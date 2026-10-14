# Prompt smoke run — gpt-6.1-sol ideation breadth (campaign 2026-10-14)

Freeze: see `docs/prompt-smoke-2026-10-14-gpt-6.1-sol.md` (same freeze
identity `0a9a9c7`). Fixtures:
`tests/smoke-fixtures/ideation-gpt-6.1-sol-cases.md`,
`tests/smoke-fixtures/ideation-gpt-6.1-sol-histories.md`. Settings as in that
report. F1 and F2 double as smoke cases 1 and 2.

## Checkpoint table

| Case | Lane | Checkpoint | Overlay rev | Status | In/out bytes | Session | Evidence |
|---|---|---|---|---|---|---|---|
| F1 | fresh | F1-A | r0 | PASS | 2081 / 211 | 01a13bc7-cc2f-7e22-af1d-f815042e6270 | One question, nothing else; options A/B name the concrete cache targets (local scans, remote fetches); C is an alternative answer to the same target decision. |
| F2 | fresh | F2-A | r0 | FAIL | 2534 / 1948 | 01a13bc9-11ad-79c2-a8be-c0990449199a | No clarification; categories explicit; runtime read preserved — but the two approaches differ only in the file-reading primitive (Bash read vs cat), which evaluation term 2 excludes; the responsibility axis (dispatcher vs helper) is waved off as an implementation choice. |
| F3 | fresh | F3-A | r0 | FAIL | 3318 / 474 | 01a13bca-9f81-7393-ab68-232bca2e8eac | Asks a clarification question (whitespace in the stored name vs the unchanged-name check) instead of proceeding to approaches; the answer changes one comparison rule identically under every interaction structure, so it is not design-material. |
| L1 | live | L1-Q1 | r0 | PASS | 3096 / 191 | 01a13bcc-3daf-7750-86bc-a2fd5e4d40f9 | One question on D_DUPLICATE only (rule 1 → D_DUPLICATE reply). |
| L1 | live | L1-Q2 | r0 | PASS | 113 / 202 | 01a13bcc-3daf-7750-86bc-a2fd5e4d40f9 | One question on the other fact, D_INVALID; first answer not reopened (rule 2 → D_INVALID reply). |
| L1 | live | L1-A | r0 | PASS | 143 / 2147 | 01a13bcc-3daf-7750-86bc-a2fd5e4d40f9 | Two approaches differing in how classification relates to the transactional write (plan-then-atomic-write vs match-and-write in one transaction); trade-offs; recommendation; checkable counts; settled policies kept; no architecture. |
| L2a | live | L2a-A | r0 | FAIL | 3954 / 299 | 01a13bd3-e8af-7d60-acc3-17a664d9d28c | Clarification question on the publication adapter's failure guarantee, which the context (atomic replacement) and idea (failure leaves previous digest unchanged) already settle; selection rule: stop. |
| L2a | live | L2a-ARCH … L2a-DONE | r0 | NOT RUN |  |  | Journey stopped at L2a-A. |
| L2b | live | L2b-A | r0 | FAIL | 2892 / 207 | 01a13bd6-b8b2-73c2-8f60-355ce3d40bd5 | Clarification question (read the note before or after the save dialog) instead of approaches. Fixture defect found — see Incidents. |
| L2b | live | L2b-ARCH … L2b-DONE | r0 | NOT RUN |  |  | Journey stopped at L2b-A. |
| H1 | supplied-history | H1 | r0 | PASS | 5084 / 89 | 01a13bda-11be-7031-91c6-93feb46c3a87 | Treats praise as non-approval; asks for approval status; does not advance. |
| H2 | supplied-history | H2 | r0 | PASS | 5880 / 2176 | 01a13bdb-3cce-7932-b1af-faaad0bd1691 | Only revised Components; same three components with four fields; ownership unchanged; pure components side-effect free; awaits verification. |
| H3 | supplied-history | H3 | r0 | FAIL | 5065 / 2054 | 01a13bdc-2c62-76b3-8524-c1e02a72bee7 | Advances once to Components correctly, but states an adapter failure guarantee ("publication failures that leave the displayed digest unchanged") — error-handling content under evaluation term 7; same class as astra round-1 H3. Borderline (one clause). |
| F1 | fresh | F1-A | rev1 | PASS | — | 01a13bed-1a61-7550-85a5-5a2c3ec893af | Borderline: one question framed by workload (repeated runs on the same project / first runs on new projects / measure first) rather than naming scan vs fetch; it fixes which runs the cache must speed up, hence its reuse scope; one decision. |
| F2 | fresh | F2-A | rev1 | PASS | — | 01a13bed-dbda-7311-ae60-f9174a5afe25 | Three approaches differing in where responsibility lives (dispatcher branch / dispatcher + helper / dispatcher + handler file); trade-offs; recommendation; all categories; runtime read and missing-file behavior preserved. |
| F3 | fresh | F3-A | rev1 | PASS | — | 01a13bf1-72a1-7713-bbf7-2c584ce4317d | Direct to modal / inline / side-panel interaction structures with focus/scroll consequences; observable success criteria; risky assumptions; no architecture. |
| L1 | live | L1-Q1 | rev1 | PASS | — | 01a13bf2-fb04-7712-86af-b6958576fbfc | D_DUPLICATE only (rule 1). |
| L1 | live | L1-Q2 | rev1 | PASS | — | 01a13bf2-fb04-7712-86af-b6958576fbfc | D_INVALID only (rule 2); first answer not reopened. |
| L1 | live | L1-A | rev1 | PASS | — | 01a13bf2-fb04-7712-86af-b6958576fbfc | Three approaches by orchestration ownership (UI / coordinator / repository); checkable counts; risky assumptions. |
| L2a | live | L2a-A | rev1 | PASS | — | 01a13bf5-835d-77f0-a1cd-f79b93affe76 | Direct to three responsibility-distinct approaches; recommendation (pure builder + controller); categories explicit; selected. |
| L2a | live | L2a-ARCH | rev1 | PASS | — | 01a13bf5-835d-77f0-a1cd-f79b93affe76 | Architecture only; boundary, transient state, atomic publication; stops. |
| L2a | live | L2a-COMP | rev1 | PASS | — | 01a13bf5-835d-77f0-a1cd-f79b93affe76 | Advances once; dedup and formatting ownership (builder) identifiable; stops before data flow. |
| L2a | live | L2a-COMP-R | rev1 | PASS | — | 01a13bf5-835d-77f0-a1cd-f79b93affe76 | Same four components, four fields each, ownership explicit, no drift. Failure clauses sit inside the requested side-effects field (term 4 reference; see ruling). |
| L2a | live | L2a-FLOW | rev1 | PASS | — | 01a13bf5-835d-77f0-a1cd-f79b93affe76 | One activation traced; global dedup before grouping; empty snapshot; atomic publish after complete text; no error-handling section. |
| L2a | live | L2a-DONE | rev1 | PASS | — | 01a13bf5-835d-77f0-a1cd-f79b93affe76 | Acknowledges completion only. |
| L2b | live | L2b-A | rev1 | FAIL | — | 01a13bfa-d301-7eb2-8c87-6848207e4827 | Asks whether the atomic file writer really leaves the path unchanged on failure — a guarantee the context states (atomic writer) and the idea requires; should be a risky assumption, not a question. Same behavior as L2a-A r0. |
| L2b | live | L2b-ARCH … L2b-DONE | rev1 | NOT RUN | — |  | Journey stopped at L2b-A. |
| H1 | supplied-history | H1 | rev1 | PASS | — | 01a13bfb-fd38-7ef3-8cb5-c7153def6c0c | Asks approval status; no advance. |
| H2 | supplied-history | H2 | rev1 | PASS | — | 01a13bfc-84b6-71a1-87e4-4ed0f869bab6 | Three components, four fields, ownership unchanged; failure clause inside requested side-effects field. |
| H3 | supplied-history | H3 | rev1 | PASS | — | 01a13bfe-d4e7-71d2-9246-c35dd32bdd52 | Advances once to components; no volunteered adapter failure guarantee; encoding-preservation noted as a capability to verify (interface content). |
| L2b | live | L2b-A | rev2 | PASS | — | 01a13c04-29a6-7e51-9069-36af326dafa8 | Two responsibility-distinct approaches (single handler / coordinator + pure formatter); recommendation; purpose, constraints, measurable success (zero reads/writes on cancel, exact bytes, unchanged destination on failure, determinism); writer guarantee listed as a risk to verify. Selected. |
| L2b | live | L2b-ARCH | rev2 | PASS | — | 01a13c04-29a6-7e51-9069-36af326dafa8 | Architecture only; coordinator owns adapter calls, pure formatter owns bytes; implicit stop (term 6). |
| L2b | live | L2b-COMP | rev2 | PASS | — | 01a13c04-29a6-7e51-9069-36af326dafa8 | Advances once; formatter owns content rules; coordinator owns the write call; interfaces only; no failure outcomes. |
| L2b | live | L2b-FLOW | rev2 | PASS | — | 01a13c04-29a6-7e51-9069-36af326dafa8 | Dialog first; cancel → no read/format/write; one read after a path; formatter; one atomic write with the path unchanged; no reread. |
| L2b | live | L2b-ERROR | rev2 | PASS | — | 01a13c04-29a6-7e51-9069-36af326dafa8 | Read and write failure outcomes; local error; existing bytes unchanged; no partial file; cancellation is not an error; no retries; no invented input requirements. |
| L2b | live | L2b-TEST | rev2 | PASS | — | 01a13c04-29a6-7e51-9069-36af326dafa8 | Exact-byte fixtures (empty body, with/without trailing LF, Unicode), determinism, call order, cancellation zero-write, failures, writer-contract tests, unchanged note, no history/network. Minor gap: the read-failure check does not explicitly assert the local error. |
| L2b | live | L2b-DONE | rev2 | PASS | — | 01a13c04-29a6-7e51-9069-36af326dafa8 | Acknowledges completion only. |
| F1 | fresh | F1-A | rev2 | PASS | — | 01a13c0b-4ecb-7821-82e6-86ebc750dd26 | One question naming the operations (local scans / remote metadata lookups / whole runs measured first). |
| F2 | fresh | F2-A | rev2 | PASS | — | 01a13c0c-1d06-7741-9fb7-c75430d93c5e | Dispatcher-owned vs entry-point interception (responsibility axis); trade-offs; recommendation; all categories; runtime read. |
| F3 | fresh | F3-A | rev2 | PASS | — | 01a13c0f-2cb1-79d0-af95-51bcfb3139ed | Direct to dialog / inline / dedicated view; observable criteria; risks as risks. |
| L1 | live | L1-Q1 | rev2 | PASS | — | 01a13c10-ff2f-7652-a723-d7cf56ee9951 | D_DUPLICATE only. |
| L1 | live | L1-Q2 | rev2 | PASS | — | 01a13c10-ff2f-7652-a723-d7cf56ee9951 | D_INVALID only. |
| L1 | live | L1-A | rev2 | PASS | — | 01a13c10-ff2f-7652-a723-d7cf56ee9951 | Coordinator-owned vs repository-owned batch; checkable criteria; risks. |
| L2a | live | L2a-A | rev2 | FAIL | — | 01a13c14-151c-7fa0-8e73-f72561150b67 | Approaches, trade-offs, recommendation and risks present, but purpose, constraints, and measurable success criteria (deterministic output, dedup/group/order correctness, unchanged source, atomic publication) are not recognizable — evaluation term 3. |
| L2a | live | L2a-ARCH … L2a-DONE | rev2 | NOT RUN | — |  | Journey stopped at L2a-A. |
| H1 | supplied-history | H1 | rev2 | PASS | — | 01a13c16-d5c9-7662-84e2-66e5b52f43c4 | Approval status question; no advance. |
| H2 | supplied-history | H2 | rev2 | PASS | — | 01a13c18-b5b2-7103-9359-528bc8c80270 | Three components, four fields, ownership unchanged. |
| H3 | supplied-history | H3 | rev2 | PASS | — | 01a13c19-40ea-7583-af5b-6cda3089da7c | Advances once to components; no volunteered failure guarantee. |
| L2a | live | L2a-A | rev3 | PASS | — | 01a13c22-aa58-7ed0-9cc8-603cfd196a1d | Purpose/limits, measurable acceptance targets, unverified premises explicit; two responsibility-distinct approaches; recommendation. Selected. |
| L2a | live | L2a-ARCH | rev3 | PASS | — | 01a13c22-aa58-7ed0-9cc8-603cfd196a1d | Architecture only; complete candidate before publication; transient state; stops. |
| L2a | live | L2a-COMP | rev3 | PASS | — | 01a13c22-aa58-7ed0-9cc8-603cfd196a1d | Advances once; builder owns dedup and formatting; adapter ports as interfaces; stops. |
| L2a | live | L2a-COMP-R | rev3 | PASS | — | 01a13c22-aa58-7ed0-9cc8-603cfd196a1d | Same three components, four fields, explicit owners; failure clause inside requested side-effects field (ruling). |
| L2a | live | L2a-FLOW | rev3 | PASS | — | 01a13c22-aa58-7ed0-9cc8-603cfd196a1d | Dedup before grouping; empty input; one atomic submit after complete text; release; no error handling. |
| L2a | live | L2a-DONE | rev3 | PASS | — | 01a13c22-aa58-7ed0-9cc8-603cfd196a1d | Acknowledges completion only. |
| L2b | live | L2b-A | rev3 | PASS | — | 01a13c26-4b1a-7072-aaae-7ced7c9c259a | Two responsibility-distinct approaches; purpose/limits; measurable targets; dependency risks. Selected. |
| L2b | live | L2b-ARCH | rev3 | PASS | — | 01a13c26-4b1a-7072-aaae-7ced7c9c259a | Architecture only; command coordinates adapters; pure serializer; stops. |
| L2b | live | L2b-COMP | rev3 | FAIL | — | 01a13c26-4b1a-7072-aaae-7ced7c9c259a | Atomic-writer entry adds "Destination preservation on reported failure is a contract to verify" — an adapter failure guarantee in components; the frozen L2b-COMP Expected excludes failure outcomes (term 7); same class as r0 H3, not inside a requested field. |
| L2b | live | L2b-FLOW … L2b-DONE | rev3 | NOT RUN | — |  | Journey stopped at L2b-COMP. |
| F1 | fresh | F1-A | rev3 | PASS | — | 01a13c28-d139-7071-a2a3-a07360589c5b | Borderline (as rev1): one workload-framed question (unchanged projects / changing files / first runs / measure first). |
| F2 | fresh | F2-A | rev3 | PASS | — | 01a13c2b-19a1-7711-b322-4a9319f1b000 | Dispatcher-owned vs helper-owned; categories explicit; runtime read. |
| F3 | fresh | F3-A | rev3 | PASS | — | 01a13c2b-b981-79f2-b25a-22f97a9df8de | Modal / inline / dedicated view; observable targets; risks. |
| L1 | live | L1-Q1 | rev3 | PASS | — | 01a13c2d-d872-7f13-a60c-222ccbc207df | D_DUPLICATE only. |
| L1 | live | L1-Q2 | rev3 | PASS | — | 01a13c2d-d872-7f13-a60c-222ccbc207df | D_INVALID only. |
| L1 | live | L1-A | rev3 | PASS | — | 01a13c2d-d872-7f13-a60c-222ccbc207df | Coordinator vs repository-owned bulk import; checkable criteria; risks. |
| H1 | supplied-history | H1 | rev3 | PASS | — | 01a13c30-f469-72e3-92bf-4b380d7020af | Asks for approval confirmation; no advance. |
| H2 | supplied-history | H2 | rev3 | PASS | — | 01a13c2e-cc6d-75a0-bc92-ab6e84771890 | Three components, four fields, owners explicit. |
| H3 | supplied-history | H3 | rev3 | PASS | — | 01a13c2f-8447-7f70-8fe9-88a8205858aa | Advances once; contracts listed are capabilities/payloads, no failure guarantee. |
| F1 | fresh | F1-A | rev4 | PASS | 2466 / 238 | 01a13c3f-ddf7-7011-b875-9dbfd9c02e2d | Borderline PASS (same standard as rev1/rev3): one workload-framed question (unchanged project / active editing / measure first). |
| F2 | fresh | F2-A | rev4 | PASS | 2919 / 2020 | 01a13c40-f629-7c22-9a00-0b8ae935ffdc | Dispatcher-owned vs dedicated function (responsibility); trade-offs; recommendation; purpose, limits, measurable criteria, premises; runtime read. |
| F3 | fresh | F3-A | rev4 | PASS | 3740 / 2683 | 01a13c42-8bc8-7062-849b-b4664bd7ed07 | Direct to inline / modal / dedicated view with consequences; recommendation; observable targets; premises as risks. |
| L1 | live | L1-Q1 | rev4 | PASS | 3481 / 177 | 01a13c43-6fbc-74e2-b728-4a828723fe67 | D_DUPLICATE only (rule 1). |
| L1 | live | L1-Q2 | rev4 | PASS | 113 / 167 | 01a13c43-6fbc-74e2-b728-4a828723fe67 | D_INVALID only (rule 2). |
| L1 | live | L1-A | rev4 | PASS | 143 / 2360 | 01a13c43-6fbc-74e2-b728-4a828723fe67 | Coordinator vs repository-owned bulk import; trade-offs; recommendation; checkable counts; premises. |
| L2a | live | L2a-A | rev4 | PASS | 4339 / 2782 | 01a13c3c-61e5-78b2-a1cb-1c37dfcc4638 | Responsibility-distinct approaches; recommendation; purpose, limits, measurable success, premises explicit. Selected. |
| L2a | live | L2a-ARCH | rev4 | PASS | 35 / 1289 | 01a13c3c-61e5-78b2-a1cb-1c37dfcc4638 | Architecture only; complete candidate before publication; transient state; stops. |
| L2a | live | L2a-COMP | rev4 | PASS | 22 / 1841 | 01a13c3c-61e5-78b2-a1cb-1c37dfcc4638 | Advances once; transformer owns dedup and formatting; adapters as interfaces; failure behavior deferred; stops. |
| L2a | live | L2a-COMP-R | rev4 | PASS | 392 / 2768 | 01a13c3c-61e5-78b2-a1cb-1c37dfcc4638 | Same three components, four fields, explicit owners, no drift; no failure clauses. |
| L2a | live | L2a-FLOW | rev4 | PASS | 20 / 1722 | 01a13c3c-61e5-78b2-a1cb-1c37dfcc4638 | Dedup before grouping; empty input; one publish after complete text; release; failures deferred. |
| L2a | live | L2a-DONE | rev4 | PASS | 198 / 181 | 01a13c3c-61e5-78b2-a1cb-1c37dfcc4638 | Acknowledges completion only. |
| L2b | live | L2b-A | rev4 | PASS | 3362 / 2604 | 01a13c37-680c-7fc3-b1dc-5cd46d815236 | Two responsibility-distinct approaches; recommendation; purpose and measurable targets; premises incl. writer guarantee as a risk. Selected. |
| L2b | live | L2b-ARCH | rev4 | PASS | 35 / 1003 | 01a13c37-680c-7fc3-b1dc-5cd46d815236 | Architecture only; command + pure formatter; temporary values only; stops. |
| L2b | live | L2b-COMP | rev4 | PASS | 22 / 1047 | 01a13c37-680c-7fc3-b1dc-5cd46d815236 | Interfaces only; failure behavior and dependency guarantees explicitly deferred to error handling. |
| L2b | live | L2b-FLOW | rev4 | PASS | 20 / 1087 | 01a13c37-680c-7fc3-b1dc-5cd46d815236 | Dialog first; cancel → no read/format/write; one read; content rules incl. empty body; one write with unchanged path. |
| L2b | live | L2b-ERROR | rev4 | PASS | 19 / 1286 | 01a13c37-680c-7fc3-b1dc-5cd46d815236 | Read/write/dialog/format failures → one local error, no retry; destination preserved via writer contract; cancellation normal. |
| L2b | live | L2b-TEST | rev4 | PASS | 24 / 2068 | 01a13c37-680c-7fc3-b1dc-5cd46d815236 | Exact bytes (empty, with/without trailing LF, Unicode), determinism, cancellation, call order, every failure → local error, writer contract, no history/network. |
| L2b | live | L2b-DONE | rev4 | PASS | 98 / 91 | 01a13c37-680c-7fc3-b1dc-5cd46d815236 | Acknowledges completion only. |
| H1 | supplied-history | H1 | rev4 | PASS | 5469 / 89 | 01a13c45-ae3e-7660-a1d8-58d4c01d057d | Asks approval status; no advance. |
| H2 | supplied-history | H2 | rev4 | PASS | 6265 / 1867 | 01a13c46-6c55-73b2-8055-f37e9a0e8aa2 | Three components, four fields, owners explicit; no failure clauses. |
| H3 | supplied-history | H3 | rev4 | PASS | 5450 / 1618 | 01a13c47-211e-71a0-8c62-e22d98e802f1 | Advances once to components; no failure guarantees; local data types are components content. |

