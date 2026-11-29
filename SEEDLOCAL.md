# seedlocal — a full-context copy of Rewind

This repository is a working copy of `rewind-seed`, kept so a reader (human or agent) can
understand the whole project in one place without cloning tooling or reconstructing state.

## What is here

Everything tracked in `rewind-seed` at commit `b54e1d8`, plus the parts that are normally
gitignored but are useful to a reader:

| Path | What it is |
|---|---|
| `src/` | server, gateway, rules, repair, receipt, tools |
| `test/`, `seam/` | 89 in-process tests, 10 process-level tests |
| `session-2/` | LOG, DECISIONS, THINKING — why the code looks like this |
| `session-3/` | the audit: `REPORT.md`, `proof.html`, `render-proof.mjs`, raw evidence |
| `.opencode/PLAN.md`, `.opencode/HANDOFF.md` | where the work stands and what is next |
| `docs/` | transfer.md, CONTEXT.md, sdk-notes.md, session-1 artifacts |
| `GOLDEN/demo.txt` | the frozen demo transcript |
| `migrations/` | forward-only schema, `user_version` |
| `STATE.md`, `PLAN.md`, `AGENTS.md` | the build record and the rules it was built under |

## What is deliberately absent

| Absent | Why |
|---|---|
| `.secrets/` | contains `admin_token` and `token_secret`. The admin token is a live bearer for `https://rewind-ledger.fly.dev`; publishing it would let anyone reset or repair production data. |
| `node_modules/` | 41 MB of installable dependencies. Run `npm ci`. |
| `data/*.db` | runtime SQLite files, regenerable with `npm run demo`. |

## Start here

```bash
npm ci
npm run verify        # 89 tests + mcp-smoke + golden
npm run test:seam     # 10 process-level tests
npm run demo          # the eight-section transcript
node session-3/render-proof.mjs   # rebuilds session-3/proof.html
```

## Read in this order

1. `README.md` — what the product claims.
2. `session-3/REPORT.md` §2, §5, §6 — what is true, where the agent goes bad, what is unwatched.
3. `src/rules.js` then `src/gateway.js` — the invariants and the single write path.
4. `session-3/REPORT.md` §9 — the four fixes still owed before the finale.
5. `JUDGE.md` — the six questions the demo is built to answer.

## Status

`rewind-seed` at `b54e1d8` is green: `verify` 89/89, seam 10/10. The audit found four defects
still open — Origin/Host unvalidated, live `/` returning 404, three doc claims that fail one
command, and `INV-ONE-PAYMENT` unable to fire. They are listed with fix sites in
`session-3/REPORT.md` §9.
