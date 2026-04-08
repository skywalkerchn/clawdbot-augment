---
name: peekaboo
description: "Use when capturing screenshots, inspecting UI elements, automating macOS interactions, or managing apps and windows with the Peekaboo CLI. Covers screen capture, element targeting, mouse/keyboard input, app/window/menu management, and vision analysis."
homepage: https://peekaboo.boo
metadata: {"moltbot":{"emoji":"👀","os":["darwin"],"requires":{"bins":["peekaboo"]},"install":[{"id":"brew","kind":"brew","formula":"steipete/tap/peekaboo","bins":["peekaboo"],"label":"Install Peekaboo (brew)"}]}}
---

# Peekaboo

Full macOS UI automation CLI: capture and inspect screens, target UI elements, drive mouse/keyboard input, and manage apps, windows, and menus. Commands share a snapshot cache and support `--json`/`-j` for scripting. Tip: run via `polter peekaboo` to ensure fresh builds.

## Workflow

1. **Check permissions**: `peekaboo permissions` (requires Screen Recording + Accessibility).
2. **Capture and annotate**: `peekaboo see --annotate --path /tmp/see.png` to get element IDs.
3. **Interact**: use element IDs from step 2 to click, type, drag, etc.
4. **Verify**: capture again or use `peekaboo image` to confirm the result.

## Features

### Core commands
- `image`: capture screenshots (screen/window/menu bar regions)
- `see`: annotated UI maps with snapshot IDs and optional vision analysis
- `capture`: live capture or video ingest + frame extraction
- `list`: apps, windows, screens, menubar, permissions
- `config`: init/show/edit/validate, providers, models, credentials
- `clean`: prune snapshot cache and temp files
- `run`: execute `.peekaboo.json` scripts

### Interaction commands
- `click`: target by ID/query/coords with smart waits
- `type`: text + control keys (`--clear`, delays, `--return`)
- `press`: special-key sequences with repeats
- `hotkey`: modifier combos like `cmd,shift,t`
- `paste`: set clipboard, paste, restore
- `drag`: drag and drop across elements/coords/Dock
- `swipe`: gesture-style drags between targets
- `scroll`: directional scrolling (targeted + smooth)
- `move`: cursor positioning with optional smoothing

### System commands
- `app`: launch/quit/relaunch/hide/unhide/switch/list apps
- `window`: close/minimize/maximize/move/resize/focus/list
- `menu`: click/list application menus + menu extras
- `menubar`: list/click status bar items
- `dock`: launch/right-click/hide/show/list Dock items
- `dialog`: click/input/file/dismiss/list system dialogs
- `clipboard`: read/write clipboard (text/images/files)
- `space`: list/switch/move-window (Spaces)
- `open`: enhanced `open` with app targeting + JSON payloads

## Common parameters

- **App/window targeting**: `--app`, `--pid`, `--window-title`, `--window-id`, `--window-index`
- **Snapshot targeting**: `--snapshot` (ID from `see`; defaults to latest)
- **Element/coords**: `--on`/`--id` (element ID), `--coords x,y`
- **Capture output**: `--path`, `--format png|jpg`, `--retina`, `--annotate`, `--analyze "prompt"`
- **Timing**: `--duration` (drag/swipe), `--delay` (type/scroll/press), `--wpm` (typing)

## Examples

### See, click, type (most reliable flow)

```bash
peekaboo see --app Safari --window-title "Login" --annotate --path /tmp/see.png
peekaboo click --on B3 --app Safari
peekaboo type "user@example.com" --app Safari
peekaboo press tab --count 1 --app Safari
peekaboo type "supersecret" --app Safari --return
```

### Capture and analyze a screen

```bash
peekaboo image --mode screen --screen-index 0 --retina --path /tmp/screen.png
peekaboo see --mode screen --screen-index 0 --analyze "Summarize the dashboard"
```

### App and window management

```bash
peekaboo app launch "Safari" --open https://example.com
peekaboo window focus --app Safari --window-title "Example"
peekaboo window set-bounds --app Safari --x 50 --y 50 --width 1200 --height 800
```

### Menu and dock interaction

```bash
peekaboo menu click --app Safari --item "New Window"
peekaboo menu click --app TextEdit --path "Format > Font > Show Fonts"
peekaboo dock launch Safari
```

### Mouse gestures and keyboard

```bash
peekaboo drag --from B1 --to T2
peekaboo scroll --direction down --amount 6 --smooth
peekaboo hotkey --keys "cmd,shift,t"
```

## Notes

- Requires Screen Recording + Accessibility permissions.
- Always use `peekaboo see --annotate` to identify element targets before clicking.
- Global flags: `--json`/`-j`, `--verbose`/`-v`, `--log-level <level>`, `--no-remote`.
