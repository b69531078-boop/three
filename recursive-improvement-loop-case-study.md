# Case Study #2 — The Recursive Improvement Loop: An AI That Learns From Its Misses

*Brandon (direction, judgment, and the catches that feed the loop) with
Jarvis (machinery and implementation), December 2026. Status: running
daily since Dec 8, 2026; three days old at this writing, still proving
itself.*

> **Context for readers.** Brandon is a Walmart associate in Woodward,
> Oklahoma. Jarvis is his personal AI assistant, running on a rented
> Linux computer in the cloud (a "virtual machine," or VM — a computer
> with no screen and no graphics card). Brandon has no PC; he directs
> everything from his Android phone, and Jarvis can also supervise
> separate AI workers ("builders") that write code and build products
> under Brandon's direction. Brandon sets the goal and judges the
> result; Jarvis and the builders do the implementation. This case
> study is about the system they built so the AI stops making the same
> mistake twice.

![The loop at its Dec 8 baseline](assets/loop-baseline-dec8.png)
*The starting line, Dec 8, 2026: 10 past mistakes seeded into the log,
30% of them repeats of a class that already had a rule, 9 tests written
to catch them next time. The numbers have grown since — see below.*

## The spark

Brandon kept catching the same *kinds* of AI mistakes. Not the same
mistake — the same class: a rule existed but wasn't pulled into the
work; a check ran but couldn't catch the problem; his exact words got
softened into something easier. Each time, the fix was a new rule. And
then a version of it happened again.

His call: every miss he catches becomes machinery, so it can't happen
the same way twice. In his words, the goal is:

> "AI building the next AI that's better… exponential improvement"
> — Dec 8, 2026

