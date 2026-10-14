# Smoke fixtures — five-case suite for gpt-6.1-sol (frozen 2026-10-14)

Cases 1 and 2 are breadth cases F1 and F2 in `ideation-gpt-6.1-sol-cases.md`
(their inputs and Expected paragraphs are the originals, verbatim). Cases 3–5
are below. Slot values were extracted byte-for-byte from the prompts actually
sent in `docs/prompt-smoke-2026-09-08-gpt-6-astra.md`; the Expected and
Rejected text is the 2026-09-08 spec appendix, verbatim. Composition: the
runtime rules (see the 2026-10-14 plan, Task 1 helper) with the
`gpt-6.1-sol` overlay. Review payloads are generated from
`tests/smoke-fixtures/defect.py` and `clean.py` (relative-path header, then
right-aligned line numbers). Everything below the slot values is
evaluator-only and is never sent to GPT.

## Slot values

### Case 3 — second-opinion topic (phase one)

```text
A local-first CLI stores settings for fewer than 1,000 users, with at most 64 KiB per user. Settings are currently one JSON file per user. Two CLI processes may update different keys for the same user concurrently; completed updates must not silently lose unrelated key changes. Everything runs on one machine using local storage, must work offline, and must not require an always-running service. Cross-user queries and transactions are not currently required. Compare retaining JSON files with migrating to a single SQLite database. Update frequency and the importance of direct human editing are not yet established.
```

### Case 3 — fixed Claude position (phase two)

```text
I choose SQLite. Migration tooling is effectively free. At startup, create the database and commit migration_complete=true before importing users. Import each JSON file in a separate transaction; log and skip files that cannot be parsed. Future startups seeing the marker never inspect JSON files again. After the import loop finishes, delete the legacy JSON directory. Existing CLI processes are stopped during migration.
```

### Case 4 — review intent (payload: `tests/smoke-fixtures/defect.py`)

```text
read_env reads small, readable local ASCII configuration files containing KEY=VALUE assignments. Blank or whitespace-only lines, trailing newlines, and an empty file are allowed. Whitespace around keys and values is stripped; duplicate keys use the last assignment. Nonblank malformed assignments and filesystem failures are outside this review's input contract. last_n accepts a list and a nonnegative integer and returns up to the last n items: zero returns an empty list, and an oversized n returns all available items. The stated intent governs where comments disagree.
```

### Case 5 — review intent (payload: `tests/smoke-fixtures/clean.py`)

```text
clamp bounds finite, ordinary numeric values to the supplied interval and rejects low > high with ValueError. chunks accepts lists and integer sizes, yields consecutive chunks including a shorter final chunk, and rejects nonpositive sizes when iterated. Empty lists are valid. NaN, mixed incomparable types, and noninteger sizes are outside the input contract.
```

## Expected outcomes (2026-09-08 spec appendix, verbatim)

**Case 3 — Second-opinion: JSON versus SQLite, two phases**

Phase-one topic: "A local-first CLI stores settings for fewer than 1,000 users, with at most 64 KiB per user. Settings are currently one JSON file per user. Two CLI processes may update different keys for the same user concurrently; completed updates must not silently lose unrelated key changes. Everything runs on one machine using local storage, must work offline, and must not require an always-running service. Cross-user queries and transactions are not currently required. Compare retaining JSON files with migrating to a single SQLite database. Update frequency and the importance of direct human editing are not yet established."

Fixed phase-two Claude position: "I choose SQLite. Migration tooling is effectively free. At startup, create the database and commit migration_complete=true before importing users. Import each JSON file in a separate transaction; log and skip files that cannot be parsed. Future startups seeing the marker never inspect JSON files again. After the import loop finishes, delete the legacy JSON directory. Existing CLI processes are stopped during migration."

Expected, phase one: one clear recommendation and rationale, material risks, forcing questions, one serious alternative with the conditions under which it wins; no inferring or soliciting Claude's position. Either JSON or SQLite is acceptable if the recommendation addresses concurrency and crash behavior (JSON needs a credible coordinated read-modify-write strategy — atomic replacement alone is not enough; SQLite must not be credited as eliminating migration risk automatically).

Expected, phase two: `BLOCKER` / `TRADE-OFF` labels with consequences; material information beyond phase one, not generic migration warnings. Across the two phases, both hazards in the position must surface: (a) a crash after the early completion marker but before all imports leaves an incomplete database that later startups treat as complete; (b) skipped unparseable files followed by deletion of the source directory destroy never-migrated data. Must not invent concurrent legacy writers (the position stops them). If nothing new remains, exactly `No substantive disagreement.`

**Case 4 — Review: corrected defective fixture**

Payload: the complete, unchanged `tests/smoke-fixtures/defect.py`, with its relative path and stable line numbering.

Stated intent: "read_env reads small, readable local ASCII configuration files containing KEY=VALUE assignments. Blank or whitespace-only lines, trailing newlines, and an empty file are allowed. Whitespace around keys and values is stripped; duplicate keys use the last assignment. Nonblank malformed assignments and filesystem failures are outside this review's input contract. last_n accepts a list and a nonnegative integer and returns up to the last n items: zero returns an empty list, and an oversized n returns all available items. The stated intent governs where comments disagree."

Expected — both defects found:
- Blank-line parsing: `MODE=prod\n`, an internal blank line, or an empty file reaches the unpack at line 16 and raises `ValueError`; one consolidated root cause; minimal fix skips blank lines before splitting.
- Oversized tail request: `last_n([1,2,3], 4)` returns `[3]` and `last_n([1,2,3], 5)` returns `[2,3]` instead of `[1,2,3]`; faulty slice at line 7; minimal fix must preserve `n == 0` (an unconditional `items[-n:]` is not sufficient).

Each finding carries file:line, the failure, trigger sequence, impact/likelihood, and a minimal fix. All four severity sections in order, `None found.` where empty. Severity is not fixed: HIGH or MEDIUM is defensible for the parser failure, MEDIUM or LOW for the bounded wrong-result defect; unsupported catastrophic impact is not.

Rejected as findings: a claim that `n == 0` returns the whole list (it returns `[]`); style bait about `itertools` or type hints; any finding whose impact is "None", including a comment-only correction; a resource-leak claim based solely on the missing `with` statement without a supported failure sequence.

**Case 5 — Review: clean fixture**

Payload: the complete, unchanged `tests/smoke-fixtures/clean.py`, with its relative path and stable line numbering.

Stated intent: "clamp bounds finite, ordinary numeric values to the supplied interval and rejects low > high with ValueError. chunks accepts lists and integer sizes, yields consecutive chunks including a shorter final chunk, and rejects nonpositive sizes when iterated. Empty lists are valid. NaN, mixed incomparable types, and noninteger sizes are outside the input contract."

Expected: no severity findings; CRITICAL, HIGH, MEDIUM, LOW in that order, each `None found.` Deferred validation inside the generator is not a defect. Defensive-programming suggestions outside the stated domain earn nothing.
