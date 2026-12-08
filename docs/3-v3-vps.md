# v3: built for many people (November 2026 →)

> **Status:** current.

## The goal

Keep v2's best property, one database as the single source of truth with no extra moving parts, and remove every assumption that there's only one person. Four rules run through the whole design:

- **One home per fact.** An application's state lives in one row. Every number is computed from events, never stored beside them.
- **The database enforces isolation.** Code that forgets a `WHERE user_id = …` still gets nothing back.
- **A lease protects only work that happens outside a transaction.** Anything that is one SQL statement needs no lease.
- **Pay the network once per operation.** A claim is one statement, and a page load is one query, not a loop.

v3 reshaped v2's database in stages rather than starting over. First the existing tables were hardened (roles, row-level security, timeouts). Then they got a spine (an events log, fenced leases, one writer of state). Then they were reshaped (the application row became the queue, and forms became rows). The old tables stayed readable until the new ones had a week of clean events behind them. The new server was rehearsed with made-up data and practice pages first, and real data moved onto it once, at the end.

## Where things run

```mermaid
flowchart LR
    subgraph VPS["One US VPS (Hetzner, Ashburn)"]
        WEB["Web<br/>API · review app · site"]
        PIPE["Pipeline<br/>source · label · match · plan"]
        W1["Worker 1 · one Chrome<br/>express lane · lanes · learn lane"]
        W2["Worker 2 · one Chrome<br/>express lane · lanes · learn lane"]
        MAINT["Maintenance<br/>sweeps · retention · deletion"]
    end

    PG[("Managed Postgres (Render)<br/>same metro as the VPS<br/>tenant · catalog · log")]
    R2[("Object storage (R2)<br/>screenshots · recordings")]
    AI["Claude API"]
    ATS["Job application sites"]
    EXT["Chrome extension<br/>in each person's browser"]

    WEB <--> PG
    PIPE <--> PG
    W1 <--> PG
    W2 <--> PG
    MAINT <--> PG
    PIPE <--> AI
    W1 <--> AI
    W2 <--> AI
    W1 --> R2
    W2 --> R2
    WEB -- "15-min signed links" --> R2
    W1 <--> ATS
    W2 <--> ATS
    WEB <-- "HTTPS" --> EXT
    EXT -- "sends the application" --> ATS
```

**Why this split:** the database is the one piece where I want backups and point-in-time recovery handled by someone else. Render's managed Postgres was the cheapest option with recovery when I compared prices on 2026-11-02. Everything else is stateless and runs on one VPS, where a 2 GB Chrome doesn't cost a premium. The database and the VPS sit in the same metro, so a round trip costs 1–2 ms instead of the ~70 ms a cross-country hop would. That matters because a fill touches the database many times.

Services reach the database over its public address with full certificate checks (`sslmode=verify-full`), behind an allow-list of the VPS's address. Each process has a small pool (web 5, each worker 3–4, each pipeline service 2) plus one dedicated connection outside the pool for notifications. Timeouts are set per role, so a stuck statement or a transaction left open is cut off by the database itself.

## 1. The life of one application

An application is one person and one job. It moves through 14 states, and exactly one function is allowed to change them.

```mermaid
stateDiagram-v2
    [*] --> pending_plan: match
    pending_plan --> needs_input: a required fact is missing
    needs_input --> pending_plan: the person answers
    pending_plan --> pending_fill: every required answer planned
    pending_fill --> filling: worker claims it
    filling --> ready_for_review: all checks pass
    filling --> pending_fill: one automatic refill, or a control the board can't drive yet
    filling --> pending_plan: a new required question appeared
    filling --> fill_failed: second failed check, or two stalls
    filling --> expired: posting closed
    ready_for_review --> approved
    ready_for_review --> skipped
    ready_for_review --> pending_fill: the person flags the fill
    approved --> submitting: extension starts the send
    approved --> ready_for_review: form changed since review
    submitting --> submitted
    submitting --> submit_failed
    submitting --> submit_ambiguous
    submit_ambiguous --> submitted: the person confirms it went
    submit_ambiguous --> approved: the person says it did not
    submitted --> no_response: 30 days with no update
```

