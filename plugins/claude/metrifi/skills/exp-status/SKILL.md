---
name: exp-status
description: "Read-only status rollup for MetriFi GEO experiments and client deliverables: for one experiment or a whole team, report where each stands, what the last operator noted, which of the four pre-publish checks are recorded, missing, or stale, and above all what is waiting on a human. Use whenever someone asks to check in or pick work back up: 'what needs me', 'what is waiting on me', 'where are we with this team', 'status of the HELOC experiment', 'check in on an experiment', 'what is the latest', 'did the client respond', 'resume where we left off', 'what is in flight', 'give me a rollup'. Answers from platform state only, never from local files, so any operator gets the same answer from any machine. It never creates, edits, sends, re-runs prompts, or records a check; when it finds obvious next work it names the skill that does it and stops. NOT for running a phase, NOT for site or page status (Site Builder skills), and NOT a campaign analytics report."
---

# exp-status: where everything stands

A rollup, not a phase. Read `references/workflow-overview.md` if you have not this session: it is
where the phases, the tools, and the human gates are defined.

## Hard rule: read-only

This skill never writes. No creates, no edits, no sends, no prompt runs, no recorded checks, no
workflow notes, not even a log event. If where an experiment stands reveals obvious next work,
name the skill that does it and stop there. Let the person decide.

## Scope

- **A named experiment, team, or topic** ("check in on the vehicle refinance one"): resolve it with
  `list-experiments(team_id)` and `list-deliverables(team_id)`. If more than one matches, list the
  candidates and ask rather than guessing.
- **Everything** ("what needs me", "status across the board"): roll up every active experiment and
  deliverable on the team.

Start from `whoami` and `list-teams` if you do not already know the team slug.

## What to read

### 1. What needs attention

Start with `list-deliverables-needing-attention(team_id)`. It is the server-side view of deliverables
with unprocessed client activity, plus anything still carrying an outstanding blocking item, and it is
the fastest path to the only question that matters here. An empty list means nothing is waiting on
anyone; say that in one line.

Then fill in the detail on what it named:

- `list-deliverables(team_id)` gives every live deliverable with its status, version, action-item
  counts, participant count, and whether it has been sent. It leaves out archived rows, which are
  history rather than live client work, and its header says how many it hid; pass `include_archived`
  when the question is about the record rather than the queue. If a team's list looks emptier than
  the person expects, that line is the answer.
- For anything already sent, `get-deliverable-activity(team_id, deliverable_id)` is the activity
  ledger: views, answers, comments, threads, attestations, and opt-out requests, oldest first, each
  row carrying its activity id. A deliverable with client answers newer than its latest revision is
  one waiting on you.

### 2. Per experiment

`get-experiment-workflow(team_id, experiment_id)` returns everything this rollup needs in one call:
the derived stage and the note the last operator left, the recent event log, which working
documents exist, the keyword research, the target prompts, and the deliverable with its outstanding
blocking items and latest check results.

That is the primary read. Only go deeper when the question demands it:

- `get-experiment-document(team_id, experiment_id, kind)` for a document body, when someone asks
  what a decision actually said.
- `get-experiment(team_id, experiment_id)` when the question is "is the baseline deep enough" or
  "when does this close". On a targeted experiment it prints `**Run mode:**`, `**Responses against
  target:** baseline N of T, measurement N of T`, `**Projected close:**` once live, and `**Runner
  skipped for quota:**` when the team's quota ran out before a pass. No run mode line means an
  experiment created before targets existed.
- `get-campaign-readiness(team_id, campaign_id)` when an experiment is waiting on baseline
  responses and the question is "did the prompts populate at all". It does not say whether the
  baseline is deep enough; only `get-experiment` does.
- `list-deliverable-checks(team_id, deliverable_id)` when you need the per-check detail, including
  which checks have gone stale since the article changed.

## What to report

One compact block per experiment:

- **Experiment.** Name, team, topic, and the experiment ID, in one line.
- **Where it stands.** The derived stage, plus the last operator's note verbatim if there is one.
  That note is usually the most useful line on the screen; do not paraphrase it away.
- **Live date, and what it is worth.** `list-experiments` and `get-experiment` print a **Live date**
  line carrying the date and where it came from. Repeat that provenance whenever you repeat a
  result, because every number in the result is anchored to that date: `recorded` came from a
  publication with a URL, `asserted` is a date somebody typed with nothing behind it, `inherited`
  was migrated from the old hand-entered value and nobody ever checked it against the live page,
  and `none recorded` means the experiment has no live date at all. **None of them means verified.**
  A result resting on an `inherited` or `asserted` date is provisional, and saying so is not a hedge.
- **Runner.** On a targeted experiment, the run mode and the responses against the target in each
  window, and the projected close once the article is live. Quote the lines rather than
  paraphrasing them.
- **Deliverable.** Status, version, open action items with how many are blocking, and whether it has
  been sent.
- **Checks.** Which of hygiene, NCUA compliance, accessibility, and fact verification have a
  recorded result, which are missing, and which have gone stale because the article changed after
  they ran. A missing or stale check is why a send carrying the article will refuse, whatever the
  deliverable's status, so say it in those words.
- **Next step.** The single next action, and the skill that does it.
- **Waiting on a human?** The load-bearing line. Name explicitly anything blocked on your operator,
  on the client contact, or on their compliance officer: an unanswered action item, a pending
  sign-off, an unapproved send, an opt-out request, a `Runner skipped for quota` line (the
  operator decides between more quota and a smaller target, or ends or parks a live experiment;
  a stuck measurement has no time cap and waits in `monitoring` for that call; no skill runs the
  prompts around it).
  If nothing is blocked, say "nothing, this can proceed" and name what would happen next.

For a whole-team rollup, order it by what the person can act on: experiments needing a human first,
then the ones in flight, then anything done or dormant. Lead with a one-line count so the shape is
visible before the detail.

## Judgment calls

- **"Did the client respond?" is an activity question**, not a status question. Read the activity
  ledger; a status field will not tell you.
- **An experiment with no deliverable yet** is not stalled. Say which phase it is in and what the
  next skill is.
- **A stale check is not a failure.** It means the article moved after the check ran, by design.
  Report it as work to redo, not as a problem.
- **"Which results are we not sure about?" is one call, not a scan.** `list-experiments` takes
  `live_date_source`, so ask it for `inherited` to get the experiments still graded on a migrated
  date nobody checked, or `none` for the ones carrying no live date at all. Report those two
  populations separately: an inherited date may well be right and nobody has looked, while no date
  means there is no result to be right or wrong. Correcting one is `record-deliverable-publication`
  when there is a published article behind it, and `update-experiment`'s `live_date` only when
  there is not.
- **Do not re-derive judgment the workflow already recorded.** If a document holds the viability
  verdict, quote it. Do not re-score the opportunity from scratch inside a status report.

## When something goes wrong

If your reply says MetriFi can't do what the person asked, even while offering another way or asking a question, end it with one offer to report the problem to MetriFi at https://platform.metrifi.com/id/report-problem. Do the same after an unexpected tool error, a tool that keeps failing, or a person frustrated with MetriFi, even the first time. Not for a limit MetriFi sets on purpose (permission, approval, quota). Offer once per conversation; it is how MetriFi learns what to build. Draft a short problem report for them to paste there, in general terms, with no names, numbers or customer details. Never put the draft in the link.
