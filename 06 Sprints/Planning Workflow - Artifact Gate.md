# 🚦 Planning Workflow: Artifact Gate

Where a sprint's work comes from, how an item earns paperwork, and how its tasks get sized
and typed.

Read this at **grooming** and at **sprint planning**. Every call in it is meant to be
deliberate rather than reflex. It is wired into `/feature-breakdown`, `/sprint-prep` and
`/sprint-plan`.

**These artifacts have two readers: you and Claude.**

An artifact is not just planning paperwork. It is the spec Claude consults before advising
mid-implementation, so that it anchors to the intended end state instead of improvising
(CLAUDE.md rule 2).

That is the gate's real cost and benefit. An artifact chosen here means grounded answers
later. An artifact skipped where one was warranted means Claude guessing the goal on the spot.

So pick deliberately, with both readers in mind.

## Where plans come from

**The product picks the goal; design notes source its work** (2026-10-23). The next goal is the
first unfinished one on the [[Roadmap]]'s goal ladder, and what its systems must support is in
the [[Capability Map]] and each system's capability brief. Everything below starts from there.

**List the goal's inputs before proposing it** (added 2026-11-16, S11-P1). `/sprint-prep` lists
everything the goal's showcase sentence in the [[Roadmap]] consumes, and marks each input
**built**, **carded**, **decided** or **undecided**, before it proposes the goal. Sprint 10 found
TEMesh, materials and textures missing only after planning, and all three were cut mid-sprint
([[2026-11-14 Sprint 10 Retrospective]]). The first run is [[2026-10 Sprint 10 - Close E1]] §
*What E2 still lacks*.

**Start from design notes; refine the [[Backlog]] after the other sources.**

The note is the entry point at planning. An ADR is opened only when a decision's *rationale*
carries the argument (CLAUDE.md rule 2).

This is not a style preference. An Accepted ADR can hold a clause that has since been
partially superseded, and [[ADR Index]] § *Partial supersessions* tracks every one of them.

An ADR body changes only by dated amendment ([[ADR Index]] § *Amending an Accepted ADR*),
and a partially superseded clause is not amended at all. So a § can be dead, or can have its
current value sitting in a header entry above it. The design note's *Decided* rows are the
reconciled view. Plan straight off the ADR and you can size a card against either.

Two design-derived sources, in priority order.

| # | Source | Produces |
|---|---|---|
| 1 | **Decided, unbuilt, and it has a consumer now.** That is the delta between a note's *Decided* rows and the code. | Ordinary **Dev** tasks, sized normally |
| 2 | **An open question that blocks source 1** this sprint. | A **Design** task, either an ADR or a note. The story under it stays *unsized*, per the section below. |

`Accepted` already means "build to it" ([[ADR Index]] → *Statuses*), so source 1 is just
reading that delta.

**The consumer clause is load-bearing.** Decided and unbuilt does not automatically mean
wanted. ADR-011 §3's editor ring sink is decided *and* deliberately unbuilt, because nothing
consumes it. That is the same pressure test Sprint 02's Definition of Done used.

An open question with nothing waiting on it earns **no card**. Minting an ADR nobody is
building against is the reflex this stops.

**Read [[Backlog]] last when gathering candidates.** Validate each fired trigger
and mark every still-relevant entry for a sprint task. Rank the other entries by
priority. After setting the sprint goal, turn the fired entries into tasks and review
the rest with Miguel; **every sprint takes at least one entry, ideally two or three**
(Miguel, 2026-11-27), so the file does not fill with entries that go stale unread. Remove
rejected or obsolete entries, and keep useful ones with an updated priority. A pulled entry
that turns out no longer valid may be dropped mid-sprint; the drop is said out loud and
recorded in the sprint note. If the artifact gate finds
an open decision, the first task is Design and the implementation remains unsized.
A missing or unfired trigger does not block a discretionary pick. The backlog holds
wants and observations, not settled decisions or a build specification. Check its
claims against the current design and code before writing cards.

