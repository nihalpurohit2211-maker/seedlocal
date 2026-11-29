# PLAN — Session 3 (audit + finish plan + dashboard)

Mode: audit only. No edits outside `session-3/` and `.opencode/`.
Constraint: one report (`session-3/REPORT.md`) + one dashboard artifact (`session-3/proof.html`).
Repo is a git repo at `7dcdaf9` with one untracked dir (`tasks/`). No worktrees used: this session
produces no product commits.

| id | goal | scope | acceptance | verification |
|---|---|---|---|---|
| S3.1 | Evidence run: suites + HTTP probes + live probes | read-only; writes `session-3/_evidence/*.txt` | exact counts, exit codes, raw bodies | `npm run verify`, `npm run test:seam`, curl matrix |
| S3.2 | Code forensics: detection path, permission matrix, coverage matrix, H1–H12 | read-only; writes `session-3/_evidence/forensics.md` | every claim cites `file:line` | reviewer spot-check |
| S3.3 | Dashboard artifact rendered from the real DB | `session-3/render-proof.mjs`, `session-3/proof.html` | every number derived at render time; no hardcoded hash | re-render twice, diff |
| S3.4 | Report | `session-3/REPORT.md` | 14 H2 sections, labels, Appendix B | word count + heading check |

Dispatch rule: one worker per task, fresh context. Orchestrator writes S3.4 itself from evidence files.
