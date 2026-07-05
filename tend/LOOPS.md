# Loop patterns

Raw material for issue generation — instantiate, combine, or adapt. Each pattern gives a phase shape, a ledger, a done-when, a prompt template with `{slots}` to fill from the diagnosis, and a **Teaches** line — the practice's industry name, so issues hand the user vocabulary along with work. Templates are **standalone** ([PROMPTS.md](PROMPTS.md) mirrors them verbatim for browsing). A completion criterion must stay exhaustive when instantiated ("every row", "zero call sites") — never soften it to "when finished". A numeric done-when hands to `/goal` verbatim; a long run rides `/loop`, each pass resuming from the ledger.

## inventory–story–test–fix–retest

The root pattern: build an exhaustive ledger of what exists, encode expected behavior, then verify it top to bottom. Fits: unfamiliar or untrusted codebases; any issue where the real problem is *nobody knows what this does*.

Phases: inventory every `{item}` from the code (done: a second full pass adds no row) → per item, expected behavior derived from the code → test every item, log every mismatch, fix nothing → fix per row, commit per row → retest touched rows until every row reads `pass`.

Ledger: `item | expected behavior | test result | errors | fix commit | retest`

```
Go over every {item — screen, endpoint, command} in this app. Ledger ledgers/INVENTORY.md: item | expected
behavior | test result | errors | fix commit | retest. First pass: record each item's expected
behavior from what the code actually does — no testing, no fixing; do a second full pass and report
when it adds no rows. Then test every row, logging mismatches without fixing; then fix and commit
per row; retest until every row reads pass.
```

Teaches: characterization — before you can improve a system you must write down what it actually does; the inventory turns "I think it works" into a list you can check.

## claim-vs-reality diff

Two extractions and a diff: what the `{claims source}` says vs what the code does. Fits: L1↔L2 drift. Three finding types: claimed-not-implemented, implemented-not-documented, implemented-differently. Per finding, one resolution: fix code, fix docs, or deprecate. Done: re-running the diff produces an empty report.

```
Extract every claim {claims source, e.g. README.md} makes about what this app does and check each
against the code; also list what the code does that the docs never mention. Ledger ledgers/CLAIMS.md:
claim | where claimed | what the code does | type (claimed-not-implemented / implemented-not-documented /
implemented-differently) | resolution | commit | recheck. Finish the whole diff before resolving
anything; then per row fix the code, fix the docs, or deprecate — one commit each, rechecking the
row after its fix. Done when re-running the full diff finds nothing.
```

Teaches: documentation drift — a README that lies is worse than none; every reader, including the AI next session, builds on the lie.

## negative-space matrix

Enumerate what *isn't* handled: per `{item}`, rows for invalid input, empty data, failure of `{dependency}`, double-submit, mid-flow interruption, permission denied. Probe each, fix nothing until every row has an actual. Done: every row passes — a deliberate failure state (a good error message) is a pass; a stack trace isn't. The outside-in twin of the silence audit: this probes whether the app responds gracefully; that probes whether anyone finds out.

```
For every {feature or endpoint} in this app, probe the cases it does NOT handle: invalid input,
empty data, {key dependency} down, double-submit, mid-flow interruption, permission denied.
Probe a local run with test keys and data — never the live deployment; simulate dependency
failures rather than causing them. Ledger ledgers/NEGSPACE.md: item | case | actual | verdict | fix commit |
retest. Fill every actual before fixing anything — a clear error message passes; a stack trace or a
silent wrong result fails. Then fix row by row. Done when every row reads pass.
```

Teaches: negative testing — the happy path is the demo, the failure paths are the product; users live off the happy path more than anyone plans for.

## journey walk

Trace `{goal a user is trying to accomplish}` end to end — first click to final result — logging every step, wait, dead end, and confusion point with a friction score. Fits: features pass individually but the product feels broken; the bugs live at the seams. Done: the journey completes with no dead end and its worst step is fixed or explicitly accepted.

