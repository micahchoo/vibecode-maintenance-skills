# Divergence patterns

Raw material for divergence generation — instantiate, combine, or adapt. Each pattern gives a phase shape, a ledger, a done-when, a prompt template with `{slots}` to fill from the field walk, and a **Teaches** line — the practice's industry name, so divergences hand the user vocabulary along with possibility. Templates are **standalone** ([PROMPTS.md](PROMPTS.md) mirrors them verbatim for browsing). A completion criterion stays exhaustive when instantiated ("every exit", "every rule") — never soften it to "when finished".

Two families. **Discovery patterns** read one vantage exhaustively and end in a classified ledger — they build nothing, and their candidate rows feed DIVERGENCES.md. **Convergence patterns** take one divergence and end in a document or a probe verdict — they build at most a flagged thin slice on a branch, and never merge it. Every convergence run states its kill criterion before its first phase.

## journey-exit census

Discovery, vantage V1–V2. Trace every place a user leaves the app to finish the job: exports opened elsewhere, values copy-pasted, screenshots taken, emails composed by hand from app output, copy that says "download and…". Each exit is either the job's natural end or a feature the app stopped one step short of. Fits: apps whose output is visibly someone else's input; README or in-app copy narrating manual steps. Done: every journey walked to its true end — the job's end, not the app's — and every exit classified with evidence.

Ledger: `exit | journey & step | evidence (channel) | what finishes the job elsewhere | class (terminal / hand-carry / tool-switch) | candidate divergence`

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

Teaches: jobs-to-be-done — users hire the app for a job that continues after your last screen; every hand-carry is a feature request written in behavior instead of words.

## struggling-moment scan

Discovery, vantage V1. Mine the artifacts around the code for moments users struggle: issue trackers, support tickets, in-app apology copy ("this may take a while", "contact us to…"), workaround docs, TODO/FIXME that quote users, changelog entries that fix the same area repeatedly. Fits: any app with a reachable trail of user contact; the question "what would make someone switch away from us?". Done: every reachable artifact source swept and every struggle classified with evidence — demand read, nothing promised.

Ledger: `struggle | evidence (channel) | force (push of the problem / pull of a better way / anxiety / habit) | today's workaround | candidate divergence`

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

Teaches: demand-side thinking — people switch products at struggling moments, and the four forces (push, pull, anxiety, habit) name why they do or don't; a workaround is stronger evidence than a feature request.

## actor census

Discovery, vantage V3. Inventory every human the app's data and outcomes imply, against every human its screens serve. The report has a recipient, the change has an approver, the invoice has a payer — do they have a login, a view, a verb? Fits: single-player apps whose nouns are plural (team, client, org in the schema — tend's headroom finds these pinned; graft asks who the unpinned dimension would serve); output that is manifestly for someone other than the operator. Done: every implied actor rowed with evidence and classified — nothing built, no role added.

Ledger: `actor | implied by (evidence, channel) | served today (screen / export / nothing) | what they'd do in-app | class (operator / recipient / approver / absent) | candidate divergence`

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

Teaches: single-player to multiplayer — the highest-leverage actor is usually already in the room, receiving the app's output by email; serving them in-app turns a tool into the place the work happens.

## operator sweep

Discovery, vantage V4. Take the app's core nouns and verbs and apply the transformation operators to each: single→batch · manual→scheduled · private→shared · snapshot→history · reactive→proactive (alerts, suggestions) · consume→produce (API/webhooks out) · one-off→template · bespoke→self-serve. Most cells will be empty of demand — the sweep is systematic so the judgment can be. A cell earns a candidate only with evidence of pull; an operator firing on its own is `Speculative` at best. Fits: any app, quarterly; roadmaps that feel empty. Done: the full matrix filled, every pull-backed cell carrying its evidence, every empty cell honestly empty.

Ledger: `noun/verb | operator | exists already? | evidence of pull (channel) | leverage class | candidate divergence`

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

