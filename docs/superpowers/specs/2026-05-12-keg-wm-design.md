# keg-wm Design Spec

**Date:** 2026-05-12
**Status:** Approved (rev 2 — post-review fixes)

## Overview

keg-wm is a cross-platform window layout manager built with Tauri (Rust + Svelte). It presents as a collapsible sidebar that launches apps into named, color-coded grid slots and snaps those OS windows into position using native platform APIs. It is not a tiling WM — it does not police window positions. It is a launcher + layout organizer.

## Platform Support Matrix

| Platform | Window snapping | Focus | Tracking | Status |
|---|---|---|---|---|
| Linux / X11 | ✅ x11rb `ConfigureWindow` | ✅ `_NET_ACTIVE_WINDOW` | ✅ PID + `_NET_WM_PID` + title | First-class |
| Linux / Wayland (native) | ❌ XDG portal has no move/resize API | ⚠️ best-effort | ⚠️ PID only | Degraded — launcher-only; recommend XWayland |
| Linux / Wayland + XWayland | ✅ via XWayland bridge | ✅ | ✅ | Supported (target apps must run under XWayland) |
| macOS | ✅ AXUIElement (requires accessibility permission) | ✅ | ⚠️ PID + title | Deferred to v2 |
| Windows | ✅ `SetWindowPos` via windows-rs | ✅ | ✅ PID + HWND | Deferred to v2 |

**v1 target: Linux/X11 (first-class) + Linux/Wayland-degraded.** macOS and Windows are architecture-ready (trait impl) but not shipped in v1.

**Wayland degraded mode:** On pure Wayland without XWayland, snapping is disabled. keg-wm still launches apps and tracks them as a launcher. A persistent banner warns: "Wayland detected — window snapping requires XWayland. Apps will launch but won't be positioned."

## App Model

**Launcher panel (Model C).** keg-wm opens apps and immediately snaps them to screen positions. It does not embed terminals or control windows it didn't launch (no arbitrary window adoption). All slots are pre-configured with a default action; clicking a slot runs that action and positions the resulting window.

## UI: Collapsible Sidebar

keg-wm is a persistent, collapsible sidebar pinned to the left edge of the primary monitor. It is always-on-top (Z-order above managed app windows). Managed app windows sit below it — slots that overlap the sidebar area are offset by sidebar width automatically.

**Expanded state:**
- Narrow sidebar (~180px) always visible
- Header row: "KEG-WM" label + collapse button (‹)
- Layout badge below header: current layout name + "⊞ layouts" button
- Slot list (scrollable): one SlotCard per slot
- Footer: "⚙ settings" + "+ add slot"

**Collapsed state:**
- Narrow icon rail (~32px)
- Expand button (›) at top
- Colored squares for each slot (slot color, click to focus app)

**Sidebar width** is configurable in settings. Changing it triggers immediate `apply_layout` — all live windows recompute their rects and reposition.

**Z-order:** keg-wm sidebar window uses `_NET_WM_STATE_ABOVE` (X11) / `NSWindowLevel.floating` (macOS) / `HWND_TOPMOST` (Win32). Managed windows are never raised above it.

## Slot Card

Each slot has two distinct hit zones — no interaction collision:

```
┌─────────────────────┐
│ [RENAME ZONE] WORK ✎│  ← colored header bar; entire header = rename zone (contenteditable on click);
├─────────────────────┤    pencil icon = settings popover (stops rename propagation)
│                     │
│   vim server.js     │  ← [LAUNCH ZONE] main body; click = default action (launch or focus)
│   PID 12304         │
│                     │
│         ▾           │  ← centered dropdown trigger at bottom edge (stops launch propagation)
└─────────────────────┘
```

- Clicking the **header bar** → activates contenteditable rename. Commit on Enter or blur.
- Clicking the **pencil icon** → opens settings popover. Does NOT trigger rename.
- Clicking the **body** → default action. Does NOT trigger rename.
- Clicking the **`▾`** → opens app picker. Does NOT trigger launch.
- **Right-clicking anywhere on slot** → color picker (8 presets).

**Slot states:**
- **Empty:** shows `+` and "click to open terminal", dashed border
- **Active:** shows app name + PID
- **Crashed:** shows "⚠ crashed", click to relaunch
- **Focus-denied:** slot border pulses orange for 1s, tooltip "Window did not accept focus"

**`▾` dropdown options** (configurable in settings):
- Terminal (default)
- Browser
- File Manager
- Git Diff Visualizer
- Custom command…
- _(user-defined entries from `config.json`)_

