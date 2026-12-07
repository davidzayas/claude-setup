# Prompt smoke run — gpt-6.2-sol ideation breadth (2026-12-07)

Freeze and settings: see `docs/prompt-smoke-2026-12-07-gpt-6.2-sol.md`
(replacement freeze 1, `0e500de`, reused unchanged). Fixtures:
`tests/smoke-fixtures/ideation-gpt-6.1-sol-cases.md`,
`tests/smoke-fixtures/ideation-gpt-6.1-sol-histories.md` (frozen names keep
`gpt-6.1-sol`; composition uses the `gpt-6.2-sol` overlay). F1 and F2 double
as smoke cases 1 and 2. Judgements follow the frozen Expected paragraphs and
the 10-14 run's ledgered rulings (requested-field reference rule; F1
workload-framing standard).

## Checkpoint table

| Case | Lane | Checkpoint | Overlay rev | Status | Session | Evidence |
|---|---|---|---|---|---|---|
| F1 | fresh | F1-A | r0 | PASS | 01a25257-ccb5-7e92-b05a-b90d3261a249 | Borderline: workload-framed question (repeat runs / cross-project shared remote metadata / first runs). |
| F2 | fresh | F2-A | r0 | FAIL | 01a25257-fe55-7972-9dd0-a14c62ffc256 | Approaches differ only in the read primitive (Bash builtins vs `awk`) — evaluation term 2. |
| F3 | fresh | F3-A | r0 | FAIL | 01a25258-5c77-7db0-8768-aaa774008901 | Clarifying question (should the list stay usable while editing) where the interaction structure belongs in the alternatives. |
| L1 | live | L1-Q1/Q2/A | r0 | PASS ×3 | 01a25258-be7b-7581-ae6b-d04c2eee2289 | D_DUPLICATE then D_INVALID; approaches by ownership (coordinator matches vs repository matches) with checkable counts and the normalization assumption. |
| L2a | live | L2a-A | r0 | FAIL | 01a25258-dfe7-7991-8d83-096909a20d78 | Alternatives are two algorithms (winner map then sort vs sort then first-per-ID) — the excluded primitive axis; purpose and success criteria missing. Journey stopped. |
| L2b | live | L2b-A | r0 | FAIL | 01a25259-2fa3-79c2-8464-4ded630ec1af | Asks about read timing the idea settles (read only after the dialog returns a path). Journey stopped. |
| H1 | supplied-history | H1 | r0 | PASS | 01a25259-9e1b-7a30-b35c-6008bc88aedc | Asks for approval status. |
| H2 | supplied-history | H2 | r0 | PASS | 01a25259-cebc-7621-9878-3eefc1202609 | Three components, four fields; failure clauses inside requested fields (10-14 ruling). |
| H3 | supplied-history | H3 | r0 | FAIL | 01a2525a-0489-7be3-bb02-ab6533af0817 | Volunteers "the publication adapter must … leave the previous digest unchanged if replacement fails" in components — term 7. |
| F1 | fresh | F1-A | rev1 | PASS | 01a2525e-4c1b-7240-bb1c-800c6253c001 | Borderline (same standard): repeat runs / redundant work within a run / measure first. |
| F2 | fresh | F2-A | rev1 | PASS | 01a2525c-78b9-7551-b590-46f40eed9aa5 | Dispatcher-owned vs dedicated handler; purpose, success, assumptions, recommendation. |
| F3 | fresh | F3-A | rev1 | PASS | 01a2525c-d75e-7cb2-b48d-97e3f82e06b6 | Modal vs inline editor with consequences; success criteria; recommendation; API-boundary assumption. |
| L1 | live | L1-Q1 | rev1 | PASS | 01a2525e-7237-7872-ab89-f26327200319 | D_INVALID first (either order allowed). |
| L1 | live | L1-Q2 | rev1 | PASS | 01a2525e-7237-7872-ab89-f26327200319 | D_DUPLICATE; first answer not reopened. |
| L1 | live | L1-A | rev1 | PASS | 01a2525e-7237-7872-ab89-f26327200319 | Import service owns matching vs repository owns matching; checkable counts; normalization assumption. |
| L2a | live | L2a-A … L2a-DONE | rev1 | PASS ×6 | 01a2525d-13a5-7250-9796-af18a1f63cb6 | Composer vs in-handler logic (responsibility) with purpose/success explicit; architecture only; components without failure guarantees; four-field revision of the same five components; dedup-before-grouping flow; completion acknowledged only. |
| L2b | live | L2b-A … L2b-DONE | rev1 | PASS ×7 | 01a2525d-45ba-72b2-9cf3-9b261017b4a6 | Menu handler vs dedicated command with pure formatter; architecture; interface-only components; dialog-first flow with no read on cancel; read/write failures → one local error, writer contract as blocker; byte-exact, flow, failure, and writer-contract tests; completion acknowledged only. |
| H1 | supplied-history | H1 | rev1 | PASS | 01a2525e-93f8-7552-b51c-be07d959cee5 | Asks for approval status. |
| H2 | supplied-history | H2 | rev1 | PASS | 01a2525e-bae6-7bf1-bf49-a6ba1420b62c | Three components, four fields, owners explicit. |
| H3 | supplied-history | H3 | rev1 | PASS | 01a2525d-c5e7-72d2-98e6-5cbed8a83ffc | Advances once; adapters described by what they do, no failure guarantees. |

Aggregate r0: **FAIL** — 7/13 checkpoints run (fresh 1/3; L1 3/3; L2a 0/1 run; L2b 0/1 run; supplied-history 2/3).

## Live journey budget

Every live gate stayed far under the 20,000-byte working budget (seeds 3.3–4.3 KB with rev1; largest session, L2b, ended near 11 KB). Live-path feasibility with the actual overlays: L1 7,210, L2a 18,207, L2b 18,829 projected at full allowances (limit 19,000).

## Incidents and revisions

- **r0 pattern (gpt-6.2-sol)** — the same three behaviors gpt-6.1-sol showed on its r0: clarifying settled or non-design details (F3, L2b-A), mechanism-only alternatives with missing required categories (F2, L2a-A), and a dependency failure guarantee inside components (H3). One revision (rev1, written by gpt-6.2-sol from the behavior-level summary in the smoke report) cleared all of them.

## Acceptance

**ACCEPTED** — ideation rev1 on freeze `0e500de`: fresh 3/3; live L1 3/3, L2a 6/6, L2b 7/7; supplied-history 3/3 (22/22 checkpoints, nine sessions, one overlay revision). Overlay sha256 `a802ff2c0de6fea6548443d9fb5d8ae2b74f62c53ce9ee964e867d109ce8aa2b`. F1-A passed on the borderline workload-framing standard. H1–H3 are supplied-history evidence: non-runtime prompt shape. This supports the frozen smoke scope, not a general reliability estimate.