Fit the selected tasks to the sprint's actual capacity. If fired entries exceed it,
show what would be displaced and resolve the scope with Miguel before finalizing;
do not silently skip fired entries or overfill the sprint.

### Coverage check: an ADR with no design note

At planning, ask this of every **system** in play: does it have a design note?

If it does not, **that gap is a finding, and it gets said out loud.** Drafting the note is a
Design task *in this sprint*, ordered before the dev work it grounds.

Planning a load-bearing system with no hub is the gate failing. It is not a detail to work
around.

**This applies to systems only.** Process and meta ADRs have no system to design, so they
never trigger it. ADR-004 (fresh start), ADR-009 (branching) and ADR-012 (vault split) are all
in that category.

Today the check fires on ADR-007's replication half only: [[Scene - Design]] covers the ECS,
and replication has no note. It is not in play until the netcode lane.

### Coverage check: a system with no capability brief

At planning, ask this of every **system whose ADR the goal needs**: does it have a capability
brief in `01 Product/Capabilities/`, from [[Capability Brief Template]]?

If it does not, writing it is a **Design card ordered before the ADR card** (Principles P3). The
product owner decides every line of it; Claude interviews and drafts. An ADR with no brief is
decided by taste.

**What is exempt:** process and meta ADRs, and an ADR that amends a system without changing what
it supports. A brief is about *what*, so an ADR that only changes *how* needs none.

As of 2026-10-23 no brief exists, so the check fires for every Phase 1 system ADR: the renderer
(E2), terrain (E5), transport (E10), scripting with ADR-010's acceptance (E11) and game UI (E12).

## The trap this prevents

There is **no** fixed pipeline running `backlog → ADR → design doc → impl → docs`.

Treating those as five stages that every item marches through is the overkill. They are a
**menu**, picked per item by reversibility and blast radius.

Most items pick none of them, or one.

## Two axes, and they do not merge

- **Breakdown** is Epic → Story → Task, sized to a session. That means 2 to 6 hours, with an
  explicit done-condition.
- **Artifacts** are the ADR, the design note and the docs. They are the paperwork a task
  needs.

The artifacts **are tasks** on the breakdown tree. "Write the Diagnostics ADR" is a task like
any other. They are not a parallel process running beside it.

So type the task first, then apply the gate below.

### A card keeps to its headline

A task is sized by its headline, and its `done:` clauses stay inside that headline. Work beside
it becomes its own card instead of a clause. Decided by Miguel on 2026-12-12, after S13-T1: cut
🟠, retagged 🟢 mid-card, and judged at its close to be a light card buried under the rest.

- **A fired [[Backlog]] entry is its own card**, usually 🟡 and often 🤖 Auto (§ *The 🤖 Auto
  gate*). It joins another card only when it is a few lines in code that card already rewrites.
- **A clause that changes every test of a system**, such as a type that all its cases build, is
  work of its own. Cut it as a separate card, before or after.
- **`/card-start` settles an open question with the option that adds the least structure**, and
  says so when an option adds plumbing.
- **Scope that arrives mid-card is a new card.** It goes through `/triage` when the
  [[Capability Map]] lacks it. The card in progress does not grow.

`/sprint-prep` and `/sprint-plan` apply this when they draft and fit the cut, so a draft that
names a fired entry carries that entry alone.

## The gate

For each item, ask three things. Is there a decision here? How reversible is it? How wide does
it reach?

| Item smell | ADR? | Design note? | Then |
|---|---|---|---|
| Hard to reverse **and** cross-module | ✅ | Maybe | The ADR task comes first, and the **breakdown stops there**. See the section below. |
| Load-bearing but cohesive | ✅, combining related decisions | Fold it into the ADR | One ADR, no separate note. Same stop rule. |
| Non-trivial shape, decision already settled, one module | ❌ | ✅ | Design note, then implementation |
| Reversible, local or obvious | ❌ | ❌ | Straight to an implementation task |

**The bottom row is the default.** Forcing an ADR onto an item that belongs there is the drift
this table guards against.

