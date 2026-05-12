# keg-wm Design Spec

**Date:** 2026-05-12
**Status:** Approved (rev 3 — post-review freeze)

## Overview

keg-wm is a cross-platform window layout manager built with Tauri (Rust + Svelte). It presents as a collapsible sidebar that launches apps into named, color-coded grid slots and snaps those OS windows into position using native platform APIs. It is not a tiling WM — it does not police window positions. It is a launcher + layout organizer.

## Platform Support Matrix

| Platform | Window snapping | Focus | Window tracking | Status |
|---|---|---|---|---|
| Linux / X11 | ✅ x11rb `ConfigureWindow` | ✅ `_NET_ACTIVE_WINDOW` | ✅ startup_id + PID + WM_CLASS + title | **v1 first-class** |
| Linux / Wayland (no XWayland) | ❌ no portal move/resize API | ⚠️ best-effort | PID-only (no WM_CLASS scan) | **v1 degraded** |
| Linux / Wayland + XWayland | ✅ via XWayland bridge | ✅ | ✅ same as X11 | v1 supported (opt-in) |
| macOS | ✅ AXUIElement | ✅ | ⚠️ PID + title | v2 (deferred) |
| Windows | ✅ `SetWindowPos` | ✅ | ✅ PID + HWND | v2 (deferred) |

**Wayland degraded mode:** Pure Wayland (no XWayland) — keg-wm launches apps and tracks liveness by PID only. No window scan, no WM_CLASS introspection (Wayland compositor does not expose this). Snapping and focus disabled. A persistent banner states: "Wayland detected — window snapping requires XWayland. Apps launch but won't be positioned." Slots in this mode show "active (unpositioned)" when PID is alive.

## App Model

**Launcher panel (Model C).** keg-wm opens apps and snaps them to screen positions. It does not embed terminals or control arbitrary windows it did not launch. All slots have a configured default action; clicking a slot runs it and positions the result.

## UI: Collapsible Sidebar

keg-wm is a persistent sidebar pinned to the left edge of the primary monitor.

**Expanded state:**
- Width ~180px (configurable); changing width debounces 200ms then triggers `apply_layout`
- Header: "KEG-WM" label + collapse button (‹)
- Layout badge: current layout name + "⊞ layouts" button
- Slot list (scrollable)
- Footer: "⚙ settings" + "+ add slot"

**Collapsed state:**
- Icon rail ~32px wide
- Expand button (›) at top
- Colored squares per slot; click to focus app

**Z-order and fullscreen policy:**

keg-wm requests always-on-top via `_NET_WM_STATE_ABOVE` (X11), `NSWindowLevel.floating` (macOS), `HWND_TOPMOST` (Win32). This does not beat `_NET_WM_STATE_FULLSCREEN` — fullscreen apps render above the sidebar. keg-wm accepts this; it is not possible to reliably overlay a fullscreen app without clearing its fullscreen state.

**Policy:** keg-wm does not clear fullscreen state on any window. If a managed slot app goes fullscreen, the sidebar is hidden behind it. A global hotkey (`Super+\``, configurable) toggles sidebar visibility to let the user escape. This is the simplest policy consistent with not policing window state.

## Slot Card

Two distinct hit zones — no collision:

```
┌─────────────────────┐
│ [RENAME ZONE]  WORK ✎│  ← entire colored header = rename zone (contenteditable on click)
├─────────────────────┤    pencil icon (✎) = settings popover; stopPropagation — does NOT trigger rename
│                     │
│   vim server.js     │  ← [LAUNCH ZONE] body; click = default action
│   PID 12304         │
│                     │
│         ▾           │  ← dropdown trigger; stopPropagation — does NOT trigger launch
└─────────────────────┘
```

- **Click header** → contenteditable rename. Commit on Enter or blur.
- **Click pencil (✎)** → slot settings popover. Stops rename propagation.
- **Click body** → default action (launch if empty, focus if active). Stops rename propagation.
- **Click `▾`** → app picker dropdown. Stops launch propagation.
- **Right-click anywhere on slot** → color picker (8 presets).

### Slot States and Composition

Persistent states (mutually exclusive, in priority order):

| Priority | State | Display | Exit condition |
|---|---|---|---|
| 1 (highest) | crashed | "⚠ crashed" — red border, click to relaunch | Successful relaunch (window found + snapped) → active; failed relaunch → stays crashed |
| 2 | empty | `+` icon, dashed border, "click to open terminal" | Launch initiated → polling; window found → active |
| 3 | active | app name + PID | Process dies → crashed; user kills → empty |
| 4 (Wayland only) | active (unpositioned) | app name + PID + "unpositioned" badge | Process dies → crashed |

