# vibecode maintenance skills — tend & graft

Two twin [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skills for working software you actually maintain:

- **tend** keeps what exists healthy — it diagnoses your codebase, generates evidence-backed improvement issues, and runs disciplined fix loops.
- **graft** proposes what doesn't exist yet — it reads demand out of your app's real behavior (exports opened in spreadsheets, tickets asking for workarounds) and converges one idea to a spec or a cheap kill.

Both refuse to guess. Every issue names files; every feature idea names its evidence channel and its kill criterion *before* anyone gets attached. Findings land in ledgers, not vibes: markdown files in your repo that survive the session, so the next run picks up where the last one stopped.

**Health first, growth on top** — graft won't propose features while your test suite is red.

```mermaid
graph LR
    subgraph T ["tend — what exists"]
        E1["explore the ladder"] --> I["ISSUES.md"] --> L1["fix loops → ledgers/"]
    end
    subgraph G ["graft — what doesn't"]
        E2["explore the field"] --> D["DIVERGENCES.md"] --> L2["spec or probe verdict"]
    end
    I -- "unbuilt idea: handed-to-graft" --> D
    D -- "latent capability: handed-to-tend" --> I
```

## What's inside

| Skill | Question it answers | Output |
|---|---|---|
| [`tend/`](tend/SKILL.md) | "What should I fix, and in what order?" | `ISSUES.md` backlog + ledger-driven fix loops |
| [`graft/`](graft/SKILL.md) | "What should I build next, and is it worth it?" | `DIVERGENCES.md` backlog + PRFAQ / thin-slice probe |

Each skill folder holds:

- `SKILL.md` — the skill itself (three phases: explore → generate backlog → run/converge)
- `LOOPS.md` — a pattern library of loops the skill instantiates with your app's specifics
- `SHARED.md` — the spine both skills obey (loop discipline, ledger conventions, the seam between them, harvest). Single source in `tend/`; graft's copy is a pointer.
- `PROMPTS.md` — a browse-and-paste card deck, usable with **no installation at all**. Single source in `tend/`, covering both skills.

## Installation

Requires both folders — graft depends on tend.

```bash
git clone https://github.com/micahchoo/vibecode-maintenance-skills.git
cd vibecode-maintenance-skills

# personal (all projects)
cp -r tend graft ~/.claude/skills/

# or per-project
cp -r tend graft /path/to/your/project/.claude/skills/
```

Both skills are user-invoked (they never fire on their own): type `/tend` or `/graft` in a Claude Code session.

## Quickstart

In a Claude Code session inside any project:

```
/tend
```

tend explores the codebase, writes `ISSUES.md` — up to 10 evidence-backed issues plus latent-capability directions, each with an instantiated, paste-ready loop prompt — and asks which loop to run. Re-runs diff the backlog instead of rewriting it.

When the platform is healthy and you want to know what to build:

```
/graft
```

graft walks your app's job, workflows, actors, operators, and hardcoded policies, writes `DIVERGENCES.md` — up to 7 ideas, each with cited evidence, a leverage class, and a pre-declared kill criterion — and asks which to converge: a PR-FAQ interview, or a thin-slice probe on a flagged branch that gets **deleted** if it meets its kill criterion.

### No-install option: the card deck

[`tend/PROMPTS.md`](tend/PROMPTS.md) is a deck of fill-in-the-`{slots}` prompt cards mirroring every loop. Copy a card, fill the braces, paste it into any fresh Claude Code session. The "Find your card" table maps symptoms ("users do half the job in a spreadsheet after using my app") to cards.

## Usage examples

**Diagnose an unfamiliar codebase** — `/tend`, then pick the root pattern (inventory–story–test–fix–retest) when it's offered. You get a ledger where every behavior is inventoried, tested, and fixed row by row.

**Find the feature your users already asked for in behavior** — `/graft`, look at the journey-exit census results: every place users export, copy-paste, or screenshot your output to finish the job elsewhere is a feature request written in behavior instead of words.

**Kill an idea for a day's work instead of building it for a month** — paste the thin-slice probe card with your idea: it forces a kill criterion before any code, builds the smallest flagged slice, and judges it against the bar you set while you were still objective.

## Conventions the skills enforce

- **Ledgers** live under `ledgers/` in *your* repo and are kept when done — they're the memory later runs mine.
- **Backlogs** (`ISSUES.md`, `DIVERGENCES.md`) and deliverables (`SPEC.md`, `PRFAQ.md`) stay at your repo root.
- **The gate**: no growth on a burning platform — a red suite, security finding, or data-loss risk gets fixed first.
- **Kill criteria never move** after a probe starts; killed probe branches are deleted, not merged "since they're there."

## Contributing

Single-source rules keep the twins from drifting:

1. Shared conventions change in [`tend/SHARED.md`](tend/SHARED.md) only.
2. Loop patterns change in the owning skill's `LOOPS.md` first; the card deck ([`tend/PROMPTS.md`](tend/PROMPTS.md)) mirrors them — prompt blocks stay byte-identical between the two.
3. graft's `SHARED.md` and `PROMPTS.md` are pointer stubs, not copies — leave them that way.

PRs and issues welcome.

## License

[MIT](LICENSE)