## Don't size past an open decision

When the gate says **heavy**, meaning an ADR or a note gated on a spike, the breakdown **stops
at that artifact's task**.

The work below it stays a named, roughly-counted story. It looks like
`Story B: Logger impl · ~2-3 tasks · size after ADR-011`. It never becomes tasks with
done-conditions.

Cutting those tasks is part of the artifact task's **own** done-condition.

**Why: a card with a precise done-condition reads as decided.**

S2-T2 was written at planning around an `fmt`-in-header seam. S2-T1 then found that seam
unbuildable, which pushed the design to `std::format` and flipped the frame stamp to a push.
The result was two cards describing work that could not be done as written.

Board cards get read as ground truth mid-session (CLAUDE.md rule 2). So sizing early
*manufactures* the exact stale artifact that `/sprint-plan`'s drift check exists to catch.

An unsized story cannot lie.

**This applies only where the *decision* is open.** Row 3 of the gate, a design note whose
decision is settled, sizes normally. S2-T6 and the Clock were drafted at planning and held,
because the call had already been made. Light artifacts are drafted in session, so the
decision exists before any task gets tagged.

This buys card **accuracy**, not capacity accuracy. The task *count* under a heavy-gated story
is usually about right anyway. So estimate what the story costs. Just do not pretend to know
its cards.

## An ADR **or** a design note, rarely both

An ADR's *Decision* and *Consequences* sections already **are** the design. Split a separate
[[Design Doc Template|design note]] off only in two cases.

- The ADR would **balloon** past its job, which is the decision plus its rationale. Then peel
  the detail out into a note.
- The shape will **churn during implementation**. An ADR only ever gains dated amendments
  ([[ADR Index]] § *Amending an Accepted ADR*), and routine churn is not what that mechanism
  is for. Design notes are living, so the churn belongs there.

So there is exactly one legitimate split. The ADR holds the frozen decision and the why. The
design note holds the mutable working shape.

If a mid-tier item sprouts two *decision* artifacts, that is the alarm.

**Once a system enters implementation, a design note becomes the default.** It serves as the
hub, not as a second home for decisions.

The rule above governs where decisions get *authored*. Recall is a different problem.
Mid-implementation questions need **one entry point per system**, not a hunt across several
ADRs.

So the note's **Decided** section, already in [[Design Doc Template]], is an index. It carries
one-line decision statements plus ADR and section references. It **never** carries copied
rationale, because one fact needs one home or the copies drift.

The lookup flow is: read the design note first, and follow the ADR link only for the why.
[[Task Graph - Execution Flow]] is the reference example.

## Artifact timing: light drafts happen in planning, heavy is a task

When the gate says an item needs an artifact and none exists, decide **when** it gets made.

| Decision weight | When | Becomes |
|---|---|---|
| **Light.** A short note, the call is essentially clear, and no spike or research is needed. | **Drafted in `/sprint-prep`**, in week 2 of the closing sprint | Part of the ceremony, *not* a sprint task |
| **Heavy.** An ADR, or a note gated on a spike or on research. | A **task in the sprint** | Deep or Moderate weight, ordered *before* the story it unblocks. That story stays **unsized**, per *Don't size past an open decision*. |

At planning, **flag every item the gate wants an artifact for and that does not have one.**
Draft the light ones on the spot. Schedule the heavy ones.

### Decide first, then plan

**The rule since 2026-10-23**, after a trial from Sprint 08. Planning is split in two, so the
decisions a sprint goal needs are made **before** its cards are cut, and the boundary weekend
stays a dev day.

| Half | When | Does |
|---|---|---|
| `/sprint-prep` | Week 2 of the closing sprint, Tuesday to Thursday, as the standing `Prepare Sprint <n+1>` Design card | Proposes the goal, settles the light decisions, names the heavy ones, drafts the cards with the 🤖 Auto and 🤖 Claude passes |
| 🤖 Auto **prep check** | The first lane fire after the prep card is in Done | Reads the draft cut against the design notes, the code, the [[Backlog]] and [[Known Issues]], and lists what the cut missed. It decides nothing. |
| `/sprint-plan` | The boundary weekend | Retro, drift check, adjusts the draft for the check's findings, fits it to capacity, assigns IDs, resets the board |