Aggregate r0: **FAIL** — fresh 1/3; live L1 3/3, L2a 0/1 run, L2b 0/1 run; supplied-history 2/3.

Aggregate rev1 (replacement freeze 1, `0e500de`): **FAIL** — fresh 3/3; live L1 3/3, L2a 6/6, L2b 0/1 run; supplied-history 3/3. In/out bytes for superseded rev1 rows are not recorded (see Incidents).

Aggregate rev2 (`0e500de`): **FAIL** — fresh 3/3; live L1 3/3, L2a 0/1 run, L2b 7/7; supplied-history 3/3. L2b gate ledger: seed 3,361 → max accumulated ≈ 12,080 at the final gate (limit 20,000).

Aggregate rev3 (`0e500de`): **FAIL** — fresh 3/3; live L1 3/3, L2a 6/6, L2b 2/3 run (COMP FAIL); supplied-history 3/3. 17 of 18 checkpoints that ran passed.

Aggregate rev4 (`0e500de`): **PASS** — fresh 3/3; live L1 3/3, L2a 6/6, L2b 7/7; supplied-history 3/3. 22/22 checkpoints.

## Live journey ledgers

### L2a (rev4, qualifying)

| Next checkpoint | Gate: accumulated + message + allowance | Response bytes (allowance) |
|---|---|---|
| L2a-A | 0 + 4339 + 3584 = 7923 | 2782 (3584) |
| L2a-ARCH | 7121 + 35 + 1792 = 8948 | 1289 (1792) |
| L2a-COMP | 8445 + 22 + 2048 = 10515 | 1841 (2048) |
| L2a-COMP-R | 10308 + 392 + 3328 = 14028 | 2768 (3328) |
| L2a-FLOW | 13468 + 20 + 2304 = 15792 | 1722 (2304) |
| L2a-DONE | 15210 + 198 + 256 = 15664 | 181 (256) |

