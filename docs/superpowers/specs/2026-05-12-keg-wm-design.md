# keg-wm Design Spec

**Date:** 2026-05-12
**Status:** Approved

## Overview

keg-wm is a cross-platform window layout manager for Ubuntu (and macOS/Windows) built with Tauri (Rust + Svelte). It presents as a collapsible sidebar that launches apps into named, color-coded grid slots and snaps those OS windows into position using native platform APIs. It is not a tiling WM — it does not police window positions. It is a launcher + layout organizer.

## App Model

**Launcher panel (Model C).** keg-wm opens apps and immediately snaps them to screen positions. It does not embed terminals or control windows it didn't launch (no window adoption). All slots are pre-configured with a default action; clicking a slot runs that action and positions the resulting window.

## UI: Collapsible Sidebar

keg-wm is a persistent, collapsible sidebar pinned to the left edge of the screen.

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

**Sidebar width** is configurable in settings.

## Slot Card

Each slot displays as a card in the sidebar:

```
┌─────────────────────┐
│ WORK              ✎ │  ← colored header bar; click name to rename inline; pencil = settings popover
├─────────────────────┤
│                     │
│   vim server.js     │  ← main clickable area; click = default action (launch or focus)
│   PID 12304         │
│                     │
│         ▾           │  ← centered dropdown trigger at bottom edge
└─────────────────────┘
```

**Slot states:**
- **Empty:** shows `+` and "click to open terminal", dashed border
- **Active:** shows app name + PID
- **Crashed:** shows "⚠ crashed", click to relaunch

**Interactions:**
- **Click main area:** run default action (launch app if empty, focus window if active)
- **Click header name:** inline rename (contenteditable)
- **Right-click slot:** color picker popover (8 preset colors)
- **Click pencil icon (✎):** slot settings popover
- **Click `▾` dropdown:** app picker menu

**`▾` dropdown options** (configurable in settings):
- Terminal (default)
- Browser
- File Manager
- Git Diff Visualizer
- Custom command…
- _(user-defined entries)_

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

Layouts are stored as JSON with fractional slot positions (0.0–1.0), resolved to pixel coordinates at runtime against screen dimensions. This makes layouts resolution-independent.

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

Sidebar width is subtracted from available screen width before computing slot pixel rects.

### Built-in Layouts (per count)

- **1:** fullscreen
- **2:** side-by-side, stacked, 70/30 split, 30/70 split
- **3:** equal thirds (H), equal thirds (V), main+2 right, main+2 bottom, 2 left+main
- **4:** 2×2 grid, main+3 right, main+3 bottom, 3 top+1 bottom, 4 columns, 4 rows, wide-top+col-right, 1 left+3 right
- **5:** 2×2+1 bottom, 2×2+1 right, main+4 right, main+4 bottom, 1 left+2 mid+2 right
- **6:** 2×3, 3×2, main+5
- **7+:** user-defined only

## Session Persistence

Full persistence across restarts. On close, keg-wm saves complete state to `~/.config/keg-wm/session.json`. On startup, it restores everything.

**Slot state saved per slot:**
```json
{
  "id": "slot-1",
  "name": "WORK",
  "color": "#e94560",
  "default_action": "terminal",
  "custom_command": null,
  "pid": 12304,
  "window_id": "0x03a00012"
}
```

**Restore logic:**
1. Load `session.json`
2. For each slot with a saved PID: check if process still alive
3. If alive: locate the previously-launched window by saved `window_id`, reposition to slot rect
4. If dead: slot shows empty, logs "lost: WORK (PID 12304)"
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
  AppLauncher    — spawns processes, tracks PIDs
  WindowManager  — trait with platform impls
  ConfigManager  — global settings (terminal emulator, app list, sidebar width)

        ↕  platform-specific impls

Platform Adapters (Rust)
  X11Adapter     — x11rb crate (Linux/X11)
  WaylandAdapter — zbus + XDG desktop portal (Linux/Wayland)
  MacOSAdapter   — accessibility-rs / core-graphics (macOS)
  Win32Adapter   — windows-rs SetWindowPos/MoveWindow (Windows)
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
    fn focus(&self, window_id: WindowId) -> Result<()>;
    fn find_window_for_pid(&self, pid: u32) -> Option<WindowId>;
    fn is_alive(&self, pid: u32) -> bool;
}
```

Each platform adapter implements this trait. Selected at startup based on detected environment.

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
| Window moved externally | No enforcement; resnap on next layout apply |
| X11 not available (Wayland-only) | Warn on startup; suggest XWayland; snapping disabled |
| Command not found | Slot shows "⚠ command not found: `<cmd>`" with edit button |
| Platform adapter error | Log error; slot remains functional as launcher without snapping |

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Tauri 2.x |
| Frontend | Svelte 5 + TypeScript |
| Backend | Rust (stable) |
| Linux/X11 | x11rb |
| Linux/Wayland | zbus + XDG portal |
| macOS | accessibility-rs / core-graphics |
| Windows | windows-rs |
| Persistence | JSON (serde_json) |
| Build | cargo + vite |