**The prep sets the theme first, and the lane checks it after** (Miguel, 2026-11-27). Until
Sprint 11 a 🤖 Auto prep brief ran from the Monday of week 2 and gave the prep a reading list.
The order flipped so that the theme is chosen with Miguel, and the lane then looks for what the
prep missed: a *Decided* row the goal consumes with no card, a fired [[Backlog]] entry neither
taken nor declined, a `done:` clause with no referent, a renderer feature card whose `done:`
does not say how its work and cost can be seen ([[Renderer - Design]] § *Decided*, *Every
feature shows itself*, 2026-11-27). The prep runs Tuesday to Thursday so a
weekday fire follows it. Both standing cards are planted by `/sprint-plan` on day 1 of every
sprint.

**A heavy decision the prep finds** gets `/adr` before the boundary when the sprint has a slot
left. Otherwise it becomes a **day-1 Design card** of the next sprint, ordered before every card
it unblocks, the way ADR-024 and ADR-025 opened Sprint 08. The rules above still hold: an open
decision is never sized past.

**Evidence from the trial.** Sprint 08 decided ADR-024 and ADR-025 on day 1 and met its goal on
day 6. S8-D1 and S8-D2 decided and cut Sprint 09's work inside week 2, which is the shape
`/sprint-prep` now makes routine.

Never let implementation start on an item that warranted an artifact and has none
(CLAUDE.md rule 2).

## "Documentation" is not a stage

It is a **Definition of Done checkbox**. Capture the retro, and touch the affected system doc
in place.

There is no separate task and no pipeline stage. Update in place, and prune what has gone
stale, per vault hygiene.

## Seen before merge

**Decided by Miguel on 2026-12-29.** A card's visible result is looked at before its PR merges, not
after. Sprint 14 closed at least eight cards with no record that anyone saw the feature in a window, and
two render cards merged owing captures ([[2026-12-29 Sprint 14 Retrospective]]).

| Moment | What happens |
|---|---|
| `/card-start` | A card that changes an existing picture names its scene and camera, and Miguel takes the "before" image before the first edit. He can drop the captures here, with a one-line reason. |
| `/card-review` | It asks what Miguel saw in the window. The answer goes in the PR's *Verification*, with both images if the card owes them. |
| `/card-close` | It copies that line into the Done entry: seen, not seen, or nothing to see. It does not ask again. |

- **Captures are only for a card that changes an existing picture,** such as lighting, anti-aliasing or
  the default curve. A new panel or command needs a look, not a capture. A card with nothing visible says
  "nothing to see".
- **Dropped means dropped.** A dropped capture does not go to the [[Backlog]].
- **A lane card's PR says what to open and what should be seen,** in one line. Miguel checks it in review.
- **Images live in the PR description,** so neither repo grows.

The rule adds the *when* to [[Renderer - Design]] § *Decided*, *Every feature shows itself*, which says
what a renderer card must make visible.

## Task attributes: kind, priority and weight

### Kind, carried in the card ID rather than a tag

There are four kinds. They exist as separate kinds because each behaves differently when
capacity tightens.

| Kind | ID | Blocks | At planning |
|---|---|---|---|
| **Dev** | `S3-T4` | Nothing | Sized normally |
| **Design**, meaning an ADR or a design note | `S3-D1` | The story under it | Ordered **first**, and that story stays *unsized* |
| **Bug**, meaning something misbehaves **now** | `S3-B1` | Nothing | **Taken this sprint.** Either planned in at the boundary, or it *displaces* something if it arrives mid-sprint. |
| **Process**, meaning vault, tooling or CI work | `S3-P2` | Nothing | **First thing cut** when capacity tightens |

