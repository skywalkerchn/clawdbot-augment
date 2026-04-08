---
name: canvas
description: "Use when displaying HTML content on connected Moltbot nodes (Mac, iOS, Android) via the canvas tool: present games, visualizations, or dashboards; navigate, snapshot, eval JavaScript, or hide canvas views on remote nodes."
metadata: {"moltbot":{"emoji":"🖼️","requires":{"config":["canvasHost"]}}}
---

# Canvas

Present web content on any connected Moltbot node's canvas view. Supports games, visualizations, dashboards, and interactive HTML demos across Mac, iOS, and Android.

## Architecture

```
Canvas Host (HTTP :18793) → Node Bridge (TCP :18790) → Node App (WebView)
```

- **Canvas Host**: serves static HTML/CSS/JS from `canvasHost.root`
- **Node Bridge**: relays canvas URLs to connected nodes
- **Node Apps**: render content in a WebView

## Workflow

1. **Place HTML files** in the canvas root directory (default `~/clawd/canvas/`).
2. **Determine canvas host URL** based on `gateway.bind` setting:
   - `loopback` → `http://127.0.0.1:18793/__moltbot__/canvas/<file>.html`
   - `lan`/`tailnet`/`auto` → `http://<hostname>:18793/__moltbot__/canvas/<file>.html`
3. **Find connected nodes**: `moltbot nodes list` (look for Mac/iOS/Android with canvas capability).
4. **Present content**: `canvas action:present node:<node-id> target:<full-url>`
5. **Navigate, snapshot, or hide**:
   - `canvas action:navigate node:<node-id> url:<new-url>`
   - `canvas action:snapshot node:<node-id>`
   - `canvas action:hide node:<node-id>`

## Actions

| Action | Description |
|--------|-------------|
| `present` | Show canvas with optional target URL |
| `hide` | Hide the canvas |
| `navigate` | Navigate to a new URL |
| `eval` | Execute JavaScript in the canvas |
| `snapshot` | Capture screenshot of canvas |

## Configuration

In `~/.clawdbot/moltbot.json`:

```json
{
  "canvasHost": {
    "enabled": true,
    "port": 18793,
    "root": "/Users/you/clawd/canvas",
    "liveReload": true
  },
  "gateway": {
    "bind": "auto"
  }
}
```

### Bind modes

| Bind Mode | Server Binds To | Canvas URL Uses |
|-----------|-----------------|-----------------|
| `loopback` | 127.0.0.1 | localhost (local only) |
| `lan` | LAN interface | LAN IP address |
| `tailnet` | Tailscale interface | Tailscale hostname |
| `auto` | Best available | Tailscale > LAN > loopback |

When bound to Tailscale, nodes receive URLs like `http://<tailscale-hostname>:18793/__moltbot__/canvas/<file>.html`. Localhost URLs will not work in that mode since the node resolves the Tailscale hostname from the bridge.

### Live reload

When `liveReload: true` (default), the canvas host watches the root directory for changes, injects a WebSocket client into HTML files, and automatically reloads connected canvases when files change.

## Examples

### Present a game on a connected Mac node

```bash
moltbot nodes list
# → mac-63599bc4-b54d-4392-9048-b97abd58343a (canvas: true)
```

```
canvas action:present node:mac-63599bc4-b54d-4392-9048-b97abd58343a target:http://peters-mac-studio-1.sheep-coho.ts.net:18793/__moltbot__/canvas/snake.html
```

### Create and display custom HTML

```bash
cat > ~/clawd/canvas/my-game.html << 'HTML'
<!DOCTYPE html>
<html>
<head><title>My Game</title></head>
<body>
  <h1>Hello Canvas!</h1>
</body>
</html>
HTML
```

Then present it: `canvas action:present node:<node-id> target:http://<host>:18793/__moltbot__/canvas/my-game.html`

### Find your Tailscale hostname

```bash
tailscale status --json | jq -r '.Self.DNSName' | sed 's/\.$//'
```

## Debugging

- **White screen**: URL mismatch between server bind and node expectation. Check `gateway.bind` in config, verify port with `lsof -i :18793`, test URL with `curl`.
- **"node required" error**: always specify `node:<node-id>` parameter.
- **"node not connected"**: node is offline — run `moltbot nodes list` to find online nodes.
- **Content not updating**: verify `liveReload: true` in config and that the file is in the canvas root directory.

## Notes

- Keep HTML self-contained (inline CSS/JS) for best results.
- The `/__moltbot__/canvas/` URL prefix is defined by `CANVAS_HOST_PATH` constant.
- The canvas persists until you `hide` it or navigate away.
- A2UI JSON push is WIP — use HTML files for now.