```
Act as a first-time user trying to {goal}: start the app locally — never the live deployment —
and begin at {entry point}, following only what the interface suggests — don't read the code
first — until {end state}. No browser tool? Recruit me as the hands: tell me where to click and
record what I report. Ledger ledgers/JOURNEY.md: step | expected | actual | friction 0-3 | fix commit |
re-walk. Score every wait, dead end, and moment you had to guess; fix nothing mid-walk. Then fix
worst-first, one commit each, re-walking the entire journey after each fix. Done when the journey
completes with no dead end and its worst step is fixed or explicitly accepted.
```

Teaches: end-to-end journeys — features pass alone and fail together; the product is the path between features, and the bugs live at the seams.

## deletion sweep

Ask everywhere: what breaks if `{module}` goes away? Classify every module dead / healthy / god. Delete the dead (full test run after each deletion, commit per deletion); plan — don't execute — splits for the gods. A dead module that is feature-shaped — an exporter, generator, artifact writer — is a capability-reach row first: verdict it before deleting it. Done: zero dead rows; every god row has a plan or a recorded reason to stay.

```
For every module in {scope}, answer: what breaks if this goes away? Trace real inbound references —
imports, dynamic imports, string references — not guesses. Ledger ledgers/DEADWOOD.md: module | inbound
references | class (dead / healthy / god) | action | commit | test run. Classify everything before
deleting anything; then delete each dead module — full test run after every deletion, one commit
per deletion. For god modules, write a split plan but don't execute it. Done at zero dead rows and
every god row holding a plan or a recorded reason to stay.
```

Teaches: dead-code elimination — unused code isn't free: it's text your AI rereads, your tests skip, and your next bug hides behind.

## canonicalization

One concern, several implementations → pick a winner with reasons, enumerate every losing call site *first*, migrate them all under tests, then lock the rule into `CLAUDE.md` or lint. Done: the losing pattern has zero call sites and the lock is recorded.

```
This codebase does {concern} several different ways. Pick the winner with reasons. Ledger ledgers/CANON.md:
losing call site | file | migrated commit | tests green. Enumerate every losing call site BEFORE
migrating any; then migrate them all under tests, committing as you go. At zero losing call sites,
add the one-line rule to CLAUDE.md or a lint rule so the old way can't creep back. Done at zero call sites
and the lock recorded.
```

Teaches: canonicalization, one way to do each thing — every second way to do the same job doubles the ways the next change can go wrong.

## cold-start rehearsal

Rehearse from nothing: inventory every prerequisite the code consumes — env vars, services, runtime versions, seed data — then get the app running from a fresh clone in a clean environment, logging every stumble verbatim and fixing nothing; then encode each prerequisite into the repo, automation (`.env.example`, lockfile, setup script) before prose, and re-rehearse from scratch. Fits: env reads that no `.env.example` or README lists; a missing or stale lockfile; README run steps naming commands or files that don't exist; localhost services with no setup file. Done: a fresh clone in a clean environment reaches a running app with zero undocumented steps.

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

Teaches: reproducible environments — if the app only runs on your machine, you own a machine, not software; every setup step lives in the repo, as automation before prose.

## dependency triage

Make the dependency list a decision: inventory every declared dependency — usage, installed vs latest, advisories — classify each unused / vulnerable / stale / healthy fixing nothing, then act in class order, one dependency at a time with the fullest check the repo has per row; majors get a changelog read and a written plan, never a blind bump. Usage means imports *plus* config files, manifest scripts, and tool configs — types and build tooling are used without ever being imported. Fits: open advisories from `npm audit` / `pip-audit`; packages whole majors behind; manifest entries nothing uses; lockfile missing or months staler than the manifest. Done: zero unused; every advisory at or above the floor fixed or carrying its reason in-row; fresh scans add no rows.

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

Teaches: dependency hygiene — every dependency you don't update is a decision someone else will eventually make for you, usually a security disclosure at the worst time.

## story-driven coverage climb

