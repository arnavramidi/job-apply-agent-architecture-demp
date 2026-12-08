# How Demp fills and learns a job board

Job applications live on dozens of different hiring systems. A few are big and consistent (Greenhouse, Lever, Ashby, Workday). The long tail is hundreds of smaller platforms and one-off company career sites, each with its own widgets, page flows and quirks.

v3 handles all of them the same way:

- **One fill engine** reads the live page and fills it. It has no board-specific code.
- **Board notes** hold what differs between boards. Notes are data, versioned and immutable. Greenhouse, Lever, Ashby and Workday are just boards whose notes were written first.
- **A learner** writes the notes for a board Demp has never seen, and repairs them when a board changes.

This is the part of Demp that took the most iterations, and the part where most of the reliability work lives.

## The core idea: learn once, replay many times

Asking an AI model to fill every form live is expensive and doesn't repeat. The same form can come out differently on two runs, so failures can't be reproduced. Demp splits the work instead:

1. A **learner** works out a board **once**, using a strong model that operates the page through a small set of guarded tools.
2. Only what worked is saved, as a new version of that board's notes.
3. Every later application on that board **replays the plan through the engine deterministically**. The strong model isn't called at all. Answers were already planned before the browser opened ([v3, section 5](3-v3-vps.md#5-planning-happens-before-the-fill)), and a cheap model only looks over a sample of finished forms.

## The engine

### Read the live page, not a copy of it

v2's fillers read a text copy of the page's HTML. That copy misses what custom widgets hold in their own state, goes stale the moment the page redraws, and can't see inside some frames. v3's reader runs inside the live page and produces a **field map**: one record per question, with its label, kind of widget, options, whether it's required, and which earlier answer reveals it.

