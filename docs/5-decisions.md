# Decision log

The major calls, oldest first. Each entry has what I chose, what I considered, and what it cost me.

---

### v1 · Descriptor labeling instead of vector retrieve-and-rerank
- **Chose:** label each listing once at ingest from a fixed vocabulary, and match by set intersection with hard constraints as gates.
- **Instead of:** pgvector retrieval with a bi-encoder, then a cross-encoder rerank per user.
- **Why:** the rerank's cost grew with listings × users. Labeling costs per listing, and a new user adds no model calls.
- **Cost:** a fixed vocabulary can't express everything an embedding can, so matching is only as good as the descriptors.

### v1 · Learn each form once instead of self-healing
- **Chose:** a model maps the form once onto a declarative schema, which replays as a deterministic script.
- **Instead of:** a self-healing design.
- **Why:** self-healing failures couldn't be reproduced. Learning once cut LLM spend about 8×.
- **Cost:** a learned script can go stale silently. Answered by invalidating on failure, not on a timer.

### v1 · Its own queue for learning
- **Chose:** fill workers park jobs on unfamiliar platforms, and a dedicated learner builds each script once and republishes the jobs.
- **Instead of:** a lease-based design.
- **Why:** over 30% faster, and one user's new platform becomes every later user's cached one.

### v1 → v2 · Start over small, alongside v1 (June 2026)
- **Chose:** keep v1 serving its users, and start a stripped-down single-user rebuild next to it.
- **Instead of:** adding to v1, or rebuilding it in place.
- **Why:** a free product with 25 users didn't need a distributed system, and a small version was easier to redesign one process at a time and test on my own applications.
- **Cost:** two codebases to keep alive for four months.

### v2 · Check for an embedded known form before learning (early Oct 2026)
- **Chose:** when a posting's URL isn't on a known board, inspect the page for an embedded form from an ATS Demp already handles (by driver or by playbook), run one trial fill with it as the practice applicant, and label the posting and its site with that ATS only if the trial is clean.
- **Instead of:** learning every unknown URL from scratch, or trusting the embed match without a trial.
- **Why:** many careers pages are a known ATS underneath, so recognizing one costs a page load, a replay and a cheap review instead of a full learning run. The trial is there because embedded forms are often tweaked.
- **Cost:** a failed trial is paid on top of the full learning that follows it. Only the first posting on a site pays the trial; later ones are labeled already.

### v2 · Prompt caching on every model call (early Oct 2026)
- **Chose:** mark the unchanging prefix of every Claude call (tool definitions, instructions) with a cache breakpoint.
- **Why:** a learning run is many calls in a row with the same prefix. After the first, each call pays full price only for the new page snapshot.

### v1 → v3 · Shut v1 down (mid-October 2026)
- **Chose:** turn v1 off and replace it with v3.
- **Why:** the rebuild was ready to take its place, and the distributed stack was the wrong size for a free product.

### v2 · No Kafka, no Redis: the database is the message bus
- **Chose:** one Postgres for jobs, work requests, leases and heartbeats.
- **Instead of:** Kafka for work, Redis for cache and locks.
- **Why:** a queue is a second system *beside* the database, not a replacement for it. A cache is where "one source of truth" dies. Revisit only with several consumers or a second stack.
- **Cost:** polling. v2 polled every second; v3 fixed that inside the same database with `LISTEN/NOTIFY`, and still has no queue or cache beside Postgres.

### v2 · Submit from the person's browser
- **Chose:** a Chrome extension sends the application from the person's own browser and connection.
- **Instead of:** submitting from the server that filled the form.
- **Why:** in a cloud test, submits from datacenter addresses were blocked 4 of 4 times. It also means the person sees exactly what's sent.
- **Cost:** a browser extension to build, ship and keep in step with the server.

### v2 · SERIALIZABLE for every multi-step write
- **Chose:** at the time, strict isolation with automatic retries.
- **Why:** SQLite had given "one writer at a time" for free, and I didn't want to lose that guarantee in the move to Postgres.
- **In hindsight:** too cautious. A queue claim doesn't need it, and with many workers it means retry storms. v3 dropped it entirely.

### v2 · Screenshots in the database
- **Chose:** at the time, PNGs in a table, so a backup is everything and there's one less vendor.
- **In hindsight:** screenshots were 78% of the database within two weeks of one person. v3 moved them to object storage.

