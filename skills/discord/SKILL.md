---
name: discord
description: "Use when controlling Discord from Moltbot via the discord tool: send or edit messages, react, post stickers, upload emojis, run polls, manage threads and pins, search messages, create or edit channels and categories, fetch permissions or member info, or handle moderation actions."
metadata: {"moltbot":{"emoji":"🎮","requires":{"config":["channels.discord"]}}}
---

# Discord

Manage Discord messages, reactions, threads, polls, channels, and moderation through Moltbot's discord tool. Uses the bot token configured for Moltbot.

## Workflow

1. **Identify the target** — collect `channelId`, `guildId`, or `user:<id>` from message context lines (which include `discord message id` and `channel` fields).
2. **Choose an action** — see Actions below.
3. **Execute** — pass the action as JSON to the discord tool.

**Key format differences:**
- `sendMessage` uses `to: "channel:<id>"` or `to: "user:<id>"` for DMs — not `channelId`.
- Other actions (`react`, `readMessages`, `editMessage`, etc.) use `channelId` directly.
- `fetchMessage` accepts a `messageId` or a full link like `https://discord.com/channels/<guildId>/<channelId>/<messageId>`.

## Actions

### Messages

**Send a message:**
```json
{"action": "sendMessage", "to": "channel:123", "content": "Hello from Moltbot"}
```

With media: add `"mediaUrl": "file:///tmp/audio.mp3"` (supports local `file:///` and remote `https://`). Optional `"replyTo": "<messageId>"` to reply.

**Edit / delete:**
```json
{"action": "editMessage", "channelId": "123", "messageId": "456", "content": "Fixed typo"}
```
```json
{"action": "deleteMessage", "channelId": "123", "messageId": "456"}
```

**Read recent / fetch single:**
```json
{"action": "readMessages", "channelId": "123", "limit": 20}
```
```json
{"action": "fetchMessage", "guildId": "999", "channelId": "123", "messageId": "456"}
```

### Reactions

```json
{"action": "react", "channelId": "123", "messageId": "456", "emoji": "✅"}
```
```json
{"action": "reactions", "channelId": "123", "messageId": "456", "limit": 100}
```

### Stickers

**Send a sticker** (up to 3 IDs per message, `to` can be `user:<id>` for DMs):
```json
{"action": "sticker", "to": "channel:123", "stickerIds": ["9876543210"], "content": "Nice work!"}
```

**Upload a sticker** (PNG/APNG/Lottie JSON, max 512KB):
```json
{"action": "stickerUpload", "guildId": "999", "name": "moltbot_wave", "description": "Moltbot waving hello", "tags": "👋", "mediaUrl": "file:///tmp/wave.png"}
```

### Emoji

**Upload custom emoji** (PNG/JPG/GIF, max 256KB; `roleIds` optional):
```json
{"action": "emojiUpload", "guildId": "999", "name": "party_blob", "mediaUrl": "file:///tmp/party.png"}
```

**List available custom emojis:**
```json
{"action": "emojiList", "guildId": "999"}
```

### Polls

`durationHours` defaults to 24, max 768 hours (32 days). 2–10 answers required.
```json
{"action": "poll", "to": "channel:123", "question": "Lunch?", "answers": ["Pizza", "Sushi", "Salad"], "allowMultiselect": false, "durationHours": 24}
```

### Threads

```json
{"action": "threadCreate", "channelId": "123", "name": "Bug triage", "messageId": "456"}
```
```json
{"action": "threadList", "guildId": "999"}
```
```json
{"action": "threadReply", "channelId": "777", "content": "Replying in thread"}
```

### Pins

```json
{"action": "pinMessage", "channelId": "123", "messageId": "456"}
```
```json
{"action": "listPins", "channelId": "123"}
```

### Search

```json
{"action": "searchMessages", "guildId": "999", "content": "release notes", "channelIds": ["123", "456"], "limit": 10}
```

### Info lookups

```json
{"action": "memberInfo", "guildId": "999", "userId": "111"}
```
```json
{"action": "roleInfo", "guildId": "999"}
```
```json
{"action": "channelInfo", "channelId": "123"}
```
```json
{"action": "channelList", "guildId": "999"}
```
```json
{"action": "permissions", "channelId": "123"}
```
```json
{"action": "voiceStatus", "guildId": "999", "userId": "111"}
```
```json
{"action": "eventList", "guildId": "999"}
```

### Channel management (disabled by default — enable via `discord.actions.channels: true`)

```json
{"action": "channelCreate", "guildId": "999", "name": "general-chat", "type": 0, "parentId": "888", "topic": "General discussion"}
```

- `type`: 0 = text, 2 = voice, 4 = category. `parentId`, `topic`, `position`, `nsfw` are optional.

```json
{"action": "categoryCreate", "guildId": "999", "name": "Projects"}
```
```json
{"action": "channelEdit", "channelId": "123", "name": "new-name", "topic": "Updated topic"}
```
```json
{"action": "channelMove", "guildId": "999", "channelId": "123", "parentId": "888", "position": 2}
```
```json
{"action": "channelDelete", "channelId": "123"}
```
```json
{"action": "categoryEdit", "categoryId": "888", "name": "Renamed Category"}
```
```json
{"action": "categoryDelete", "categoryId": "888"}
```

### Roles (disabled by default — enable via `discord.actions.roles: true`)

```json
{"action": "roleAdd", "guildId": "999", "userId": "111", "roleId": "222"}
```

### Moderation (disabled by default — enable via `discord.actions.moderation: true`)

```json
{"action": "timeout", "guildId": "999", "userId": "111", "durationMinutes": 10}
```

## Action gating

Use `discord.actions.*` config to disable/enable action groups:

| Group | Default | Actions |
|-------|---------|---------|
| `reactions` | enabled | react, reactions, emojiList |
| `stickers` | enabled | sticker |
| `polls` | enabled | poll |
| `permissions` | enabled | permissions |
| `messages` | enabled | sendMessage, editMessage, deleteMessage, readMessages, fetchMessage |
| `threads` | enabled | threadCreate, threadList, threadReply |
| `pins` | enabled | pinMessage, listPins |
| `search` | enabled | searchMessages |
| `emojiUploads` | enabled | emojiUpload |
| `stickerUploads` | enabled | stickerUpload |
| `memberInfo` | enabled | memberInfo |
| `roleInfo` | enabled | roleInfo |
| `channelInfo` | enabled | channelInfo |
| `voiceStatus` | enabled | voiceStatus |
| `events` | enabled | eventList |
| `roles` | **disabled** | roleAdd, roleRemove |
| `channels` | **disabled** | channelCreate, channelEdit, channelDelete, channelMove, categoryCreate, categoryEdit, categoryDelete |
| `moderation` | **disabled** | timeout, kick, ban |

## Discord writing style guide

- Short, punchy messages (1–3 sentences). Multiple quick replies over one wall of text.
- Use emoji for tone 🦞. Lowercase casual style is fine.
- **bold** for emphasis, `code` for technical terms, lists for multiple items, `>` for quotes.
- Avoid markdown tables (Discord renders them as raw `| text |`), `## Headers` in casual chat, and multi-paragraph essays.
