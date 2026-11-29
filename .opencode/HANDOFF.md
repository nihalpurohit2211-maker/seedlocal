# HANDOFF â€” Rewind final execution

## Position
- Baseline: `main` at `8080ca0` (final PRD adopted). Working tree clean.
- Task order: PRD.md Â§0. Deploy after W1.4 and after W2.4 only.
- Session journal: `session-2/` is historical; session 4 records in STATE.md + this file.

## Branch / worktree state
- No task worktrees yet. Worktrees are created per task under `.opencode/worktrees/<id>` and removed after merge.

## Completed tasks
- W1.1 Origin + Host 403 — `46cffd7`.
- W1.3 Landing page at `/` — `1fab475`.
- W1.6 Non-string entity/field ? bad_input — `177a31f`.
- W1.4 `/proof` + `docs/proof.html` — `b418cb0`, `31c0ca4` (reproducible build fix).
- All merged to main; worktrees removed.

## Next task
- Deploy once (`flyctl deploy --app rewind-ledger --ha=false --remote-only`), then W1.2 live f1, then W1.5.

## Open questions / blockers
- W3.3 submission form URL is not present anywhere in the repo; external human action required.
- W3.1 public video URL cannot be produced without an upload destination; local `demo.mp4` will be recorded.