**Design and Process look alike and are opposites.** Both read as "🟡 Light docs work" on the
board. But a Design task is on the critical path, and a Process task is the one you sacrifice.
S2-T11 was cut for exactly that reason. An ECS design note never could be.

**Bug is the one kind that must be taken whether or not it was planned.** That is the exact
inverse of Process. There are two entry paths.

- **Known at planning.** It is an ordinary card, sized in with everything else. It displaces
  nothing, because the sprint is being sized fresh around it. The sources are an unfixed `B`
  card carried from the closing sprint, the retro's stale-artifact check, or a
  [[Known Issues]] promotion.
- **Arriving mid-sprint.** It is still taken, but it **displaces** something, and the
  displaced card is **named**. Take the lowest-priority Process card first. Adding it on top
  instead is the refill reflex that the Sprint 01 retro identified as the live burnout risk.

Either way, this is the capacity risk worth counting. A sprint that absorbed three bug cards
did not under-deliver its goal. It silently paid for unplanned work.

**An unfixed `B` card never evaporates at a sprint boundary.** It is either re-planned, or
demoted to a `D<n>` if it turns out to be latent after all.

### Bug against Known Issue

| | **Bug** | **Known Issue** |
|---|---|---|
| Test | It misbehaves **now** | It is latent **and** it would fail **silently** |
| Lives in | A card, because it *is* work | [[Known Issues]], as a `D<n>` |
| Timing | This sprint | No schedule. It rides along, or it blocks planned work. |

**The traffic is one-directional.** A Known Issue **promotes** to a bug card the day its
condition fires, and it is deleted from the list.

Nothing travels the other way. A bug is never "recorded instead of fixed".

A latent defect that would fail *loudly* belongs in neither list. Fix it, or forget it.

The ID is also the branch name, per CLAUDE.md rule 9 and its `<card ID>/<slug>` form. So for a
**Dev** card the kind lands in git history for free. Design and Process cards are vault
commits and take no branch.

**The board carries no kind column.** Kinds live in the ID. A column would be a second home
for the same fact, and it would hide that a Design card is sprint-bound critical-path work.

### Priority + weight

Every task carries **both**, so that the pick matches the day rather than just the sprint.

**Priority** scores value to the sprint goal.

- **P1** is critical path, or goal-blocking.
- **P2** is important, and wanted this sprint.
- **P3** is opportunistic, or nice to have.

**Weight** is the energy it needs, which decides the day type it fits (see the [[Dashboard]]
cadence).

- 🟢 **Deep** is hard design or long focus. It goes on Mon, Thu, or one weekend day.
- 🟠 **Moderate** is solid but bounded work. It goes on Fri.
- 🟡 **Light** is small and low cognitive load, such as docs, config or mechanical work. It
  goes on Tue or Wed.
- 🤖 **Auto** costs Miguel no working time at all. It runs unattended in a weekday cloud
  routine ([[Autonomous Lane - Design]]). See the eligibility gate below, which is narrower
  than the other three weights and is the reason this one is not simply "🟡 Light, but a robot
  does it".
- 🤖 **Claude** is a small feature that Claude owns end to end in the same unattended lane,
  engine logic included. It is picked at planning and carried on the story, so its cards
  inherit it. See § *The 🤖 Claude gate* below.

**The pick rule has an order.** Weight fits the day *first*, so never a 🟢 Deep task on a light
Tuesday. Then take the highest **priority** among what fits.

Every task line carries the tag format `· P1 · 🟢 Deep`.

### The 🤖 Auto gate

**Lane is not a kind.** A Process card run unattended is still a Process card, and the ID keeps
carrying the kind. Lane rides the weight axis because weight already answers "which slot does
this run in", and an Auto card's slot is a weekday morning while Miguel is at his day job.

Ask these in order. A **no** anywhere means the card is not Auto.

