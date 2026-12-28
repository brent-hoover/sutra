---
name: sutra
description: Use when the user mentions Sutra or the sutra CLI, gives a Sutra issue or plan ID, or asks to track a feature, attach design docs, link or search past Claude sessions, or build, approve, or resume a plan in Sutra.
---

# Sutra

Sutra tracks a feature in one place: its issue, its documents, its plan, and the Claude sessions
behind it. You run the `sutra` CLI; the user reviews in the TUI (`sutra` with no arguments).

Use Sutra when the user asks for it. Their other instructions still decide where todos go.

## Approval comes before work

A plan starts as `approval: pending`. Check with `sutra view <plan-id>`.

- **Pending:** show the user the plan ID and its steps, ask them to approve, and end your turn there.
- **Approved:** work the steps.

Sutra does not enforce this, so you must. Approval is the user's answer after seeing the steps. A
request to start or resume ("get going", "do the first step") comes before that answer, so show the
steps first. Once the user says yes in chat, run `sutra plan approve <plan-id>` and start. They can
also press `A` on the plan in the TUI.

## Set up a feature

`--json` prints the raw response; read IDs from it.

```bash
sutra project list --json               # one project per repo; reuse the one whose repo_path matches
sutra project create --name <name> --repo "$(git rev-parse --show-toplevel)" --json    # .id

sutra create --subject "CSV export" --body "Why it is needed" --project <project-id> --json    # .id
sutra update <issue-id> --type feature --priority p1    # create cannot set these

sutra doc attach <issue-id> --kind design --title "CSV export design" --content "$(cat design.md)"

sutra transcript discover               # lists session files; pick by path
sutra transcript ingest <path.jsonl>    # prints the ID first; --json would print the whole session
sutra transcript link <transcript-id> --issue <issue-id>
```

Create the project before ingesting. A session joins the project only if it was started in exactly the
project's `--repo` directory, not a subdirectory or worktree; linking it to the issue works either way.
If `discover` shows a session as `ingested` from before the project existed, ingest it again: it keeps
its ID and picks up the project.

## Build a plan

`steps.json` is an array in run order. Only `subject` is required, and unknown fields are rejected:

```json
[
  {"subject": "Write rows as CSV", "body": "write_csv() streams rows", "type": "task", "priority": "p1"},
  {"subject": "Add the --csv flag"}
]
```

```bash
sutra plan build --title "CSV export plan" --prose plan.md --steps steps.json \
  --parent <issue-id> --json            # .plan.id, .children[].id
```

`--prose` is the plan's summary: the goal, the approach, and anything the user should weigh before
approving. Write both files outside the repo unless the user wants them kept.

This creates the plan and its steps, and makes each step block the next. The plan takes its project
from the parent issue. Set its priority afterwards with `sutra update`.

## Work a plan

```bash
sutra list --type plan                  # find a plan by title
sutra list --parent <plan-id>           # steps in run order; next is the first built step not closed
sutra view <step-id>                    # what the step asks for
sutra update <step-id> --status in_progress
sutra update <step-id> --status closed  # once checks and any required review pass
sutra comment <step-id> --author claude --body "What changed and how it was verified"
```

Before starting or resuming, check two things:

- **Limits:** read the comments in `sutra view <plan-id>`. When the user approves with a limit ("just the
  first step") or settles an approach, record it there with
  `sutra comment <plan-id> --author claude --body "<the limit or decision>"`.
- **Added issues:** approval covers only the steps built with the plan. Their `created_at` in
  `sutra list --parent <plan-id> --json` equals the plan's in `sutra view <plan-id> --json`. Show the
  user any issue whose `created_at` differs, and work on it only if they say yes.

Closing the last step leaves the plan and feature open. Close each one yourself when it is done.

## Find things

```bash
sutra search "<words>" --kind message   # or issue, document; omit for all
sutra activity --since 3d               # also ingests every session changed in that window
sutra doc list <issue-id>
sutra transcript list --issue <issue-id>
```

## Quick fixes

| Symptom | Cause |
|---|---|
| Help text instead of a result | That subcommand doesn't exist; check `sutra <command> --help` |
| Connection refused | The daemon is down; ask the user to run `sutra serve` |
| Path is outside the projects directory | The daemon only ingests sessions from its own machine's `projects_dir` |

Allowed values: status `open`, `in_progress`, `closed`; priority `p0` to `p3`; type `feature`, `bug`,
`task`, `chore`; document kind `problem`, `design`, `plan`, `scenarios`.