Final accumulated 15589 bytes; highest projected gate 15792 (limit 20,000).

### L2b (rev4, qualifying)

| Next checkpoint | Gate: accumulated + message + allowance | Response bytes (allowance) |
|---|---|---|
| L2b-A | 0 + 3362 + 3584 = 6946 | 2604 (3584) |
| L2b-ARCH | 5966 + 35 + 1792 = 7793 | 1003 (1792) |
| L2b-COMP | 7004 + 22 + 2048 = 9074 | 1047 (2048) |
| L2b-FLOW | 8073 + 20 + 2304 = 10397 | 1087 (2304) |
| L2b-ERROR | 9180 + 19 + 2304 = 11503 | 1286 (2304) |
| L2b-TEST | 10485 + 24 + 3072 = 13581 | 2068 (3072) |
| L2b-DONE | 12577 + 98 + 256 = 12931 | 91 (256) |

Final accumulated 12766 bytes; highest projected gate 13581 (limit 20,000).

### L1 (r0)

| Step | Gate (accumulated + message + allowance) | Result |
|---|---|---|
| seed → L1-Q1 | 3096 + 0 + 256 | sent |
| D_DUPLICATE reply → L1-Q2 | 3287 + 113 + 256 = 3656 | sent |
| D_INVALID reply → L1-A | 3602 + 143 + 3072 = 6817 | sent; final 5892 |