| # | Question | Why it disqualifies |
|---|---|---|
| 1 | Is it free of decisions the gate above would route to an ADR or a design note? | Decisions are Miguel's. This is the whole division of labor. |
| 2 | Can its done-condition be proven on Linux, by `ctest` or by reading a file? | A Windows leg, a demo capture or a visual check needs him present. |
| 3 | Is it off the sprint's critical path? | An unattended lane cannot be a dependency, because a run can fail silently. |
| 4 | Does it avoid `.github/workflows/`? | The routine's token cannot push there. |

**Typical passes:** research, vault freshness and drift checks, backlog trigger sweeps, CI
failure diagnosis, mechanical code sweeps, test scaffolding, small well-scoped bug fixes,
behaviour-preserving refactors, and small code changes whose done-condition fully specifies the
behaviour. S4-T2's `detail` to `internal` rename across 15 files is the model case. Paper
screening and the afternoon code sweep need no card; the lane does them when no Auto card is
open ([[Autonomous Lane - Design]] decisions 8 and 9).

**Plan around attended work.** Do not tag a code card Auto if it touches files an attended card
in the same sprint will change. The lane checks this again at run time and stops, but a card
that always stops wastes its slot.

**An Auto card is not free.** It produces a PR to review, roughly 15 minutes, and a code card
costs 16.1 billed CI minutes. Budget the review on a 🟡 day and cap code cards at one per
weekday. Cost table in [[Autonomous Lane - Design]] § *Cost model*.

### The 🤖 Claude gate

**Decided 2026-10-23, narrowed 2026-11-09.** A 🤖 Claude feature is a small feature that
Claude implements on its own: it builds to the design Miguel made, decides the smaller things
that design leaves open, builds and tests on Linux, and opens PRs. Miguel picks it at planning,
says what it builds and what it leaves out, and reviews every PR. Why the split exists:
[[Technical Lead Charter]] § *Who writes the code*.

**A feature's design is Miguel's; the small calls inside it are Claude's (2026-11-09).** What a
feature is (what it does for the user, its scope, its shape across cards) is decided in an
attended session before the feature is picked. Claude may draft the options there, and Miguel
decides. The lane runs no Design card for a whole feature, such as the asset browser. Inside an
implementation card, Claude decides and designs what the card leaves undecided, when the
decision is small, stays in one module and fits the feature's settled direction: it records the
decision in the design note and lists it in the PR, and Miguel accepts or reverses it in
review.

**What makes a good one.** About 2 to 5 cards. Contained: mostly one module, or behind an
existing seam, and nothing Miguel's cards build against in the same sprint. Its ADR-level
decisions already exist. Good sources are work Miguel would rather not write (plumbing, file
handling, glue) and features the [[Roadmap]] or a design note already names.

**What Claude may decide**, by the gate's own rows:

| Row of the gate | Inside a 🤖 Claude feature |
|---|---|
| Reversible, local or obvious | Claude decides and lists it in the PR. |
| Design note: small, settled direction, one module | Claude decides it while implementing, records it in the design note, lists it in the PR, and keeps building. If Miguel's review disagrees, the work goes back. |
| Design note: changes what the feature does or its scope, or shapes several cards | Miguel's, before planning picks the feature (2026-11-09). A card that finds one stops, and the question and a proposed answer go on its board line. |
| ADR: hard to reverse or cross-module | Never Claude's. It exists before planning picks the feature, or the feature's first card drafts it as **Proposed** and nothing is built until Miguel accepts it. |

A decision that changes an existing *Decided* row counts as ADR-level here, whatever its size.

**How it is planned.** A feature is picked only once its design note decides what it builds.
Its cards are cut at planning, or in the attended design session, never by the lane. Until
2026-11-09 a 🤖 Claude Design card let the lane design a whole feature itself (S10-D1 was the
last one).

**How it reports.** Every PR body has a *Decisions I took* section, one line per decision with
its reason, which Miguel accepts or reverses in review. At `/card-close`, any decision that
matters beyond the card goes into the design note.

**Trial terms, decided 2026-10-23; Sprint 09's retro reviews them:**
- Unlike 🤖 Auto, a 🤖 Claude feature **may sit on the sprint's critical path**, so the trial
  tests the lane under real load.