The coverage report is the worklist; expected behavior is the spec. Rank files by importance × lack of coverage; write tests that assert behavior, not lines. New tests on old code expose bugs — each becomes a ledger row with its own fix. Done: every core file above `{threshold}` and every exposed bug's row reads `pass`.

```
Run {coverage command} for {scope} and rank files by how much the app depends on them × how little
coverage they have — core logic outranks glue. Ledger ledgers/COVERAGE.md: file | behavior under test |
before | after | bug exposed | fix commit | retest. Write tests that assert what the code should do,
never tests that merely touch lines; when a test on old code exposes a real bug, give it its own row
and its own fix commit. Done when every core file exceeds {threshold} and every bug row reads pass.
```

Teaches: test coverage — tests are executable memory; they let you change code you no longer remember without re-understanding it first.

## budget descent

Convert felt slowness into a number: per `{journey}`, name the metric a user feels, measure a reproducible baseline, set a target. Optimize the worst offender, re-measuring after every change until under budget; then guard the number in CI. Done: every budget under target and enforced.

```
For {journey}, name the number a user actually feels — load time, time-to-result, payload size.
Measure it {N} times with {measure method}; the median is your baseline. Ledger ledgers/BUDGET.md: metric |
baseline | target | change | measured after | guarded in CI. Optimize only the current worst offender,
re-measure after every change, and stop at budget — never optimize what you haven't measured. Then
add a CI check that fails on regression. Done when every budget is under target and guarded.
```

Teaches: performance budgets — "feels slow" can't be fixed, 900 milliseconds can; convert the feeling into a number, then make CI defend it.

## tripwire installation

Install the place guards live: inventory every check the repo can run — test, typecheck, lint, build — repair each to green locally, wire them into CI on push, then trip each wire with one deliberate defect on a branch and watch it go red. Where a category has no command, add the smallest viable one — a single smoke test counts; real suites are the coverage climb's job. Fits: no CI config while the manifest defines check commands; CI that never invokes the defined checks; fix-the-fix chains landing directly on main; a suite currently red. Done: every check green in CI on main and each witnessed red once on a planted defect.

```
Set up CI for this repo. Ledger ledgers/GATE.md: check | command | local result | CI wired | tripped red |
commit. No remote yet? Stop and ask me where to host and whether it must be private before pushing
anything. Inventory every check the repo can run (test, typecheck, lint, build); where a category
has no command, add the smallest viable one — a single smoke test counts; real suites are the
coverage climb's job. Make each pass locally, wire them into {CI system, e.g. GitHub Actions} on
every push, then prove each wire trips: one deliberate defect per check on a branch, watch it go
red, revert it. Done only when every check is green on main AND each has been seen to fail once.
```

Teaches: continuous integration — a check that doesn't run automatically will stop running, and a gate never seen to fail is decoration, not protection.

## silence audit

Census the error handling from inside: inventory every handler site — catch/except blocks, rejection callbacks, external calls with no failure branch — classify each by disposal (unhandled / swallowed / logged-and-lost / surfaced / reported), then fix in blast-radius order, money and data paths first, until every failure reaches a log a human actually reads or a message the user sees; force each fixed site's failure once, simulated in a dev run, and watch it land. The inside-out twin of the negative-space matrix: that probes whether the app responds gracefully; this proves anyone finds out. Fits: swallow-only handlers in double digits (`catch {}`, `except: pass`, `.catch(() => {})`); success returned after a caught failure; no global error handler registered. Done: every row reads surfaced or reported and every forced failure was observed landing where its row says.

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

Teaches: observability — a swallowed failure still happens; you've just agreed to learn about it from your users.

## regression ratchet

Mine history for unguarded fixes: list the last `{n}` fix commits, revert-probe each on a scratch branch to learn guarded or unguarded, then per unguarded row add the guard that makes the bug loud — a test that fails on the reverted code and passes on the fix, or a validation or lint rule where a test can't reach — committed on the working branch, fails-on-revert verified. Lock the habit into `CLAUDE.md`: no bugfix without its failing-first test. Fits: high fix-share in `git log -i --grep=fix`; the same files recurring across 3+ fix commits; reverts present; fix commits touching zero test files. Done: every mined fix guarded — or recorded unrevertable with its reason — and the rule stored.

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