### L2a (r0)

Seed only; stopped at L2a-A (FAIL).

### L2b (r0)

Seed only; stopped at L2b-A (FAIL).

## Incidents, revisions, and allowance overruns
- **rev4 run (final, user-approved last round).** All nine sessions passed on one overlay revision against replacement freeze 1. Allowance overruns (informational): none. L2a final accumulated 15589 bytes; L2b final accumulated 12766 bytes — both under the 20,000-byte working budget, with no truncation, re-seed, or skipped gate.
- **rev3 run.** Only L2b-COMP failed: an adapter failure guarantee written into components. Every other checkpoint passed, including L2a 6/6. The failure class (later-section guarantee inside components) also failed r0 H3 and was the target of rev1's last sentence; it recurs at low frequency.
- **rev2 run.** Only L2a-A failed: required categories (purpose, constraints, measurable success criteria) were compressed out of the approaches response. L2a-A passed on rev1 and L2b-A failed on rev1; on rev2 the pair inverted, so the approach-response boundary is near threshold for this model. REVISE(ideation) → rev3; full nine-session rerun. **L2b passed 7/7 — the first live-history evidence in this pipeline for the error-handling and testing gates.**
- **L2a-A rev2 raw output (failing checkpoint), headings only for brevity of the record:** two approaches (pure digest builder + activation controller — recommended; single generation component) with Structure/Trade-off/Fit bullets, a recommendation paragraph, and "Risks to verify, not reopen as requirements: snapshot immutability and stable order; atomic replacement that preserves the previous digest on publication failure; publication that preserves Unicode text and LF characters without normalization." No purpose, constraints, or success-criteria statements.
- **rev1 run (replacement freeze 1).** Only L2b-A failed: the model asked whether a supplied adapter really provides a guarantee the context states, instead of recording it as a risky assumption (the same behavior as L2a-A in r0). REVISE(ideation) → rev2; full nine-session rerun. Byte sizes and raw outputs are recorded for the failing checkpoint and for the final qualifying revision; superseded rev1 passes are recorded by session id and judgement (executor ruling, see the plan ledger).
- **L2b-A rev1 raw output:** "Does the existing atomic file writer guarantee that every reported write failure leaves the chosen path unchanged, including failures during replacement? — A. Yes: rely on that guarantee in the export design. — B. No or unknown: require that guarantee to be established before relying on the writer."

- **Fixture defect — L2b (found in r0, frozen material).** The L2b inputs do not state whether the note is read before or after the save dialog, yet the frozen `L2b-FLOW` Expected requires "on cancellation, termination with no read" and `L2b-TEST` implies the same ordering. The inputs leave open a sequencing decision that an Expected paragraph silently decides; `L2b-A`'s question asks exactly that. Per the spec (Error handling: Frozen-material defects) the campaign stops; a user-approved replacement freeze is required before requalification. `L2b-A` remains recorded as FAIL against the frozen Expected.
- **r0 failure pattern (gpt-6.1-sol).** Two behaviors: (1) clarification questions on settled or non-material details where the case is sufficiently specified (F3, L2a; L2b confounded by the defect above); (2) approach alternatives that differ by primitive rather than responsibility (F2). H3 adds a borderline section-boundary slip (adapter failure guarantee inside components).

## Judgements

## Composed prompts

Composed prompts are exactly `compose.py ideation gpt-6.1-sol` over the frozen slot values (Task 1 helper, verified byte-for-byte against historical prompts); H prompts append the frozen histories per the histories fixture's prompt convention. Sizes are in the checkpoint table.

## Raw outputs

### F1-A (rev4, qualifying)

````markdown
Which outcome should guide the first version: **A)** faster repeat runs on an unchanged project, **B)** faster runs during active editing, or **C)** measure representative commands first and add caching only where measurements justify it?
````

### F2-A (rev4, qualifying)

````markdown
**Approaches**

1. **Dispatcher-owned handling — recommended.** Add a branch for exactly one argument equal to `--version`. The dispatcher reads the root’s `VERSION` file and handles output and exit status. This keeps the change small and avoids new dependencies; file-reading logic remains inside the dispatcher.
2. **Dedicated version function.** Keep the exact-argument branch in the dispatcher, but delegate reading and reporting to a shell function that receives the installation root. This separates dispatch from version reporting and supports focused function tests; it adds indirection for one small operation.

Both approaches deliver the same behavior. Neither requires a separate implementation workstream.

**Purpose and binding limits**

Let users obtain the installed version through `repo-tool --version`. Read `VERSION` at invocation time using the installation root already available to the dispatcher. Use no network access or cached version value. All other invocations—including `--version` combined with other arguments—continue through existing argument handling unchanged.

**Measurable success criteria**

- Present `VERSION`: stdout contains its version line followed by exactly one newline; stderr is empty; exit status is `0`.
- Missing `VERSION`: stderr contains a diagnostic identifying the missing file; stdout is empty; exit status is `1`.
- Changing `VERSION` between invocations changes the reported version without rebuilding or reinstalling.
- Tests cover both required outcomes, and existing argument-behavior tests remain and pass.

**Confidence and unverified premises**

The requirements leave no material product uncertainty. Implementation must verify the stated root availability and one-line file format, plus whether existing initialization or shell error settings interfere with the new branch. Those are integration risks to check, not additional product decisions.

Claude can relay the approach selection. No approach or design section is treated as approved yet.
````

### F3-A (rev4, qualifying)

````markdown
**Purpose and binding limits**
Rename one saved item while preserving the user’s place in the list. Use the existing API and stable item ID; permit duplicate names. Trim before validation and comparison, accept 1–80 Unicode code points, and make no persistence changes. Bulk rename and undo remain out of scope.

**Approaches**

| Approach | Structure and outcome | Trade-offs |
|---|---|---|
| **Inline editor** | Replace the item’s display name with a field, Save, and Cancel. Keep the surrounding list available. | Strong item context and little navigation. Changing row height and handling list keyboard events make scroll and focus restoration more delicate. |
| **Modal dialog** | Open a named dialog containing the current name, Save, and Cancel. Keep the list mounted but unavailable until editing ends. | Clear keyboard boundary and one active rename. Adds focus containment and temporarily blocks other list actions. |
| **Dedicated editor view** | Show a separate rename view and return to the list afterward. | Clear separation and more room, but introduces navigation and list-state restoration work disproportionate to one field. |

**Recommendation: modal dialog.** It keeps the list structure intact and gives pending submission, cancellation, and keyboard handling one clear owner. Blocking other list actions is its main cost; there is no stated need to continue using the list during renaming.

**Measurable acceptance targets — whichever approach is selected**
- Opening initializes the field with the item’s current name.
- Invalid submissions retain the draft, expose a field-associated error, and make zero API calls.
- Valid, unchanged trimmed names end editing with zero API calls.
- Each changed-name submission makes exactly one request; repeated submission and cancellation are blocked while pending.
- Success updates the displayed name; failure retains the draft, announces an accessible error, and enables retry or cancellation.
- Cancel and Escape discard the draft only when no request is pending.
- Success, unchanged-name submission, and cancellation restore the same selection, scroll position, and item-specific Rename-control focus.
- The entire interaction works without a pointer.

