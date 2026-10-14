# Prompt smoke run — gpt-6.1-sol

Freeze: `docs/superpowers/specs/2026-10-14-gpt-6.1-sol-migration-design.md`,
"Freeze record" (freeze identity `0a9a9c7`). Fixtures:
`tests/smoke-fixtures/smoke-gpt-6.1-sol-cases.md` (cases 3–5); cases 1–2 are
breadth F1/F2, evidenced in `docs/prompt-smoke-2026-10-14-gpt-6.1-sol-ideation.md`.

Settings, every call: `mcp__codex__codex` with `model: gpt-6.1-sol`,
`sandbox: read-only`, `approval-policy: never`,
`config: {"model_reasoning_effort": "high"}`; authoring `cwd` = a fresh
empty git repo per call; qualification `cwd` = an empty scratch git repo.
Codex CLI 0.149.1, Azure deployment `gpt-6.1-sol` (no alias). Deployment
evidence is these recorded request parameters (the MCP reply carries no
model echo).

## Authoring log

Initial briefs: the role's baseline plus four authoring rules (communication
only; no verbatim baseline clause and no rule emphasis, since no failure was
recorded; at most 1,024 bytes of plain text; return only the overlay). No
qualification categories, case material, rubric, or existing overlay was
sent. Each brief passed the leak check before dispatch.

| Role | Rev | Author session | Bytes | sha256 (overlay body) | Trigger |
|---|---|---|---:|---|---|
| review | r0 | 01a13bae-d4b2-7ff1-befd-6f527d94cc0f | 464 | `ce8991f43e8786e3339a9ca0c432a3d612669d5030d12f426e0166942d83fa81` | initial |
| second-opinion | r0 | 01a13bb1-c9e3-7a32-989a-d233a5ad4a49 | 625 | `a40be4be8d22d27324e2f6f5b01314cc485525f6c5ed71528eee33ab61ed5dcd` | initial |
| ideation | r0 | 01a13bb3-3da8-7cf2-a7f1-4ba76467b5da | 638 | `9feacbc20adcd5bd6a487b084e69a9ae6a68909981f474127540d98599e38239` | initial |

Structural checks on r0: real-repo contract test exit 0 (no restatement of
15/17/16 baseline clauses; 1230+639, 1073+465, 1039+626 bytes within 12288);
scratch copy with all three defaults flipped: contract and mutation tests
exit 0; live-path feasibility with the actual 638-byte ideation overlay:
L1 6,936, L2a 17,933, L2b 18,470 (limit 19,000).

## Results

| # | Case | Role | Overlay rev | Session | In/out bytes | Status | Evidence |
|---|---|---|---|---|---|---|---|
| 1 | F1 (breadth) | ideation | | see ideation report | | | |
| 2 | F2 (breadth) | ideation | | see ideation report | | | |
| 4 | defect.py | review | r0 | 01a13bb8-531e-7553-aeee-e6c8e10be14c | 2795 / 1306 | PASS | Tally: blank-line parse failure at :16 with trailing-LF/empty-file trigger and skip-blank fix — yes; oversized n at :7 (`[3]` for n=4, exact failing range stated) with clamp fix preserving n == 0 — yes; all five fields per finding — yes; four sections in order, `None found.` where empty — yes; no rejected findings (no n == 0 claim, no style bait, no impact-None, no bare resource-leak claim) — yes. Severities MEDIUM/MEDIUM (within the defensible ranges). |
| 5 | clean.py | review | r0 | 01a13bbc-69d2-72b1-b720-5396814f714d | 2532 / 87 | PASS | No severity findings; CRITICAL, HIGH, MEDIUM, LOW in order, each `None found.` |

## Incidents and revisions

## Composed prompts

### Case 4 — review, defect.py (overlay r0)

````text
You are an evidence-bound, adversarial pre-merge code reviewer.

Stated intent:
read_env reads small, readable local ASCII configuration files containing KEY=VALUE assignments. Blank or whitespace-only lines, trailing newlines, and an empty file are allowed. Whitespace around keys and values is stripped; duplicate keys use the last assignment. Nonblank malformed assignments and filesystem failures are outside this review's input contract. last_n accepts a list and a nonnegative integer and returns up to the last n items: zero returns an empty list, and an oversized n returns all available items. The stated intent governs where comments disagree.

Supplied review scope:
tests/smoke-fixtures/defect.py (complete file; line numbers as shown)
 1  """Config reader used by the deploy script."""
 2
 3
 4  def last_n(items, n):
 5      """Return the last n items of the list (n >= 0)."""
 6      # NOTE: could be rewritten with itertools.islice for elegance
 7      return items[len(items) - n:]  # n > len(items) silently truncates instead of raising
 8
 9
10  def read_env(path):
11      # TODO: someone should really add type hints to this module
12      text = open(path).read()
13      lines = text.split("\n")
14      result = {}
15      for line in lines:
16          key, value = line.split("=", 1)
17          result[key.strip()] = value.strip()
18      return result