Teaches: regression testing — a fix without a test closes the instance and schedules the recurrence; the test turns a one-time fix into a permanent fact about the system.

## sweep–triage–fix–resweep

Subagent audits `{scope}` directory by directory — injection, auth bypass, unvalidated input, secrets, unsafe deserialization — compiled and ranked by what user trust each finding breaks. Fix in severity order, one finding per commit. Done: every finding at or above the severity floor reads clean on re-audit and a fresh full sweep adds no rows.

```
Audit {scope} directory by directory for injection, auth bypass, unvalidated input, committed
secrets, and unsafe deserialization; for secrets, scan full git history too (git log -p). Ledger
ledgers/SECURITY.md: finding | file | severity | user trust broken | fix commit | re-audit. Compile and rank
the complete list before fixing anything; then fix in severity order, one finding per commit,
re-auditing each. A key git history has ever seen is burned: rotate it at the provider first —
deleting the file is theater. Done when everything at or above {severity floor} reads clean and a
fresh full sweep adds no rows.
```

Teaches: security auditing, run on a calendar — attackers don't file bug reports; the sweep is how you hear about a hole before someone walks through it.

**Direction patterns.** The next three read the ladder up — surplus, not friction — and end in a **classified ledger**, not commits: every flagged row (dark, gated or orphaned, pinned) classified, its intent read from the repo. They never build, delete, or unpin anything; the finished ledger is the deliverable — verdicts on its rows come after, never in-loop.

## dark-data census

Trace every stored value to a user's eyes: inventory everything the app stores or computes — schema fields, derived totals, relationships, kept history — trace read paths, classify surfaced / internal / dark with file evidence, and read each dark value's intent from git history, comments, and flags. This loop deletes nothing. Fits: data models that outgrew their screens; deletes that are forever while the rows sit in a history table; forms re-collecting what a populated column already holds. Done: every value classified with evidence (a second full pass adds no rows) and every dark row holding its intent — nothing built.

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

Teaches: dark data — every value stored but never shown is a feature you already paid for and forgot to ship; surfacing beats greenfield.

## capability-reach diff

The census's dual — verbs, not nouns: inventory every operation the backend exposes — routes, mutations, commands, public service methods, exports and artifact writers — record each one's user path and gate (none / auth / admin / flag-off / unrouted), classify reachable / gated / orphaned, and read intent from guards and history. Referenced is not reachable: the router's import keeps a route alive for the deletion sweep while no screen lets a user invoke it. Fits: backends the AI grew ahead of the UI; an export with no import; README or in-app copy telling users to hand-carry an app-produced value into another tool; an implemented-not-documented finding from a claim-vs-reality diff, when no user path exists — verdict before documenting or deprecating. Done: every operation inventoried (a second full pass adds no rows) and every gated or orphaned row holding its intent — nothing built, no gate opened.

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

Teaches: product discovery — a capability no user can reach doesn't exist for them; the cheapest item on any roadmap is one the backend already does.

## headroom audit

The write-side twin of the census's read-side trace: inventory every declared value-space — enums, state fields, vocabulary columns, flags, config knobs — grep declared vs actually constructed, note what pins each dimension to one value (`currency='USD'` everywhere, `tenant_id=1`), and read intent from flags, comments, ADRs, and history. A pinned dimension can be fully surfaced and fully reachable — only the declared-vs-constructed grep finds it. Fits: the one-field-away features (multi-tenant, multi-currency, roles, plans); speculative generality never cashed in. Done: every declared space inventoried (a second full pass adds no rows) and every pinned row holding its intent — nothing built, unpinned, or pruned.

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

Teaches: speculative generality — headroom you never cash in is a cost you pay anyway; every pinned dimension is your next feature or your next deletion, and only a verdict says which.

## harvest

Lives in [SHARED.md](SHARED.md) — single source, shared with graft. Runs at the end of every session, whatever ran.
