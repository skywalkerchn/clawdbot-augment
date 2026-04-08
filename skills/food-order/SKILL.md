---
name: food-order
description: "Use when reordering Foodora orders or tracking delivery ETA and status with ordercli. Requires explicit user confirmation before placing any order. Triggers: order food, reorder, track ETA."
homepage: https://ordercli.sh
metadata: {"moltbot":{"emoji":"🥡","requires":{"bins":["ordercli"]},"install":[{"id":"go","kind":"go","module":"github.com/steipete/ordercli/cmd/ordercli@latest","bins":["ordercli"],"label":"Install ordercli (go)"}]}}
---

# Food Order (Foodora via ordercli)

Reorder previous Foodora orders safely and track delivery status. Always preview first and confirm only on explicit user approval.

## Safety rules

- **Never** run `ordercli foodora reorder ... --confirm` unless the user explicitly confirms placing the order.
- Always preview first, show what will happen, then ask for confirmation.
- If user is unsure, stop at preview and ask questions.

## Workflow

1. **Setup** (once per device):
   - Set country: `ordercli foodora countries` then `ordercli foodora config set --country AT`
   - Login (preferred, no password): `ordercli foodora session chrome --url https://www.foodora.at/ --profile "Default"`
   - Login (password): `ordercli foodora login --email you@example.com --password-stdin`

2. **Find what to reorder**:
   - List recent orders: `ordercli foodora history --limit 10`
   - Show order details: `ordercli foodora history show <orderCode>`
   - Machine-readable: `ordercli foodora history show <orderCode> --json`

3. **Preview the reorder** (no cart changes):
   - `ordercli foodora reorder <orderCode>`

4. **Place the reorder** (requires explicit user confirmation):
   - `ordercli foodora reorder <orderCode> --confirm`
   - With specific address: `ordercli foodora reorder <orderCode> --confirm --address-id <id>`

5. **Track the order**:
   - Active orders with ETA: `ordercli foodora orders`
   - Live updates: `ordercli foodora orders --watch`
   - Single order detail: `ordercli foodora order <orderCode>`

## Examples

### Reorder last meal with preview

```bash
ordercli foodora history --limit 5
# Pick an order code from the list
ordercli foodora reorder ABCD-1234
# Show preview to user, wait for explicit "yes"/"confirm"
ordercli foodora reorder ABCD-1234 --confirm
```

### Track an active delivery

```bash
ordercli foodora orders
# or watch live:
ordercli foodora orders --watch
```

## Notes

- Use a throwaway config for testing: `ordercli --config /tmp/ordercli.json ...`
- Multiple delivery addresses? Ask user for the correct `--address-id` from their Foodora account or prior order data.
