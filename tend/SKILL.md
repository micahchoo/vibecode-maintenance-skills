---
name: tend
description: Keep what exists healthy — diagnose the codebase, generate evidence-backed issues and directions, then run whichever loop the user picks. Twin of graft.
disable-model-invocation: true
---

Three phases, always in this order: **explore → generate issues → run the loop**. Every issue is generated from evidence found in *this* codebase; [LOOPS.md](LOOPS.md) is a pattern library to instantiate from, not a menu to serve. [PROMPTS.md](PROMPTS.md) is the human mirror — browse-and-paste cards, never needed during a run; patterns change in LOOPS.md first, and only its conversation and drill cards exist nowhere else. [SHARED.md](SHARED.md) is the spine tend shares with its twin, graft — loop discipline, ledger conventions, backlog skeleton, the seam, harvest, commits — load it every run; nothing in it is restated here.

## The ladder

| Rung | Question | Friction hides in | Surplus hides in |
|---|---|---|---|
| L1 Purpose | why does this exist? | drift between README/docs claims and what the code does; code you can't tell who it's for | domain concepts modeled (teams, orgs, plans) that the stated purpose never mentions; "phase 2" comments and ADRs deferring features the model already accommodates |
| L2 Behavior | what does it do? | features with only happy paths (untested negative space); journeys that break at the seams between individually-passing features | operations only tests or admin gates can invoke; an export with no import; journeys stopping one step short of the evident goal (report generated, no way to share it) |
| L3 Structure | how is it organized? | modules nothing would miss if deleted; god-modules everything depends on; the same concern implemented three ways; shallow modules whose interface is as complex as their implementation | modules generalized past their one caller (currency-agnostic payments under a USD-only UI); plugin seams with one plugin; parameters no caller passes; a permissions model with one role |
| L4 Implementation | how is it built? | thin coverage on core logic; operations a user feels as slow; input crossing a trust boundary unvalidated | fields written but never read by any surface; computed values persisted then dropped; kept history with no restore or view; columns and flags that have only ever held one value |

Every issue spans at least two rungs — a mismatch *between* rungs is what makes it high-leverage. The mismatch has a sign: friction reads down (a rung failing the one above — improvement issues), surplus reads up (a rung out-providing what's exposed above it — the raw material of directions). Never dead-level: exploration that hasn't changed rungs means move — re-read the story (up) or run the code (down).

## 1. Explore

Read `README`, `docs/`, `CLAUDE.md`, and any ADRs first — recorded decisions are not re-litigated. Then use a subagent to walk the codebase. Don't run the ladder table as a checklist; explore, and note where you experience friction — the places understanding required effort, promises didn't match behavior, or a change would be scary to make. Note surplus in the same pass — don't walk the codebase twice.

Record every observation with evidence: file paths, counts, concrete examples. Done when every rung holds at least one friction and one surplus observation — or an explicit none-found for that cell — and every observation carries evidence.

## 2. Generate issues

Write `ISSUES.md` on the [SHARED.md](SHARED.md) backlog skeleton (provenance, re-run diffing, Evidence · Lesson · Loop · Strength · Status). Up to 10 issues; fewer if the evidence only supports fewer. On the skeleton, each issue carries:

- **Symptom** — the Evidence field, tend-flavored: friction from this codebase, files cited.
- **Rungs** — which ladder rungs it spans and the mismatch it reveals.
- **Why it's high-leverage** — what improves across the codebase, and the Lesson.

Then a `## Directions` section — the surplus, turned into possibilities. Up to 5; fewer if the surplus supports fewer; zero is honest — "no surplus found" beats invented possibilities. On the skeleton, each direction carries:

- **Surplus** — the Evidence field: built-but-latent capability, files cited.
- **Rungs** — spanned upward: the rung that over-provides → the rung that under-delivers.
- **Who feels it** — the user's workaround today (the spreadsheet opened, the value re-typed, the tool switched to).
- **Intent** — designed-latent or forgotten-latent, with the repo's evidence: a flag deliberately off, a "phase 2" comment, an ADR, git blame; `unknown` where the repo can't tell.

A direction's Loop prompt converges to a classified ledger and stops. A possibility that would have to be *built* — no latent capability behind it — is not a direction: hand it across the seam (`handed-to-graft: <vantage>`, [SHARED.md](SHARED.md)) and move on.

Order issues by leverage; order directions by strength, then by how much of each feature already exists. End with a **Top recommendation** — an improvement issue while any Strong issue stands; the [SHARED.md](SHARED.md) gate governs any growth recommendation — plus a **Top direction** line when a Strong direction exists. Fix nothing in this phase. Done when every phase-1 observation is claimed by an issue or direction, handed to graft, or dropped with a reason — and every entry carries all its fields. Then ask the user which issue or direction loop to run.

## 3. Run the loop

Instantiate the chosen issue's or direction's loop and work it under [SHARED.md](SHARED.md)'s loop and ledger disciplines — contract stated up front, phases in strict order, findings ledgered the moment they land. tend adds two rules of its own:

- Direction loops have no fix phase at all: they end when every flagged row is classified with its intent read, and stop — verdicts on the finished ledger come later, outside the run.
- Improvement ledger rows pair the fix with its retest; a direction ledger's verdict and commissioned-as seats stay empty until its rows get verdicts.

The run ends when the done-when is met, the Status line reads `done <date>`, and **harvest** ([SHARED.md](SHARED.md)) has stored or dropped every lesson.
