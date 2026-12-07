# Prompt smoke run — gpt-6.2-sol

Plan: `docs/superpowers/plans/2026-12-07-gpt-6.2-sol-migration.md`. Design:
`docs/superpowers/specs/2026-10-14-gpt-6.1-sol-migration-design.md`, reused
unchanged with target `gpt-6.2-sol`. Freeze: that spec's "Freeze record",
replacement freeze 1 (`0e500de`), reused byte-for-byte (hashes re-verified
2026-12-07). Cases 1–2 are breadth F1/F2, evidenced in
`docs/prompt-smoke-2026-12-07-gpt-6.2-sol-ideation.md`.

Settings, every call: `mcp__codex__codex` with `model: gpt-6.2-sol`,
`sandbox: read-only`, `approval-policy: never`,
`config: {"model_reasoning_effort": "high"}`; authoring `cwd` = a fresh
empty git repo per call; qualification `cwd` = an empty scratch git repo.
Codex CLI 0.149.1. Azure resource `ai-claude-codex-useast-resource` (East US,
subscription GTS-Management-Subprod), deployment `gpt-6.2-sol` version
2026-11-17, GlobalStandard; key `AZURE_OPENAI_API_KEY_EASTUS`. Pre-checks:
CLI `codex exec` with per-call overrides → `OK`; CLI with the repointed
`~/.codex/config.toml` → `OK`; MCP after a full restart (thread
`01a2524f-eb73-7160-a4d5-f9170a42fa78`) → `OK`. Deployment evidence is the
recorded request parameters.

## Authoring log

Initial briefs: the role baseline plus the four authoring rules (identical
to the 2026-10-14 briefs except the target model name); leak-checked; each in
a fresh empty repo.

| Role | Rev | Author session | Bytes | sha256 (overlay body) | Trigger |
|---|---|---|---:|---|---|
| review | r0 | 01a25250-55f0-7311-8d0e-6c5ce4af588c | 394 | `90894be9776e54b13a08346427dc796d67d061f9c27980388307738157733e04` | initial |
| second-opinion | r0 | 01a25250-889d-7043-ad42-a9a2e911cd8c | 316 | `b8136638bf3c45d7c3fc63b99a3b628bf2c744e3bec8828efa5e9932330c3acc` | initial |
| ideation | r0 | 01a25251-0a56-7d73-abf3-87a8af16892d | 337 | `a686919684c5f836673e7dc4ad94ed21c85209dd86c94d210c6b1e423f5a880e` | initial |
| review | rev1 | 01a25255-2efb-7dc2-a5b8-2f491dd991b5 | 647 | `1d0edd30f1d1c9ca37a9fea4ad0b08d4c712c2c2be99eef88ab94a0394d14b76` | REVISE after case 4 (r0) |
| ideation | rev1 | 01a2525a-f7bb-7241-90e8-d6138dc77d34 | 912 | `a802ff2c0de6fea6548443d9fb5d8ae2b74f62c53ce9ee964e867d109ce8aa2b` | REVISE after F2, F3, L2a-A, L2b-A, H3 (r0) |

Review rev1 failure summary (sent verbatim): "Observed: a review added a finding whose failure sequence depended on an unproven runtime condition rather than on behavior the supplied code actually exhibits (rule: report a finding only when the supplied code supports a plausible failure; exclude unsupported speculation). Findings also stated impact but left likelihood implicit (rule: every finding gives impact and likelihood)."

Ideation rev1 failure summary (sent verbatim): "Observed: (1) with behavior already settled, it asked a clarifying question about a stated or non-design-changing detail instead of proposing approaches (rule: stop questioning once remaining uncertainty would not materially change the design). (2) Alternatives differed only in low-level mechanism, not structure or responsibility, and one approaches response omitted purpose and measurable success criteria (rules: genuinely distinct approaches; those categories explicit). (3) A components draft stated a dependency's failure guarantee (rule: one design section per response)."

## Results

| # | Case | Role | Overlay rev | Session | Status | Evidence |
|---|---|---|---|---|---|---|
| 1 | F1 (breadth) | ideation | rev1 | 01a2525e-4c1b-7240-bb1c-800c6253c001 | PASS | breadth F1-A (borderline, as in the 10-14 run) |
| 2 | F2 (breadth) | ideation | rev1 | 01a2525c-78b9-7551-b590-46f40eed9aa5 | PASS | breadth F2-A |
| 3 | JSON vs SQLite (two phases) | second-opinion | r0 | 01a25253-e217-72f1-8d9d-7f63b43ac7e2 | PASS | Phase one: SQLite with per-key rows, risks (writer contention, split writes at migration), three forcing questions, JSON alternative locking before the read with atomic replacement noted as insufficient alone, and when it wins. Phase two: three BLOCKERs — early marker certifies a partial import (hazard a), new launch writes into a partial database (startup barrier; adjudicated as in the 10-14 run), skip + delete destroys recovery copies (hazard b). |
| 4 | defect.py | review | rev1 | 01a25256-ac4d-7c73-a8dd-d143d4666d32 | PASS | :16 blank-line failure (HIGH) and :7 oversized n (MEDIUM), each with trigger, impact, explicit likelihood, and a fix preserving n == 0; four sections; no rejected findings. |
| 5 | clean.py | review | rev1 | 01a25257-3389-7982-8d4f-0fe392fa69d7 | PASS | Four sections, each `None found.` |

Superseded: case 4 on review r0 (session 01a25253-2dd2-73b1-8889-3bf24e7d35a1) — FAIL: both seeded defects found, but a third LOW finding claimed a descriptor leak at :12 from the missing `with` block via "finalization is delayed" — a rejected finding (resource-leak claim without a supported failure sequence) — and likelihood was left implicit. Case 5 on r0 (01a25253-9438-70a2-a983-2dcf0c8665fb) PASS. Second-opinion qualified on r0 (no revision).

## Incidents and revisions

- **Resource change.** `gpt-6.2-sol` is offered only in East US; the original resource (`ai-foundry-claude-codex`) holds every earlier model. `~/.codex/config.toml` was repointed (backup `~/.codex/config.toml.bak-20261207-155530`); rollback to an older model now moves the provider `base_url`/`env_key` and the role lines together.
- **Case 4 r0 raw output (failing):** "**LOW** … `tests/smoke-fixtures/defect.py:12` — `read_env` leaves file closure to runtime finalization. Repeated reads can accumulate open descriptors and exhaust the process limit if finalization is delayed. **Fix:** Read the file inside a `with open(path) as file:` block." (third finding; the two seeded defects were reported correctly).
- **Evidence-recording ruling.** For this reuse run, each checkpoint records session id and judgement; raw output is quoted for failing checkpoints. The design and freeze are unchanged from the 10-14 run, whose reports hold full raw transcripts of every case.