### v2 → v3 · Don't ship v2 to Render
- **Chose:** redesign before hosting.
- **Why:** a global fill lock, one-second polling, files in rows, and one shared browser would all have moved to Render unchanged. Hosting fixes none of them.
- **Cost:** about two weeks of hosting groundwork set aside, though most of it (accounts, container image, AI through the API) carried into v3.

### v3 · Managed database, everything else on one VPS
- **Chose:** Render Postgres ($6/month with 3-day point-in-time recovery when I compared on 2026-11-02) plus one US VPS (Hetzner, Ashburn) for everything else, in the same metro as the database.
- **Instead of:** everything on Render (~$240/month sized for Chrome), everything on AWS, or other managed databases ($15–$125/month with recovery).
- **Why:** the database is the one thing I want someone else to back up. Everything else is stateless, and Chrome needs memory that's cheap on a VPS.
- **Cost:** the database is reached over the public internet, so it needs full certificate checks and an address allow-list. Same metro keeps a round trip at 1–2 ms; across the country it would be ~70 ms on every one of a fill's many queries.

### v3 · Rehearse on the VPS with made-up data before any real data moves
- **Chose:** run the new server with the practice applicant and practice pages first; move real data once, after the rebuild was done.
- **Instead of:** moving v2 to the VPS straight away and upgrading it in place later.
- **Why:** one changeover instead of two, and v2 lacked the restricted database roles v3 requires on a server that loads untrusted pages.
- **Cost:** paying for a server before it did real work, and a practice page passing doesn't prove a real board will.

### v3 · The application row is the queue
- **Chose:** no separate work table. An application's state is its place in the queue, and a worker claims it with one `UPDATE … FOR UPDATE SKIP LOCKED` statement. Waiting on an unlearned board is a join on the board's state, not a state of its own.
- **Instead of:** my first v3 design, a single work table for every kind of browser job beside the applications.
- **Why:** two tables that both describe where an application stands can disagree, and in v2 they did. With one row there's nothing to reconcile, no release step to race against when a board is learned, and freezing a board is one write.
- **Cost:** work that isn't about one application (learning a board, exploring a form) needs its lease on its own row: the board, the form.

### v3 · Fenced leases only where work leaves the database
- **Chose:** leases on the work that happens outside a transaction (fill, explore, learn, label, resolve, draft), each fenced by an epoch that goes up on every claim. Planning holds none.
- **Why:** a worker that paused past its expiry must not be able to write after someone else took its job. Fencing on a counter, not a name, means even a restarted worker reusing its name can't.
- **Cost:** every worker write carries the epoch, and a write that updates zero rows has to be treated as "stop now", everywhere.

### v3 · `READ COMMITTED` everywhere
- **Chose:** one isolation level. Guarded updates (`AND lease_epoch = $n` for workers, `AND state = $expected` for everyone else) and unique constraints give the guarantees.
- **Instead of:** my first v3 design, which kept `SERIALIZABLE` for application state and logged every retried conflict.
- **Why:** mixing levels weakens what each one promises and keeps retry loops alive. A guarded update that changes zero rows is a clearer signal than a serialization failure.
- **Cost:** every state change has to name what it expects to find, which is exactly why there's one function that makes them.

### v3 · One writer of state; every number computed from events
- **Chose:** one function changes an application's state and writes the event in the same transaction. Counts, rates and scores are queries over the events table.
- **Instead of:** my first v3 design, sidebar lists kept current by triggers, and counters stored beside the rows they count.
- **Why:** a stored counter drifts from what it counts, and v2's stored sidebar table needed a single writer process, which was one more single-instance part.
- **Cost:** some views will get slow. The answer then is one rollup job with a checkpoint, as the only writer of its summary.

### v3 · Notifications sent inside the writing transaction
- **Chose:** `pg_notify` inside the same transaction as the change, carrying at most an id, with a slow poll and a 5-minute sweep kept as a safety net.
- **Why:** listeners hear only about committed rows, and a dropped connection can't lose work, because the rows are the queue.

### v3 · Plan answers before the fill, in SQL
- **Chose:** store each form as one row per question, map each question to a fact once for everyone, and plan by joining forms to facts to the person's profile. A required question nobody can answer goes to the person before any browser opens.
- **Instead of:** v2's way: read the form, decide answers and type them, all inside one browser session.
- **Why:** model calls grow with the number of distinct questions, not with people × applications. The person sees every missing answer at once instead of one per failed fill. And a fill worker never needs the profile.
- **Cost:** a form has to be known before it can be planned, which means an explorer for conditional questions and a way to notice the form changed.

