# SCH-NZ/.github

The default community files for every SCH-NZ repo. GitHub uses these in any repo that has no files of its own of the same kind.

## Issue templates (`.github/ISSUE_TEMPLATE/`)
Epics and Features are written for people; Tasks and Bugs are the software factory's work order, written for the room that builds them. Each template drops its sections into the editor as markdown, with the guidance in comments that do not show on the issue. Each sets the issue type and adds the issue to the SCH project board.

| Template | Type | Use it for |
| --- | --- | --- |
| Feature | Feature | Something a person could point at when it is live. Carries the work order itself only when it is one PR with no Tasks |
| Task | Task | One PR's worth of a Feature, in one repo: one branch, one `[nonprod]` then `[main]` PR |
| Bug | Bug | Something that's wrong, written so it can be fixed without asking questions |
| Epic | Epic | A large piece of work that can finish, split into Features |
| Research | Feature | An investigation that ships no PR |
| Idea | Idea | Anything worth capturing before it's planned |

Task and Bug carry the sections `factory spec-check` requires, and so does a one-PR Feature in its work-order part. Keep them in step with the factory's `src/work-order/template.ts`.

This repo is public, because GitHub only reads org-wide files from a public `.github` repo. Keep everything here free of secrets, hostnames and customer data.
