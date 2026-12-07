# Backlog

Repository-local backlog. NOT installed into ~/.claude (and must never be
added to managed-files.sh).

## Missing prompt variants

Recorded automatically by the GPT-dispatching roles when a resolved model has
no tuned overlay (see CLAUDE.md "GPT model routing"). Entry format, one per
role/model pair:

`- [ ] prompt-variant: role=<ideation|second-opinion|review> model=<exact-model-id>`

## Other

- [ ] install.sh: refuse to link a managed path whose parent directory is itself a symlink into this repo; today link() would move the real repo file aside and create a self-referential link (codex review 2026-09-14, MEDIUM, pre-existing)

## Follow-ups from final branch review (2026-10-14)

- [x] overlay-wording: the gpt-6.1-sol ideation overlay (rev4) says "In components, omit failure outcomes and guarantees from dependency interfaces, even existing promises" — "guarantees" is unqualified, so a stated non-failure contract (e.g. ordering) that shapes component boundaries could be pushed out of components; evaluation term 7 only moves failure outcomes and adapter failure guarantees. Fix via REVISE(ideation) narrowing to failure guarantees, add a frozen case where a non-failure dependency guarantee determines component responsibilities, and requalify all nine ideation sessions (codex review 2026-10-14, MEDIUM, accepted debt — the session was capped at rev4 by user decision) — won't-fix 2026-12-07: gpt-6.1-sol is now rollback-only; the gpt-6.2-sol ideation overlay that replaced it scopes the rule to failure guarantees ("save its failure guarantees for error handling"), so the over-broad wording did not carry forward
