# PLAN — Rewind final execution (session 4)

Source of task order: `PRD.md` §3–§6. One task = one deliverable = one gate = one commit.
Worker subagents run in isolated worktrees under `.opencode/worktrees/<id>`; reviewer verifies each
branch against `main` before fast-forward merge. Deploys happen exactly after W1.4 and after W2.4.

| id | goal | files | acceptance | verification |
|---|---|---|---|---|
| W1.1 | Origin + Host 403 | src/mcp.js, src/config.js, test/s23-origin.test.js | evil Origin/Host 403; no Origin/prod Origin 200; seams green | node --test test/s23-origin.test.js -> pass 4; npm run verify:all |
| W1.3 | Landing page at / | src/landing.js, src/mcp.js, test/s24-landing.test.js | GET / 200 with Rewind/rows//proof; GET /nope 404; no script/form/button | node --test test/s24-landing.test.js -> pass 3 |
| W1.6 | Non-string entity isError | src/gateway.js, test/s26-input.test.js | entity 42 and field {} -> isError true, no -32603 | node --test test/s26-input.test.js -> pass 2; npm test fail 0 |
| W1.4 | /proof + docs/proof.html | src/proof.js, src/mcp.js, scripts/build-proof.mjs, docs/proof.html, test/s25-proof.test.js | live proof 28 rows open; static 32 rows 15 preserved R-1-32; two builds differ only timestamp | node scripts/build-proof.mjs; node --test test/s25-proof.test.js -> pass 3 |
| W1.2 | Live world mid-incident | operator only | f1 isError false writes 19; deep health alerts 2 rules 2 rows 28 intact true | live curls (admin bearer from .secrets) |
| W1.5 | Documentation truth pass | README.md, JUDGE.md, DEMO.md | no "never a throw"/"pass->fail"; health rows/alerts; /proof note; head note | node scripts/check-docs.mjs -> docs: ok |
| W1.7 | scripts/preflight.mjs | scripts/preflight.mjs, package.json | eight checks, PASS 8 exit 0, twice; tmpdir only | node scripts/preflight.mjs twice |
| W2.1 | INV-ONE-PAYMENT caller-independent | src/rules.js, test/s27-one-payment-rule.test.js | PAY-1042 resolves invoice; 2 payments FAIL naming INV-1042 and 2 | node --test s27 -> pass 2; npm run verify |
| W2.2 | Narrow writable columns | src/gateway.js, test/s28-writable.test.js | po_id/discount_rate/tax_rate -> bad_input; approved_total accepted; golden ok | node --test s28 -> pass 3; npm run verify |
| W2.3 | ALLOW_RESET in reset.js | src/reset.js, src/tools.js, test/s20-reset.test.js:58, test/s29-reset-gate.test.js | allow false throws; allow true archives+reseeds; callers pass config.allowReset | node --test s29 -> pass 2; npm run verify:all |
| W2.4 | Fly deep health check | fly.toml | path = "/health?deep=1"; deploy one passing check | Select-String; flyctl checks list |
| W2.5 | Proof controls are curls | src/proof.js, DEMO.md | five fenced curls; no button/form/input; nine tools | Select-String; node scripts/check-docs.mjs |
| W3.1 | Video under 3:00 | demo.mp4, DONE.md | file exists, duration <180s, matches transcript | ffmpeg duration; DONE.md |
| W3.2 | README/JUDGE alignment | README.md, JUDGE.md, DEMO.md | docs ok; demo prints 32 rows and 15/3/1/0 | node scripts/check-docs.mjs; npm run demo |
| WAVE4 | README ## Limits | README.md | six limits + proof/head disclosure; check-docs ok | node scripts/check-docs.mjs |
| W3.3 | Submission | DONE.md | submission URL + timestamp | Select-String DONE.md |
| W3.4 | Tag v1.1.0-demo + DONE.md | DONE.md, git tag | seven-binary table, tag | git tag -l; count 7 rows |

## Non-negotiables carried from AGENTS.md / GOAL.md
- Never edit GOLDEN/demo.txt or existing assertions; only permitted edit is test/s20-reset.test.js:58 (`allow: true`).
- No new dependency, rule, scenario, UI framework, TypeScript, OAuth, rate limit, tracing, REST API, dashboard.
- W2.2 removes only invoices.po_id, purchase_orders.discount_rate, purchase_orders.tax_rate.
- Never print/commit the admin token; read `.secrets\admin_token`.
- /proof: no script/form/button/input; five bands; read-only. Record D-060 in STATE.md ## deviations.
- If golden-check turns red on W2.2/W2.3/rule change: revert and move item to Wave 4 as a documented limit.
