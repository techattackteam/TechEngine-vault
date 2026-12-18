# 📺 Channel

How TechEngine is shown to developers on YouTube. It is the engine company's first step
([[Vision]] § *What the company is*): developers who follow the channel are its first users.
Decided 2026-10-23, Miguel as product owner.

## Three kinds of video

| Kind | What it shows | When |
|---|---|---|
| **Showcase** | One engine system, as it lands (the renderer, voxel terrain, networking), in a scene shaped like the [[Reference Game]] | **About one a month, starting with E3.** E1, E2 and E2b each end in an internal demo; from E3 on, each goal gets a public showcase when it has something worth a cinematic, and never two goals in a row go without one ([[Principles]] P4, amended 2026-12-18). |
| **Devlog** | A TechAttack stage, showing the game grow and the engine carrying it | One per stage, in Phase 2 |
| **Short** | Something fun or surprising a system just did | Any time; informal and outside the plan |

Tutorials (how to make a game with TechEngine) wait until the SDK and the editor are stable
enough to teach.

## How a video fits the plan

- **A showcase is a cinematic**: an edited, professional video, not live footage of someone
  editing (2026-10-31). It is recorded with OBS while the runtime flies a camera path in real
  time; the engine itself records no video ([[Capability Map]] § *Cinematics*, 2026-11-27).
- **A showcase is part of its goal's Definition of Done.** The goal is not done until its video
  is out.
- **Recording and editing are real work**, so each showcase gets its own card in the goal's
  last sprint, sized like any other card and counted against capacity.
- **Goals are sized to about a month** so the cadence holds. A goal that grows past that is
  split, and its first half gets the showcase.
- **Shorts never get a card.** If a short would cost a planned slot, it waits.

## Videos

Each showcase's outline lives in `01 Product/Showcases/`, written with `/showcase`.

| Goal | Working title | Status | Link |
|---|---|---|---|
| | | | |

## Decided

| Question | Answer | Date |
|---|---|---|
| Where the first public showcase launches | **E3**, not E2. The first video must show a very strong renderer: E2 has no shadows and no ambient occlusion, while E3 brings the physically based sky, a moving sun, dynamic sun shadows and ambient occlusion. E2 and E2b end in internal demos, and P4 is amended accordingly. | 2026-12-18, `/product-review` |
| Ambient occlusion in E3 | Ambient occlusion joins E3's scope alongside the sky, moving sun and sun shadows ([[Roadmap]], [[Capability Map]] § *Renderer*, [[Renderer - Brief]]). | 2026-12-18, `/product-review` |

## Open questions

- The channel's name, and whether it is TechEngine's or Miguel's.
- Whether showcases are narrated, captioned or both.
