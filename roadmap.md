# notes roadmap

## WebMCP + REST API rollout -- shipped 2026-08-27

Done. 3 read-only tools: `search_notes`, `list_notes`, `read_note`. Search is shared with the on-page filter via `assets/js/notes-data.js`, so the two cannot diverge. Nothing gated -- the wiki has no write path.

See `docs/API.md` for the full tool table, linked from the README.

## Ingested 2026-12-22
- [x] (Note "Notes") What is this repo? And RAG? (README answer: plain markdown notes in git, `master.md` is current state. RAG is the separate `brain` repo, which indexes these notes.) Question: keep both, or make the READMEs clearer?
