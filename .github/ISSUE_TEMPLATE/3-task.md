---
name: Task
about: "One PR's worth of a Feature, in one repo, written for the room that builds it. The sections are the software factory's work order."
title: ''
type: Task
projects: ["SCH-NZ/8"]
---

<!--
**Title:** what this PR delivers, as a noun phrase, in sentence case, with no numbers or status. For example: Seasons admin screen.
A Task is a sub-issue of its Feature and ships as one `[nonprod]` PR, then one `[main]` PR. Link, don't paste: no secrets, hostnames, account ids or grower data.
-->

## Summary
<!-- Start with `Feature: <name> (#n)`. Then one or two sentences on what this PR changes. -->


## Goal & why
<!-- The outcome that should exist when this ships, and why it matters now. -->


## Scope
<!-- Write `In:` and `Out:` lines, one thing each. Work for another Task goes under Out. -->


## Decisions made
<!-- Optional. Choices already settled, so the builder does not reopen them. Include any ordering that matters (a migration first), and why this is its own Task if that is not obvious (provider-first, migrations, size or mixed risk). -->


## Pointers
<!-- Each file or directory in backticks, for example `apps/backend/src/...`. Mark files to create as `new: path`. -->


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