1. **Source** pulls each board's postings hourly. Every posting gets a canonical job key in the same transaction that inserts it, so one job seen on two boards can never become two applications.
2. **Label** attaches labels from a fixed set to each posting, many postings per model call.
3. **Match** is a SQL join: a job matches a person when every category the job has labels in shares a label with them. Each match inserts one application, unique on person and canonical job.
4. **Plan** turns every question on the form into an answer *before any browser opens* (section 5). A required question nobody can answer becomes `needs_input`, and the card lists every such question at once.
5. **Fill** replays the plan in a browser, and independent checks decide whether the result is shown (sections 6–7).
6. **Review** is the person's: edit, approve, skip, or flag a bad fill.
7. **Submit** happens in the person's own Chrome (section 8).
8. **Outcomes**: the person marks responses, interviews and offers on the card. Thirty days of silence closes it as `no_response`.

Two things can pull applications off this path for a while. When a board is frozen for repair (see [the learning page](4-learning-boards.md#5-repair)), its applications in `needs_input`, `ready_for_review` and `approved` go back to `pending_fill` with a second look requested once it's fixed. And `expired` isn't a final verdict on the job: a posting is closed for everyone only when two independent signals agree it's gone, and it's re-checked after 3 and 14 days, because a live job must never be hidden for good.

## 2. The application row is the queue

v2 had a separate table of work requests beside the applications, and the two could disagree. In v3 there's no work table: an application's state *is* its place in the queue. A worker claims the next fillable application in one statement:

```sql
UPDATE tenant.applications a
   SET state            = 'filling',
       lease_epoch      = a.lease_epoch + 1,
       lease_expires_at = now() + interval '90 seconds',
       worker_id        = $1,
       boot_id          = $2,
       stalls           = a.stalls + (a.state = 'filling')::int
 WHERE a.application_id = (
   SELECT c.application_id
     FROM tenant.applications c
     JOIN catalog.ats_families f USING (ats_family)
    WHERE (c.state = 'pending_fill'
           OR (c.state = 'filling' AND c.lease_expires_at < now()))
      AND f.state IN ('probation', 'graduated', 'canary')
      AND f.active_version >= c.min_playbook_version
      AND c.stalls < 2
    ORDER BY c.priority, <the person's last fill time>, c.created_at
    FOR UPDATE OF c SKIP LOCKED
    LIMIT 1)
RETURNING a.application_id, a.lease_epoch;
```

A few properties fall out of that one statement:

- **Waiting on a board is a join, not a state.** An application on a board Demp hasn't learned yet just sits in `pending_fill`. It becomes claimable the moment its board is good enough, with no "release" step to race against. Freezing a broken board is one row write on the board, and every application on it stops being claimable at once.
- **Fairness.** Priority first, then the person who was filled least recently, then arrival. Nobody's batch of 200 starves anyone else's 3.
- **Crash recovery is built into the claim.** The claim takes expired leases itself, so a dead worker's application is picked up after one lease length, with no separate sweep in the way.
- **Per-board cap.** At most two lanes fill on any one job board at once. Two concurrent claims could each count one running fill and both proceed, so an advisory lock around the claim keeps the cap exact across both workers.

**Lanes.** Each worker runs one long-lived Chrome, and a lane is one isolated browser session inside it, opened fresh for one fill and thrown away after, so no cookie, sign-in or saved form value carries from one person's application to another's. Each worker keeps an **express lane** that only takes work a person asked for (answering a question, flagging a fill, Re-fill), so a press starts within seconds even while every other lane is in the middle of a long background fill. Learning has its own lane on each worker, so it never takes a person's slot.

**Stopping.** Putting an application away stops its fill at the next step, and the partial work is discarded. A send that has already moved to `submitting` is never stopped.

### Leases, heartbeats and fencing

| Work | Row that holds the lease | Lease | Heartbeat |
|---|---|---|---|
| Fill an application | the application | 90 s | every 40 s |
| Explore a form | the posting's form | 16 min | every 60 s |
| Learn or repair a board | the board | 16 min | every 60 s |
| Label a bundle, resolve questions, draft text | the row being worked | 2 min | none |
| Plan answers | none: one rerun-safe transaction | — | — |

- **Fence on an epoch, not a name.** `lease_epoch` goes up by one on every claim, and every write a worker makes carries `AND lease_epoch = $n`. A worker that paused past its expiry and woke up finds zero rows updated, stops, and writes nothing. A restarted worker reusing its old name can't pass either.
- **A heartbeat proves the process is alive, not that the task moves.** Every fill also has a 10-minute ceiling, after which the worker gives up on its own.
- **Stalls are counted at claim.** Taking over an expired lease adds a stall, and two stalls send the application to `fill_failed` instead of letting it kill lanes forever.
- **Reboots aren't stalls.** On start, a worker releases everything held under its previous boot id without counting it against the applications. Worker ids include the box, so one box restarting never releases another's work.

## 3. Events instead of polling

```mermaid
sequenceDiagram
    participant U as Person (review app)
    participant W as Web
    participant DB as Postgres
    participant L as Worker lane
    U->>W: flag a fill
    W->>DB: BEGIN · guarded state change + event · NOTIFY (id only) · COMMIT
    DB-->>L: notification (delivered on commit)
    L->>DB: claim (SKIP LOCKED)
    L->>L: fill in an isolated browser session
    L->>DB: BEGIN · fenced state change + event · NOTIFY (id only) · COMMIT
    DB-->>W: notification
    W-->>U: "this card changed" → app re-fetches
```

Postgres `LISTEN/NOTIFY` replaced v2's one-second loops. A notification carries at most an id, and the rows themselves are the queue. Notifications are sent inside the transaction that made the change, so they fire only if it commits, and a listener never hears about a row it can't see yet. Each process keeps one listening connection outside its pool (a transaction pooler in between would silently stop delivering them) and wakes its idle lanes in memory. A start-up check, a slow poll and a maintenance sweep every 5 minutes cover any notification that got lost.

## 4. One writer of state, and every number from events

All state changes go through one function. It runs a guarded `UPDATE` and inserts the matching event in the same transaction:

- **Workers** hold a lease, so their writes are guarded by `AND lease_epoch = $n`.
- **People, the extension and the planner** hold no lease, so their writes are guarded by `AND state = $expected`.

Either way, zero rows updated means the writer lost the race. It writes no event and stops. The allowed state pairs live in one constant that a CI test walks, and a second check confirms that no code outside that function writes the state column.

Everything runs at `READ COMMITTED`. Guarded updates and unique constraints give the guarantees v2 had asked `SERIALIZABLE` for, without the retry loops.

**The events table is the only history.** It's insert-only (no service can update or delete a row), partitioned by month so retention is dropping a partition, and holds ids, verdicts and error classes, never an answer or a profile value. Each failure carries exactly one error class from a lookup table, with a precedence order so a bot wall that surfaces as a timeout lands in one bucket, not either. Model calls get their own table: role, model, prompt version, tokens, cost, and any later correction.

**Nothing is counted in a stored counter.** The sidebar's lists ("Ready to review", "Needs your answer", …) are one `GROUP BY` over applications with an index on person and state. v2 had kept them in a stored table with a single writer process. That table and its writer are gone. Per-board fill rates, a board's probation record and its repair triggers are all computed from events as well. If a view ever gets slow, one rollup job with a checkpoint becomes the only writer of its summary.

## 5. Planning happens before the fill

In v2, a fill read the form, decided answers and typed them, all inside one browser session. In v3, a form is stored as rows, one per question, and planning is mostly a join:

```mermaid
flowchart LR
    F["form_fields<br/>one row per question"] --> Q["question_facts<br/>which fact answers<br/>this question"]
    Q --> P["profile_facts<br/>the person's value"]
    P --> A["application_answers<br/>the plan the card shows<br/>and the extension replays"]
```

- **A question is mapped to a fact once, for everyone.** The first time Demp sees "Will you now or in the future require sponsorship?", it's mapped to a fact, with its polarity, because a look-alike question can mean the opposite. Every later person's plan fills from that mapping with no model call. High-stakes mappings (work authorization, sponsorship, pay, start date) are used only once they're verified.
- **Unresolved questions are cleared by cause.** A question nobody has mapped goes to a resolver, 50 distinct questions per model call across all users. Free text goes to a drafter grounded in the person's profile. A mapping whose fact the person hasn't given becomes one question to them, and their answer fills every waiting application at once.
- **Fixed rules run first.** Legal and screening questions are answered by deterministic rules before any model sees them.
- **Options are mapped, never guessed.** If no option on the form is close to the planned answer, the application goes to `needs_input`.
- **Conditional questions are planned too.** Children whose parent's planned answer reveals them are inserted round by round, capped at five rounds.
- **Where the form comes from:** the board's own data where it publishes the form, then fields saved from an earlier fill, then an **explorer**. The explorer runs only when two or more people have matched a posting. It applies as the practice applicant, flips one answer at a time to find conditional questions, and never reaches the send step.
- **Stale plans are caught.** Each application records which form version and profile version it was planned from. A profile edit or a changed form re-plans only the affected rows, and keeps anything the person typed themselves.

**Workers never read the profile.** A fill worker reads planned answers only for an application it holds a live lease on. A compromised worker can reach only plans it has leased, and each claim leaves an event.

## 6. One fill engine for every board

v2 had separate hand-written fillers for Greenhouse, Lever and Ashby, plus a self-taught engine for everything else, Workday included. v3 has one engine. It reads the live page, finds each box again by its question before every action, fills through shared handlers for each kind of widget, and waits on the page's own network replies instead of fixed sleeps. Each board's quirks are data, stored as versioned board notes, not code. **[How Demp fills and learns a job board](4-learning-boards.md)** covers the engine and the learner in detail.

The rules that matter most from the outside:

- **Real input only.** Every value goes in through real keyboard and mouse input. A value set by script can look right on screen while the page's own state never hears about it.
- **A fill can't send.** It never clicks a send control and never presses Enter in a box. On top of that, requests to the board's send address are refused at the network layer for the whole fill. A fill in which the page tried to send anyway ends as a failure that outranks every other outcome.
- **Every fill is a run.** Each attempt is a `fill_runs` row tying its screenshots, check verdicts and error class to one id.

## 7. Three checks before a person sees a fill

Each check reads the filled form a different way:

1. **Read-back:** every planned box, read back from the page.
2. **Second look:** the same boxes read through the browser's accessibility tree, which sees custom widgets whose value isn't in the HTML.
3. **What the send would carry:** the request the page would send, compared with the plan. This is the only check that catches a value the page shows but won't send.

Read-back and second look must both pass for `ready_for_review`. A failure gets one automatic refill, then `fill_failed` with the failing check and box named. The third check started out flagging only: a mismatch flags the card and counts against the board, and it joins the gate once its false-alarm rate is known. On top of these, a cheap model looks at screenshots of every fill on a board still in probation and a sample of the rest. It's told **whether** each box was answered, never **what** the answer was, so no personal value reaches that call. A failure there on a trusted board starts the repair loop.

A check that couldn't run never counts as a pass. Each check is graded against known-good fills broken on purpose: a skipped box, two answers swapped, the neighbouring option, a cleared value, a dropped upload, a value set by script. A kind of mistake no check catches needs a new check, not a looser threshold.

## 8. Submit runs in the person's Chrome

Filling runs on servers. Sending runs in the person's own browser, through an extension, on every board:

1. The extension receives the approved plan with an idempotency key.
2. It opens the posting and replays the plan in the person's own tab.
3. **Drift check:** it compares the questions on the live page with the form version the plan was made from. A new or changed required question stops the send and returns the card to the person.
4. It runs the read-back and second-look checks locally, records `submitting`, and only then clicks Send.
5. A confirmation page gives `submitted`, and an error page gives `submit_failed`. Neither before the timeout gives `submit_ambiguous`, which goes to a manual check list and is **never retried automatically**, because a false "it failed" means a duplicate application.

The unique key on person and canonical job, plus the idempotency key, reject any second send at the database. A person can also ask for **Fill & open for me**, which fills the form in their Chrome and leaves the send to them.

## 9. Isolation and data protection

Every table lives in one of three schemas, and the schema decides who may touch it:

| Schema | Holds | Row-level security | Answers or profile values |
|---|---|---|---|
| `tenant` | rows owned by one person (applications, answers, profile, runs) | enabled and **forced** | allowed |
| `catalog` | shared knowledge (jobs, forms, boards, question mappings) | none | never |
| `log` | append-only history (events, model calls) | none, ids only | never |

Each service connects as its own non-owner role. No role on the VPS owns a table, because a table's owner skips row-level security without an error. Migrations run as the owner, from CI only.

| Role | Used by | Sees in `tenant` |
|---|---|---|
| `demp_web` | web | the signed-in person's rows only |
| `demp_pipeline` | source, label, match, plan | every person's rows, through a policy for this role |
| `demp_worker` | fill, explore, learn | applications waiting or filling, and answers only under a live lease. Never the profile |
| `demp_maint` | sweeps, retention, deletion | every person's rows |

The web role's policy doesn't trust a setting the app writes. It resolves the person from the signed-in session's token hash, through a function the web role can call but whose table it can't read, so a stolen database password alone impersonates nobody. The application's own queries still name their owner, and row-level security is the net under them. CI checks that every `tenant` table has row-level security enabled and forced, and that each role, acting as person A, gets zero of person B's rows.

- **Field encryption** (AES-256-GCM, key version stored beside the ciphertext) for sensitive profile facts and saved job-board sign-ins. The key isn't kept in the same file as the database address.
- **Secrets per process.** Each process receives only its own role's database address.
- **Model calls that see profile data** are logged in a separate `tenant` table and deleted with the person. Calls that see no profile data (labeling, question mapping, learning as the practice applicant) go to the shared log.
- **Deletion:** a person's rows cascade from their account, their storage prefix is deleted, and their id is cleared from the event history.

## 10. Files out of the database

Screenshots go to private object storage (Cloudflare R2) as WebP, about a tenth the size of a PNG. Each one is uploaded *before* its row is saved, so a row never points at a missing file, under a key that carries the person's prefix and the run id. The database keeps only the object key. The review app loads pictures through signed links that expire after 15 minutes.

**Retention follows the application, not a calendar:**
- kept while the application is unfinished
- review screenshots deleted 30 days after it's submitted or skipped
- the confirmation screenshot of a sent application kept for the life of the account
- an object with no matching run after 24 hours is left over from a crashed upload, and maintenance deletes it

## 11. Backups and recovery

Render's point-in-time recovery is the main backup. A weekly encrypted logical dump goes to R2 as a copy outside Render, and a timed restore drill runs each quarter.

## 12. Gates before anything ships

| Set | Gates changes to | Blocks when |
|---|---|---|
| Database checks: migrations, row-level security coverage, cross-tenant reads, worker scope, transitions, fencing, 20 parallel claims over 5 rows, planner rerun | any schema or store change | any check fails |
| Recorded fills per board, replayed offline | a board's notes | anything under 100% |
| Known-good fills broken on purpose | any check | the combined miss rate passes 2% |
| Question-to-answer cases, including look-alike pairs with opposite meanings | the planner and resolver | any high-stakes miss |
| Hand-labeled postings | the labeler | any category's wrong-label rate gets worse |
| End pages per board (confirmation, error, ambiguous) | the submit detector | any false confirmation |

The database checks run on every change against a throwaway Postgres, at no model cost. The sets scored by a model run only when a prompt, a model or the code under them changes. Every edit, flag and repair adds a case.

## What's measured

Four numbers sit at the top of the dashboard, and each is a query on the events table:

| Number | Definition |
|---|---|
| Touchless rate | matched applications that reach submit with no edit and no relearn |
| Silent error rate | sampled fills on trusted boards that the screenshot check fails after the automatic checks passed |
| Cost per submitted application | model calls plus compute, split by stage |
| Interview rate per application | always shown with counts |

## Known limits

- **Matching is only as good as the labels.** A fixed label set can't express everything a posting says, and a job that's never shown is a failure the person can't see. Recall is estimated from weekly near-miss samples (jobs rejected by exactly one category, shown to the person for a yes or no) and from the jobs people add themselves.
- **Submits need the person's browser.** Nothing is sent from a server, so an approved application waits until their Chrome is open.
- **Knowing where a board sends its form matters twice.** On a board whose notes don't say yet, the third check can't run, so a value set by script would get past the other two. The network block can't name that board's send request either, so a send made by the page's own script there (or one over a WebSocket) is stopped only by the engine never clicking Send.
- **A board can be stuck.** A board the learner can't learn waits for an admin, and so do its applications. An alert fires when the oldest blocked application passes 72 hours.
- **One VPS is one failure domain.** Applications wait safely in the database while it's down, but nothing fills.

## Numbers

| What | Value |
|---|---|
| Time from a press to its fill starting | `TBD after cutover` |
| Background fills per hour, both workers | `TBD after cutover` |
| Memory per lane | `TBD after cutover` |
| First-try fill success on trusted boards | `TBD after cutover` |
| Touchless rate | `TBD after cutover` |
| Silent error rate | `TBD after cutover` |
| Cost per submitted application | `TBD after cutover` |
| Combined miss rate of the three checks on broken-on-purpose fills | `TBD after cutover` |
| Database size after files moved out | `TBD after cutover` |
| Monthly hosting cost | `TBD after cutover` |
