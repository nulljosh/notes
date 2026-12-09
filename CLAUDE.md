# Notes

Personal notes as plain markdown, published at notes.heyitsmejosh.com. Public repo (github.com/nulljosh/notes). Also a small iOS/Mac wrapper in `ios/`.

## Layout

- `notes/`: markdown content. `notes/master.md` is the current state (projects, Ship Now), shown at `pages/master.html`. Edit in place, never stack "Updated" lines
- `pages/`: styled note routes. `index.html`: dashboard
- `assets/`: shared CSS, JS (theme toggle, note data) and images
- `scripts/sync.sh`: notes -> Obsidian vault -> brain, one way. `/save` runs it
- `scripts/sync-reminders.sh`: Apple Reminders -> `notes/reminders.md` (local only)
- Open `notes/` as an Obsidian vault if wanted; git is the sync

The memory graph lives in the `brain` repo (`brain/public/graph/`, `build.py` regenerates it with PII redaction), live at brain.heyitsmejosh.com/graph. Deploy with `cd ../brain && npx wrangler deploy`.

## Rules

- Public repo: no money figures, family, health, legal, addresses, phone numbers or other people's details. `reminders.md`, `attachments/` and `re/` stay local (gitignored)
- Plain markdown, no frontmatter, no emojis. Bullets over paragraphs
- TODOs as `- [ ]`, done as `- [x]`; prune done items