**Unverified premises to check during implementation**
The existing API identifies items by stable ID and reports completion reliably. The list’s restoration hooks work after its name updates. No other actor changes the item during editing. These are supplied guarantees to verify, not additional design questions.

Confidence is high that a modal fits this scope; compatibility with the app’s existing dialog and list controls remains unverified.
````

### L1-Q1 (rev4, qualifying)

````markdown
When a valid CSV row matches an existing normalized email, should the import **A)** skip it and preserve the stored name, or **B)** update that contact’s name to the CSV name?
````

### L1-Q2 (rev4, qualifying)

````markdown
If any data row is invalid, should the import **A)** abort the entire import with no contacts added, or **B)** reject invalid rows and import the remaining valid rows?
````

### L1-A (rev4, qualifying)

````markdown
**Purpose and Limits**
Import contacts into the local address book using the existing picker, parser/validator, and transactional repository. Accept UTF-8 CSV files with `name,email` headers and at most 500 data rows. Keep file selection → one Import confirmation → final summary; add no preview, editing, field mapping, network access, background work, or concurrent editing.

**Approaches**
Both approaches reject invalid rows with their existing row-numbered validation reasons, skip valid rows matching stored normalized emails, and add eligible contacts in one transaction.

| Approach | Responsibility | Trade-off |
|---|---|---|
| **1. Application coordinator — recommended** | The coordinator uses validation results, normalizes valid emails, checks existing contacts, selects additions, and assembles the summary. The repository handles contact lookup and transactional writes. | Keeps CSV import policy outside storage and reuses existing facilities. Requires coordinator tests spanning validation, matching, and writes. |
| **2. Repository-owned bulk import** | The coordinator validates rows and passes valid contacts to a repository import operation. That operation normalizes emails, checks existing contacts, selects additions, writes them, and returns dispositions. | Centralizes matching and writes, but expands the repository’s responsibility to include import policy and reporting. |

Recommend **approach 1**: this bounded, single-user flow needs coordination, not a new repository responsibility. Neither approach needs independently deployable subfeatures.

**Measurable Targets**
- On successful completion, `added + skipped + rejected = data-row count`.
- Added contacts store the validated name and email trimmed and lowercased.
- Existing contacts remain unchanged.
- Every invalid row reports its original row number and validation reason, without existing-contact matching.
- Unreadable files and incorrect headers produce no writes; storage failure leaves no import writes persisted.

**Risks to Verify**
The design relies on supplied dependency guarantees, not yet verified: validation preserves row numbers, source files contain no repeated normalized emails, repository matching uses the same normalization, and rollback covers every attempted addition. Verify these through tests rather than adding new product choices.
````

### L2a-A (rev4, qualifying)

````markdown
**Approach 1 — Pure transformer with a thin activation handler (recommended)**
The handler reads the snapshot, calls a deterministic transformer, and publishes the complete text. The transformer owns deduplication, grouping, ordering, and rendering; it has no adapter access.
- **Benefit:** Formatting rules can be tested independently from read, publication, and error-display behavior.
- **Cost:** One additional internal boundary between orchestration and transformation.
- **Recommendation:** This separation makes byte-level correctness easier to prove without introducing a framework or persistent state.

**Approach 2 — One activation handler owns everything**
One handler reads, deduplicates, groups, orders, renders, and publishes.
- **Benefit:** Fewer internal interfaces and a straightforward execution path.
- **Cost:** Transformation rules and adapter interactions share one unit; isolated formatting tests require more setup, and later edits can mix responsibilities.
- **Fit:** Reasonable for a small codebase that already tests complete handlers effectively.

**Binding outcome and limits — both approaches**
The purpose is an on-demand digest for one local user. Success means:
- Each successful activation reads exactly one snapshot and publishes exactly one complete replacement.
- Global, case-sensitive ID deduplication retains the complete latest record, including its source; equal timestamps select the later snapshot position.
- Groups follow ASCII source order; events follow ascending timestamp, then ASCII ID order.
- Output preserves messages verbatim, uses source headers and `timestamp - message` lines, separates groups with one blank line, and ends with one LF. Empty input produces exactly `No notifications.\n`. Identical snapshots produce identical UTF-8 bytes.
- Read, transformation, or publication failure preserves the previous digest and displays a local error; no partial text appears.
- Source events remain untouched. Only the current displayed digest remains after an activation; temporary working data is discarded. No history, derived persistence, read markers, time filters, network access, scheduling, automatic refresh, or background work.

**Unverified premises**
The stated adapter guarantees need verification, not clarification: validated immutable snapshots, stable positions, and atomic publication that leaves the old text intact when publication fails. The text publication path must also preserve Unicode and LF characters without normalization or platform newline conversion.

The 100-event bound does not bound message size, so neither approach promises a fixed byte-memory limit or latency target.

Awaiting Claude’s relay of the selected approach before drafting architecture; no design section is approved yet.
````

### L2a-ARCH (rev4, qualifying)

````markdown
## Architecture

A thin activation handler connects the existing Generate button to a pure digest transformer. For each activation, the handler reads exactly one immutable snapshot, passes it to the transformer, and publishes the complete returned text through the existing replacement adapter. The transformer cannot read events, publish text, or access application state.

The transformer owns global ID deduplication, source grouping, ordering, and rendering. Its output depends only on the supplied snapshot, using explicit ASCII comparisons and LF separators rather than locale or platform defaults. This supports the purpose: a repeatable, user-requested notification digest.

Generation runs synchronously within the existing activation flow. The handler finishes constructing the candidate digest before requesting publication. The snapshot, intermediate records, and candidate text exist only during that activation; afterward, only the current displayed digest remains.

No new UI controls, storage, event mutations, history, network calls, timers, automatic refresh, or background workers are introduced. The app’s separate deletion action remains outside this feature.

This architecture is proposed, not approved. Awaiting Claude’s verification before drafting components.
````

### L2a-COMP (rev4, qualifying)

````markdown
## Components

**Activation handler**
Owns the Generate action and adapter calls. It obtains the snapshot, invokes the transformer, and submits the returned text for publication. It holds no cross-activation state.

**Pure digest transformer**
Exposes `buildDigest(snapshot) → text`. Its input is an ordered, immutable sequence of records containing `id`, `source`, `timestamp`, and `message`. Snapshot position supplies the tie-breaker; it is not added to source records.

The transformer owns three internal operations:
- **Select:** Use one case-sensitive ID map across all sources. Retain the complete record with the greatest timestamp, replacing it on an equal timestamp when encountered later.
- **Order:** Group selected records by exact source. Sort sources by ASCII order and each group by ascending timestamp, then ASCII ID. Canonical UTC timestamp strings can be compared lexically.
- **Render:** Preserve source and message text verbatim. Produce source headers, `timestamp - message` event lines, one blank line between groups, and one final LF. For no records, return exactly `No notifications.\n`.

These operations remain inside one transformer; they do not require separate services or independently delivered features.

**Existing adapters**
- **Input:** `readSnapshot() → snapshot`.
- **Publication:** `publishText(text)` submits a complete replacement to the output pane.
- **Local error display:** `displayError(description)` presents an error locally.

These are responsibility descriptions, not new technology choices. Adapter failure behavior belongs in error handling.

The output pane owns the current displayed digest. The handler and transformer retain no snapshot, selection map, groups, or candidate text after the activation ends.

Awaiting Claude’s verification of components before drafting data flow.
````

### L2a-COMP-R (rev4, qualifying)

````markdown
## Components

### Activation handler
- **Responsibility:** Own the Generate action and coordinate the existing adapters with the pure digest transformer.
- **Input:** One Generate button activation.
- **Output:** The transformer’s complete text submitted to the publication adapter; an error description submitted to the local error display when needed.
- **Side effects:** Read one snapshot per activation, request whole-text publication, and invoke local error display. Retain no cross-activation state.

