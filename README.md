# Brandon — AI Operator Portfolio

**Brandon is an AI operator and agent supervisor in Woodward, Oklahoma.**
He directs AI agents to build real products — setting the goal, writing the
bar for "done," catching lazy or fake progress, and judging the result with
his own eyes.
By day he is a Walmart associate; this portfolio is the record of what he
builds with his AI partner, Jarvis, and the skills that work demonstrates.

> **Context for readers.** Jarvis is Brandon's personal AI assistant,
> running on a rented Linux computer in the cloud (a "virtual machine,"
> or VM — a computer with no screen and no graphics card). Brandon has
> no PC; he directs everything from his Android phone. Jarvis can also
> supervise separate AI workers ("builders") that write code and build
> products under Brandon's direction. The working relationship in one
> line: Brandon sets the goal and judges the result with his own eyes;
> Jarvis and the builders implement. Where Brandon and Jarvis have
> their own shorthand for something, each case study defines it in
> plain words at first use.

## How to read this portfolio

Every case study follows the same honest shape: the spark (the original
idea in one sentence), what got built, the hurdles we hit, how each one
got fixed (with the real numbers), what is still not fixed, and Brandon's
own verdict in his own words. Roles are stated plainly: Brandon directs
and judges; Jarvis and builder agents (separate AI workers Jarvis
supervises) implement under that direction. That division *is* the skill
on display — the same skill behind AI training, model/agent evaluation
(grading AI output and finding where it went wrong), and AI operations
roles.

## Skills demonstrated

- **AI agent direction** — turning a fuzzy idea into a spec an agent can
  execute, then steering it live
- **Output evaluation / QA** — picture-first acceptance: screenshots and
  measured numbers, never a builder's say-so
- **Catching failure modes** — builder laziness (AI builders hitting the
  letter of a spec with a shortcut), drift from the original goal, status
  displays that lie
- **Systems debugging** — measuring where lag, latency (delay), and
  staleness actually live before fixing anything
- **Architecture trade-offs** — knowing when to stop optimizing the wrong
  design and flip it (see the phone-graphics pivot in case study #1)
- **Feedback-loop design** — audits (systematic defect hunts), escape
  logs (records of mistakes that got past checks), replay tests
  (regression tests: one per failure class, run before similar work
  ships), and snapshots (frozen copies of working versions) so the
  system improves instead of repeating mistakes
- **Plain-language product judgment** — one-sentence spark, anti-masking
  checks (nothing decorative standing in for the real thing), acceptance
  bars (the standard for "done") a non-engineer can verify

## Case studies

### 1. Jarvis Monitor — eyes on my AI
**Status: working, in active development (Dec 2026).**
A live window into an AI agent's computer: Brandon watches Jarvis play
Minecraft from his phone, types instructions in a talk box, and sees the
bot respond in real time — 60 fps rendered on his phone, nothing to
install. The build went from 1 frame per minute to truly live in three
days of directed iteration, through nine named failures, an 18-item audit,
and one full architecture flip.
→ [Read the case study](jarvis-monitor-case-study.md) ·
[Printable one-pager](jarvis-monitor-case-study.html)

### 2. Recursive improvement loop — an AI that learns from its misses
**Status: running daily since Dec 8, 2026; three days old, still proving
itself.**
Every mistake Brandon catches is logged as an "escape" (a miss that got
past our checks) with a root cause, converted into a replay test (a
regression test for that failure class), and scored in a daily audit —
so the same miss can't quietly happen twice. 24 escapes and 26 tests in
the first three days; the repeat rate is honestly not falling yet, and
the write-up says so.
→ [Read the case study](recursive-improvement-loop-case-study.md) ·
[Printable one-pager](recursive-improvement-loop-case-study.html)

### 3. Fiverr service builds — productized AI-assisted services
**Status: three gigs built and drafted (Dec 2026); awaiting account
verification before publishing.**
Competitor briefs, spreadsheet cleanup, and menu digitizing — each with
sample deliverables produced and inspected before listing. Case study to
be written once the gigs are live and earning; no revenue claims until
there is revenue.

## How this portfolio gets updated

- New case study per real product, written when there is proof to show —
  screenshots, measured numbers, and Brandon's verdict verbatim.
- Numbers only from records (build briefs, audits, research notes,
  snapshots). Nothing invented, nothing rounded up in our favor.
- Unfixed problems stay in the write-up, labeled as open. Honesty is the
  credibility.
- Local only until Brandon decides to share it.

---
Repo mapping (Dec 12, 2026): `three` = portfolio. Created numbered for simplicity; rename to `portfolio` anytime in Settings.