Transient overlay (does not change persistent state, clears after 1s):

| Trigger | Overlay |
|---|---|
| Focus request denied by WM | Slot border pulses orange, tooltip "Window did not accept focus" |

### Preset Colors

8 preset swatches; header text (slot name) auto-selects black or white for WCAG AA contrast:

| Name | Hex | Text color |
|---|---|---|
| Red | `#e94560` | white |
| Teal | `#4ecdc4` | black |
| Amber | `#f7b731` | black |
| Purple | `#a29bfe` | black |
| Blue | `#74b9ff` | black |
| Green | `#55efc4` | black |
| Pink | `#fd79a8` | black |
| Grey | `#636e72` | white |

### `▾` Dropdown Options

Configurable in `config.json → app_menu`. Default:
- Terminal
- Browser
- File Manager
- Git Diff Visualizer
- Custom command…

### Slot Settings Popover

Compact popover (pencil icon), dismisses on outside click:
- Name field
- Color swatches (8 presets)
- Default action selector
- Custom command field
- Save / close

## Layout System

### Layout Picker

Opened via "⊞ layouts". Slides out as a panel overlapping the main area (not a new window). Tabs: **1 | 2 | 3 | 4 | 5 | 6 | 7+**. Each tab shows all layouts for that count as 16:10 thumbnails. Active layout highlighted. Click to apply instantly.

Footer: "+ custom layout".

### Layout Definition

Fractional positions (0.0–1.0), resolved to pixels at runtime. Available rect = `(screen_width - sidebar_width) × screen_height`, X-offset by `sidebar_width`.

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

### Built-in Layouts

- **1:** fullscreen
- **2:** side-by-side, stacked, 70/30 split, 30/70 split
- **3:** equal thirds (H), equal thirds (V), main+2 right, main+2 bottom, 2 left+main
- **4:** 2×2 grid, main+3 right, main+3 bottom, 3 top+1 bottom, 4 columns, 4 rows, wide-top+col-right, 1 left+3 right
- **5:** 2×2+1 bottom, 2×2+1 right, main+4 right, main+4 bottom, 1 left+2 mid+2 right
- **6:** 2×3, 3×2, main+5
- **7+:** user-defined only

## Multi-Monitor

**v1: primary monitor only.** All slots target the primary monitor. LayoutEngine calls `WindowManager::screens()`, picks the screen with `is_primary: true`. If none is marked primary, falls back to `screens()[0]`.

**Launch-to-primary:** On fresh app launch, keg-wm immediately calls `move_resize` after the window is found to snap it onto the primary monitor. Apps that open on a secondary monitor by default are corrected at snap time, not at hotplug time.

**Monitor hotplug:** `on_screen_change(Vec<Screen>)` fires when displays connect/disconnect/resize. LayoutEngine selects the new primary, recomputes rects, calls `apply_layout`. Managed windows on a disconnected display are repositioned to primary.

**v2 (future):** per-monitor layouts.

## Session Persistence

Full persistence. On close, saves to `~/.config/keg-wm/session.json`. On startup, restores.

### Window Tracking Strategy

Two distinct flows — fresh launch vs. restore:

**Fresh launch (no prior window_id):**
1. Set `DESKTOP_STARTUP_ID=keg-wm-<slot-id>-<timestamp>` in child env before `exec`
2. Poll X11 every 200ms for up to 10s:
   - **Pass 1:** find window with `_NET_STARTUP_ID` == our startup_id (most reliable)
   - **Pass 2 (fallback):** find window with `WM_CLASS` == expected class, created after spawn timestamp
   - **Pass 3 (last resort):** find any window with `WM_CLASS` == expected class
3. On match: record `(pid, wm_class, window_id, title_hint)` → save session
4. On 10s timeout: slot shows "⚠ window not found"; stays empty; user can retry

Note: startup_id works for GTK, Qt, and most X11-aware apps. Electron apps may not set `_NET_STARTUP_ID` — fall through to pass 2 immediately. 10s covers slow Electron/browser cold starts.

**Restore (PID saved from prior session):**
1. Check `is_alive(pid)` — if dead, slot is empty
2. **PID reuse guard (cross-reboot):** read `/proc/<pid>/comm` (Linux) or platform equivalent. If the process name does not match the base name of `wm_class`, the PID has been reused by a different process — treat as dead, slot is empty.
3. Scan X11 window tree for windows matching `pid` + `wm_class` (equality assertion — skip windows with non-matching WM_CLASS even if PID matches)
4. If multiple matches, prefer best `title_hint` substring match
5. If exactly one match, use it (WM_CLASS equality already confirmed in step 3)
6. On no match: slot is empty

