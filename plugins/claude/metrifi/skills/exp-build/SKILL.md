---
name: exp-build
description: "Phase two of a MetriFi GEO experiment: take a campaign whose baseline responses are in and turn it into a defensible client deliverable. Scores every prompt on measured demand, on whether models name any specific financial institution, and on the gap in the client's own content, then opens with a Viability Verdict (STRONG, VIABLE, WEAK, or AVOID) and locks the biggest viable target. On WEAK or AVOID it pivots rather than shipping a weak target. Then it writes the opportunity block and the evidence and decision documents, drafts the article against the institution's verified live site, and assembles the client page. Use once responses have populated: 'analyze the baseline', 'the responses are in', 'score the opportunity', 'which prompt should we target', 'write the article', 'draft the deliverable', 'build the client page', 'lock the target', 'pivot this experiment'. It never sends to a client. NOT for creating a campaign (exp-research), NOT the pre-publish checks (exp-review), NOT sending (exp-deliver)."
---

# exp-build: from a populated campaign to a defensible draft

This phase decides whether the experiment is worth running at all, and only then writes anything the
client will read. Getting that order backwards is how a weak target ships.

Read `references/methodology-rules.md` and `references/workflow-overview.md` before you write. Rules
5, 9, 10, 11 to 14, 16, 19, 20, and 21 all bite inside this phase.

## Orient first

`get-experiment-workflow(team_id, experiment_id)` when an experiment already exists: it returns the
status, the last operator's note, the event log, which documents exist, the keyword research, the
target prompts, and the deliverable with its blocking items and checks. That is your resume point.

No experiment yet? `list-experiments(team_id)` and `list-campaigns(team_id)`, then reuse a draft
experiment that clearly belongs to this campaign and topic. A draft for a **different** topic can
legitimately sit on the same campaign, so leave it alone. Create one only when neither matches
(the recipe is in step 3).

## 1. Is the campaign populated enough to score?

Two reads before anything else, and **no polling loop** on either: read the number once, report
it, and stop if it is not there. Everything here is safe to re-run once the responses land.

**`get-experiment(team_id, experiment_id)` on a targeted experiment** prints `**Run mode:**` and
`**Responses against target:** baseline N of T, measurement N of T`. In `baseline` mode the
platform's runner is filling the window on its own: an immediate pass of up to 5 per prompt when
the prompts were attached, then a top-up once a day until the target is met or the article goes
live. Scoring can start once that first pass has landed; the target is what the live date waits
for, not the analysis. A `**Runner skipped for quota:**` line is an action for the operator
(quota, or a smaller target before the live date), never a reason to run the prompts by hand. No
run mode line at all means an experiment created before targets existed; there, the readiness read
below is the whole story and the manual run tools are how a thin baseline gets deeper.

**`get-campaign-readiness(team_id, campaign_id)`** reports the share of prompts with enough
completed responses, the per-prompt counts, and any jobs still running. Below the 80 percent line,
say so plainly, name the prompts still waiting, and stop: scoring a half-populated campaign reads
empty slots as closed ones and can trigger a pivot on nothing. It answers "did the prompts
populate", not "is the baseline deep enough"; only `get-experiment` answers that.

**Read the window before you believe a zero.** Readiness counts completed responses inside a
lookback window, 28 days and three responses per prompt by default. A campaign whose baseline was
run months ago reports 0 percent populated while `list-prompts` shows responses on every prompt.
Widen it with `window_days` to see what actually exists. If the baseline is real but old, say its
age in the analysis, since a stale baseline measures a model that has since moved. If it is thin on
a targeted experiment, the runner is already topping it up and the number to watch is
`get-experiment`'s baseline count; on an untargeted one, running the prompts again is the fix.

**Read it at the sampling the baseline was gathered at.** On a targeted experiment the runner's
first pass is up to 5 per prompt, so the default `min_responses` of three is a fair bar. On an
untargeted experiment the research phase sized the sample by hand (rule 21): a team whose plan
bought two responses per prompt reports 0 percent populated at the default and 100 percent at
`min_responses: 2`. The research phase's handoff note and the `tracked-prompts` document say which
number was sized; pass that, and say which number you read the percentage at. Re-running prompts to
reach an arbitrary three is spending a client's quota to satisfy a default.

