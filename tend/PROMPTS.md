# The work you don't know to ask for

Software that works is the start of the job, not the end of it. Engineers spend most of a normal week on work that produces no visible feature — checking what actually runs, guarding against regressions, keeping dependencies current, proving the app survives strangers. This is that work, as fill-in-the-slots prompts: copy a card's prompt, fill the `{braces}`, paste it into a fresh Claude Code session. No setup, no skill, no framework required. The deck now covers both practices: **tend** keeps what exists healthy; **graft** proposes what doesn't exist yet — health first, growth on top.

Every loop prompt here — everything above the appendix — shares five rules. Knowing them is how you hold the agent to them:

1. **Look before touching.** Every prompt makes the agent log findings into a ledger file *before* fixing anything. If it starts fixing during the looking phase, say: "log it, don't fix it yet." Growth discovery cards build *nothing* — if it starts building, the phrase is "log it, don't build it yet."
2. **The ledger is the memory.** One markdown file per loop, one row per finding — the finding, its fix, and its recheck share a row (in the stage-6 discovery cards, the last seats stay empty during the run — they hold the verdicts you make afterward). You can close the laptop mid-run and later say "continue the ledger." When the chat's story and the ledger disagree, trust the ledger.
3. **Done is a condition, not a feeling.** Every card ends with a check you can verify yourself. Never accept "should be good now."
4. **Evidence has a channel.** Every finding is repo-readable (files named), artifact-readable (tickets, analytics, docs — source named), or a claim-to-test that names its own cheapest probe. A candidate with no channel gets deleted. "A competitor has it" is not a channel.
5. **Kill criteria are set before code and never moved.** A probe judges an idea by a bar declared while nobody was attached. If the agent argues the bar down mid-probe, say: "the kill criterion stands."

The `{braces}` are yours to fill; each card lists its non-obvious slots with example values. This isn't a course — find your symptom below and run that card.

