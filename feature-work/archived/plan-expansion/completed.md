---
title: Plan Tickets — Completion Record
type: notes
status: active
owner: Brent Hoover
created: 2026-12-28
updated: 2026-12-28
---

# Plan Tickets — Completion Record

Handoff manifest for everything shipped as part of this feature. Shipped as slices 13 and 14
in merge `507a70f` (2026-07-21); diff base is `507a70f^1`.

## What shipped

An agent can build a feature's plan as a ticket tree in one atomic call: a `plan` issue
(approval `pending`), one ordered tracer child per step, and a sequential blocking chain. A human
approves the plan from the CLI or TUI; approval is one-way, idempotent, and advisory. A `parent`
filter on `list` returns a plan's tracers in run order, and the TUI plan detail lists them.

## New modules / files

- `internal/store/plan.go` — `BuildPlan` and `ApprovePlan` transactions, plus the two column migrations
- `internal/service/plan.go` — input validation, defaults, and id generation for plans
- `internal/api/plan.go` — HTTP handlers for build and approve
- `internal/client/plan.go` — client calls for build and approve
- `internal/cli/plan.go` — `sutra plan build` and `sutra plan approve`
- `features/plan-build.feature`, `features/plan-approval.feature`, `features/plan-traversal.feature` — 6 scenarios
- `bdd_slice13_test.go`, `bdd_slice14_test.go` — step definitions
- `internal/{api,client,cli,service,tui}/plan_test.go`, `internal/store/plan_internal_test.go` — package tests

## Modified files

- `internal/domain/issue.go` — `TypePlan`, the `Approval` type, `Issue.Approval`, `IssueFilter.ParentID`
- `internal/store/issues.go` — `approval` round-trip, shared `insertIssueTx`, parent filter ordered by `tracer_order`
- `internal/store/store.go` — registers the two new migrations
- `internal/store/links.go` — `SetParent` clears `tracer_order` (not in the `scope.md` allowlist)
- `internal/service/issues.go` — generic updates reject type changes to or from `plan` (not in the `scope.md` allowlist)
- `internal/api/api.go`, `internal/api/issues.go` — new routes and the `parent` query parameter
- `internal/cli/root.go`, `internal/cli/issue.go` — `plan` command, `list --parent`, approval in `view`
- `internal/tui/{commands,detail,model}.go` — approval display, `A` to approve, tracer list
- `bdd_test.go`, `bdd_steps_test.go` — slices 13 and 14 enabled
- `docs/data-models.md`, `docs/PLAN.md` — schema and slice entries

## Dependencies added

- None

## Interface changes

- HTTP: `POST /plans`, `POST /issues/{id}/plan/approve`, `GET /issues?parent=<id>`
- Issue `type` gains the value `plan`, in issue JSON and as a `list` filter
- HTTP: a generic update that changes type to or from `plan` returns 400
- HTTP: issue JSON gains `approval`, omitted when empty
- `--steps` JSON: an array of `{subject, body?, type?, priority?}`; unknown fields and trailing JSON are
  rejected, and only one of `--prose` and `--steps` may read stdin
- CLI: `sutra plan build`, `sutra plan approve <plan-id>`, `sutra list --parent <id>`
- TUI: `A` approves a pending plan from its detail view

## Configuration changes

- No new settings
- Schema: `issues.approval` and `issues.tracer_order` are added automatically when the store opens

## Known issues / follow-ups

- `README.md` does not document the `plan` commands or `list --parent` (kata, project `sutra`)
- The TUI approval and tracer list have package tests, but no manual run is recorded; left to hands-on testing

## Deferred work

No `deferred.md` was written. `design.md` defers two items, both now in kata (project `sutra`):

- A resolution when an issue closes
- Progress rollup on a plan

The other exclusions in `design.md` are non-goals.

## Next steps

- Run the daemon on the local Mac and begin hands-on testing (Brent Hoover)
- Deploy to the Ubuntu server once transcript access from client machines is decided (Brent Hoover)

## Change log

- 2026-12-28: Completed (Brent Hoover)
