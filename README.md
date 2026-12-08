# Demp: three architectures for one product

**Demp** finds job postings, matches them to a person, fills in each application in a real browser, and shows every filled application to that person for review. When they press Submit, Demp sends it. The person never does the mechanical part of applying, but nothing is sent without their approval.

**Live site:** [demp.app](https://demp.app), with a demo video and a clickable toy version of Demp you can try (nothing is ever sent from it). · [How it works](https://demp.app/how-it-works)

Demp was called Dr. Employment until October 2026.

This repo tells the story of the three architectures Demp has run on: what each one looked like, why I built it that way, what broke, and what I changed. It contains documentation and selected code excerpts. For privacy and product reasons, it does not contain the product's source code, and you can't run anything from it (see [what's not here](#whats-deliberately-not-here)).

---

## The short version

```mermaid
flowchart LR
    V1["<b>v1 · Mar–Oct 2026</b><br/>Built to learn the heavy tools<br/>Kafka · EKS · pgvector · S3<br/>25 users"]
    V2["<b>v2 · Jun–Nov 2026</b><br/>Stripped-down rebuild, for one person<br/>Postgres as the message bus<br/>4 processes on one machine"]
    V3["<b>v3 · Nov 2026 →</b><br/>Built for many people<br/>Managed Postgres + one VPS<br/>state is the queue · one fill engine"]
    V1 -- "started alongside it in June:<br/>the smallest thing that could work" --> V2
    V2 -- "single-user by design" --> V3
    V1 -. "shut down mid-October,<br/>replaced by" .-> V3
```

| | v1 | v2 | v3 |
|---|---|---|---|
| **The bet** | Use the industry-standard distributed stack and get hands-on with it | Strip it to the least that could work, for one person, and rebuild each process properly from there | Keep the simplicity, remove the single-user assumptions |
| **Matching** | Labels assigned once, set intersection | A model verdict per person per posting | Labels assigned once, a SQL join |
| **Coordination** | Kafka topics, Postgres, heartbeat leases | Polling one Postgres: request rows, leases, 1-second loops | The application row is the queue: one-statement claims, fenced leases, `LISTEN/NOTIFY` |
| **Answers** | — | Decided inside the fill | Planned in SQL before any browser opens |
| **Form filling** | Playwright workers on EKS, custom autoscaler | One Chrome on one machine, one global lock, three hand-written fillers plus a self-taught engine | One engine for every board; two workers, each one Chrome with isolated lanes |
| **Isolation between people** | — | Every query names its owner | Forced row-level security, one non-owner role per service |
| **Files** | S3 with presigned URLs | Screenshots stored in Postgres rows | Object storage (R2), short-lived signed links |
| **Where Submit runs** | The user's machine | Moving to the user's Chrome through an extension (Greenhouse first, from Oct 29) | The user's Chrome, on every board: the extension re-runs the fill with the planned answers, then sends |
| **Why it ended** | Replaced by v3 in mid-October 2026 | Single-user by design; v3 is the version built for other people | — |

Read in order:

1. **[v1: built to learn](docs/1-v1-built-to-learn.md).** The overbuilt version, and what it taught me.
2. **[v2: one database does everything](docs/2-v2-one-database.md).** The rebuild, the Render plan I pulled, and why.
3. **[v3: built for many people](docs/3-v3-vps.md).** What runs today.
4. **[How Demp fills and learns a job board](docs/4-learning-boards.md).** How a posting finds its board, how an unknown board gets learned, and how a fill runs, with code excerpts.
5. **[Decision log](docs/5-decisions.md).** Every major call, what I considered, and what it cost.

---

## What I took away

**Building to learn is fine if you're honest that that's what you're doing.** v1 used Kafka, Kubernetes, pgvector and a custom autoscaler because I wanted to work with them hands-on, not only read about them. It worked, and it served 25 people until mid-October. But a free product with 25 users doesn't need a distributed system, so in June I started over from the smallest thing that could work, as a tool for myself, where I could redesign each process and test it on my own applications. The lessons carried over even though the infrastructure didn't.

**A database can be your queue, up to a point.** In v2 I deliberately rejected Kafka and Redis. I'd already run Kafka, and for one team and one database it was a second system to keep alive, with no extra capability I needed. Postgres handled claims, leases and heartbeats well. What failed wasn't the idea but how I'd implemented it: everything polled once a second.

**Single-user assumptions hide in the execution model, not the schema.** v2's tables had a user column by September. The real assumptions were elsewhere: one global lock on form filling, one Chrome for everyone, and SERIALIZABLE transactions on every state change, which works when there's no contention to speak of. v3 is mostly about removing those.

**One home per fact.** v2 kept an application's status on the application and its pending work in a separate table, and the two could disagree. In v3 the application's state is its place in the queue, one function is the only thing that changes it, and every count is a query over an events log instead of a number stored beside the rows. Most of the bugs I'd had were two copies of one fact drifting apart.

**Decide before you touch the browser.** v2 read each form, chose answers and typed them in one browser session, so every unanswerable question cost a whole fill and the person learned about missing answers one at a time. v3 stores forms as rows and plans answers with a SQL join first. A question gets mapped to a fact once for everyone, and the fill worker never sees the profile at all.

**Learn once, replay many times.** The biggest cost and reliability gains came from not asking an AI model what to do on every form. A dedicated learner works out a job board once and writes that board's notes. After that, every application on that board is filled deterministically by one engine shared across all boards, and a new version of a board's notes has to pass every recorded fill of that board before it's used. A cheap model is called only to map a question no rule or shared mapping covers, and that happens before anything is typed.

**Keep the irreversible step next to the person.** Filling runs on servers, in the background, and produces the card the person reviews. Submitting runs in the person's own browser: the extension replays the same fill from the saved plan there, then sends. Partly that's trust, since they see exactly what's sent. Partly it's practical: in a 2026-09-30 test, submits from datacenter IP addresses were blocked by bot checks 4 out of 4 times.

---

## Numbers

All numbers are as of the date shown and come from the project's own records.

| What | Value | As of |
|---|---|---|
| v1: users / applications / interviews | 25 / ~4,500 / 50 | Jun 2026 |
| v2: real applications submitted (one user) | 270 | 2026-11-02 |
| v2: postings ingested | ~8,000 | 2026-10-28 |
| Codebase (v2/v3 repo, before the v3 rebuild) | ~70K lines of non-test TypeScript (~28K of it the fill engine), ~9,000 tests, 2,600+ commits | 2026-10-30 |
| v2: AI cost to learn a new board (one Opus learning run, rehearsal on a test database) | $0.18 | 2026-10-30 |
| v2: AI cost of one application on that board afterwards (replay plus the screenshot check) | under $0.01, with no call to the expensive model | 2026-10-30 |
| Parallel vs. serial filling, 9 forms (cloud test) | 324 s vs. ~665 s | 2026-09-30 |
| Database size taken up by screenshots before v3 | 228 MB of 291 MB | 2026-11-02 |
| v3: time from a press to its fill starting | 5 seconds | 2026-11-02 |
| v3: touchless rate (matched applications reaching submit with no edit and no relearn) | `TBD after cutover` | — |
| v3: cost per submitted application | `TBD after cutover` | — |
| v3: monthly hosting cost | $70 | 2026-11-02 |

---

## What's deliberately not here

This repo describes the design fully: the flows, the trade-offs, the failures and what replaced them. What it leaves out is the material that took months of failed applications to build up:

- the exact prompts
- how board notes are stored, and the vocabulary the learner is allowed to write in
- per-board fixes (date pickers, custom dropdowns, upload widgets, multi-page sign-in flows)
- the rules for answering screening and legal questions
- browser settings

The ideas are all here; the accumulated detail that makes them work on dozens of real job boards is not.

---

## Stack

TypeScript on Node · Hono · React 19 + Vite · Postgres 17 (Render) · Patchright (a fork of Playwright) driving real Chrome · Anthropic Claude · a Chrome extension for the submit step · Cloudflare R2 · one Hetzner VPS · v1 additionally used Kafka, pgvector, Kubernetes (EKS), S3 and Google Gemini.