**Slot settings popover** (pencil icon, compact, dismisses on outside click):
- Name field
- Color swatches (8 presets)
- Default action selector
- Custom command field
- Save / close buttons

## Layout System

### Layout Picker

Opened via "⊞ layouts" button. Slides out as a panel overlapping the main screen area (not a separate window). Tabs across top: **1 | 2 | 3 | 4 | 5 | 6 | 7+**. Selecting a tab shows all built-in layouts for that window count as visual thumbnails (16:10 aspect ratio miniatures). Active layout highlighted. Click any thumbnail to apply instantly — all live windows rearrange.

Footer: "+ custom layout" to define a new arrangement.

### Layout Definition

Layouts store fractional slot positions (0.0–1.0), resolved to pixel rects at runtime. The available rect is `(screen_width - sidebar_width) × screen_height`, offset by `sidebar_width` on X. Resolution-independent.

```json
{
  "id": "2x2-grid",
  "name": "2×2 grid",
  "window_count": 4,
  "slots": [
    { "x": 0.0, "y": 0.0, "w": 0.5, "h": 0.5 },
    { "x": 0.5, "y": 0.0, "w": 0.5, "h": 0.5 },
    { "x": 0.0, "y": 0.5, "w": 0.5, "h": 0.5 },
    { "x": 0.5, "y": 0.5, "w": 0.5, "h": 0.5 }
  ]
}
```

### Built-in Layouts (per count)

- **1:** fullscreen
- **2:** side-by-side, stacked, 70/30 split, 30/70 split
- **3:** equal thirds (H), equal thirds (V), main+2 right, main+2 bottom, 2 left+main
- **4:** 2×2 grid, main+3 right, main+3 bottom, 3 top+1 bottom, 4 columns, 4 rows, wide-top+col-right, 1 left+3 right
- **5:** 2×2+1 bottom, 2×2+1 right, main+4 right, main+4 bottom, 1 left+2 mid+2 right
- **6:** 2×3, 3×2, main+5
- **7+:** user-defined only

## Multi-Monitor

**v1: primary monitor only.** All slots and the sidebar target `screen 0` (the monitor marked primary by the OS/WM). Layout rects are computed against primary monitor dimensions only.

**Monitor hotplug:** When screens change (connect/disconnect/resize), `WindowManager::on_screen_change()` fires. keg-wm recomputes primary monitor dimensions and calls `apply_layout` with the current layout. Windows on disconnected monitors that were keg-wm slots are repositioned to primary.

**v2 (future):** Per-monitor layout support — each monitor gets its own sidebar + layout. Not in scope for v1.

## Session Persistence

Full persistence across restarts. On close, saves complete state to `~/.config/keg-wm/session.json`. On startup, restores everything.

### Window Tracking

`window_id` alone is not stable across app restarts (X11 reuses IDs). keg-wm tracks windows with a composite key:

| Field | Purpose |
|---|---|
| `pid` | Primary identifier — checked first |
| `wm_class` | X11 `WM_CLASS` hint — used to filter candidates |
| `title_hint` | Last known window title — tiebreak when multiple windows share a PID |
| `startup_id` | X11 startup notification ID (set before `exec`) — most reliable for fresh launches |

On restore: PID alive → scan X11 window tree for windows matching `pid` + `wm_class` → pick best title match → reposition. If no match found → slot shows empty.

**Slot state saved per slot:**
```json
{
  "id": "slot-1",
  "name": "WORK",
  "color": "#e94560",
  "default_action": "terminal",
  "custom_command": null,
  "pid": 12304,
  "wm_class": "kitty",
  "title_hint": "vim server.js",
  "startup_id": "keg-wm-slot-1-1746000000"
}
```

**Restore logic:**
1. Load `session.json`
2. For each slot with a saved PID: call `is_alive(pid)`
3. If alive: scan window tree for `(pid, wm_class)` match, pick best by `title_hint` → reposition to slot rect
4. If dead or not found: slot shows empty, logs "lost: WORK (PID 12304)"
5. User manually relaunches dead slots

## Architecture

### Layers