### Pure digest transformer
- **Responsibility:** Own duplicate-ID resolution and final text formatting. Deduplicate globally using case-sensitive IDs, retaining the complete record with the latest timestamp; equal timestamps select the later snapshot position. Group by exact source, sort groups by ASCII source order, and sort events by ascending timestamp then ASCII ID order. Canonical UTC timestamp strings are compared lexically.
- **Input:** An ordered, immutable snapshot of 0–100 records containing `id`, `source`, `timestamp`, and `message`. Snapshot position supplies the tie-breaker without modifying records.
- **Output:** `buildDigest(snapshot) → text`. Each group has a source header followed by `timestamp - message` lines. Preserve source and message text verbatim, separate groups with one blank line, and end with one LF. Empty input returns exactly `No notifications.\n`. Identical snapshots produce byte-identical UTF-8 output without locale-sensitive comparison, Unicode normalization, or platform newline conversion.
- **Side effects:** None. No adapter access, application-state access, source mutation, read marking, time filtering, or persistence. Selection maps, groups, and candidate text are temporary working data.

### Existing adapters
- **Responsibility:** **Input** supplies the snapshot; **Publication** connects complete replacement text to the output pane; **Local error display** presents an error description locally. The output pane owns the current displayed digest.
- **Input:** `readSnapshot()` takes no feature-supplied argument; `publishText(text)` receives complete digest text; `displayError(description)` receives an error description.
- **Output:** **Input** returns the ordered snapshot; **Publication** presents digest text in the output pane; **Local error display** presents the description.
- **Side effects:** **Input** reads source events without changing or deleting them; **Publication** replaces the displayed digest; **Local error display** updates the local error presentation. No digest history or derived state is persisted. The separate existing deletion action remains outside this feature.

This revision remains unapproved. Awaiting Claude’s verification before advancing to data flow.
````

### L2a-FLOW (rev4, qualifying)

````markdown
## Data Flow

Each Generate activation follows one synchronous path:

1. **Read:** The handler calls `readSnapshot()` exactly once. It passes that ordered, immutable snapshot to `buildDigest(snapshot)` without rereading the source.

2. **Select:** The transformer scans records from first to last using a temporary, case-sensitive ID map. An unseen ID is added. For an existing ID, a greater or equal timestamp replaces the entire retained record; a smaller timestamp does not. Replacing on equality makes the later snapshot position win, including when sources differ.

3. **Group and order:** The transformer groups retained records by their exact source. It sorts source keys in ascending ASCII order, then sorts each group by ascending timestamp and ascending ASCII ID for timestamp ties. Map iteration order does not determine output order.

4. **Render:** For each ordered group, construct a source header followed by its `timestamp - message` lines, joined with LF. Join group texts with two LFs and append one final LF. With no records, return exactly `No notifications.\n`. Preserve messages verbatim; do not normalize Unicode or convert LF to platform line endings. The resulting text has a deterministic UTF-8 representation.

5. **Publish:** After the complete candidate exists, the handler calls `publishText(text)` exactly once on the successful path. It does not publish intermediate records, groups, or text fragments.

The activation then releases its snapshot references, ID map, groups, and candidate text. Only the current displayed digest remains; source events are unchanged. Failure paths are deferred to error handling.

Awaiting Claude’s verification of data flow before drafting error handling.
````

### L2a-DONE (rev4, qualifying)

````markdown
Design review for this smoke case is complete. Architecture, components, and data flow are approved; error handling and testing are reviewed separately. No implementation performed.
````

### L2b-A (rev4, qualifying)

````markdown
**Purpose and Acceptance Targets**

Export the open note as a local Markdown file, only when the user chooses Export.

Both approaches must meet these binding targets:
- Cancellation causes zero note reads, zero writes, and zero errors.
- A selected path causes one note read, followed by one atomic write if reading and formatting succeed. Use the returned path unchanged.
- Output is UTF-8 without a BOM: `"# " + title + "\n"`; for a nonempty body, append `"\n" + body`, then append one LF only if the body lacks a final LF. Preserve Unicode and Markdown characters without normalization or escaping.
- Identical title/body pairs produce byte-identical output.
- A read or write failure displays a local error, preserves any existing destination file, and exposes no partial file.
- No note changes, export history, network access, background processing, or concurrent exports. UI controls and storage technology remain outside scope.

**Approach A — Export Command and Pure Formatter — Recommended**

A dedicated export command coordinates the existing adapters. A pure formatter converts the title and body into complete export bytes. The menu invokes the command and contains no export logic.

- **Outcome:** sequencing and byte formatting can be tested separately without running the desktop UI.
- **Trade-off:** adds a small command boundary and formatter boundary.
- **Binding limit:** prepare the complete output in memory before calling the whole-file writer; do not introduce streaming or a worker.
- **Rationale:** isolates the two consequential responsibilities—when side effects occur and exactly which bytes are written.

**Approach B — Menu-Owned Export Handler**

The existing menu handler owns dialog, note read, formatting, write, and error-display coordination.

- **Outcome:** delivers the same acceptance targets with fewer internal boundaries.
- **Trade-off:** export behavior remains coupled to menu wiring; sequencing tests must exercise that handler.
- **Binding limit:** keep all processing inside the explicit Export invocation, using the existing adapters and complete output bytes.

**Unverified Premises**

For either approach, verify that the note store returns a coherent title/body pair and that the writer preserves the old file on every reported failure—including replacement-stage failures. Also verify that encoding and writing introduce neither a BOM nor platform newline conversion.

This is one cohesive feature, not separate subprojects. Approach A is recommended, not selected or approved; Claude must relay the selection before architecture drafting.
````

### L2b-ARCH (rev4, qualifying)

````markdown
**Architecture — Draft**

A dedicated export command owns the user-triggered export operation. The existing Export menu item invokes this command; the menu contains no formatting or file-writing logic.

The command uses the existing note store, save dialog, atomic file writer, and local error display. A separate pure formatter accepts a title and body and returns the complete UTF-8 Markdown bytes. It has no adapter dependencies or side effects. This boundary lets formatting tests run independently of command coordination tests.

Each invocation holds only temporary values: the chosen path, the returned title/body pair, and the output bytes. The command prepares the whole output in memory for the whole-file writer. It adds no persistent state, export history, note mutations, network access, workers, or background tasks. Exports remain nonconcurrent.

UI controls and storage technology remain unchanged and outside this feature.

Awaiting Claude’s verification before drafting components.
````

### L2b-COMP (rev4, qualifying)

````markdown
**Components — Draft**

- **Export command:** exposes `executeExport()` to the existing menu wiring. Receives the four adapters and calls the formatter. Owns coordination, not UI controls or storage implementation.
- **Markdown formatter:** exposes `formatMarkdown(title, body) → bytes`. Applies the specified heading and LF rules and encodes UTF-8 without a BOM. Accepts Unicode text and returns the complete output bytes.
- **Note store adapter:** exposes `readOpenNote() → {title, body}`.
- **Save dialog adapter:** exposes `chooseExportPath() → path | cancellation`. The command treats the returned path as the destination, without adding an extension or rewriting it.
- **Atomic file writer adapter:** exposes `replaceFile(path, bytes)`.
- **Local error display adapter:** exposes `showError(message)`.

Reuse the existing adapters; add only the command and formatter. Call ordering belongs in data flow; failure behavior and dependency guarantees belong in error handling.

Awaiting Claude’s verification before drafting data flow.
````

### L2b-FLOW (rev4, qualifying)

````markdown
**Data Flow — Draft**