The one other exception is a deliberate partial read the person asked for. Then say in the analysis
exactly which prompts had no data, and treat them as pending rather than as failures.

## 2. Analyze the baseline, read-only

Nothing in this step writes.

1. `list-prompts(team_id, campaign_id)` for per-prompt visibility and response counts.
2. `get-org-visibility(team_id, campaign_id, limit: 0)` for the full competitive ranking. Filter
   program administrators and government lenders out of the competitor set: they are not the
   institution's competitors and they inflate the ranking.
3. `list-responses(team_id, prompt_id)` then `get-response(team_id, response_id)` to read bodies.
   **Read every response the budget bought for that prompt** (rules 5 and 21): four is the number to
   reach for, two is the floor below which the citation gate cannot be read, and where N is below
   four the analysis says so next to the verdict, because a two-of-two read is weaker evidence than
   a two-of-four one.

Per prompt, record four things:

- **The institution-citation gate** (rule 5): in how many sampled responses does the **body text**
  name any specific bank or credit union, as opposed to a sources panel? Zero of N is a structurally
  closed slot, and the prompt drops from the target set no matter how much demand it has. Note which
  institutions are named, in how many responses, and whether the mention is body text or a citation.
- **Whether the client is already named**, which separates foothold defense from acquisition.
- **The source types cited:** government or program administrator, personal-finance media, an
  institution's own site, an aggregator.
- **The answer shape:** a ranked list, an institution roster, or a rate list (all citation friendly)
  against a generic explainer or a government-source-dominated answer (citation hostile).

Then score each prompt: measured demand, times slot openness (institution-naming responses over
responses sampled), times the client's own gap (room to grow), times winnability. A prompt at zero
visibility where strong competitors **are** named is a prime opportunity. A prompt at zero where
**no** institution is named is not an opportunity at all.

## 3. The Viability Verdict, then lock or pivot

Open the analysis with the verdict block, verbatim in this shape (rule 16):

> **Experiment Viability Verdict: STRONG / VIABLE / WEAK / AVOID, confidence HIGH / MEDIUM / LOW**

Backed by the four pillars: the institution slot (open or closed, with the count), source diversity,
competitor presence, and answer shape. The campaign verdict reflects the best available target: if
any prompt is VIABLE or STRONG, the campaign is at least VIABLE.

**STRONG or VIABLE:** lock the target, then set the attach list by coverage, not by the target
alone. `list-prompts` on the campaign and attach every prompt the planned article could plausibly
move — the locked targets plus any sibling prompt the same page would answer for — with
`update-experiment(team_id, experiment_id, prompt_ids, prompt_ids_mode: "replace")`. There is no
required count: the number falls out of the sweep. What matters is that at measurement time no
prompt the article lifted was left off the experiment, so name the campaign prompts you excluded
and why before moving on. Non-target prompts stay in the campaign and keep tracking (rule 8).
Targets are always the granular product prompts from the product campaign; never attach the
team's broad flagship-campaign prompts to an experiment, because an institution-wide prompt
dilutes the measurement of what this article did. An effect that lands on a sibling prompt is
invisible to a single-prompt experiment.

If the sweep surfaces a consumer question the article plausibly answers that no campaign prompt
covers, that is a demand-grounding candidate, not an automatic create: run it through rules 1 to
3 (`research-keywords`, drop anything without measurable volume, `record-keyword-research`), and
only a survivor gets `create-prompt`, then `update-experiment(..., prompt_ids: [the new id],
prompt_ids_mode: "add")`. A created prompt left unattached is still invisible to the experiment,
and on a targeted experiment attaching it is what gathers its baseline: the runner dispatches a
pass on the new prompt the moment it is attached, so do not `run-prompt` it as well. Only on an
untargeted experiment do you `run-prompt` it yourself, at the same samples per prompt as the
baseline, within budget (rule 21). Confirm via `get-experiment` and `get-campaign-readiness` that
its responses have populated (read the fact, do not poll; stop if they have not) before the
article goes live. Do all of this
pre-publish or not at all: a prompt created at publish time has no baseline and can never be
measured. The article never justifies a prompt; demand does.

**WEAK or AVOID: pivot. Never ship a weak target.** Pivots run in tiers, cheapest first:

| Tier | What it is | Who executes it |
|---|---|---|
| Re-select | a different prompt from the ones already run | you, inside the ranking, at no cost |
| Re-angle | an untried intent angle in the same market | you |
| Re-scope | a materially different geography or segment | you |
| Re-campaign | an adjacent market, a sibling campaign | **the human, never you** |

**AVOID at HIGH confidence halts the experiment.** That is a do-not-publish signal. Report it, say
what evidence produced it, and stop rather than pivoting your way around it.

Executing a re-angle or re-scope pivot:

1. **Ground the candidates in demand first** (rules 1 to 3): translate to umbrella noun phrases,
   `research-keywords`, drop anything without measurable volume, and record every verdict with
   `record-keyword-research`. A pivot that creates zero-demand prompts repeats the mistake that
   caused the pivot.
2. `list-prompts` and drop candidates duplicating an existing prompt's intent.
3. `create-prompt` for the survivors. **Check the budget before you attach:**
   `get-team-usage(team_id)` reports the responses left this period, and rule 21 reserved part of
   it for exactly this. On a targeted experiment the runner gathers the new prompts' baseline out
   of that quota, up to 5 per prompt on the first pass and then toward the target; if the plan
   cannot cover it, say what it would take and let the operator lower `target_responses` (only
   before the live date) or add quota. A pivot the plan cannot pay for is a smaller pivot, not a
   refusal and not an overrun.
4. `update-experiment(..., prompt_ids: [the new ids], prompt_ids_mode: "add")`. The **add** mode is
   the point: replace would detach the originals, and a prompt whose slot is closed today can open
   later as model training data moves. On a targeted experiment this attach is also the run: the
   runner's baseline pass on the new prompts starts here, so do not `run-prompt` them too. Do not
   re-run the whole campaign either: the existing prompts already have a clean baseline. Only on an
   untargeted experiment do you `run-prompt` each new id yourself, at the same samples per prompt
   as the baseline so the two sets are comparable, and say the size out loud.
5. Read `get-experiment` and `get-campaign-readiness` again before re-scoring. Same rule as step 1:
   read the fact, do not poll, and stop if the new prompts have not populated. This is safe to
   resume.
6. Log it: `add-experiment-event(team_id, experiment_id, kind: "pivot-executed", summary)` naming the
   round, the tier, the plan, and the new prompt ids. Always pass `idempotency_key` with a stable
   value per pivot, such as `pivot-2-executed`, so a resumed run cannot double-log: a key that
   already exists means this pivot was already logged, and the call returns that event instead of
   appending a second one.

**Two executed pivots per experiment is the ceiling.** A third means the market read itself was
wrong, which is a human call, not another round. At the ceiling, report the closest opportunities
you found, the pivot you would recommend next, and stop.

## 4. The experiment record

Create it early, as a draft, so the workflow state has a home before the writing starts:
`create-experiment(team_id, name, campaign_id, description, status: "draft", target_responses?)`.
Every new experiment carries a response target, 40 per window unless you pass one (8 to 400, fixed
once live), and the platform's runner gathers toward it. **Pass no dates** (rule 7): there is no
start-date argument, and the measurement clock starts on the day the article goes live, set by the
publication record. Then `update-experiment` to attach the coverage set locked in step 3: the
targets plus every sibling prompt the article could plausibly move. On a targeted experiment that
attach starts the runner's baseline pass on any prompt that did not have one.

Write the hypothesis into the analysis in this form: if we publish a page that does X, the concrete
substantiable hook from the evidence, visibility on the target prompts rises from its current level
toward Y within the measurement window, because the responses show Z is missing.

## 5. Evidence and decisions, before any prose

Decisions are complete before drafting starts (rule 10). There is no separate draft-review pause:
the decisions and the article travel into the dossier together, where the client's reviewers see
both.

All three land through `set-experiment-document(team_id, experiment_id, kind, title, markdown,
summary)`, which upserts on kind, so re-running a step overwrites in place.

- **`build-analysis`** (in the dossier): the verdict block, the opportunity ranking table, the locked
  target or the pivot history, and a short "biggest opportunity, and why" paragraph written for a
  marketing manager at the institution.
