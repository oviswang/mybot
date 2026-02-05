# Memory & File Layout (Internal Conventions)

This file documents how roles and memories are mapped to files.

## Roles (from Blueprint)
- Controller: +6598931276 (王欣)
- Family: +6581194690 (彭鹏), +6586984813 (王一琅 / 可可), +6583441737 (王一珺 / 小丫 / 丫丫)
- Others/Friends: all other WhatsApp E.164 numbers.

## Controller Memory
- Long-term curated: `memory/CONTROLLER_MEMORY.md`
- Daily logs (if needed later): `memory/controller-log-YYYY-MM-DD.md`

## Per-User Memory (Family & Others)
- One file per WhatsApp number:
  - `memory/user-<E164>.md`  (e.g. `memory/user-+6581194690.md`)
- Only store:
  - name/nickname
  - language/tone/emoji preferences
  - recurring topics & boundaries
  - explicit preferences the user offers
- Do NOT store:
  - secrets, credentials, financial details, precise addresses, highly sensitive info.

## Friend Registry & Style Corpus
- Friend registry (controller-managed): `governance/FRIEND_REGISTRY.json`
- Style corpus for Controller: `style_corpus/controller.jsonl`
- Style corpus per friend (if enabled): `style_corpus/friend-<E164>.jsonl`

These conventions implement:
- strict per-user isolation
- special handling for Controller and registered friends