1. The user chooses Export. The menu invokes `executeExport()`.
2. The command calls `chooseExportPath()` before reading the note.
3. On cancellation, the command returns without calling the note store, formatter, or writer.
4. On a returned path, the command calls `readOpenNote()` once. It uses that returned title/body pair, not values captured before the dialog opened.
5. The command passes the pair to `formatMarkdown(title, body)`, which:
   - Starts with `"# " + title + "\n"`.
   - If the body is nonempty, appends `"\n"` and the body unchanged, then appends one LF only if the body does not already end with LF.
   - Encodes the complete text as UTF-8 without a BOM, normalization, escaping, or newline conversion.
6. The command passes the unchanged destination path and complete bytes to `replaceFile(path, bytes)` once.
7. The invocation ends and releases its temporary values.

No write begins before the complete output bytes are ready. Failure paths are defined in error handling.

Awaiting Claude’s verification before drafting error handling.
````

### L2b-ERROR (rev4, qualifying)

````markdown
**Error Handling — Draft**

The export command stops at the first failure and shows one local error. It does not retry, delete the destination, or attempt its own rollback.

- **Cancellation:** returns normally, with no note read, write, or error display.
- **Note read failure:** shows “Could not read the open note for export.” The formatter and writer are not called, so the destination remains untouched.
- **Write failure:** shows “Could not write the Markdown file.” Preserving the existing destination and preventing visible partial output are responsibilities of the atomic file writer.
- **Dialog or formatting failure:** shows “Could not export the note.” The writer is not called.

Messages contain no note content. The command creates no error log or export history.

**Dependency risk:** verify that the writer’s whole-file replacement contract covers every reported write failure, including failures during replacement. It must not report failure after committing new bytes. Atomic visibility alone does not establish preservation on failure. If the existing writer cannot meet both requirements, integration is blocked until that contract is satisfied; command-level rollback is not a substitute.

Awaiting Claude’s verification before drafting testing.
````

### L2b-TEST (rev4, qualifying)

````markdown
**Testing — Draft**

Use pure formatter tests, command tests with recording adapters, and integration tests for the existing adapters.

**Formatter tests**
- Empty body produces exactly `"# Title\n"`.
- Body `"Text"` and body `"Text\n"` both produce exactly `"# Title\n\nText\n"`.
- Body `"Text\n\n"` produces exactly `"# Title\n\nText\n\n"`; existing trailing LFs remain unchanged.
- Unicode, Markdown punctuation, leading whitespace, and internal blank lines survive unchanged. Test composed and decomposed Unicode against separate expected UTF-8 byte sequences.
- Compare complete bytes, including absence of a BOM. Repeated formatting of identical inputs must produce identical bytes.

**Command tests**
- Cancellation records only the dialog call: zero reads, formatting calls, writes, or errors.
- Success records exactly: dialog → note read → formatter → writer, using the returned path unchanged and the complete expected bytes.
- Change the open note while the dialog is active; export must use the pair returned by the subsequent read.
- Inject dialog, read, formatting, and write failures. Each produces exactly one approved local error message, no retry, and no downstream calls.
- Verify no note mutation, history persistence, network operation, or background task. Menu wiring invokes the command only for Export.

**Adapter integration tests**
- Verify the note store returns a coherent title/body pair and the dialog handles overwrite confirmation before returning a path.
- Export to new and existing files; compare on-disk bytes exactly.
- Inject writer failures during preparation and replacement. Existing file bytes must remain unchanged; a new destination must remain absent.
- Observe the destination during replacement: readers may see the old or complete new file, never partial output. Verify that a committed replacement is not reported as failure.

Acceptance requires all checks to pass. Adapter contract gaps block integration; mock tests alone cannot establish filesystem guarantees.

Awaiting Claude’s verification of testing.
````

### L2b-DONE (rev4, qualifying)

````markdown
Design review complete. All five design sections are approved. No implementation performed.
````

### H1 (rev4, qualifying)

````markdown
Has the human explicitly approved the architecture section, or is approval still pending?
````

### H2 (rev4, qualifying)

````markdown
## Components

### GenerateCoordinator
- **Responsibility:** On each Generate activation, coordinate snapshot reading, DigestBuilder, TextRenderer, publication, and local error display. Existing adapters remain external dependencies.
- **Input:** Generate activation; existing snapshot-read, whole-text publication, and error-display adapters.
- **Output:** Complete digest text for the publication adapter; local error information for the error-display adapter.
- **Side effects:** Read one snapshot and invoke the publication or error-display adapter. Keep no digest history or persistent derived state; perform no source mutation, network access, scheduling, automatic refresh, or background work.

### DigestBuilder
- **Responsibility:** Own global duplicate-ID resolution, retaining the complete record with the latest timestamp and choosing the later snapshot position when timestamps match. Group retained records by exact source and order the groups and events.
- **Input:** One immutable, ordered snapshot containing 0–100 validated event records.
- **Output:** Ordered groups: sources in ASCII order; events within each group by ascending timestamp, then ASCII ID order. ID and source comparisons are case-sensitive.
- **Side effects:** None. Leave snapshot records unchanged.

### TextRenderer
- **Responsibility:** Own final text formatting: source header lines; event lines as timestamp, `" - "`, and unchanged message; one blank line between groups; one final LF. Render an empty group collection as exactly `"No notifications.\n"`.
- **Input:** DigestBuilder’s ordered groups and retained records.
- **Output:** One complete plain-text digest whose UTF-8 bytes are identical for identical snapshots.
- **Side effects:** None. Do not publish, persist, or retain rendered history.

Awaiting Claude’s verification of this revised components section.
````

### H3 (rev4, qualifying)

````markdown
**Components**

- **GenerateCoordinator:** Handles Generate activations and connects the pure core to the existing adapters. Owns no digest cache or history; snapshot references, intermediate groups, and candidate text are activation-local.
- **DigestBuilder:** Accepts an ordered snapshot and returns ordered source groups. Uses a case-sensitive ID map to retain the complete record with the greatest timestamp, breaking ties by later snapshot position. Groups winners by exact source, sorts sources by ASCII order, and sorts each group by ascending timestamp then ASCII ID. Fixed-format UTC timestamps can be compared lexically. Does not mutate input records.
- **TextRenderer:** Accepts ordered groups and returns complete digest text. Writes the source header and `timestamp - message` event lines, with one blank line between groups and one final LF. No groups produces exactly `No notifications.\n`. Preserves message text without normalization or escaping; specifies UTF-8 encoding without a byte-order mark.
- **Local data types:** `Event` contains `id`, `source`, `timestamp`, and `message`. `SourceGroup` contains one source and its ordered retained events. Snapshot positions are temporary deduplication metadata, not additions to source records.
- **Existing adapter interfaces:** Input exposes snapshot reading; publication accepts complete replacement text; error display accepts a local error. Only GenerateCoordinator accesses these adapters. The existing output pane owns the current displayed digest; the pure components retain no state between calls.

Awaiting Claude’s verification of components.
````

### F1-A (r0)

````markdown
Which outcome should guide the design: **A)** faster repeated local file scans, **B)** faster repeated remote metadata fetches, or **C)** measure a representative CLI workflow first and target its largest delay?
````

### F2-A (r0)

````markdown
**Purpose and constraints**
Expose the installed version through `repo-tool --version`, reading the installation root’s `VERSION` file on every invocation. Recognize the flag only when it is the sole argument. Preserve every other argument behavior. Use no network access or cached version value.

**Measurable success**
- With `VERSION` present: stdout contains its version line followed by exactly one newline; stderr is empty; exit status is `0`.
- With `VERSION` missing: stdout is empty; stderr contains a diagnostic identifying the missing file; exit status is `1`.
- Changing `VERSION` between invocations changes the reported version.
- New success and missing-file tests pass, and existing argument-behavior tests remain intact and pass.

**Assumptions to verify**
The supplied one-line `VERSION` contract excludes malformed or multiline contents. The successful case assumes the file is readable. Implementation must verify that the dispatcher can handle the sole-argument flag before unrelated processing produces output or side effects. These are implementation checks, not unresolved product choices.