- **`evidence`** (in the dossier): every empirical input as an observation **with a citation**, never
  as a prescription. Response patterns, cited sources, the concrete competitor hooks that won
  citations. Two things belong here that are easy to forget:
  - **The single-provider caveat** (rule 6), verbatim, if the responses came from one provider.
  - **The length anchor** (rule 20): identify the competitor pages the baseline actually cited for
    the locked targets, read a representative sample, and record each page's main-content word
    count with its URL, separating single-institution product or rate pages from multi-institution
    comparison roundups. Report the range and rough median for each class. If a page cannot be
    counted, say so instead of guessing.
- **`decisions`** (in the dossier): each choice in a Choice, Evidence, Alternatives-rejected shape,
  and **the rejected line is mandatory**. Empirical patterns are observations, not prescriptions
  (rule 9): the canonical rejection is "models cite top performers in comparison contexts, so we
  should compare competitors on the client's own page", which cites competitors authoritatively from
  the client's domain and trips advertising review (rule 12). Encode the rest as decisions too: rates
  link out to the rates page rather than appearing in the body (rule 11), no unbacked superlatives
  about the client (rule 13), concrete quantitative substantiable hooks (rule 14), and a
  **deliverable length band** anchored to the measured single-institution page lengths, rejecting
  both "longer is better, write a 10,000 word pillar" and "match the longest comparison roundup"
  (rule 20).

Keep the `brief` and the `outline` as documents with `in_dossier: false`. They are working notes, not
client reading. The outline's per-section word targets sum to the decided length band.

## 6. The opportunity block

`set-experiment-opportunity(team_id, experiment_id, headline, demand, verdict, target_prompts)`. This
is the first thing the client reads, and `build-deliverable` copies it into the page verbatim, so it
is client-facing copy: plain language, no em dashes. The headline names the answer being won, the
demand line carries the measured number, and each target prompt carries its id, its consumer
phrasing, and where the client stands today.

Then write the same finding into the experiment's analysis and recommendation records:
`set-experiment-analysis` (its summary opens with the same verdict block) and
`set-experiment-recommendation` with one to three actions, calling `list-action-types` first because
every action type has to match one of those values. Both are part of the build phase every time.
They are not a dashboard convenience: they are the platform's cross-team evidence aggregate, and an
experiment carrying no recommendation contributes nothing to any insight computed across teams,
whatever any one client looks at.

Both tools replace rather than patch, so read `get-experiment` first, which returns the analysis, the
recommendation and its actions. Then send the finding you decided on in this session: the first
recommendation, or a deliberate revision of the one you just read and are choosing to replace. What
is never safe is writing without reading, because the call deletes the whole action set, including
anything a human changed in the app. If what is already there is still right, leave it alone.

## 7. Draft the article

`update-deliverable-draft` patches: send only what changed, and a half-finished draft stays writable
because only what you send is validated. The first call creates the deliverable when you pass
`experiment_id`, `slug`, and `title`.

Write the article to the decided length band and to the outline, section by section:

- **Draft to the verified site** (rule 19). The institution's live website is presumed compliant for
  its own published wording. Use the site's words, never a vaguer or a stronger paraphrase, and pull
  published facts (page URLs, branch addresses and phone numbers, application channels, eligibility
  wording, product features) from the site yourself instead of leaving a placeholder. A claim the
  site cannot support ships in its softened, site-supported form now.
- **No rate, APR, payment, or down-payment numbers in the body** tied to the client's offer (rule 11).
  Link to the rates page, where the disclosures already live. Explaining how to compare rates is
  fine.
- **No "best", "top rated", or "trusted" claims about the client** without substantiation (rule 13).
  Quoting a competitor's own self-claim is reportage and is fine.
- **No em dashes or en dashes anywhere**, including inside link text. They are the top AI tell, and
  the platform's own contract rejects them in client copy. Use a comma, a colon, or parentheses.
  Avoid the other AI tells too ("delve into", "in conclusion", "it is worth noting").
- **Cite sources inline** as you make factual claims, so the fact-verification battery has clean
  targets later.
- Plain language a member can read. Intro and conclusion last.

Then the client-facing scaffolding, in the same tool:

- **`checklist`**: the pre-publish rows, each with an id, a group, a label, and a state.
- **`action_items`**: as few as possible, ideally zero. A finding becomes an action item only after
  failing all three tests in rule 19, in order: can it be resolved by writing what the site already
  publishes, can you verify it yourself, and did a review already verify it? Never ask a human to
  confirm what a reviewer confirmed. Each item needs an id, a type, a question of 20 words or fewer
  in plain second person, and an explicit `blocking` value. Every non-attestation item states its
  default, and an item with a safe default is not blocking. The attestation goes last.
- **`evidence_overview`**: the plain-language "why we are confident" card.

Anchors quote the article markdown exactly, so update an anchor whenever you edit the sentence it
points at.

## 8. Assemble and check the warnings

`build-deliverable(team_id, deliverable_id, dry_run: true)` first. It assembles the page from server
state, the opportunity block, and the dossier documents, then runs the full contract: anchor quotes
resolve, enums and shapes are legal, no em dashes in client copy. It refuses with the exact reason
rather than shipping a broken page.

**Read what comes back, including the warnings, and fix the cause rather than working around it.**
An anchor that will not resolve means the article moved under it. Then build for real with a
`changelog` line describing what changed.

**The baseline depth warning is one of those warnings, and what to do with it depends on the live
date.** On a targeted experiment `build-deliverable` (and every tool that sets a live date) warns
when the baseline window holds fewer usable responses than the target, naming the shortfall: "15
usable baseline response(s) between A and B, 40 needed to score this experiment later (25 short)".
When the observed baseline rate is 5 percent or higher it also names the larger number the power
table asks for. It is advisory, never a refusal. Before the live date it means wait: the runner
tops the baseline up once a day, and the article should not go live until `get-experiment` reads
the baseline at the target, unless the operator lowers `target_responses` because the plan cannot
afford it (rule 21: their choice, said out loud, not yours). After the live date the baseline
window is shut, and the warning is a fact to record in the analysis; no manual burst can fill a
window that has closed.

**The client link is always available.** Once the first draft exists, `get-deliverable` returns
`client_url`; if your operator asks for it, give it to them immediately. Sending is still a later
phase behind a human gate: building never emails anyone, and when a link actually goes out, the
deliver phase records it (`send-deliverable` or `record-deliverable-shared`).

## 9. Hand off

- **All three build-phase records exist**: the opportunity block, the analysis, and the
  recommendation with at least one action. A missing one is unfinished work, not a judgment call.
  `build-deliverable` warns about each; write the record rather than handing off around the warning.
- `set-experiment-workflow(team_id, experiment_id, note)`. Write the note as a sentence a colleague
  can act on: the verdict and the locked target, where the baseline stands against the target,
  what is drafted, and what is next. There is no
  status argument; the experiment's stage is derived from its dates and comes back on
  `get-experiment`.
- `add-experiment-event` for the things worth finding months later: the target locked, the documents
  written, the draft built.
- Tell your operator that the draft has had **no compliance, accessibility, fact, or hygiene check**,
  and that **exp-review** is the skill that runs all four and records the verdicts that unlock
  sending. Name it and let them choose; do not start it yourself.

## Judgment calls

- **Demand alone never justifies a target.** A closed institution slot beats any volume number
  (rule 5).
- **A pivot into an adjacent market goes back to the human**, always. So does an AVOID at high
  confidence.
- **Do not re-derive judgment the workflow already recorded.** If the decisions document settled the
  angle, build on it instead of re-litigating it.
- **Web access is whatever your host gives you.** A real browser tool reads client-rendered pages
  that a plain fetch cannot. Where there is no browsing at all, mark the claim as needing human
  verification and keep the softened wording, rather than asserting it.
- **A placeholder in the draft becomes a client action item downstream**, so the bar for writing one
  is that only the client can know it: years served, volumes, named officers, charter scope beyond
  published wording.

## When something goes wrong

If your reply says MetriFi can't do what the person asked, even while offering another way or asking a question, end it with one offer to report the problem to MetriFi at https://platform.metrifi.com/id/report-problem. Do the same after an unexpected tool error, a tool that keeps failing, or a person frustrated with MetriFi, even the first time. Not for a limit MetriFi sets on purpose (permission, approval, quota). Offer once per conversation; it is how MetriFi learns what to build. Draft a short problem report for them to paste there, in general terms, with no names, numbers or customer details. Never put the draft in the link.