```
Frontend (Svelte + TypeScript — Tauri WebView)
  Sidebar · SlotCard · LayoutPicker · SlotSettingsPopover · SettingsPage

        ↕  Tauri IPC (commands + events)

Backend (Rust)
  LayoutEngine   — computes pixel rects from fractional layout + screen size
  SessionStore   — reads/writes ~/.config/keg-wm/ JSON files
  AppLauncher    — spawns processes, sets startup_id env var, tracks PIDs
  WindowManager  — trait with platform impls
  ConfigManager  — global settings (terminal emulator, app list, sidebar width)

        ↕  platform-specific impls

Platform Adapters (Rust)
  X11Adapter     — x11rb (first-class; v1)
  WaylandAdapter — launcher-only degraded mode (v1); XWayland bridge optional
  MacOSAdapter   — AXUIElement via accessibility API (v2)
  Win32Adapter   — windows-rs SetWindowPos/MoveWindow (v2)
```

### Key IPC Commands

| Command | Description |
|---|---|
| `launch_slot(id)` | Spawn app for slot, snap window to rect |
| `focus_slot(id)` | Bring slot's window to front |
| `apply_layout(layout_id)` | Recompute all rects, move all live windows |
| `update_slot(id, patch)` | Update name/color/action, save session |
| `kill_slot(id)` | Kill process, clear slot state |
| `get_session()` | Return full session state to frontend |
| `get_layouts()` | Return all layouts grouped by window count |
| `save_custom_layout(def)` | Persist user-defined layout |

### `WindowManager` Trait

```rust
trait WindowManager {
    fn move_resize(&self, window_id: WindowId, rect: PixelRect) -> Result<()>;
    fn focus(&self, window_id: WindowId) -> Result<FocusResult>;
    fn find_window(&self, pid: u32, wm_class: &str, title_hint: &str) -> Option<WindowId>;
    fn is_alive(&self, pid: u32) -> bool;
    fn screen_rect(&self) -> PixelRect;
    fn on_screen_change(&self, handler: Box<dyn Fn(Vec<Screen>) + Send>);
}

enum FocusResult { Ok, Denied }
```

`focus()` returns `Denied` when the WM rejects the request (e.g. focus-stealing prevention). Frontend responds by pulsing the slot border orange.

### macOS Accessibility Permission Flow

On macOS, `AXUIElement` requires the Accessibility permission. On first launch (or after permission is revoked):

1. keg-wm detects permission missing via `AXIsProcessTrusted()`
2. Shows modal: "keg-wm needs Accessibility permission to move windows. Open System Settings → Privacy & Security → Accessibility and enable keg-wm."
3. Button: "Open System Settings" → calls `open x-apple.systempreferences:...`
4. Polls `AXIsProcessTrusted()` every 2s; auto-dismisses modal when granted
5. Until granted: runs in launcher-only degraded mode (same as Wayland)

## Config Files

```
~/.config/keg-wm/
  config.json        # global settings
  session.json       # active layout + all slot state
  layouts/
    builtin.json     # shipped layouts (read-only)
    custom.json      # user-defined layouts
```

**`config.json`:**
```json
{
  "terminal_emulator": "kitty",
  "browser": "firefox",
  "sidebar_width": 180,
  "default_layout": "2x2-grid",
  "app_menu": [
    { "label": "Terminal", "command": "kitty" },
    { "label": "Browser", "command": "firefox" },
    { "label": "File Manager", "command": "nautilus" },
    { "label": "Git Diff", "command": "lazygit" }
  ]
}
```

## Error Handling

| Scenario | Behavior |
|---|---|
| App crashes | Slot shows "⚠ crashed"; click to relaunch |
| PID dead on restore | Slot shows empty; logs lost window info |
| Window not found by composite key | Slot shows empty; user relaunches |
| Window moved externally | No enforcement; resnap on next layout apply |
| Focus request denied by WM | Slot border pulses orange 1s; tooltip "Window did not accept focus" |
| Wayland (no XWayland) | Persistent banner; launcher-only mode; snapping disabled |
| Monitor hotplug | Recompute primary rect; reapply current layout |
| Sidebar width changed | Trigger `apply_layout`; all windows reposition |
| Command not found | Slot shows "⚠ command not found: `<cmd>`" with edit button |
| Platform adapter error | Log error; slot remains functional as launcher without snapping |
| macOS: no accessibility permission | Modal with instructions; degraded launcher-only mode until granted |

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Tauri 2.x |
| Frontend | Svelte 5 + TypeScript |
| Backend | Rust (stable) |
| Linux/X11 | x11rb |
| Linux/Wayland | launcher-only (zbus for detection) |
| macOS (v2) | AXUIElement / accessibility-rs |
| Windows (v2) | windows-rs |
| Persistence | JSON (serde_json) |
| Build | cargo + vite |