**Wayland mode tracking:** PID-only. No window scan (WM_CLASS not accessible). `is_alive(pid)` is the only check. Slots show "active (unpositioned)" when alive.

### Slot State in `session.json`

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

## Architecture

### Layers

```
Frontend (Svelte + TypeScript — Tauri WebView)
  Sidebar · SlotCard · LayoutPicker · SlotSettingsPopover · SettingsPage

        ↕  Tauri IPC (commands + events)

Backend (Rust)
  LayoutEngine   — computes pixel rects; calls wm.screens() to get primary
  SessionStore   — reads/writes ~/.config/keg-wm/ JSON files
  AppLauncher    — spawns processes, sets DESKTOP_STARTUP_ID, polls for window
  WindowManager  — trait with platform impls
  ConfigManager  — global settings

        ↕  platform impls

Platform Adapters (Rust)
  X11Adapter     — x11rb (v1 first-class)
  WaylandAdapter — PID-only degraded mode (v1)
  MacOSAdapter   — AXUIElement (v2)
  Win32Adapter   — windows-rs (v2)
```

### Key IPC Commands

| Command | Description |
|---|---|
| `launch_slot(id)` | Spawn app, poll for window, snap to rect |
| `focus_slot(id)` | Bring slot's window to front |
| `apply_layout(layout_id)` | Recompute all rects, move all live windows |
| `update_slot(id, patch)` | Update name/color/action, save session |
| `kill_slot(id)` | SIGTERM → 2s wait → SIGKILL; clear slot state on confirmed dead |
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
    fn screens(&self) -> Vec<Screen>;                                       // LayoutEngine picks primary
    fn on_screen_change(&self, handler: Box<dyn Fn(Vec<Screen>) + Send>);  // symmetrical with screens()
}

enum FocusResult { Ok, Denied }

struct Screen {
    id: u32,
    rect: PixelRect,
    is_primary: bool,
}
```

`focus()` returns `Denied` when WM rejects (focus-stealing prevention). Frontend responds with orange pulse on slot border (1s transient overlay).

### macOS Accessibility Permission Flow (v2)

1. On launch, call `AXIsProcessTrusted()`
2. If false: show modal — "keg-wm needs Accessibility permission to move windows. Open System Settings → Privacy & Security → Accessibility and enable keg-wm." + "Open System Settings" button
3. Poll `AXIsProcessTrusted()` every 2s; auto-dismiss when granted
4. Until granted: Wayland-equivalent degraded mode (launcher-only)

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
  "sidebar_hotkey": "Super+`",    // keg-wm tries to register on startup; on conflict, shows warning in settings with rebind UI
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
| App crashes | Slot → "⚠ crashed"; click to relaunch |
| PID dead on restore | Slot → empty; log "lost: WORK (PID 12304)" |
| Window not found after 3s poll | Slot → "⚠ window not found"; stays empty; user retries |
| Window moved externally | No enforcement; resnap on next layout apply |
| Focus denied by WM | Orange pulse on slot (1s transient); tooltip "Window did not accept focus" |
| Slot is crashed AND receives focus-deny | Show "⚠ crashed" (crashed takes priority; focus-deny is transient only on active slots) |
| Wayland (no XWayland) | Persistent banner; launcher-only; "active (unpositioned)" state |
| Monitor hotplug | Recompute primary; reapply current layout |
| Sidebar width changed | 200ms debounce; then `apply_layout` reflow |
| App goes fullscreen | Sidebar hidden behind it; `Super+\`` toggles sidebar visibility |
| Hotkey `Super+\`` already claimed by WM | Registration fails silently; settings page shows "Hotkey conflict — rebind in Settings" banner |
| Command not found | Slot → "⚠ command not found: `<cmd>`" with edit button |
| `kill_slot` | SIGTERM → wait 2s → SIGKILL; slot cleared when process confirmed dead |
| Platform adapter error | Log error; slot functional as launcher; snapping disabled with badge |
| macOS: no accessibility permission | Modal with instructions; degraded launcher-only until granted |

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Tauri 2.x |
| Frontend | Svelte 5 + TypeScript |
| Backend | Rust (stable) |
| Linux/X11 | x11rb |
| Linux/Wayland | PID-only degraded (zbus for detection) |
| macOS (v2) | AXUIElement / accessibility-rs |
| Windows (v2) | windows-rs |
| Persistence | JSON (serde_json) |
| Build | cargo + vite |