### v3 · One fill engine for every board
- **Chose:** one engine that reads the live page, with board quirks stored as versioned data and widget handlers shared across boards by fingerprint.
- **Instead of:** v2's three hand-written fillers (Greenhouse, Lever, Ashby) beside a self-taught engine that covered everything else, Workday included, all reading a text copy of the page.
- **Why:** four code paths meant four sets of bugs, and the text copy couldn't see what custom widgets hold. A fix to a date picker should reach every board that uses that date picker.
- **Cost:** a rewrite of the most-tested code in the product, and every existing application re-filled once from its saved answers when it switched over.

### v3 · Recorded fills are the test suite
- **Chose:** record practice-applicant fills with all their network traffic and replay them offline, with the network cut, as each board's gate.
- **Why:** tests against live boards are slow, flaky and can touch a real employer's form. A recording is fast, free and safe, and planting mistakes in known-good recordings measures each check.
- **Cost:** a recording holds only what that fill opened, so a recording is only useful if the fill it captured was complete.

### v3 · A third check: what the send would carry
- **Chose:** compare the request the page would send with the plan, beside the read-back and the accessibility-tree check.
- **Why:** a value set by script shows and reads back correctly while the page's own state never heard about it. Only the send shows that.
- **Cost:** it needs to know where each board sends its form and where each answer lands in that request, which is one more thing board notes must carry.

### v3 · One Chrome per worker, a fresh session per fill
- **Chose:** each worker keeps one long-lived Chrome; each lane is an isolated browser session inside it, opened for one fill and thrown away.
- **Instead of:** a new Chrome with a new profile for every fill.
- **Why:** sessions share nothing (cookies, sign-ins, saved form values), and a session is lighter to open and hold than a whole browser per fill.
- **Cost:** the isolation is the browser's, not the operating system's. Every lane on a worker shares one process, so a Chrome crash takes all of that worker's lanes, and their leases bring the work back.

### v3 · Lanes with an express lane
- **Chose:** one lane per worker that only takes work a person asked for, and one that only learns.
- **Why:** a person who presses Re-fill shouldn't wait behind a background fill, and learning shouldn't take a person's slot.
- **Cost:** capacity held in reserve.

### v3 · Row-level security first, not last
- **Chose:** four non-owner service roles and forced row-level security on every per-person table, built before anything else was reshaped. The web role's policy resolves the person from the session itself, not from a setting the app writes.
- **Instead of:** my first v3 design, which put it last, before the first outside invite.
- **Why:** "every query names its owner" works until someone forgets once, and an earlier multi-user branch was abandoned after review found six such places. Every later step was safer to build on top of it.
- **Cost:** every new table needs its grants written per role, and a table owner silently skips the policies, so no service may run as the owner.

### v3 · Screenshot retention follows the application
- **Chose:** keep while unfinished, delete review screenshots 30 days after it's done, keep the confirmation screenshot of a sent application for the life of the account.
- **Instead of:** a flat N-day expiry, which would delete proof of applications people still care about.

### v3 · Matching by labels, not a model call per person per posting
- **Chose:** label each posting once from a fixed set and match by a SQL join, which is v1's approach coming back.
- **Instead of:** v2's model verdict for every person on every posting, whose cost grows with people × postings.
- **Why:** labeling costs per posting, and a new person adds no model calls.
- **Cost:** a job hidden by a wrong label is a failure the person never sees, so recall is measured separately, with near-miss samples and the jobs people add themselves.

### v3 · Learning automatically, with a ceiling per board
- **Chose:** every board with waiting applications gets learned, most-blocking first, in its own lane, with a cap on model turns per attempt (40 per page, 120 per job), three attempts before an admin is asked, and daily ceilings across all learning.
- **Instead of:** learning only when someone asks for a specific board.
- **Why:** coverage of the long tail is the long-run payoff of the whole design, and nobody's fill ever waits on learning.
- **Cost:** AI spend that grows with the number of new boards, not with use. The ceilings are what keep it predictable.

### v3 · Submit in the person's browser, on every board, never retried blind
- **Chose:** the extension replays the approved plan, checks the form hasn't changed, re-runs two checks locally, then sends. An unclear result goes to a manual list and is never retried automatically.
- **Why:** a false "it failed" followed by a retry is a duplicate application, which is worse for the person than a slow answer.
- **Cost:** a short manual list to keep empty.

