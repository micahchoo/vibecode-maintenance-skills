# Shared spine — tend & graft

tend keeps what exists healthy; graft proposes what doesn't exist yet. Health first, growth on top. This file is the single source for everything both skills obey — load it at the start of every run of either. It lives in tend (the elder); graft reaches it by symlink.

## The gate

Never grow on a burning platform. Before proposing or converging growth, check `ISSUES.md`: any Strong tend issue, red suite, security finding, or data-loss risk means the answer is "run tend first" — write that and stop. No ISSUES.md → check directly: run the suite, scan for open security findings and data-loss risks.

## Loop discipline

- Phases run in strict order; a phase ends only when its completion criterion is checkably met — then switch phases explicitly. Criteria stay exhaustive when instantiated ("every exit", "every rule") — never softened to "when finished".
- Never act during an inventory phase: findings land in the ledger; fixes wait for a fix phase, builds for a probe phase.
- Out-of-scope finds land in the right backlog as new `queued` rows — friction in ISSUES.md, unbuilt possibility in DIVERGENCES.md — never fixed or built opportunistically.
- Open every run by stating the contract: the instantiated done-when, the kill criterion where one applies, and the control phrases: "log it, don't fix it yet" · "continue the ledger" · "classify only" · "the kill criterion stands".
- Narrate the lessons: when a finding demonstrates a general principle, say so in one line as you log it.

## The ledger

One per loop: a row-per-item markdown file where a finding and what became of it share a row. Every action lands in the ledger the moment it happens; a stale ledger means the run has fragmented — stop and reconcile. Ledgers live under `ledgers/` at the repo root and are kept when done — they're the history later runs mine; recurring loops reuse theirs, a new dated section per run. Backlogs (ISSUES.md, DIVERGENCES.md) and deliverables (SPEC.md, PRFAQ.md, RUNBOOK.md) stay at repo root. Status lines update at the boundaries: `running — ledger: ledgers/<NAME>.md` at start, the terminal value when the done-when is met.

## Backlog entries

ISSUES.md and DIVERGENCES.md share this skeleton; each skill adds its own fields on top. Both files are plain markdown, no HTML, opened with provenance (generated date, commit examined). A re-run reads the existing file first: done markers, verdicts, kills, and parked reasons are recorded decisions, not re-litigated without new evidence — a re-run diffs the backlog, never rewrites it.

- **Evidence** — from this codebase or its artifacts, cited. An entry that names no files and no sources is a template, not a finding — delete it.
- **Lesson** — carried inside the entry's why-it-matters field: the general principle this instance demonstrates, one or two sentences pitched to teach, quoting the pattern's Teaches line and its industry name.
- **Loop** — the pattern from the skill's LOOPS.md, instantiated as one standalone paste-ready prompt: ledger named, every `{slot}` filled from this run's evidence, done-when and safety guards baked in. A fresh session with no skill loaded could run it. If patterns combine or adapt, write one merged prompt — one ledger with merged columns, one exhaustive done-when — never two templates pasted together.
- **Strength** — `Strong`: two independent signals or channels, each verified this run · `Worth exploring`: one verified · `Speculative`: pattern-matched or operator-fired, not yet verified.
- **Status** — `queued` when written; updated at the boundaries; terminal values per skill, plus the seam values below.

## The seam

The boundary is built vs unbuilt. tend works on capability that exists — including latent capability (dark data, gated or orphaned operations, pinned dimensions). graft proposes only what would have to be built. Cross-finds hand over, never convert:

- tend surfaces a possibility that would have to be built → Status `handed-to-graft: <vantage>` in ISSUES.md, one line, move on.
- graft finds built-but-latent capability → Status `handed-to-tend: <tend loop>` in DIVERGENCES.md, one line, move on.

## harvest

Runs at the end of every session, whatever ran. Extract what was figured out or corrected → turn each into a one-line rule ("use named exports", not "fix that file") → store: rules to `CLAUDE.md`, repeatable sequences become skills, pattern decisions to their ledger. Prune stored rules that no longer change behavior — they pay context load to say nothing. Done: every correction from the session stored or deliberately dropped.

```
Review this whole session: list everything figured out, corrected, or decided. Ledger ledgers/HARVEST.md:
lesson | rule | stored where. Restate each as a one-line rule — 'use named exports', not
'fix that file' — then store it where it will act: rules in CLAUDE.md, repeatable sequences as
skills, pattern decisions in their loop's ledger. Prune stored rules that no longer change behavior.
Done when every lesson is stored or deliberately dropped — show the list with each destination.
```

Teaches: retrospectives — a lesson that lives only in the chat gets relearned at full price; store it where the next session must trip over it.

## Commits

- No AI attribution or co-author trailers on any commit.
- One fix per commit; one probe per branch. Messages reference the ledger row or backlog entry they serve.
- Ledger updates ride the commits that close their rows — a commit referencing a row in an uncommitted ledger is a dangling pointer.
