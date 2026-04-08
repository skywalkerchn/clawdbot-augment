---
name: gog
description: "Use when interacting with Google Workspace via the gog CLI: send or search Gmail, manage Calendar events, search Drive, list Contacts, read or update Sheets, and export Docs. Requires OAuth setup."
homepage: https://gogcli.sh
metadata: {"moltbot":{"emoji":"🎮","requires":{"bins":["gog"]},"install":[{"id":"brew","kind":"brew","formula":"steipete/tap/gogcli","bins":["gog"],"label":"Install gog (brew)"}]}}
---

# gog

Google Workspace CLI for Gmail, Calendar, Drive, Contacts, Sheets, and Docs.

## Workflow

1. **Setup** (once):
   - Import credentials: `gog auth credentials /path/to/client_secret.json`
   - Add account: `gog auth add you@gmail.com --services gmail,calendar,drive,contacts,docs,sheets`
   - Verify: `gog auth list`
2. **Use commands** for the target service (see below).
3. **Confirm** before sending mail or creating calendar events.

## Gmail

- **Search threads**: `gog gmail search 'newer_than:7d' --max 10`
- **Search individual messages**: `gog gmail messages search "in:inbox from:ryanair.com" --max 20 --account you@example.com`
- **Send (plain text)**: `gog gmail send --to a@b.com --subject "Hi" --body "Hello"`
- **Send (multi-line)**: `gog gmail send --to a@b.com --subject "Hi" --body-file ./message.txt`
- **Send (stdin)**: `gog gmail send --to a@b.com --subject "Hi" --body-file -`
- **Send (HTML)**: `gog gmail send --to a@b.com --subject "Hi" --body-html "<p>Hello</p>"`
- **Reply**: `gog gmail send --to a@b.com --subject "Re: Hi" --body "Reply" --reply-to-message-id <msgId>`
- **Create draft**: `gog gmail drafts create --to a@b.com --subject "Hi" --body-file ./message.txt`
- **Send draft**: `gog gmail drafts send <draftId>`

## Calendar

- **List events**: `gog calendar events <calendarId> --from <iso> --to <iso>`
- **Create event**: `gog calendar create <calendarId> --summary "Title" --from <iso> --to <iso>`
- **Create with color**: `gog calendar create <calendarId> --summary "Title" --from <iso> --to <iso> --event-color 7`
- **Update event**: `gog calendar update <calendarId> <eventId> --summary "New Title" --event-color 4`
- **Show colors**: `gog calendar colors` (IDs 1–11)

## Drive, Contacts, Sheets, Docs

- **Drive search**: `gog drive search "query" --max 10`
- **Contacts**: `gog contacts list --max 20`
- **Sheets get**: `gog sheets get <sheetId> "Tab!A1:D10" --json`
- **Sheets update**: `gog sheets update <sheetId> "Tab!A1:B2" --values-json '[["A","B"],["1","2"]]' --input USER_ENTERED`
- **Sheets append**: `gog sheets append <sheetId> "Tab!A:C" --values-json '[["x","y","z"]]' --insert INSERT_ROWS`
- **Sheets clear**: `gog sheets clear <sheetId> "Tab!A2:Z"`
- **Sheets metadata**: `gog sheets metadata <sheetId> --json`
- **Docs export**: `gog docs export <docId> --format txt --out /tmp/doc.txt`
- **Docs cat**: `gog docs cat <docId>`

## Examples

### Send a multi-line email via stdin

```bash
gog gmail send --to recipient@example.com \
  --subject "Meeting Follow-up" \
  --body-file - <<'EOF'
Hi Name,

Thanks for meeting today. Next steps:
- Item one
- Item two

Best regards,
Your Name
EOF
```

### Send an HTML email

```bash
gog gmail send --to recipient@example.com \
  --subject "Meeting Follow-up" \
  --body-html "<p>Hi Name,</p><p>Next steps:</p><ul><li>Item one</li><li>Item two</li></ul><p>Best,<br>Your Name</p>"
```

## Notes

- Set `GOG_ACCOUNT=you@gmail.com` to avoid repeating `--account`.
- Use `--json` plus `--no-input` for scripting.
- `--body` does not unescape `\n` — use `--body-file` or a heredoc for multi-line content.
- `gog gmail search` returns one row per thread; `gog gmail messages search` returns each individual email separately.
- Confirm before sending mail or creating events.