- **Stable ids.** A question's id comes from the board's own name for it where the board has one. Position only breaks ties, so two questions with the same wording (your name and a reference's name) still get two ids and two answers.
- **Found again before every action.** A held reference to a box goes stale when the page redraws, and some boards redraw constantly. Before each action the engine finds the box again by its question, and never settles for the neighbour.
- **Only real questions are filled.** Boxes a person couldn't see, and "autofill from résumé" boxes, are never filled. A file goes to the box its label names, never to the first file box on the page.

### Shared widget handlers

A custom dropdown on one board is usually the same component library as on fifty others. Handlers are stored per **widget fingerprint**, not per board, so a fix for one board's date picker reaches every board that uses it. Any change to a shared handler has to pass the recorded fills of every board that uses it.

### Wait on the page, not the clock

The engine tracks the page's network requests. After typing into a search box it waits for the reply to *that* text to arrive and be drawn before it picks an option, instead of sleeping a fixed time. That makes fills faster on fast pages and correct on slow ones, including in a person's own browser on a slow connection, where the extension uses longer limits.

### Outcomes, in order of precedence

When a fill ends, exactly one outcome describes it, and the order is deliberate:

```ts
export type EngineOutcome = 'filled' | 'new-required-question' | 'new-control' | 'faulty-control' | 'timeout' | 'send-blocked';

/** The run's outcome from what it found, first that holds: the page tried to send (a request the send block refused); the deadline;
 *  a planned, shown box no recipe can work; a required question the plan does not answer; an answer not stuck or not reached; else
 *  filled. */
export function outcomeOf(s: { sendBlocked: boolean; timedOut: boolean; newControl: boolean; newRequired: boolean; incomplete: boolean }): EngineOutcome {
  return s.sendBlocked ? 'send-blocked' : s.timedOut ? 'timeout' : s.newControl ? 'new-control' : s.newRequired ? 'new-required-question'
    : s.incomplete ? 'faulty-control' : 'filled';
}
```

A page that tried to send outranks everything, because it means the safety net was the only thing between a draft and a real application. A fill can't send: it never clicks a send control, never presses Enter in a box, and requests to the board's send address are refused at the network layer while it runs.

### Whose problem is a failure?

When a fill can't finish, the important question is **whose problem it is**:

- **The board's.** A control no handler can drive (`new-control`), or one whose answer won't stick (`faulty-control`). The application goes back to wait, its minimum notes version is set one above the version that failed, and the board goes to the learner with that reason.
- **The plan's.** A new required question appeared since the form was stored (`new-required-question`). The new fields are saved, the form's version goes up, and the application is re-planned. The engine never plans inside a fill.
- **The person's.** Their answer matches none of the options, or they have no document for an upload. With planning before the fill, this is caught at planning, before any browser opens, and becomes a question on their card.

Getting this split right matters in both directions. Calling a person's problem structural wastes AI money relearning a board that works. Calling a board's problem the person's asks them to fix something they can't.

## A board's life

```mermaid
stateDiagram-v2
    [*] --> unknown: a matched posting on a new board
    unknown --> learning: learner claims the board
    learning --> probation: judge and replay gate pass
    learning --> frozen: 3 failed attempts, admin alerted
    probation --> graduated: 100 consecutive clean fills
    probation --> frozen: a probation fill fails its check
    graduated --> canary: an edit to its notes
    canary --> graduated: clean on its share of fills
    canary --> frozen: fails
    graduated --> frozen: repair trigger
    frozen --> graduated: repaired, gate passed, batch passed
    frozen --> unknown: admin presses Try again
```

### 1. Queue

There's no separate learning queue. A board's priority is simply how many applications are waiting on it, counted with a `GROUP BY` over applications in `pending_fill` whose board isn't fillable yet. Boards that block the most people's applications go first, and a person's fill never stops to learn. The learner claims a board by taking a fenced lease on the board's own row (16 minutes, renewed every 60 seconds). A learner whose lease lapsed and finds the board held under a newer epoch throws its work away.

### 2. Learn, as a practice applicant

The learner never uses a real person's profile. It applies as a **practice applicant**, a made-up person whose profile is deliberately rich enough to exercise every kind of question, in its own isolated browser session. It stops before Submit, every time.

Every learn records its **reason**, and the reason decides how much gets rewritten:

| Reason | What the learner does |
|---|---|
| Fresh learn | drives the whole form and writes complete notes |
| New control | gets the current notes and edits only that control |
| Faulty control | gets the current notes and edits only that control |
| Full reformat | the board changed its form wholesale; treated like a fresh learn |

The model acts only through a few tools, and rules in code decide what it may **not** do, whatever it decides: type a real answer itself, press the final send control, or leave the application. A cap on model turns per attempt, and daily ceilings across all learning, bound what any one board can cost.

### 3. Verify before trusting

A new version of a board's notes passes three gates before any real application uses it:

1. **A judge.** A cheaper model, with its own prompt, reviews the practice applicant's attempt from the screenshots, the planned answers and the page. A judge fail means another attempt, up to three, after which the board is frozen and I'm alerted.
2. **A write gate.** The notes must parse and pass lint rules.
3. **A replay gate.** The new version must pass every recorded fill for that board at 100% (see below). Every posting on that board that ever failed joins the set for good, so a fix to one control can't silently break another.

Then a fresh board enters **probation**: every fill gets the screenshot check until 100 consecutive clean fills, and then the board graduates. An edit to a graduated board goes out as a **canary** on a small share of fills first.

An attempt that tells us nothing about the board isn't counted against it: a posting that turned out to be closed, an AI outage, a crash. The lease is given back and the attempt doesn't count as a strike.

### 4. Recorded fills, replayed offline

Every practice-applicant fill can be recorded, including the page and all of its network traffic. A recording replays offline with the network cut, and the page comes back with the same boxes. Searches return the recorded results when the same text is typed. Pressing Send inside an offline replay is refused, and the test can see exactly what the page tried to send.

That gives every board a test suite of real pages that runs in seconds, costs nothing, and can't touch the real board. It's also how the checks are graded: known-good recordings are broken on purpose, and each of the three checks is scored on what it catches. On the test pages the checks were built against:

| Mistake planted | Read-back | Accessibility second look | What the send carried |
|---|---|---|---|
| a box skipped | ✓ | ✓ | ✓ |
| two answers swapped | ✓ | ✓ | ✓ |
| the neighbouring option | ✓ | ✓ | ✓ |
| a value cleared | ✓ | ✓ | ✓ |
| the upload dropped | ✓ | — | ✓ |
| a value set by script | — | — | ✓ |

The last row is the one that justified building the third check: a value set by script shows correctly on screen and reads back correctly, but the page's own state never heard about it, so the application would go out with that box empty. Only comparing what the send carries catches it.

Real people's fills are never fully recorded. They keep the field map, the action log and timings, with no answer values and no cookies.

### 5. Repair

When a trusted board starts producing bad fills, the repair loop stops the damage, fixes the notes and requeues:

1. **Triggers:** flags from several people on one posting, a failed screenshot check on a graduated board, or a drop in first-try success for one board and version. All three are computed from events.
2. **Freeze:** one row write on the board. Nothing on it is claimable, its review cards are hidden, and approved applications are held back from the extension, all through the same join.
3. **Relearn** with the reason recorded, against several of the board's applications, both ones that passed before and ones that haven't been filled.
4. **Gate:** the new version must pass the board's recorded fills at 100%, and the posting that triggered the freeze joins them for good. It joins by being recorded again with the practice applicant: a person's own fill, answers and screenshots never go to the learner.
5. **Batch test** on a set of the frozen applications.
6. **Unfreeze:** the board's waiting applications go back to `pending_fill` with the new minimum version. Ones the person had already reviewed are marked for a second look.

Two failed repairs leave the board frozen and alert me. As in v1, notes are invalidated **by failure, not by age**. Boards change without notice, so any fixed lifetime would be either wasteful or stale.

## How it got here

The engine went through five designs. Each was replaced because of something measured.

| When | Design | Why it was replaced |
|---|---|---|
| Aug 2026 | **Helper:** ask a model *about* the page, then run its CSS-selector recipe | Its recipes had to pass a hand-written word list. In tracer runs that list rejected 10 of 10, correct ones included, and the model was never told why. No board family reached ready |
| Sep 2026 | **Agent decides "ready"**, with a repair button for the person | A check on 2026-09-30 found 45 of 77 "ready" applications had a box that hadn't taken its answer. The agent's own read-back missed boxes, and a crashed check counted as a pass. The fix: an independent check decides "ready", and a check that couldn't run never counts as one |
| Oct 19 | Triage | 136 self-taught applications stuck in the human-review list. The diagnosis was that the shape of the engine was the problem, not any one bug |
| Oct 21–27 | **Driver:** the model acts *on* the page through guarded tools; the program replays what it learned and calls the model only at the failing step | Worked, but learning ran inside each person's fill. One person's press waited 13.6 minutes behind a learning run they hadn't asked for |
| Oct 29–30 | **Separate learner with a practice applicant.** Fills can no longer learn at all; the code was removed, not switched off | Still two engines: three hand-written fillers beside the self-taught one, all reading a text copy of the page. In one rehearsal on a test database, learning a board cost $0.18 and each later application under $0.01 |
| Nov 2026 | **One engine for every board** (v3): the live-page reader, shared widget handlers, network-aware waiting, board notes as versioned data, recorded fills as the test suite, learning in the board's own lease | Current design |

The thread through all of them: **the model should do as little as possible, as rarely as possible, and never be the one that decides its own work is correct.**

*(The code excerpt is from the real code, lightly trimmed.)*

## What this page leaves out

- the prompts
- the format board notes are stored in, and the vocabulary the learner is allowed to write
- the page-reading code
- per-board fixes
- the rules for screening and legal questions
- browser settings

The design is all here; the months of edge cases aren't.