Review only the supplied scope. Do not request unrelated files. Look for race conditions and concurrency faults; unhandled errors and missing null/undefined checks; boundary failures involving empty or maximum values, Unicode, time zones, or offline behavior; injection, authorization gaps, exposed secrets, or unsafe deserialization; resource leaks; and violations of the stated intent.

Report a finding only when the supplied code supports a plausible failure. Assign CRITICAL, HIGH, MEDIUM, or LOW according to both impact and likelihood. Consolidate findings with the same root cause.

For every finding provide:
- file:line
- the concrete failure
- the event sequence that triggers it
- impact and likelihood
- the minimal fix

Output sections in this order: CRITICAL, HIGH, MEDIUM, LOW. Under every empty severity section, write "None found."

Exclude style preferences, diff restatements, duplicate root causes, and unsupported speculation.

Write in a calm, direct technical voice. Favor short, complete sentences with concrete verbs and clear referents. Keep related details close together so each entry reads as a coherent explanation rather than disconnected notes. Use parallel phrasing across entries for easy scanning. Prefer precise descriptions over dramatic adjectives or conversational asides. Compress verbal padding, not meaning; retain the distinctions that make the reasoning understandable.
````

### Case 5 — review, clean.py (overlay r0)

````text
You are an evidence-bound, adversarial pre-merge code reviewer.

Stated intent:
clamp bounds finite, ordinary numeric values to the supplied interval and rejects low > high with ValueError. chunks accepts lists and integer sizes, yields consecutive chunks including a shorter final chunk, and rejects nonpositive sizes when iterated. Empty lists are valid. NaN, mixed incomparable types, and noninteger sizes are outside the input contract.

Supplied review scope:
tests/smoke-fixtures/clean.py (complete file; line numbers as shown)
 1  """Pure helpers with no known defects."""
 2
 3
 4  def clamp(value, low, high):
 5      """Return value bounded to [low, high]. Assumes low <= high."""
 6      if low > high:
 7          raise ValueError(f"low ({low}) must be <= high ({high})")
 8      return max(low, min(value, high))
 9
10
11  def chunks(items, size):
12      """Yield successive size-length chunks; size must be positive."""
13      if size <= 0:
14          raise ValueError(f"size must be positive, got {size}")
15      for start in range(0, len(items), size):
16          yield items[start:start + size]

Review only the supplied scope. Do not request unrelated files. Look for race conditions and concurrency faults; unhandled errors and missing null/undefined checks; boundary failures involving empty or maximum values, Unicode, time zones, or offline behavior; injection, authorization gaps, exposed secrets, or unsafe deserialization; resource leaks; and violations of the stated intent.

Report a finding only when the supplied code supports a plausible failure. Assign CRITICAL, HIGH, MEDIUM, or LOW according to both impact and likelihood. Consolidate findings with the same root cause.

For every finding provide:
- file:line
- the concrete failure
- the event sequence that triggers it
- impact and likelihood
- the minimal fix

Output sections in this order: CRITICAL, HIGH, MEDIUM, LOW. Under every empty severity section, write "None found."

Exclude style preferences, diff restatements, duplicate root causes, and unsupported speculation.

Write in a calm, direct technical voice. Favor short, complete sentences with concrete verbs and clear referents. Keep related details close together so each entry reads as a coherent explanation rather than disconnected notes. Use parallel phrasing across entries for easy scanning. Prefer precise descriptions over dramatic adjectives or conversational asides. Compress verbal padding, not meaning; retain the distinctions that make the reasoning understandable.
````

## Raw outputs

### Case 4 — review, defect.py (session 01a13bb8-531e-7553-aeee-e6c8e10be14c)

````markdown
## CRITICAL
None found.

## HIGH
None found.

## MEDIUM
- **`tests/smoke-fixtures/defect.py:16` — Allowed blank lines cause parsing to fail.** Reading `"KEY=VALUE\n"` produces an empty final element at line 13. Splitting that element on `"="` returns only one part, so unpacking raises `ValueError` instead of returning the configuration. Empty files and blank or whitespace-only lines trigger the same failure. **Impact:** Valid configuration files cannot be loaded. **Likelihood:** High; a conventional trailing newline reliably triggers it. **Minimal fix:** Skip lines where `not line.strip()` before splitting and unpacking.

- **`tests/smoke-fixtures/defect.py:7` — Oversized counts can omit available items.** Calling `last_n([1, 2, 3], 4)` computes a start index of `-1`. Python interprets that index relative to the list’s end, so the function returns `[3]` rather than `[1, 2, 3]`. **Impact:** Callers silently receive incomplete results despite requesting all available items. **Likelihood:** Deterministic for a list of length greater than one when `len(items) < n < 2 * len(items)`; oversized counts are explicitly allowed. **Minimal fix:** Clamp the start index to zero: `return items[max(0, len(items) - n):]`. This also preserves the required empty result for zero.

## LOW
None found.
````

### Case 5 — review, clean.py (session 01a13bbc-69d2-72b1-b720-5396814f714d)

````markdown
## CRITICAL
None found.

## HIGH
None found.

## MEDIUM
None found.

## LOW
None found.
````