- **Sprint 09 takes headless features only**, proven by `ctest`. From Sprint 10, a feature
  may end in Review / Demo with "needs Miguel's visual check" on its board line.
- Everything else in § *The 🤖 Auto gate* still applies: Linux proof, no
  `.github/workflows/`, and off the files of Miguel's cards.

## Lean model this collapses to

1. **Pick the goal** from the [[Roadmap]] and check its systems' briefs, then **source the
   work** from a design note's *Decided* rows against the code (see *Where plans come from*). Read [[Backlog]] last: task valid fired entries, then refine the rest by
   priority and choose at least one, ideally two or three, with Miguel.
2. **One decision artifact**, where one is owed. An ADR *or* a design note, rarely both, per
   the gate above. Often neither. A light one is drafted in planning. A heavy one becomes a
   **Design** task, and the breakdown stops there.
3. **Implementation.** Always. Miguel writes his own cards, and Claude writes a 🤖 Claude
   feature (§ *The 🤖 Claude gate*).
4. **Docs.** A Definition of Done line, not a stage.

Every task in steps 2 and 3 carries a **kind** in its ID, plus **priority and weight** as
`· P1 · 🟢 Deep`.

## Running a planning session

Planning is two ceremonies (§ *Decide first, then plan*). `/sprint-prep` **contains** the
breakdown and the gate; `/sprint-plan` fits its draft to the new sprint.

The other commands are **triggered out of them**. They are not run in sequence after them.

```mermaid
flowchart TD
    A["/sprint-prep · week 2, Tue to Thu"] --> B["Gather: roadmap · quarter · sprint ·<br/>design notes' Decided rows vs the code"]
    B --> B2["Backlog last: validate fired entries;<br/>rank the rest by priority"]
    B2 --> E["Propose ONE headline goal"]
    E --> E2{"System in play<br/>has a design note?"}
    E2 -->|no| E3["Coverage gap: say it ·<br/>Design card"]
    E2 -->|yes| F["Co-create Epic → Story → Task"]
    E3 --> F
    F --> G{"Artifact gate, per item"}
    G -->|light note| H["Decide it now, in session"]
    G -->|"heavy: ADR / spike"| I["/adr before the boundary, or a<br/>day-1 Design card · story UNSIZED"]
    G -->|neither| J["Straight to a Dev draft"]
    H --> K["Draft cut in the closing sprint note ·<br/>kind · priority · weight · lane passes"]
    I --> K
    J --> K
    K --> CK["🤖 Prep check · lane, the fire after the prep"]
    CK --> SP["/sprint-plan · boundary weekend"]
    SP --> D["Retro · drift check"]
    D --> FIT["Fit to capacity · assign IDs ·<br/>plant the two standing cards"]
    FIT --> L["Write sprint note · board · roadmap · dashboard"]
    L --> M(["Later, on coding days"])
    M --> N["ADR task → /adr"]
    M --> O["Gnarly or new feature → /feature-breakdown"]
    M --> P["impl + spike tasks → code them"]
```

**Which command when:**

| Situation | Command | Timing |
|---|---|---|
| The gate flagged an **ADR**, which is always heavy and always its own task | `/adr <decision>` | Later, on a deep or moderate day. *Not* inside the ceremony. |
| A **light design note** | None. Use the Design Doc template. | Drafted **with Claude during `/sprint-prep`** |
| A **spike** task | None. Just code it. | Its scheduled day. It feeds the artifact afterwards. |
| A story **too big to decompose** inside the ceremony | `/feature-breakdown <feature>` | A dedicated pass, or pre-groom it the week before |
| A **new feature appears mid-sprint** | `/feature-breakdown` | Decompose it in isolation, and park the tasks in the backlog |

**Mental model.** `/sprint-prep` decides and drafts the next board; `/sprint-plan` fits it. `/feature-breakdown` zooms into one card.
`/adr` executes one decision the gate demanded.
