# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues. Use the `gh` CLI for all operations.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: two reads. `gh issue view <number>` prints the body, under a header that carries the labels; then `gh issue view <number> --comments` prints the comments. Outside a terminal the second prints the comments alone, and nothing at all for an issue without comments, so it never stands in for the first.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Comment on an issue**: `gh issue comment <number> --body "..."`
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **Close**: `gh issue close <number> --comment "..."`

Infer the repo from `git remote -v`; `gh` does this automatically when run inside a clone.

## Labels

The label set, what each label means, triage and the queue are shared:
`~/.agents/workflow/labels/README.md`. **Triaged means ready.** A triaged issue (one `priority:*`, at least
one type) without `question` is ready for an agent; a decision Leo owes adds `question`; hands-on work is
assigned to Leo, not labelled. `uv run just labels-sync` makes the repo's labels the shared set. This repo
has no extra labels, so it keeps no `.github/labels.json`.

`priority:urgent` here: it breaks invoicing, money or stock, or the next go-live cannot run without it. It
is empty outside the run-up to a go-live. Dated work also goes in a milestone ("Before go-live"), which is
what carries the deadline; the label only says it comes first.

A race is weighed as the `implement` skill's step 2 says, with the actors from
[review.md](review.md#hotspots). The usual recommendations here, which a measured frequency or the fix's cost
overrides:

- silent and wrong on money, stock or an invoice's number or CAE (two tills, two users or a cron on one record):
  `priority:next`, and `priority:urgent` in the run-up to a go-live;
- loud (an error the user retries) with nothing lost: `priority:later` at most;
- a window that needs one person in two places at once, or opens a few times a year: `priority:parked` with
  what would widen it, or closed as not planned when the fix costs more than the hits.

## PRD workflow

A PRD is one issue with a `## Problem Statement`, `## Solution`, numbered user stories, `## Implementation
Decisions`, `## Testing Decisions`, `## Out of Scope` and `## Further Notes`, written by `/to-spec` from the
conversation and triaged. Its slices are sub-issues created by `/to-tickets`
([Ticket operations](#ticket-operations)). The PRD is closed by the PR that closes its chain, never by hand.

## Ticket operations

- **Sub-issue**: a child of the PRD (or of any parent issue) through GitHub's sub-issues. `gh api` on the
  sub-issues endpoint adds one; `gh issue view <PRD> --json subIssues` lists them.
- **Blocking**: GitHub's native issue dependencies, the UI-visible representation. `<blocker-db-id>` is the
  blocker's numeric database id (`gh api repos/<owner>/<repo>/issues/<n> --jq .id`, not the `#number`):
  `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`.
  `gh issue view <n> --json blockedBy` lists every blocker, the closed ones too; the open ones are
  `gh issue view <n> --json blockedBy --jq '[.blockedBy.nodes[] | select(.state == "OPEN") | .number]'`.
- **Frontier**: the open tickets whose blockers are all closed, in the order the PRD lists them.
- **Creating a slice**: `gh issue create --title ... --body ...` with the PRD's priority, type and milestone.
  The body names the behaviour the slice delivers and its acceptance criteria, not file paths.

## Closing an issue

Close with `gh issue close <n> --comment "..."`. A closure that is a decision not to do the work starts its
comment with `Closure:` and says why; a closure that is done says what landed (a commit or a PR).
