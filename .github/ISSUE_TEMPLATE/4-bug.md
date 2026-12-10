---
name: Bug
about: "Something that's wrong, written so it can be fixed without asking questions. The sections are the software factory's work order."
title: ''
type: Bug
projects: ["SCH-NZ/8"]
---

<!--
**Title:** what's wrong, as observed, prefixed with the feature when there is one. For example: Flower counting: photo counts dropped when the queue overflows.
A fix ships as one `[nonprod]` PR, then one `[main]` PR. Link, don't paste: no secrets, hostnames, account ids or grower data.
-->

## Summary
<!-- One or two sentences on what is wrong and who it affects. Start with `Epic: <name> (#n)` if it belongs to one, and who raised it and when. -->


## Goal & why
<!-- What should happen instead, and why it matters (how many users, how much data, since when). -->


## Scope
<!-- Write `In:` and `Out:` lines, one thing each. Anything that must not change goes under Out. -->


## Decisions made
<!-- Optional. Choices already settled, so the builder does not reopen them. Include any ordering that matters (a migration first), and the split reason if this was split from another Feature (provider-first, migrations, size or mixed risk). -->


## Pointers
<!-- Each file or directory in backticks, for example `apps/backend/src/...`, starting with where the bug is. Mark files to create as `new: path`. -->


## Acceptance criteria
<!-- At most 5, one per line, as `- [ ] AC-1 [test] ...` or `- [ ] AC-2 [manual] ...`. Say what must be true, not how to build it. A step for the owner, such as a secret to set or delete, is a `[manual]` AC. -->


## Verify
<!-- The command that proves it, in backticks (needed when any AC is `[test]`), and how to test it on nonprod. -->


## Edge cases
<!-- Optional. Inputs and states that must keep working. -->


## Dependencies
<!-- `Blocked by #n` or `Blocks #n`, with the repo for another repo's issue (`SCH-NZ/sch-infra#n`). Infra comes before the app that uses it. Write None if nothing. -->


## Open questions
<!-- Questions only the owner can answer. Must be None before building starts. -->


## Size
<!-- 1 × risk (Low 1, Medium 2, High 3), from `tools/sizing` in sch-workspace, for example `2 (risk medium: changes shared DTOs)`. Write Unscored until it is scored. -->