Ledgers collect in a `ledgers/` folder in your repo — one file per loop, kept when done (they're the history later runs mine); recurring cards reuse theirs with a new dated section per run. Long runs survive interruption: a fresh session told "continue the ledger" picks up exactly where you left off. And if your Claude Code has them, two mechanisms drive runs for you: a card's done-when hands to `/goal` verbatim, and under `/loop` each pass just continues the ledger.

## Find your card

| It feels like… | Run |
|---|---|
| works for me, breaks for everyone else | [cold-start rehearsal](#cold-start-rehearsal--make-it-run-on-a-machine-that-isnt-yours) |
| I find out things broke by noticing | [tripwire installation](#tripwire-installation--make-the-repo-go-red-on-its-own) |
| it broke and there's no trace of why | [silence audit](#silence-audit--find-the-failures-nobody-hears) |
| the same bug came back | [regression ratchet](#regression-ratchet--make-fixed-bugs-stay-fixed) |
| the libraries the AI chose have never been reviewed (security emails piling up) | [dependency triage](#dependency-triage--decide-your-dependencies-instead-of-inheriting-them) |
| the docs describe an app that doesn't exist | [claim-vs-reality diff](#claim-vs-reality-diff--make-the-readme-stop-lying) |
| I'm afraid to touch anything | [inventory–story–test–fix–retest](#inventorystorytestfixretest--turn-i-think-it-works-into-a-list-you-can-check), then [coverage climb](#story-driven-coverage-climb--give-the-code-a-memory-of-what-it-promised) |
| works in the demo, breaks when users get creative | [negative-space matrix](#negative-space-matrix--test-what-you-never-thought-to-try) |
| each feature works, using it feels broken | [journey walk](#journey-walk--use-it-like-a-stranger) |
| feels slow | [budget descent](#budget-descent--turn-feels-slow-into-a-number-then-beat-it) |
| it's a mess in there | [deletion sweep](#deletion-sweep--delete-what-nothing-would-miss), [canonicalization](#canonicalization--one-way-to-do-each-thing) |
| am I about to get hacked? | [sweep–triage–fix–resweep](#sweeptriagefixresweep--find-the-holes-before-someone-walks-through-one) |
| I don't know what to build next | [dark-data census](#dark-data-census--find-what-the-app-knows-but-never-shows), then [capability-reach diff](#capability-reach-diff--find-what-the-backend-can-do-that-no-user-can-ask-for) |
| the app collects things it never shows anyone | [dark-data census](#dark-data-census--find-what-the-app-knows-but-never-shows) |
| the AI built more backend than the screens ever use | [capability-reach diff](#capability-reach-diff--find-what-the-backend-can-do-that-no-user-can-ask-for) |
| deletes are forever, yet the data's all still in there | [dark-data census](#dark-data-census--find-what-the-app-knows-but-never-shows) |
| how big a job is multi-tenant / multi-currency, really? | [headroom audit](#headroom-audit--find-the-features-that-are-one-field-away) |
| the AI repeats the same mistake every session | [harvest](#harvest--keep-what-the-session-taught) |
| I describe a feature, the AI builds something else | [spec interview](#spec-interview--decide-before-you-build) |
| edge cases only show up after they bite | [pre-mortem](#pre-mortem--list-the-failures-before-they-exist) |
| if my data vanished, could I get it back? | [restore drill](#restore-drill--prove-your-backups-are-real) |
| shipping updates scares me | [release-and-rollback drill](#release-and-rollback-drill--prove-you-can-go-backward) |
| users do half the job in a spreadsheet after using my app | [journey-exit census](#journey-exit-census--find-where-the-job-outruns-the-app) |
| I don't know what users actually struggle with | [struggling-moment scan](#struggling-moment-scan--read-demand-out-of-the-paper-trail) |
| my single-player app keeps getting shared by screenshot and email | [actor census](#actor-census--find-the-people-your-data-already-knows) |
| the roadmap is empty and I'm about to copy a competitor | [operator sweep](#operator-sweep--generate-the-option-space-then-let-evidence-prune-it) |
| every big customer asks me to "just change X for them" | [policy-to-lever audit](#policy-to-lever-audit--find-the-rules-that-should-be-settings) |
| I have an idea and I'm about to just build it | [pr-faq interview](#pr-faq-interview--write-the-launch-before-the-code) |
| I can't tell if the idea is good without building it | [thin-slice probe](#thin-slice-probe--spend-a-day-to-avoid-spending-a-month) |
| too many good ideas, which first? | [betting table](#betting-table--rank-the-bets-park-the-rest-out-loud) |

## When builders run these

The schedule senior engineers carry in their heads, made explicit:

| When | Run |
|---|---|
| **before any growth card** | the health cards — never grow on a burning platform: a red suite, a security finding, or data-loss risk gets fixed first |
| end of every session | harvest |
| once, on any codebase you didn't write line-by-line | inventory–story–test–fix–retest · claim-vs-reality diff |
| before building anything big | spec interview · pre-mortem |
| before it leaves your machine | cold-start rehearsal · tripwire installation |
| before other people use it | negative-space matrix · silence audit · sweep–triage–fix–resweep |
| once it's deployed anywhere | release-and-rollback drill |
| weekly, ~30 minutes | dependency triage |
| monthly, once it's public | sweep–triage–fix–resweep · restore drill |
| quarterly, or whenever the roadmap feels empty | dark-data census · capability-reach diff · journey-exit census · operator sweep |
| before scoping any multi-anything (tenants, currencies, languages) | headroom audit |
| after every bugfix | regression ratchet |
| when it feels wrong or slow | journey walk · budget descent |
| when it's grown tangled | deletion sweep · canonicalization · story-driven coverage climb |
| before copying any competitor feature | struggling-moment scan (is there pull, or just envy?) |
| when sharing-by-screenshot shows up | actor census |
| when the third customer asks for a special case | policy-to-lever audit |
| before building anything transformative | pr-faq interview, then thin-slice probe |
| when 3+ strong ideas compete | betting table |

---

## Health — tend cards

*tend's cards — keep what exists healthy. Health first: the growth cards further down assume these are green.*

### 1 · Take stock

*You are here if you have working software you couldn't explain, because an AI wrote most of it.*

### inventory–story–test–fix–retest — turn "I think it works" into a list you can check

**Run this when:** an AI built most of this and you couldn't say exactly what it does. Once per codebase you didn't write line-by-line — it's the foundation the other cards build on.

```
Go over every {item — screen, endpoint, command} in this app. Ledger ledgers/INVENTORY.md: item | expected
behavior | test result | errors | fix commit | retest. First pass: record each item's expected
behavior from what the code actually does — no testing, no fixing; do a second full pass and report
when it adds no rows. Then test every row, logging mismatches without fixing; then fix and commit
per row; retest until every row reads pass.
```

**Slots:** `{item}` — the unit to walk: screen, endpoint, or CLI command; pick the one your app is made of.

**Why this works:** Engineers call this characterization — before you can improve a system you must write down what it actually does; the inventory turns "I think it works" into a list you can check. The two-pass rule is the mechanism, not ceremony: a list that hasn't survived a second look can't be trusted to be complete.

**You're done when:** every row in ledgers/INVENTORY.md reads pass — tested, fixed if needed, retested.

### claim-vs-reality diff — make the README stop lying

**Run this when:** the README, the docs, or the AI's own summaries describe an app that doesn't quite exist. Once, then whenever the docs feel off.

```
Extract every claim {claims source, e.g. README.md} makes about what this app does and check each
against the code; also list what the code does that the docs never mention. Ledger ledgers/CLAIMS.md:
claim | where claimed | what the code does | type (claimed-not-implemented / implemented-not-documented /
implemented-differently) | resolution | commit | recheck. Finish the whole diff before resolving
anything; then per row fix the code, fix the docs, or deprecate — one commit each, rechecking the
row after its fix. Done when re-running the full diff finds nothing.
```

**Slots:** `{claims source}` — README.md, docs/, or the landing-page copy; whatever makes promises on the code's behalf.

**Why this works:** Engineers call this documentation drift — a README that lies is worse than none; every reader, including the AI next session, builds on the lie. Finishing the whole diff before resolving anything is the discipline: deciding fixes mid-extraction is how drift survives audits. (To deprecate = officially retire the promise — mark the feature as going away instead of pretending it works.)

**You're done when:** running the whole comparison again turns up nothing new to fix.

### 2 · Make it run anywhere

*You are here if it works on your machine and you've never tried a second one.*

### cold-start rehearsal — make it run on a machine that isn't yours

**Run this when:** setup lives in your memory and old chat logs, not the repo. Once, before the project leaves your laptop — a collaborator, a deploy box, or future-you's new machine is coming.

```
In a clean {directory or container}, get this app running from a fresh git clone — never a copy
of your working folder. Ledger ledgers/COLDSTART.md: prerequisite | where consumed | documented? | stumble |
fix commit | clean rerun. First inventory every env var, service, runtime version, and seed step
the code consumes; then rehearse the cold start using only committed files plus documented manual
steps — throwaway keys and a datastore created for the rehearsal, never your real .env — logging
every stumble verbatim and fixing nothing. Then fix per row — automation (.env.example, lockfile,
setup script) over prose — commit per row, and re-rehearse from scratch until a full run needs
zero undocumented steps.
```

**Slots:** `{directory or container}` — a fresh temp directory works; a container is stricter and better if you have Docker.

**Why this works:** Engineers call this a reproducible environment — if the app only runs on your machine, you own a machine, not software; every setup step must live in the repo, as automation before prose. Rehearsing without fixing comes first because every stumble you log is a setup step the repo was silently missing. (Secrets are the one exception: real key values never go in the repo — they become a documented "paste your key here" step.)

**You're done when:** a fresh clone in a clean environment reaches a running app with zero undocumented steps.

### dependency triage — decide your dependencies instead of inheriting them

**Run this when:** nobody has reviewed the dependency list since the AI generated it. Weekly, ~30 minutes; the first run may take an afternoon. If the repo has no tests at all, run tripwire installation first so each change has a check to pass.

```
Audit every dependency in {manifest}. Ledger ledgers/DEPS.md: dependency | used by | installed → latest |
advisories | class | action | commit | retest. Inventory and classify everything unused / vulnerable /
stale / healthy before touching anything — "used by" means imports plus config files, manifest
scripts, and tool configs; types and build tooling are used without ever being imported. Then act
in class order — remove unused, patch vulnerable, upgrade stale — one dependency at a time; per row
run the fullest check you have (tests, or build + typecheck + a smoke run), commit per row; majors
get a changelog read and a written plan, not a blind bump. Done at zero unused, every advisory at
or above {floor} fixed or carrying its reason in its row, and fresh scans adding no rows.
```

**Slots:** `{manifest}` — package.json, requirements.txt, Cargo.toml, go.mod. `{floor}` — "moderate" is a sane default: fix everything moderate and above.

**Why this works:** Engineers call this dependency hygiene — every dependency you don't update is a decision someone else will eventually make for you, usually a security disclosure at the worst time. One dependency per commit with a check between is what makes a bad bump findable in minutes instead of archaeology.

**You're done when:** nothing unused remains, every known vulnerability at or above your floor is fixed or carries its written reason, and a fresh scan turns up nothing new.

### 3 · Make it guard itself

*You are here if you are the only thing that notices when something breaks.*

### tripwire installation — make the repo go red on its own

**Run this when:** you find out things broke by noticing them. Once, before anyone else touches the repo.

```
Set up CI for this repo. Ledger ledgers/GATE.md: check | command | local result | CI wired | tripped red |
commit. No remote yet? Stop and ask me where to host and whether it must be private before pushing
anything. Inventory every check the repo can run (test, typecheck, lint, build); where a category
has no command, add the smallest viable one — a single smoke test counts; real suites are the
coverage climb's job. Make each pass locally, wire them into {CI system, e.g. GitHub Actions} on
every push, then prove each wire trips: one deliberate defect per check on a branch, watch it go
red, revert it. Done only when every check is green on main AND each has been seen to fail once.
```

**Slots:** `{CI system}` — GitHub Actions if the repo lives on GitHub; that default is worth taking.

**Why this works:** Engineers call this continuous integration — a check that doesn't run automatically will stop running, and a gate never seen to fail is decoration, not protection. Tripping each wire on purpose is the point, not ceremony: you're buying an alarm, so you test the alarm.

**You're done when:** every check is green on the main branch and you have watched each fail once on a defect you planted, then removed. Green and red are physical things you can see: the checkmark or X next to your latest commit on the repo's GitHub page, with each run's detail under the Actions tab.

### story-driven coverage climb — give the code a memory of what it promised

**Run this when:** you're afraid to change code because nothing would tell you if you broke it. When the code has outgrown your memory of it.

```
Run {coverage command} for {scope} and rank files by how much the app depends on them × how little
coverage they have — core logic outranks glue. Ledger ledgers/COVERAGE.md: file | behavior under test |
before | after | bug exposed | fix commit | retest. Write tests that assert what the code should do,
never tests that merely touch lines; when a test on old code exposes a real bug, give it its own row
and its own fix commit. Done when every core file exceeds {threshold} and every bug row reads pass.
```

**Slots:** `{coverage command}` — `npx vitest run --coverage`, `pytest --cov`, `go test -cover`; not sure which fits? fill the slot with "whatever coverage tool fits this repo — set it up if none exists" and let the agent pick. `{scope}` — start with the directory your core logic lives in. `{threshold}` — 80% is a defensible default for core files.

**Why this works:** Engineers call this test coverage — tests are executable memory; they let you change code you no longer remember without re-understanding it first. Ranking by importance × lack of coverage aims the effort where a bug would hurt most, not where lines are easiest to touch.

**You're done when:** every core file is above your threshold and every bug the new tests exposed is fixed and passing.

### regression ratchet — make fixed bugs stay fixed

**Run this when:** the same bug has come back twice. Run the prompt once to backfill history; after that, the CLAUDE.md rule it installs does the per-bugfix work — re-run the full prompt only if fixes slipped through untested.

```
List the last {n} fix commits (git log -i --oneline --grep=fix) in ledgers/REGRESSIONS.md: fix commit | bug |
guarded? | guard added | fails-on-revert | pass. Per fix, revert it on a scratch branch and run the
tests — record guarded or unguarded; if the revert conflicts, reintroduce the bug by hand minimally,
or record unrevertable with the reason. Then per unguarded row add the guard on your working branch:
a test that fails on the reverted code and passes on the fix, or a validation or lint rule where a
test can't reach — one commit each; delete each scratch branch once its row passes. Done when every
row reads guarded — or unrevertable with its reason recorded — and CLAUDE.md says: no bugfix without
a failing-first test.
```

**Slots:** `{n}` — 20 is a good backfill; on a young repo, all of them.

**Why this works:** Engineers call this regression testing — a fix without a test closes the instance and schedules the recurrence; the test turns a one-time fix into a permanent fact about the system. The revert-probe is the honest check: if removing the fix makes nothing fail, nothing is guarding it. (Lint is an automatic checker that flags rule-breaking code without running it — the guard of last resort where a test can't reach.)

**You're done when:** every mined fix has a guard that provably fails when the fix is removed — or its row says why it couldn't be reconstructed — and the no-fix-without-a-test rule is written into CLAUDE.md.

### 4 · Make it survive people

*You are here if real users — or attackers — are about to meet it.*

### negative-space matrix — test what you never thought to try

**Run this when:** it works in the demo and breaks when users get creative. Before real users arrive. The prompt probes a local copy with test keys — hold it to that; your live app is not the test bench.

```
For every {feature or endpoint} in this app, probe the cases it does NOT handle: invalid input,
empty data, {key dependency} down, double-submit, mid-flow interruption, permission denied.
Probe a local run with test keys and data — never the live deployment; simulate dependency
failures rather than causing them. Ledger ledgers/NEGSPACE.md: item | case | actual | verdict | fix commit |
retest. Fill every actual before fixing anything — a clear error message passes; a stack trace or a
silent wrong result fails. Then fix row by row. Done when every row reads pass.
```

**Slots:** `{feature or endpoint}` — "every endpoint under src/api/" or one feature per run. `{key dependency}` — the database, the payment API, whatever the app can't live without.

**Why this works:** Engineers call this negative testing — the happy path is the demo, the failure paths are the product; users live off the happy path more than anyone plans for. Filling every "actual" before fixing anything is the discipline: otherwise you fix three loud cases and never see the quiet ones. (Its inside-out twin is the silence audit below — this checks the app responds gracefully; that checks anyone finds out.)

**You're done when:** every cell has been probed and reads pass — a good error message passes, a stack trace doesn't.

### journey walk — use it like a stranger

**Run this when:** every feature works and using it still feels broken. When it feels wrong, and before a launch. The walk happens on a local run of the app, not your live deployment.

```
Act as a first-time user trying to {goal}: start the app locally — never the live deployment —
and begin at {entry point}, following only what the interface suggests — don't read the code
first — until {end state}. No browser tool? Recruit me as the hands: tell me where to click and
record what I report. Ledger ledgers/JOURNEY.md: step | expected | actual | friction 0-3 | fix commit |
re-walk. Score every wait, dead end, and moment you had to guess; fix nothing mid-walk. Then fix
worst-first, one commit each, re-walking the entire journey after each fix. Done when the journey
completes with no dead end and its worst step is fixed or explicitly accepted.
```

**Slots:** `{goal}` — "sign up and create a first project". `{entry point}` / `{end state}` — the first thing a stranger sees, and the result that means they succeeded.

**Why this works:** Engineers call this an end-to-end journey — features pass alone and fail together; the product is the path between features, and the bugs live at the seams. Not reading the code first is the point: the code says what should happen, and you're here to find out what does. If the agent can't drive a browser, it recruits you as the hands — you click, it records; either way the ledger fills.

**You're done when:** the whole journey completes with no dead end, and the worst moment is fixed or you've written down why it stays.

### silence audit — find the failures nobody hears

**Run this when:** something broke and there was no trace of why. Before real users arrive — their complaints are currently your only monitoring. Failures get forced in a dev run, simulated — never against live money or data services.

```
Find every error-handling site in this app — catch/except blocks, rejection callbacks, external
calls with no failure branch. Ledger ledgers/SILENCE.md: site | trigger | disposal today | should be |
fix commit | forced check. Classify each — unhandled / swallowed / logged-and-lost / surfaced /
reported — fixing nothing; then fix so every failure reaches a log a human actually reads or a
message the user sees, money and data paths first. Then force each fixed site's failure in a dev run — a
simulated fault (unreachable URL, revoked test key, injected exception) counts; never fire real
failures at live money or data services — and confirm it lands where the row says. Done when
every row reads surfaced or reported and every forced failure was observed.
```

**Slots:** none — it reads your code.

**Why this works:** Engineers call this observability — a swallowed failure still happens; you've just agreed to learn about it from your users. Forcing one failure per fixed site is the proof phase: quiet code isn't evidence that anything is caught. "Surfaced" means the user sees it on screen; "reported" means it reaches a place you actually check — an error tracker or a log you really read. A log nobody opens is just a slower way of swallowing.

**You're done when:** no swallowed or lost errors remain — every failure reaches you or the user — and you saw each fixed failure fire once and land where its row says.

### sweep–triage–fix–resweep — find the holes before someone walks through one

**Run this when:** you're about to put it on the internet. Monthly after that, and before anything goes public.

```
Audit {scope} directory by directory for injection, auth bypass, unvalidated input, committed
secrets, and unsafe deserialization; for secrets, scan full git history too (git log -p). Ledger
ledgers/SECURITY.md: finding | file | severity | user trust broken | fix commit | re-audit. Compile and rank
the complete list before fixing anything; then fix in severity order, one finding per commit,
re-auditing each. A key git history has ever seen is burned: rotate it at the provider first —
deleting the file is theater. Done when everything at or above {severity floor} reads clean and a
fresh full sweep adds no rows.
```

**Slots:** `{scope}` — the whole repo, the first time. `{severity floor}` — "high" to start: fix everything high and above, log the rest.

**Why this works:** Engineers call this a security audit, run on a calendar — attackers don't file bug reports; the sweep is how you hear about a hole before someone walks through it. Ranking the complete list before fixing means severity order, not discovery order. One step is yours alone: rotating a burned key means going to the service that issued it (Stripe, OpenAI, Supabase…), creating a new key, revoking the old one, and updating your .env — the agent can't click those dashboards for you.

**You're done when:** everything at or above your severity floor is fixed and re-audited, and one more full sweep finds nothing new.

### 5 · Keep it changeable

*You are here if adding one thing keeps breaking another, or the codebase feels heavier — or slower — every week.*

### deletion sweep — delete what nothing would miss

**Run this when:** the codebase feels heavier every week and you suspect half of it does nothing. One exception: something dead but feature-shaped — an exporter, a report generator — goes to the [capability-reach diff](#capability-reach-diff--find-what-the-backend-can-do-that-no-user-can-ask-for) for a verdict before anything deletes it.

```
For every module in {scope}, answer: what breaks if this goes away? Trace real inbound references —
imports, dynamic imports, string references — not guesses. Ledger ledgers/DEADWOOD.md: module | inbound
references | class (dead / healthy / god) | action | commit | test run. Classify everything before
deleting anything; then delete each dead module — full test run after every deletion, one commit
per deletion. For god modules, write a split plan but don't execute it. Done at zero dead rows and
every god row holding a plan or a recorded reason to stay.
```

**Slots:** `{scope}` — src/, or the whole repo.

**Why this works:** Engineers call this dead-code elimination — unused code isn't free: it's text your AI rereads, your tests skip, and your next bug hides behind. Classify-before-delete plus a test run per deletion keeps courage cheap: any single step can be undone. (A god module is one doing so many jobs that everything depends on it — too risky to delete, too tangled to keep growing; those get a plan, not an axe.)

**You're done when:** no dead modules remain, and every god module has a split plan or a written reason to stay.

### canonicalization — one way to do each thing

**Run this when:** the same job is done three different ways and every change means finding all three.

```
This codebase does {concern} several different ways. Pick the winner with reasons. Ledger ledgers/CANON.md:
losing call site | file | migrated commit | tests green. Enumerate every losing call site BEFORE
migrating any; then migrate them all under tests, committing as you go. At zero losing call sites,
add the one-line rule to CLAUDE.md or a lint rule so the old way can't creep back. Done at zero call sites
and the lock recorded.
```

**Slots:** `{concern}` — "how the app talks to the database", "how errors are shown to users", "how dates are formatted".

**Why this works:** Engineers call this canonicalization, one way to do each thing — every second way to do the same job doubles the ways the next change can go wrong. Enumerating first turns a vague cleanup into a countdown: a call site is each place in the code still using a losing way, and you watch that count hit zero instead of wondering whether you're done. (Lint is an automatic checker that flags rule-breaking code — the lock that keeps the old way from creeping back.)

**You're done when:** the losing pattern has zero call sites and the rule is locked into CLAUDE.md or lint.

### budget descent — turn "feels slow" into a number, then beat it

**Run this when:** it feels slow. That feeling is real; this converts it into something fixable. No CI yet — nothing runs your checks automatically? Run [tripwire installation](#tripwire-installation--make-the-repo-go-red-on-its-own) first; this card's last step bolts the speed number onto that alarm.

```
For {journey}, name the number a user actually feels — load time, time-to-result, payload size.
Measure it {N} times with {measure method}; the median is your baseline. Ledger ledgers/BUDGET.md: metric |
baseline | target | change | measured after | guarded in CI. Optimize only the current worst offender,
re-measure after every change, and stop at budget — never optimize what you haven't measured. Then
add a CI check that fails on regression. Done when every budget is under target and guarded.
```

**Slots:** `{journey}` — "cold load of the dashboard". `{measure method}` — Lighthouse, `curl -w`, or a timing script; not sure? fill it with "whatever measurement fits this journey" and let the agent pick. `{N}` — 5 runs; the median resists flukes.

**Why this works:** Engineers call this a performance budget — "feels slow" can't be fixed, 900 milliseconds can; convert the feeling into a number, then make CI defend it. Measure → change → re-measure per change is the loop: optimizing two things between measurements means you don't know which one worked.

**You're done when:** the number is under target and CI fails if it regresses.

### 6 · Find the features you already built

*You are here if the app works and the next feature is a guess — before asking for new ones, find the features half-built inside this one.*

One extra rule for these three cards: **a classified ledger, not features**. The agent inventories, classifies, and reads intent; nothing gets built — if the agent starts building, say: "classify only." The verdicts on the finished ledger are yours, made afterward, row by row. The three verdicts: **pursue** means you want it — write the next step into the row's commissioned-as column, a filled-in [spec interview](#spec-interview--decide-before-you-build) or [pre-mortem](#pre-mortem--list-the-failures-before-they-exist) prompt (or a prototype brief — a throwaway-build prompt) you run in a fresh session. **Park** means not now — the row keeps its evidence and waits for your next pass. **Reject** means no, with your reason logged — and a reject is often the audit succeeding, not failing.

### dark-data census — find what the app knows but never shows

**Ends in a classified ledger, not code.**

**Run this when:** you don't know what to build next, or the app collects things it never shows anyone. Quarterly, or whenever the roadmap feels empty.

```
Inventory every value {scope — this whole app, or one area} stores, or computes and keeps — schema
fields, derived totals, relationships, kept history nothing restores (deleted_at, *_history, audit
tables) — and trace which ever reach a user through a screen, API response, export, email, or
webhook. Ledger ledgers/DARKDATA.md: value | written at | surfaced at | class (surfaced / internal / dark) |
intent | verdict | commissioned as. Evidence comes from code, config, and git only — never query a
live database or copy stored values into the ledger: name fields, not data. No grep hits is not yet
dark — wildcard reads (select('*'), to_json, spreads, generic serializers) surface every column they
touch; call a value dark only when every traced read path is exhausted. Classify everything — a
second full pass must add no rows; read each dark value's intent from git history, comments, and
flags, its evidence in-row. Build and delete nothing. Done when every value is classified and every
dark row holds its intent.
```

**Slots:** `{scope}` — the whole app the first time; one area on later passes.

**Why this works:** Engineers call this dark data — every value stored but never shown is a feature you already paid for and forgot to ship; surfacing beats greenfield (building new from zero). The verdicts stay yours on purpose — made on the finished ledger, never mid-run — and a well-evidenced "reject: internal by design" is the audit working, not failing.

**You're done when:** every stored value is classified with file evidence and every dark row holds its intent — the verdicts are the next conversation, and nothing new got built.

### capability-reach diff — find what the backend can do that no user can ask for

**Ends in a classified ledger, not code.**

**Run this when:** the AI built more backend than the screens ever use, or users finish the job by hand in another tool. Quarterly, alongside the dark-data census. Something built-but-undocumented that no user can reach belongs here first — verdict it before documenting it or deleting it.

```
List every operation {scope — this backend, or one service} exposes — routes, mutations, commands,
public service methods, exports and artifact writers (count an export with no import, and writers
whose output nothing serves onward). Ledger ledgers/CAPABILITY.md: operation | defined at | user path |
gate | intent | class (reachable / gated / orphaned) | verdict | commissioned as. Read paths and
gates from code and config only — never probe a running service. Record each operation's user path
and gate (none / auth / admin / flag-off / unrouted): auth alone is not gated — a login-required
operation a screen invokes is reachable, and a scheduler, queue, or webhook invoker is a machine
path — record it. A path is proven absent only past the client layer — check route helpers,
API-client wrappers, and computed URLs (fetch(`/api/${…}`)) before classing anything orphaned.
Inventory everything — a second full pass must add no rows; read each gated or orphaned row's
intent from its guard, comments, and git history, its evidence in-row. Build nothing, open no
gate. Done when every operation is classified and every gated or orphaned row holds its intent.
```

**Slots:** `{scope}` — the whole backend the first time.

**Why this works:** Engineers call this product discovery — a capability no user can reach doesn't exist for them; the cheapest item on any roadmap is one the backend already does. Reachable is the test, not present-in-the-code: the app can fully contain an action — defined, connected, even tested — while no button, link, or page lets a user trigger it. Rejecting a row as internal-by-design is the audit working, not failing.

**You're done when:** every operation shows its user path — or the evidence there is none — and every gated or orphaned row holds its intent; nothing built, no gate opened.

### headroom audit — find the features that are one field away

**Ends in a classified ledger, not code.**

**Run this when:** you're wondering how big a job multi-tenant, multi-currency, or multi-language really is — before scoping any multi-anything.

```
Find every dimension {scope — this app's model, or one area} declares but the product pins to one
value: enum or state variants nothing constructs, columns written with one literal everywhere
(currency, locale, tenant_id, plan, role), flags that have only ever held one value across code,
env samples, and git history. A write from user input, request context, or config is reached, not
pinned — check mass-assignment and spread writes (create(**params), update(payload), object
spreads) before calling a column pinned; pinned means every write site resolves to the same
constant. Ledger ledgers/HEADROOM.md: dimension | declared | reached | pinned at | intent | verdict |
commissioned as. Fill declared-vs-reached with grep evidence for every row — a second full pass
must add no rows; read each pinned row's intent from flags, comments, ADRs, and history, its
evidence in-row. Build, unpin, and prune nothing. Done when every pinned row holds its intent.
```

**Slots:** `{scope}` — the app's data model, or one area of it.

**Why this works:** Engineers call this speculative generality — headroom you never cash in is a cost you pay anyway; every pinned dimension is your next feature or your next deletion, and only a verdict says which. Declared-vs-reached is the mechanism: the data model says currencies, the code only ever writes USD — that gap is either a roadmap item or a cleanup, never neither. Prune-rejects queue the [deletion sweep](#deletion-sweep--delete-what-nothing-would-miss) or [canonicalization](#canonicalization--one-way-to-do-each-thing) cards above.

**You're done when:** every declared dimension shows declared-vs-reached with the exact code lines as evidence, and every pinned row holds its intent — nothing built, unpinned, or pruned.

### 7 · After every session

### harvest — keep what the session taught

**Run this when:** always — end of every working session, whatever else ran. It's also the cure for "the AI repeats the same mistake every session."

**Shared:** the pattern's single source is [SHARED.md](SHARED.md) — one harvest, shared by tend and graft; this card mirrors it.

```
Review this whole session: list everything figured out, corrected, or decided. Ledger ledgers/HARVEST.md:
lesson | rule | stored where. Restate each as a one-line rule — 'use named exports', not
'fix that file' — then store it where it will act: rules in CLAUDE.md, repeatable sequences as
skills, pattern decisions in their loop's ledger. Prune stored rules that no longer change behavior.
Done when every lesson is stored or deliberately dropped — show the list with each destination.
```

**Slots:** none — it reads the session.

**Why this works:** Engineers call this a retrospective — a lesson that lives only in the chat gets relearned at full price; store it where the next session must trip over it. Chat scrolls away; CLAUDE.md gets loaded next session — rules only pay when stored where they'll be read again.

**You're done when:** every lesson from the session is stored where it will act — or deliberately dropped.

---

## Growth — graft cards

*graft's cards — the growth twin of the health cards above: tend makes what exists healthy; these propose what doesn't exist yet, reading demand out of behavior instead of guessing it.*

### Read the demand

*You are here if you'd rather discover what to build than guess it.*

### journey-exit census — find where the job outruns the app

**Run this when:** users export, copy-paste, or screenshot your app's output to finish their work somewhere else. Quarterly, or whenever you suspect the app stops one step short.

```
Walk every primary journey in this app past its last screen: for each, name the job the user is
actually completing and find where they leave the app to finish it — exports, copy-paste,
screenshots, hand-written emails from app output, copy saying "download and…". Trace journeys from
the UI and its strings, {artifact sources, e.g. support tickets / docs}, and the code's export and
output paths. Ledger ledgers/EXITS.md: exit | journey & step | evidence (channel: repo / artifact /
claim-to-test) | what finishes the job elsewhere | class (terminal / hand-carry / tool-switch) |
candidate divergence. Classify every exit — terminal means the job truly ends there; hand-carry and
tool-switch rows get a candidate divergence naming what the app would do instead. Build nothing.
Done when every journey is walked to the job's end and every exit is classified with evidence.
```

**Slots:** `{artifact sources}` — wherever user contact leaves traces: a support inbox export, GitHub issues, docs/ folder; "none reachable" is a valid fill.

**Why this works:** Builders call this jobs-to-be-done — users hire the app for a job that continues after your last screen. Every hand-carry is a feature request written in behavior instead of words, which makes it stronger evidence than anything users say.

**You're done when:** every journey in ledgers/EXITS.md runs to the job's end and every exit row is classified with cited evidence.

### struggling-moment scan — read demand out of the paper trail

**Run this when:** you're about to guess what users want, or copy what a competitor built. First check what the paper trail already says.

```
Sweep {artifact sources — issue tracker, support inbox export, docs/, in-app strings} for moments
users struggle with this app: repeated complaints, apology copy, workaround instructions, areas the
changelog fixes again and again. Ledger ledgers/STRUGGLE.md: struggle | evidence (channel) | force
(push / pull / anxiety / habit) | today's workaround | candidate divergence. Classify each by
which force it shows — the push of the problem, the pull of a better way, the anxiety or habit
holding users in place — and record the workaround as behavior, not the feature users asked for by
name. Build and promise nothing. Done when every reachable source is swept and every struggle is
classified with evidence.
```

**Slots:** `{artifact sources}` — every place user pain leaves a trace, including your own in-app apology copy.

**Why this works:** Builders call this demand-side thinking — people switch products at struggling moments, and four forces (push, pull, anxiety, habit) decide whether they actually move. A recorded workaround beats a requested feature: the workaround is what they already pay in effort.

**You're done when:** every reachable source is swept and every struggle row carries its force and its evidence.

### actor census — find the people your data already knows

**Run this when:** your single-player app's output keeps getting forwarded — the report emailed to a client, the screenshot posted to the team chat, the export handed to the accountant.

```
List every human this app's data and outcomes imply — authors, recipients, approvers, payers,
teammates, clients, auditors — from schema names, output artifacts, copy, and {artifact sources}.
Against each, record how the app serves them today: a screen, an export someone forwards, or
nothing. Ledger ledgers/ACTORS.md: actor | implied by (evidence, channel) | served today | what
they'd do in-app | class (operator / recipient / approver / absent) | candidate divergence. If
tend's ledgers already classify a pinned role or tenant dimension, cite the row — don't re-derive
it; graft's question is who the dimension would serve and what verb they'd need. Build nothing,
add no role. Done when every implied actor is classified with evidence.
```

**Slots:** `{artifact sources}` — as above.

**Why this works:** Builders call this the single-player-to-multiplayer transition — the highest-leverage new user is usually already in the room, receiving your app's output by email. Serving them in-app is how a tool becomes the place the work happens.

**You're done when:** every implied actor holds a row, a class, and evidence — and nothing was built.

### operator sweep — generate the option space, then let evidence prune it

**Run this when:** the roadmap feels empty, or you want to check your idea list against the full option space instead of what happened to occur to you.

```
List this app's core nouns and verbs — the 5–10 things users make and do. For each, sweep the
operators: single→batch, manual→scheduled, private→shared, snapshot→history, reactive→proactive,
consume→produce (API/webhooks out), one-off→template, bespoke→self-serve. Ledger
ledgers/OPERATORS.md: noun/verb | operator | exists already? | evidence of pull (channel) |
leverage class | candidate divergence. Check exists-already against the code and tend's ledgers
before rowing anything as new. A cell becomes a candidate only with evidence of pull — a
workaround, a ticket, a repurposed field; an operator firing alone is Speculative and kept only
if its probe is nearly free. Competitor-has-it is not pull. Build nothing. Done when the full
matrix is filled and every candidate cell carries its evidence.
```

**Slots:** none beyond what the agent reads from the app.

**Why this works:** Builders use operators the way brainstorming methods intend but rarely deliver — to generate the space systematically so the judgment can be. The discipline is the split: the matrix proposes, only pull promotes. That split is your defense against the feature factory.

**You're done when:** the matrix is complete, every candidate carries evidence, and the empty cells stayed honestly empty.

### policy-to-lever audit — find the rules that should be settings

**Run this when:** the third customer asks you to "just change X" for them, or you're eyeing plans, tiers, or team features.

```
Find every rule this app decides that a user, admin, or plan could decide instead: hardcoded
limits and quotas, fixed sequences and workflows, approval steps present or absent, pricing and
packaging constants, retention and notification logic. Read constants, control flow, and config
that no UI writes. Ledger ledgers/LEVERS.md: rule | hardcoded at (evidence) | who'd set it
instead | leverage class | risk of levering | candidate divergence. This is not tend's headroom
audit — skip dimensions the schema already declares (cite tend's ledger if it classified them);
row only rules living as constants and code. Change no rule. Done when every rule is inventoried
and every lever-worthy row names its setter, class, and risk.
```

**Slots:** none.

**Why this works:** Builders learned this from systems thinking — rules outrank parameters as leverage points. A product whose rules users can set becomes infrastructure for their workflow instead of an opinion about it; that's also where plans and pricing live.

**You're done when:** every hardcoded rule holds a row, and every lever-worthy one names who'd set it and what levering risks.

### Converge on one

*You are here holding a candidate you believe in. These cards make the belief cheap to test.*

### pr-faq interview — write the launch before the code

**Run this when:** you have an idea and you're about to just build it. Always for ideas big enough to reshape the app.

```
Take this divergence: {paste the divergence row from DIVERGENCES.md, evidence and all}. Interview
me about it one question at a time, working backwards from launch: who is the customer, what
struggling moment does this end, what is the one-sentence announcement, then the hard FAQ — is it
valuable (what evidence), usable (what's the aha moment and how fast), feasible (blast radius),
viable (what it costs us to run and charge for). Set the appetite — how much build time this is
worth — before any scoping, and if the divergence is L4, make me name the wedge: the smallest
version that stands alone. Carry the kill criterion in. Then write PRFAQ.md with the press
release, FAQ, appetite, wedge, and kill criteria, plus a short list of what we decided against.
Write no code. Done when PRFAQ.md answers every question we raised and I can't add one it doesn't.
```

**Slots:** `{paste the divergence row}` — the candidate with its evidence; a plain idea in your own words works too, but expect the interview to demand the evidence.

**Why this works:** Builders call this working backwards — writing the announcement first forces the customer and the claim to exist before the code does. The appetite (a Shape Up idea) caps the bet so the idea has to fit the time, not the reverse.

**You're done when:** PRFAQ.md exists and you can't think of a hard question it doesn't answer.

### thin-slice probe — spend a day to avoid spending a month

**Run this when:** one load-bearing assumption stands between you and confidence, and no document can settle it.

```
For this divergence: {paste the divergence row, including its kill criterion} — list every
assumption it rests on and mark the riskiest. Ledger ledgers/PROBE-{name}.md: assumption |
riskiest? | probe | result | verdict. State the kill criterion before writing any code; it does
not move after. Then build the smallest slice that tests the riskiest assumption — behind flag
{flag name}, on branch probe/{name}, demo data allowed, shortcuts allowed everywhere the
assumption isn't. Demo it, record the result against the criterion, verdict every row. The slice
never merges in this run: on pursue, the divergence hands to a build session with this ledger; on
kill, delete the branch and record the criterion met. Done when every assumption row holds a
verdict and the divergence's Status is updated.
```

**Slots:** `{name}` — the divergence's short name. `{flag name}` — the feature flag guarding the slice.

**Why this works:** Builders call this a spike or walking skeleton — an experiment wearing code, judged by a bar set while nobody was attached. A killed probe that cost a day is a win; the branch gets deleted so the sunk slice can't argue its way in later.

**You're done when:** every assumption holds a verdict, the divergence's Status reads pursue / park / kill, and no probe code merged.

### betting table — rank the bets, park the rest out loud

**Run this when:** three or more strong candidates compete and "all of them, eventually" is starting to sound like a plan.

```
Read DIVERGENCES.md and ISSUES.md. First the gate: if any Strong tend issue, red suite, security
finding, or data-loss risk stands, the answer is "run tend first" — write that and stop. Otherwise
rank every Strong divergence: leverage class over blast radius first, then sequencing (does one
built first make others cheaper or moot?), then evidence freshness. Write the ordered bet list
into DIVERGENCES.md — one line of reasoning per rank, the gate check recorded, everything below
the cut parked with its reason. Change no Status except parks. Done when the list is written and
each parked row carries why.
```

**Slots:** none — it reads the two files.

**Why this works:** Builders replaced roadmaps with betting tables for a reason: a roadmap is a queue that never says no, so everything stays half-promised. A betting table re-decides from evidence each cycle — and what it doesn't bet on it parks out loud, which is what keeps the queue honest.

**You're done when:** the ordered list exists, the gate check is recorded, and every parked row says why.

---

## Not loops: conversations and drills

Some of the highest-leverage engineering work isn't loop-shaped. Conversations end with a document in hand; drills need your real environment. No ledgers here — each card instead ends with something you can hold. This is also where a direction ledger's pursue verdicts land: the row's evidence, pasted into a spec interview, pre-mortem, or prototype brief.

### spec interview — decide before you build

```
I want to build {feature}. Interview me about it — one question at a time — covering behavior,
edge cases, what happens when it fails, and what done means. Keep going until nothing is ambiguous,
then write SPEC.md with what we decided and a short list of what we decided against. Don't write
any code yet.
```

**Slots:** `{feature}` — the thing you're about to ask for, in your own words.

A conversation, not a loop — you end with SPEC.md; build against it in a fresh session. Engineers call this writing a spec — requirements before code: the cheapest place to fix a design mistake is before it's built. **Done when** SPEC.md exists and you can't think of a question about the feature it doesn't answer.

### pre-mortem — list the failures before they exist

```
We're about to build {feature}. Assume it shipped and went wrong. List the ways: bad input, empty
states, {key dependency} down, a user quitting mid-flow, two users at once. For each, say what the
design must do about it. Write EDGECASES.md — I'll build against it.
```

**Slots:** `{feature}` — what you're about to build. `{key dependency}` — whatever it can't work without: the database, the payment API.

A conversation, not a loop. Engineers call this a pre-mortem — naming the failure modes before building is ten times cheaper than discovering them after. **Done when** EDGECASES.md lists every failure you'd be embarrassed to discover live, each with a design answer.

### restore drill — prove your backups are real

**Needs your real environment** — run it where your actual data lives, against a scratch copy, never production.

```
Walk me through a restore drill for {datastore}: take a real backup now, restore it into a scratch
environment, point a copy of the app at it, and run the latest migration against it. Narrate each
step, write the exact commands into RUNBOOK.md, and stop before anything touches production data.
```

**Slots:** `{datastore}` — whatever holds your data: your Postgres/Supabase database, or the app's .sqlite file.

A backup you've never restored is a rumor. Engineers call this disaster recovery — and they rehearse it before they need it. **Done when** a copy of the app runs correctly against the restored data and RUNBOOK.md holds every command you'd need to do it again under stress.

### release-and-rollback drill — prove you can go backward

**Needs your real deploy target.**

```
Rehearse a rollback with me on {deploy target}: record exactly what's running now (tag or note the
version), ship one trivial visible change, verify it, then roll back to the recorded version and
verify that. Write the exact commands into RUNBOOK.md as we go.
```

**Slots:** `{deploy target}` — wherever the app runs: Vercel, Railway, a VPS.

Engineers call this a rollback plan — the moment you need one is the worst moment to invent one. **Done when** you watched the old version serving again and RUNBOOK.md holds the exact commands that got you there and back.

---

The names are the point. Once you know the practice is called *continuous integration*, *dependency hygiene*, *dark data*, *jobs-to-be-done*, or *working backwards*, you can search it, ask for it, and notice when it's missing. And when you'd rather be told where to start than browse: tell a fresh session "read skills/tend/SKILL.md or skills/graft/SKILL.md and follow it" — each SKILL.md diagnoses your codebase and hands you these prompts pre-filled with its evidence. Loop patterns live in each skill's [LOOPS.md](LOOPS.md) and their cards mirror them — edit there first; the conventions both skills obey — ledgers, backlogs, the burning-platform gate, harvest, control phrases — live in [SHARED.md](SHARED.md). The conversation and drill cards live only here.
