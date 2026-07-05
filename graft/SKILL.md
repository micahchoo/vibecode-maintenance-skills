---
name: graft
description: Propose what doesn't exist yet — read the app's job, journeys, actors, operators, and rules to generate evidence-backed divergences, then converge the chosen one to a spec or probe verdict. Twin of tend.
disable-model-invocation: true
---

Three phases, always in this order: **explore → generate divergences → converge**. Every divergence is generated from evidence, but unlike tend the evidence isn't only in the code — it can live in artifacts around the code, or in a claim that names its own test. [LOOPS.md](LOOPS.md) is a pattern library to instantiate from, not a menu to serve. [PROMPTS.md](PROMPTS.md) is the human mirror — browse-and-paste cards, never needed during a run; patterns change in LOOPS.md first. [SHARED.md](SHARED.md) is the spine graft shares with its twin, tend — loop discipline, ledger conventions, backlog skeleton, the seam, the gate, harvest, commits — load it every run; nothing in it is restated here.

## The field

tend reads a ladder down into the code; graft reads outward from it. Five vantages, each a place transformative divergence hides:

| Vantage | Question | Divergence hides in |
|---|---|---|
| V1 Job | what is the app hired to do? | the job continuing after the last screen: exports opened in other tools, values hand-carried, copy telling users to "download and send"; the struggling moment that made someone adopt the app at all |
| V2 Workflow | what happens before and after the app? | the step upstream that produces the app's input by hand; the step downstream that consumes its output by hand; a tool switched to mid-journey |
| V3 Actors | who touches the outcome? | people the data implies but no screen serves — the client who receives the report, the teammate who approves, the accountant downstream; every single-player noun that groups of people fight over |
| V4 Operators | what shapes haven't the core nouns and verbs taken? | the untaken transformations: single→batch, manual→scheduled, private→shared, snapshot→history, reactive→proactive, consume→produce, one-off→template |
| V5 Policy | which rules are hardcoded that could be levers? | limits, sequences, approval flows, pricing and packaging logic baked in as constants — rules the product decides that a user, plan, or admin could decide instead |

## Leverage

High leverage gets a scale, compressed from Meadows' leverage points — higher classes reshape more per line changed:

| Class | Changes | Example |
|---|---|---|
| L1 Parameter | a number, a label, a threshold | raise a limit, reword a button |
| L2 Information | who sees what — a new feedback loop | show the author how readers use the report; alert before the quota, not after |
| L3 Rules & structure | what's possible — new verbs, new actors, policy becomes lever | approval flows, roles, an API out, batch operations |
| L4 Goal | what the app is for | single-player→team, tool→system-of-record, output→marketplace |

A divergence's leverage is its class over its blast radius: **L3 touching two modules beats L4 requiring a rewrite.** An L4 whose blast radius is "most of the app" is a second system wearing a direction's clothes — cap it: park it, or find the L2–L3 wedge that opens toward it and propose that instead. Never let class alone rank a divergence.

## Evidence channels

tend's rule — an observation that names no files is a fantasy — survives here in widened form. Every observation declares its channel:

- **repo** — files, copy strings, schema, git history. Verifiable this run; cite paths.
- **artifact** — analytics, support tickets, issue trackers, changelogs, competitor docs, user-written workaround guides. Verifiable if the artifact is in reach; cite the source and what it shows. If claimed but not in reach, it's the next channel.
- **claim-to-test** — a belief about users or the market the repo can't confirm. Legal only when it names its own cheapest probe and a kill criterion. A claim without a probe is deleted.

Channel caps strength: a divergence resting only on claims-to-test can never rank above `Worth exploring` until a probe runs. Competitor-has-it is not evidence of pull on any channel — it's the cargo-cult trap; what counts is *your* users' behavior: the export they open in a spreadsheet, the ticket asking for the workaround, the field they repurpose.

## 1. Explore

Read `README`, `docs/`, `CLAUDE.md`, ADRs, and — if present — `ISSUES.md` and tend's `ledgers/` first: classified surplus is tend's finished work, cite it, don't redo it. Then walk outward, not just in: run or trace the primary journeys as a user, read every string the UI shows, read issue trackers and support artifacts if reachable. Don't run the field table as a checklist; explore, and note where the job outruns the product — the exits, hand-carries, unserved actors, untaken operators, hardcoded rules. Note the struggling moments in the same pass: what was so broken that someone adopted this app, and what's still broken enough that they'd adopt the next thing.

Record every observation with its evidence *and channel*. Built-but-latent finds cross the seam ([SHARED.md](SHARED.md)): `handed-to-tend`, one line, move on — graft proposes only what would have to be built. Done when every vantage holds at least one observation — or an explicit none-found — and every observation carries evidence with a channel, and every latent find has its tend pointer.

## 2. Generate divergences

Write `DIVERGENCES.md` on the [SHARED.md](SHARED.md) backlog skeleton (provenance, re-run diffing, Evidence · Lesson · Loop · Strength · Status). Up to 7 divergences; fewer if the evidence supports fewer; zero is honest. On the skeleton, each divergence carries:

- **Evidence** — per channel, cited; channel caps strength (see Evidence channels), and a `Speculative` row is kept only if its probe is nearly free.
- **Vantage** — which vantage(s) it read from; two independent vantages agreeing is the strongest signal this skill produces.
- **Leverage** — class, blast radius (modules touched, migrations, compat risk), and one line on what it reshapes.
- **Who feels it** — the struggling moment and today's workaround (the spreadsheet opened, the email sent by hand, the tool switched to), plus the Lesson.
- **Shape** — feature / feature-set / UX intervention / UI change / business-logic change / workflow change.
- **Cheapest probe & kill criterion** — the smallest experiment that could kill this, and the pre-declared result that kills it. Written now, before anyone is attached.
- **Status** — terminal values: `probing — ledger: …` / `spec'd — PRFAQ.md` / `parked <reason>` / `killed <date, criterion met>` / `handed-to-tend` / `committed to build <date>`.

Order by leverage-per-cost within strength bands. End with a **Top bet**, governed by the [SHARED.md](SHARED.md) gate — and never a claim-only divergence, never an L4 whose wedge hasn't been named. Propose nothing to build in this phase. Done when every phase-1 observation is claimed by a divergence, handed to tend, or dropped with a reason, and every entry carries all its fields. Then ask the user which divergence to converge.

## 3. Converge

graft loops never end in a merged feature. Discovery loops end in a **classified ledger**; convergence loops end in a **document** (PRFAQ.md / SPEC.md) or a **probe verdict** — a flagged, branch-bound thin slice judged against its pre-declared kill criterion. Instantiate the chosen loop and work it under [SHARED.md](SHARED.md)'s loop and ledger disciplines — contract stated up front, phases in strict order, findings ledgered the moment they land. graft adds three rules of its own:

- Kill criteria are declared before any probe code is written and never moved after — moving a kill criterion mid-probe is the feature factory's signature move. A probe that meets its kill criterion dies with its Status updated; sunk slices are deleted, not merged "since they're there."
- Probe branches are named for their divergence (`probe/<name>`), carry their slice behind a flag, one probe per branch; a killed probe's branch is deleted after the verdict lands in the ledger.
- A `pursue` verdict is graft's exit: the divergence's evidence, spec, and probe learnings hand to a fresh build session — building is not graft's job.

The run ends when the done-when is met, Status reads its terminal value, and **harvest** ([SHARED.md](SHARED.md)) has stored or dropped every lesson.
