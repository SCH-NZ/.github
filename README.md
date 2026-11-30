# SCH-NZ/.github

The default community files for every SCH-NZ repo. GitHub uses these in any repo that has no files of its own of the same kind.

## Issue forms (`ISSUE_TEMPLATE/`)
Every SCH issue uses one format: the software factory's work order. Each form sets the issue type and adds the issue to the SCH project board.

| Form | Type | Use it for |
| --- | --- | --- |
| Feature | Feature | A deployable part of an Epic, in one repo: one branch, one `[nonprod]` then `[main]` PR |
| Bug | Bug | Something that's wrong, written so it can be fixed without asking questions |
| Epic | Epic | A large piece of work, split into Features |
| Research | Feature | An investigation that ships no PR |
| Idea | Idea | Anything worth capturing before it's planned |

Feature and Bug carry the sections `factory spec-check` requires. Keep them in step with the factory's `src/work-order/template.ts`.

This repo is public, because GitHub only reads org-wide files from a public `.github` repo. Keep everything here free of secrets, hostnames and customer data.