Teaches: systematic derivation — operators generate the option space so evidence can prune it; the sweep's discipline is that the matrix proposes and only pull promotes.

## policy-to-lever audit

Discovery, vantage V5. Find every rule the product decides that a user, plan, or admin could decide instead: hardcoded limits, fixed sequences, baked-in approval (or its absence), pricing and packaging constants, retention windows, notification logic. Distinct from tend's headroom audit: headroom finds dimensions *declared but pinned*; this finds rules *never modeled at all* — constants and control flow, not enum variants. Fits: B2B apps growing into teams and plans; "can we just change X for this customer" requests. Done: every rule inventoried with its hardcoded site, and every lever-worthy row carrying who'd set it and its leverage class.

Ledger: `rule | hardcoded at (evidence) | who'd set it instead (user / admin / plan) | leverage class | risk of levering | candidate divergence`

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

Teaches: leverage points — rules outrank parameters: a product whose rules users can set becomes infrastructure for their workflow instead of an opinion about it.

## pr-faq interview

Convergence. Take one divergence from DIVERGENCES.md and work backwards: interview the user one question at a time to write the press release and FAQ as if it shipped — the customer, the struggling moment, the announcement sentence, the hardest FAQ entries (the four risks: valuable? usable? feasible? viable?), the appetite (how much time this is worth, set before scoping), and the kill criteria carried forward from the divergence row. Fits: any Strong divergence before code; L4 divergences always — the wedge question ("what's the smallest version that stands alone?") is mandatory for them. Done: PRFAQ.md exists, no open question remains, and the divergence's Status reads `spec'd`.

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

Teaches: working backwards — writing the announcement first forces the customer and the claim to exist before the code does; appetite caps the bet so the idea has to fit the time, not the reverse.

## thin-slice probe

Convergence. Build the smallest demoable slice of one divergence — behind a flag, on a branch named for it — to test its riskiest assumption against the pre-declared kill criterion. First list the assumptions and mark the riskiest; the slice exists to kill or confirm that one, not to preview the feature. Fits: divergences whose PRFAQ left one load-bearing "we believe"; claim-to-test evidence that a slice can convert to repo evidence. Done: the assumption ledger is fully verdicted, the divergence's Status reads its verdict, and the branch is merged never — handed onward on `pursue`, deleted on `kill`.

Ledger: `assumption | riskiest? | probe | result | verdict (confirmed / killed / inconclusive)`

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

Teaches: the walking skeleton — a probe is an experiment wearing code, judged by a criterion set when nobody was attached; moving the kill criterion mid-probe is how feature factories are built one reasonable exception at a time.

## betting table

Convergence, meta. When several Strong divergences compete, rank the bets: leverage-per-cost first, then sequencing — which divergence, built first, makes others cheaper or unnecessary — then evidence freshness. Re-check the burning-platform gate against ISSUES.md before writing the order. Fits: a re-run of graft finding 3+ Strong rows; the user asking "which first". Done: DIVERGENCES.md carries an ordered bet list with one line of reasoning per rank, the gate check recorded, and everything below the line explicitly parked.

```
Read DIVERGENCES.md and ISSUES.md. First the gate: if any Strong tend issue, red suite, security
finding, or data-loss risk stands, the answer is "run tend first" — write that and stop. Otherwise
rank every Strong divergence: leverage class over blast radius first, then sequencing (does one
built first make others cheaper or moot?), then evidence freshness. Write the ordered bet list
into DIVERGENCES.md — one line of reasoning per rank, the gate check recorded, everything below
the cut parked with its reason. Change no Status except parks. Done when the list is written and
each parked row carries why.
```

Teaches: the betting table — a roadmap is a queue that never says no; a betting table re-decides from evidence each cycle, and what it doesn't bet on it parks out loud.

## harvest

Lives in [SHARED.md](SHARED.md) — single source, shared with tend. Runs at the end of every session, whatever ran.
