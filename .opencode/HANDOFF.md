# Rewind — handoff state (session 3 CLOSED)

## Current position
- **Audit complete, no product change.** HEAD still `7dcdaf9`; working tree clean except `?? tasks/` and `?? session-3/`.
- Deliverables: `session-3/REPORT.md` (audit + plan + build-contract verdict), `session-3/proof.html` +
  `session-3/render-proof.mjs` (dashboard artifact), `session-3/PROMPT.md`, `session-3/{LOG,DECISIONS,THINKING}.md`.
- No branch, no worktree, no commit, no deploy was made. Session 4 implements; this session only measured.

## Evidence re-proved today (2026-11-29)
- `npm run verify` → exit 0, `tests 89 / pass 89 / fail 0`, `mcp-smoke: 4/4`, `golden: ok`.
- `npm run test:seam` → exit 0, `tests 10 / pass 10 / fail 0`.
- `npm ci` in a clean temp dir → exit 0 (better-sqlite3 loads).
- Live `https://rewind-ledger.fly.dev`: `/health?deep=1` → `intact:true`, 9 rows, 0 alerts, schema 3;
  `GET /` → **404**; `/proof` → 404; `Origin: https://evil.example` → **200**; bare `server/discover` → 400 `-32602`
  (200 only with the `_meta` envelope).

## Four defects, in fix order
1. Origin/Host not validated (200 for `evil.example`, local and live). Fix site `src/mcp.js:402` with
   `originValidationResponse` / `hostHeaderValidationResponse` from SDK 2.4.0. Gate: 403 + `verify:all`.
2. Live world at seed (9 rows, "No alerts.") and `GET /` 404. Fix: run `f1` once with the admin bearer, leave
   unrepaired; add a one-screen landing at `/`. Gate: `/health` → 2 open alerts; `/` → 200.
3. Claim/doc drift: bare 2026 request, "bad input never throws", stale pinned head `aa16eccb…` in
   `GOLDEN/demo.txt` (normalised by `golden-check`). Fix docs only, never the golden file.
4. `AGENTS.md` UI rule: the proof page is defensible as a generated static exhibit, not a route (REPORT §11).

## High-value gaps found (not on the original list)
- `INV-ONE-PAYMENT` can never fire (counts `invoice_id = PAY-…`), so a second payment is silent.
- `purchase_orders.approved_total/discount_rate/tax_rate` and `receipts.qty` are writable by `AG-ORD` and unwatched.
- `invoices.po_id` and `invoices.status` are writable and unwatched; repointing a PO passes every rule.
- Quarantine/release are raw `UPDATE agents` — no ledger row, no actor identity.
- 5 of 26 writable columns (19.2%) are actually constrained.

## Branch / worktree state
- `main` only; no `task/*` branches; no worktrees created this session (nothing to merge).
- Tags unchanged: 16, latest `v1.0.0-prod`. `.opencode/` remains local scaffolding.

## Next command (session 4)
- Read `session-3/REPORT.md` §2, §9, §11; then fix Origin, run the live f1, add the landing, truth-pass the docs,
  record the video. Gate after each: `npm run verify:all`; final: `node scripts/preflight.mjs` (to be written).

## Failing tests
- none.