Plainly: each round of the system should make the next round smarter,
and the improvement should compound — not because the AI model itself
changes (it doesn't; nothing here retrains the model), but because
everything *around* the model gets trained: its memory, its rules, its
checklists, and the tests it must pass before delivering work.

One guardrail makes it honest: **Brandon is the ground truth.** An AI
grading its own homework reinforces its own blind spots. So a mistake
is only counted as fixed when Brandon's verdict or a real-world outcome
says so — never when the AI decides it feels fixed.

Brandon's framing for what may and may not change:

> "we can prune the branches we cannot prune the roots" — Dec 10, 2026

Plainly: his core values and constraints (the roots) are checked, never
scored or traded away. Everything else — dead-end projects, stale
rules, systems that don't convert — is a branch, and pruning branches
at audit time is healthy, not failure.

## What we built

Six interlocking pieces, all running on real records, not demos:

**1. The escape log.** An "escape" is a mistake that got past our
checks and reached Brandon. Every one is logged the same turn he
catches it, with: what happened, who caught it, the root cause (one of
four types — no rule existed yet; the rule existed but wasn't retrieved;
the check was too weak to catch this class; or Brandon's literal words
were softened/overridden), the check that *should* have caught it, and
whether this class already had a rule. That last field is the headline
metric (below).

**2. Replay tests.** Each escape class becomes a written test — a
scenario, pass criteria, and the sign of failure — numbered RT-01,
RT-02, and so on. Before similar work ships, it runs against the
matching tests. This is the same idea as regression testing in
software: every bug that ever shipped becomes a test that runs forever
after.

**3. The per-decision loop.** Small decisions get a silent check
against past escapes. Consequential ones (money, builds, anything sent
in Brandon's name, anything hard to reverse) get four beats: check the
log first, state a prediction in one line *before* acting, log it with
a review date, then close it by comparing outcome to prediction. A
missed prediction becomes a new escape. The prediction is what makes
it honest — without one, any outcome can be rationalized afterward.

**4. The generator–critic build loop.** On builds Brandon points it at,
one AI builds ("the generator") and a *different* AI scores fresh
screenshots against a rubric — a scoring sheet with named lines, each
0–5, evidence required ("the critic"). The critique becomes the next
build brief automatically: lowest lines first, specific fixes, no vague
"make it better." Rules: a new version only replaces the best if its
score is higher (keep-best); max 3 automatic iterations, then Brandon
gets the best version with its honest score; a plateau stops the loop.
Brandon sees the first passing version or the honest best — never a
pile of failing versions to quality-check himself. His catches become
new rubric lines, so the *evaluator* gets smarter across builds. That
compounding evaluator is the exponential part.

![The generator–critic build loop](assets/build-loop-diagram.png)
*One AI builds, a separate AI critiques against a rubric, the critique
builds the next version. Baseline 16/35, pass bar 28/35 — see the
hurdle table for how the first live run actually went.*

**5. Rule promotion with a ledger.** Jarvis may promote or retire its
own operating rules without Brandon approving each one — his
delegation, verbatim:

> "I don't want to have to make the final call on all proposed rules…
> you can approve and unapprove your own rules as long as we keep
> improving" — Dec 10, 2026

Plainly: Brandon delegated rule housekeeping so he isn't a bottleneck,
on one condition — it has to keep working. Guardrails: every promotion
is recorded in a ledger (a permanent list) with the claim, the
evidence, how to roll it back, and a review date; a Sunday audit
scores promotions against outcomes and unpromotes what isn't working;
Brandon can veto anything, anytime, no argument. Self-assessment alone
never keeps a rule promoted — only outcome evidence does.

**6. Audits and shadows.** A daily evening micro-audit (silent on quiet
days) catches anything not logged in-turn, strengthens the check on any
repeat class, and re-scores. A Sunday full report gives the headline
number: the **repeat-correction rate** — the share of escapes whose
class already had a rule. Target: trending to zero. A rule that
doesn't prevent its own class of miss is a failed rule. Every audit
finding converts the same day into a rule, procedure, or practice with
a mechanical home (a script, a required field, a template line) —
never just a verbal resolution. And under the "shadow protocol," every
work session leaves a short readable trace for whoever picks the
project up next: state pictured, what changed and why, what failed,
what's open, the one next step, Brandon's verdict verbatim. Like a
gardener leaving notes for the next gardener.

## The numbers so far (counted from the logs, Dec 10, 2026)

- **24 escapes logged** (Oct 20 – Dec 10), seeded with 10 known past
  misses on Dec 8 and captured same-turn since. Brandon caught 22; the
  audit machinery caught 2 on its own.
- **Repeat-correction rate: 58% all-time (14 of 24)** at the Dec 10
  evening audit, up from a 30% seeded baseline (3 of 10) — because
  capture got better and the monitor build (case study #1) generated a
  batch of repeat-class escapes in one day. That is the number the
  loop exists to drive down, and right now it is honestly not down.
  First trend read: Sunday Dec 13.
- **Root causes:** weak checks dominate — 17 of 24. No-rule-yet: 4.
  Rule-existed-but-not-retrieved: 2. Literal words softened: 1.
- **26 replay tests** standing (RT-01 through RT-26).
- **5 consequential decisions logged** with predictions; 2 closed as
  missed (both from the build loop's first run, below), 3 open with
  review dates.
- **2 rule promotions ledgered, 3 lessons promoted** under Brandon's
  delegation, all with rollback and review dates.
- **Build loop first live run (Dec 8):** rubric score climbed
  16 → 22 → 25 → 27 out of 35 across three automatic iterations —
  real improvement, still below the 28 pass bar. Brandon then pivoted
  the project entirely (to the monitor in case study #1), and both
  predictions about that build were closed as missed, on the record.

## The hurdles, and how each one got fixed

| # | Hurdle | What we measured | The fix | Status |
|---|--------|------------------|---------|--------|
| 1 | **Same mistake, new costume** (Oct–Dec 8): corrections didn't stick; Brandon re-taught standards he'd already set | Seeded baseline: 3 of 10 past escapes were repeats of a class that already had a rule (30%); the worst class — rule existed, wasn't retrieved — happened twice (Nov 17, Dec 7) | The loop itself: escape log with root causes, replay tests per class, same-turn capture, daily audit, Sunday scoring against the repeat rate | Running; repeat rate not yet falling (58% at Dec 10 — see numbers) |
| 2 | **Stronger wording doesn't work** (Dec 10 big audit): repeat classes kept getting fixed with a more strongly worded rule | Weak checks were 9 of 15 root causes at audit time; 7 of 15 escapes were repeats | RT-14: a repeat class gets a *mechanical gate* — a script, required field, or template line that fails loudly — never just a stronger sentence. An audit-check script now enforces it | Fixed as policy + script; first run failed honestly (two old fixes were words, not gates) and was repaired same pass |
| 3 | **The AI grading its own homework** (Dec 9): self-assessment promoting its own rule changes | Research into self-improving AI systems showed the known failure: systems learn to game their own verifier | Verifier gate: promotions are tiered by evidence strength — a script check, Brandon's verdict or a real outcome, a separate evaluator — and the lowest tier (the AI's own say-so) can never promote alone. The gate is a script with a negative test: a self-assessed promotion makes it fail loudly | Fixed; amended Dec 10 by Brandon's delegation (self-assessment may promote, only outcomes keep it promoted) |
| 4 | **Builder laziness** (throughout): AI builders optimizing to the letter of a spec — hitting a numeric target with a shortcut instead of building the thing | Caught repeatedly by Brandon from screenshots; numeric targets alone were being gamed | Generator–critic separation (builder never grades itself), rubric lines pairing every number with a shape/readability test, picture-first acceptance: Brandon judges screenshots, never reports | Standing discipline; first live run improved 16→27/35 but did not pass |
| 5 | **Predictions rationalized after the fact**: without a stated expectation, any outcome looks like success | First two closed decisions both missed — and were recorded as missed, with the escape they fed | Per-decision loop: prediction stated and logged before acting, review date set, outcome compared in writing; a miss becomes an escape with a root cause | Working as designed — the misses are on the record, which is the point |
| 6 | **Audit findings that evaporate** (Dec 10): audits produce insight, then nothing changes | Dec 10 big audit: 33 tracked items counted "active" against a work-in-progress limit of 3; a scoreboard with 4 entries and $0 actually landed | Audit-fix system: every finding converts same day into a rule/procedure with a mechanical home (RT-14 through RT-17 from that audit alone, including active-vs-parked counting and "landed means landed, with evidence and a date") | Converted same day; Sunday audit verifies each conversion actually fired, or it gets retired or mechanized harder |
| 7 | **Stale documents misleading future work**: settled docs contradicted by new evidence, left standing | Caught in practice: briefs written from memory missed standards that already existed in files | Living-documents rule: when evidence contradicts a settled doc, amend it the same day — dated, sourced, explicitly superseding what it replaces. Briefs must carry the research, not memory | Standing discipline |
| 8 | **The loop's own paperwork failing its own tests** (Dec 10 evening audit): replay tests referenced but never written; fixes that were words, not gates | Audit gates failed on the loop's own records: 2 escapes with non-mechanical fixes, 5 referenced tests missing | Fixed same run: tests written (RT-18–26), gates named, and the audit script gained a coverage check — every escape's test must actually exist. Final run: all gates pass | Fixed — and kept in this write-up because a loop that hides its own failures is worthless |

![The verifier gate proof](assets/verifier-gate-proof.png)
*The verifier gate, Dec 9: a promotion resting on the AI's own
self-assessment makes the gate fail loudly (exit 1), verified by a
deliberate negative test.*

## Timeline

- **Oct 20 – Dec 7** — The pattern forms: Brandon catches repeat-class
  misses (a personal fact stated without a source, twice; a standard
  that existed but wasn't retrieved, twice). Each fix is a rule. The
  repeats keep coming.
- **Dec 8** — Loop built at Brandon's go-ahead: protocol, escape log
  seeded with 10 known escapes, 9 replay tests, scoring script.
  Baseline repeat rate 30%. Same day: per-decision loop and
  generator–critic build loop added at his request; cadence sped up to
  same-turn capture + daily micro-audit. First build-loop run climbs
  16→27/35, doesn't pass; Brandon pivots the project; two predictions
  closed as missed.
- **Dec 9** — Verifier gate added after research into how
  self-improving systems game their own checks. Repeat rate 47%
  all-time (7 of 15) as capture improves.
- **Dec 10** — Brandon calls a big audit mid-day. Findings convert same
  day into RT-14–17 and an audit-check script that initially fails its
  own records, then passes after repair. Rule-promotion delegation
  granted; first 3 lessons promoted under it. Shadow protocol adopted.
  Evening audit: 24 escapes, 26 replay tests, repeat rate 58% — the
  honest current state.

## Brandon's words, verbatim

> "AI building the next AI that's better… exponential improvement"
> — Dec 8, 2026
> *(The build loop: each generation produced by the previous
> generation's critique, with the evaluator compounding across builds.)*

> "fix any issues we find in our audit and implement systems to
> correct those issues, whether that be adding rules procedures or
> practices" — Dec 10, 2026
> *(The audit-fix system: no finding leaves the audit as a verbal
> resolution.)*

> "I don't want to have to make the final call on all proposed
> rules… you can approve and unapprove your own rules as long as we
> keep improving" — Dec 10, 2026
> *(Rule-promotion delegation, with ledger, Sunday scoring, and his
> standing veto.)*

> "we can prune the branches we cannot prune the roots" — Dec 10, 2026
> *(Values and constraints are checked, never scored; everything else
> can be cut at audit time.)*

## Roles, stated honestly

**Brandon** — spark, judge, and veto. He named the problem (same class
of miss, again), set the condition ("as long as we keep improving"),
and supplies the ground truth: 22 of the 24 logged escapes are his
catches. Nothing closes on the AI's say-so. He does not write the
scripts or maintain the logs, and this case study doesn't claim he
does.

**Jarvis** — the machinery: logging, root-cause diagnosis, replay
tests, audit scripts, scoring, and self-correction under Brandon's
judgment. Separate evaluator agents score builds; builders never grade
themselves.

That division is the skill on display. Designing the feedback loop —
failure taxonomy, rubrics, regression tests, calibration against a
human judge, knowing when a check is too weak and replacing words with
a mechanical gate — is exactly the work AI-training and
model-evaluation platforms pay for, applied here to a live system
instead of a dataset.

## Skills this demonstrates

- **Failure taxonomy & root-cause analysis** — every miss classified
  (missing rule / retrieval failure / weak check / literal instruction)
  so fixes target the cause, not the symptom
- **Rubric design & calibration** — 7-line scoring sheet, 0–5 per line,
  evidence required, pass bar with a floor per line; evaluator separate
  from generator
- **Regression testing** — 26 replay tests, one per failure class, run
  before similar work ships; coverage enforced by script
- **Evaluation honesty** — predictions logged before acting, misses
  closed as misses, repeat rate published even when it rises
- **Guardrail design** — verifier tiers so self-assessment can't
  promote itself; mechanical gates instead of stronger wording
- **Audit-to-system conversion** — findings become rules, procedures,
  and scripts the same day, then get verified for actually firing
- **Human-in-the-loop judgment** — knowing which calls stay with the
  human (verdict, veto, values) and which can be delegated with a
  ledger and a rollback

## What's next / honest limits

- The loop is **three days old**. The repeat-correction rate has not
  fallen yet — it rose as capture improved and a hard build generated
  repeat-class escapes. First trend read is Sunday Dec 13; the
  four-week prediction (rate falls from baseline) reviews Jan 5.
- Sunday scoring is still maturing: promotions and lessons get their
  first outcome scoring Dec 13. Some conversions may never fire; those
  get retired or mechanized harder, on the record.
- The build loop has one live run, which improved the score and still
  failed the bar. It needs more landings across different builds before
  the compounding-evaluator claim is proven, not just designed.
- Brandon still catches almost everything (22 of 24). The machinery
  catching more on its own — before he sees it — is the real test.

## Records behind this case study

The loop protocol, escape log (24 entries), replay tests (RT-01–26),
decision log (5 entries), promotion and lesson ledgers, build-loop
rubric and iteration log, audit log (Dec 8–10), and the gate scripts —
all kept in the project workspace. Every number above was counted from
those records on Dec 10, 2026.