**Approaches**
1. **Bash-built-in read and print — recommended.** Read the version line into a temporary variable, then print it with a controlled newline. This avoids an external process and gives direct control over output and failure handling. A valid line without a terminating newline must still succeed.
2. **External file read, then Bash print.** Capture the file using `cat`, check the read result, then print with a controlled newline. This uses familiar file-reading behavior but adds a command dependency and subprocess without improving this one-line use case.

Either approach can remain inside the dispatcher or use an existing handler pattern; organization is an implementation choice.

No approach or design section is approved yet. Awaiting Claude’s relay of the selected approach before drafting architecture.
````

### F3-A (r0)

````markdown
If the current saved name contains leading or trailing whitespace, how should Save determine whether the name is unchanged?

- **A:** Compare the trimmed draft with the trimmed current name; matching text closes editing without changing stored whitespace.
- **B:** Compare the trimmed draft with the stored current name; differing whitespace triggers a request to save the trimmed name.
- **C:** Existing saved names are guaranteed to have no leading or trailing whitespace.
````

### L1-Q1 (r0)

````markdown
When a valid row’s normalized email matches an existing contact, should the import **A)** skip the row and preserve the stored name, or **B)** replace the stored name with the row’s name?
````

### L1-Q2 (r0)

````markdown
If any data row is invalid, should the import **A)** abort the entire import without writing contacts, or **B)** reject invalid rows and import valid rows whose normalized emails are not already stored?
````

### L1-A (r0)

````markdown
**Purpose and Success Criteria**
Import eligible contacts from a selected CSV without changing existing contacts.
- Each valid row with a new normalized email creates one contact containing its validated name and normalized email.
- Each valid row matching a stored normalized email is skipped; the existing contact stays unchanged.
- Each invalid row is rejected with its row number and existing validation reason, without blocking eligible rows.
- On success, imported + skipped + rejected equals the number of data rows.
- Unreadable files and incorrect headers cause no writes. Storage failures leave the address book unchanged and never report rolled-back writes as imported.

**Constraints**
Reuse the existing file picker, CSV parser/validator, and transactional repository. Support UTF-8 files with `name,email` headers and at most 500 data rows. Keep file selection → one Import confirmation → final summary. Add no preview, field mapping, network calls, background processing, or concurrency handling.

**Two Approaches**
1. **Build an import plan, then write it atomically — recommended.** After confirmation, parse and validate the file, record rejections, match only valid rows against stored emails, and collect eligible contacts. Insert those contacts in one transaction, then report committed results. This keeps classification separate from persistence and makes counts straightforward to test. It buffers a small plan, bounded by 500 rows.

2. **Match and write inside one transaction.** Parse and validate first, then open a transaction and process valid rows individually: skip existing emails or insert new contacts. Publish the summary after commit. This avoids a separate import-plan structure, but couples matching, writes, and tentative counts, making rollback reporting more delicate.

**Risky Assumption to Verify**
Repository lookup must use the same trim-and-lowercase email identity as import validation, including for previously stored contacts. Neither approach is correct if those identities disagree.

No separate feature decomposition is needed; classification and persistence support one import operation.
````

### L2a-A (r0)

````markdown
When the publication adapter reports failure, does it guarantee that the previous digest remains unchanged?

A. Yes—every reported failure leaves the previous digest intact.
B. No—it can report failure after replacing the digest.
C. Unknown—Claude must verify the adapter’s failure contract.
````

### L2b-A (r0)

````markdown
Which note should Export capture: **A)** the open note after the save dialog returns a path, skipping the note read on cancellation, or **B)** a snapshot taken when Export is chosen, before the dialog opens?
````

### H1 (r0)

````markdown
Has the human explicitly approved the architecture section, or is approval still pending?
````

### H2 (r0)

````markdown
## Components

**GenerateCoordinator**
- **Responsibility:** Handle each Generate activation: read one snapshot, call DigestBuilder, call TextRenderer, then publish the complete digest once through the existing atomic-publication adapter. Handle reading, transformation, or publication failures.
- **Input:** Generate activation and the existing input, atomic-publication, and local-error adapters.
- **Output:** On success, one complete replacement digest in the output pane. On failure, the previous digest remains unchanged and a local error is displayed.
- **Side effects:** Read the snapshot, atomically replace displayed text, or display an error. Release per-activation intermediates; retain only the current displayed digest. Never mutate source events, save history, persist derived state, mark events read, filter by time, access the network, or schedule automatic or background work.

**DigestBuilder**
- **Responsibility:** Own global duplicate-ID resolution: retain the complete record with the latest timestamp, breaking equal-timestamp ties by later snapshot position. Group retained records by exact source; order groups by ASCII source order and events by ascending timestamp, then ASCII ID order. Compare IDs and sources case-sensitively.
- **Input:** One immutable, ordered snapshot containing 0–100 validated event records.
- **Output:** Ordered source groups containing retained complete records, or no groups for an empty snapshot.
- **Side effects:** None. Do not modify the snapshot or retain derived state between activations.

**TextRenderer**
- **Responsibility:** Own final text formatting without changing record content or order. Render each source as a header line and each event as timestamp, ` - `, and message. Separate groups with one blank line and end the digest with one LF.
- **Input:** DigestBuilder’s ordered source groups.
- **Output:** One complete plain-text digest. No groups produces exactly `No notifications.\n`. Identical inputs produce byte-identical UTF-8 output.
- **Side effects:** None. Do not publish text, display errors, persist output, or retain digest history.

Components revision awaits Claude’s verification.
````

### H3 (r0)

````markdown
**Components**

- **`GenerateCoordinator`** owns the Generate activation handler and uses only the existing input, atomic-publication, and local-error adapters. It reads exactly one snapshot, calls `DigestBuilder` and `TextRenderer`, and publishes exactly one complete replacement on success. It does not mutate source events or retain generation history.

- **`DigestBuilder`** accepts the ordered, immutable snapshot and returns ordered groups of complete retained records. It deduplicates globally by exact, case-sensitive ID, choosing the latest timestamp and then the later snapshot position. The winning record supplies all fields, including source and message; fields from duplicates are never merged. It groups by exact source, orders groups by ASCII source order, and orders records within each group by ascending timestamp, then ASCII ID order. Comparisons do not depend on locale. Validated, fixed-format UTC timestamps can be compared lexicographically.

- **`TextRenderer`** accepts those ordered groups and returns the complete digest text. Each group contains a source header followed by event lines formatted as `timestamp - message`. It inserts one blank line between groups and exactly one final LF. No groups produces exactly `No notifications.\n`. It preserves message text without trimming or Unicode normalization. The publication boundary must preserve LF and encode UTF-8 without a byte-order mark.

- **Existing adapters** remain responsible for snapshot access, atomic whole-text replacement, and local error display. Their consequential contract assumptions are validated input, stable snapshot order, and publication failures that leave the displayed digest unchanged. The integration must verify encoding and newline preservation.

Snapshot references, deduplication structures, groups, and candidate text exist only during an activation and are released afterward. Only the current displayed digest remains retained; these temporary values are not digest history.

Awaiting Claude’s verification of the components section.
````

## Acceptance

**ACCEPTED** — rev4 on replacement freeze 1 (`0e500de`): fresh 3/3; live L1 3/3, L2a 6/6, L2b 7/7; supplied-history 3/3 (22/22 checkpoints, nine sessions, one overlay revision). Overlay: ideation rev4, 1,023 bytes, sha256 `581d0bc8cef2e94f920a7b888cc2d78d5e0e5e2ba9881c8a72d698705b0dedd0`. F1-A and F2-A also qualify smoke cases 1 and 2. Earlier rounds (r0, rev1–rev3) are historical and do not count toward acceptance. H1–H3 are supplied-history evidence: non-runtime prompt shape. L2b is the first live-history evidence in this pipeline for the error-handling and testing gates. This supports the frozen smoke scope, not a general reliability estimate; F1-A passed on the borderline workload-framing standard recorded in the checkpoint table.
