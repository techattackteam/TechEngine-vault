---

kanban-plugin: board

---

## 📥 Backlog

- [ ] Full backlog → [[Backlog]]


## Story A: Day 1



## Story B: The engine's shaders are files

- [ ] **S12-T14** · The shader asset · P1 · 🟢 Deep · 4-6h · after S12-D2
- [ ] **S12-T15** · The renderer's settings asset · P1 · 🟢 Deep · 4-6h · after S12-T14
- [ ] **S12-T1** · The forward shader leaves the code · P1 · 🟢 Deep · 4-6h · after S12-T13 and S12-T15
- [ ] **S12-T2** · Reload shaders · P2 · 🟠 Moderate · 2-3h · after S12-T1


## Story C: Lights as data

- [ ] **S12-T4** · Every light and camera in the packet · P1 · 🟠 Moderate · 2-3h · after S12-T3
- [ ] **S12-T5** · Inspector field hints · P2 · 🟠 Moderate · 2-3h · after S12-T3


## Story D: Seeing what the renderer does

- [ ] **S12-T6** · The shape pass · P1 · 🟢 Deep · 4-6h · after S12-T4
- [ ] **S12-T7** · Camera and light visualizers · P1 · 🤖 Claude · 2-3h · not before S12-D1 and S12-T6 are in Done
- [ ] **S12-T8** · View modes · P2 · 🟠 Moderate · 2-3h · after S12-D1 and S12-T1


## Story E: The gizmo

- [ ] **S12-T9** · ImGuizmo moves the selection · P1 · 🟢 Deep · 4-6h
- [ ] **S12-T10** · A shortcut system · P2 · 🟠 Moderate · 2-3h · after S12-T9 · moves to Sprint 13 if the sprint gets tight, after S12-T11


## Story F: Editor refinement

- [ ] **S12-T11** · The editor scales with the display · P3 · 🟠 Moderate · 2-3h · first to move to Sprint 13 if the sprint gets tight


## Story G: Two designs from the Backlog

- [ ] **S12-D4** · The null render device · P2 · 🟠 Moderate · 2-3h
- [ ] **S12-D5** · How a create shows its progress · P3 · 🟠 Moderate · 2-3h


## Story H: The lane's cards

- [ ] **S12-T12** · `logs/` is git-ignored · P3 · 🤖 Auto


## Story I: Prepare Sprint 13

- [ ] **S12-D3** · Prepare Sprint 13 · P1 · 🟠 Moderate · 2-3h · week 2, Tue to Thu (planned Tue Dec 8)
- [ ] **S12-P3** · Check Sprint 13's cut · P2 · 🤖 Auto · report-only · not before S12-D3 is in Done


## 🔨 In Progress



## 👀 Review / Demo



## ✅ Done: Sprint 12

- [x] **S12-P1** · Research clustered forward shading · P2 · 🤖 Auto · report-only: vault `41fca02`, **Dec 1**. [[Renderer - Clustered Shading Report]] maps the paper, current practice and v1 onto six questions for E2b's light cluster card; it decides nothing.
	- **The paper itself could not be opened** (its hosts are outside the sandbox's allowlist, as on Nov 3), so its rows rest on abstracts and search extracts. Check any number before a card relies on it.
	- **v1 never culled a light:** a `continue;` before the sphere test put every light in every cluster, with an unchecked 100-light cap. So [[Renderer - Design]]'s "as in v1" can carry v1's grid and bounds pass, not its assignment.
- [x] **S12-T13** · The engine's asset folder · P1 · 🤖 Claude · 2-3h: #243 (`c1dce18b`), **Dec 1**. Built by Claude in an attended session, not by the lane, and built and pushed by Miguel. The editor reads `engine://assets/` in place, and engine records are indexed, owned, unlisted and undeletable ([[Resources - Design]] § *Engine assets in the index, as built*). Unblocks S12-T1 on this side and gives S12-T11 its `engine/editor` folder.
	- **Ownership is the record's path, not a field:** a path at or under `engine://assets` is engine-owned. The engine root has no `server` side, which the note's "same side rules" did not say.
	- **The six *Decisions I took* never reached the PR**, whose body is empty. They are listed only in the design note, so the DoD line on accepting them has nothing to tick for this card.
	- **Miguel deleted the header comments**, both the ones Claude wrote and the older ones in `AssetIndex.hpp` and `AssetNaming.hpp`. *Retro:* Claude's contract comments failed the comment bar again.
	- *Retro:* the squash also carries about 200 `projects/dev` files: the AnotherTest import, `Startup.tescene` and a deleted `TestMaterial.tematerial`. None of them is the card's work, and nothing in the PR says they were meant to ride along.
- [x] **S12-P2** · The prep check runs after the prep · P2 · 🤖 Auto: #241 (`5428f153`), **Nov 30**, well before S12-D3 (Tue Dec 8). `/sprint-prep` starts without the brief, and `/sprint-plan` reads the prep check and plants it behind the prep card. The PR has no review conversation.
	- **It went past its `done:` clause:** `weekly-review.md`'s step 6 still named the brief card, so the lane fixed it in a separate commit and offered it for revert. It merged as written.
	- The lane's routine still owes step 4's card-wait line ([[Autonomous Lane - Routine Prompt]] § *Routine configuration*), so S12-P3 relies on its own text to wait until the paste.
	- #242, a second PR from the same branch, was opened and closed unmerged on Nov 30.
- [x] **S12-T3** · The light components · P1 · 🤖 Claude · 2-3h: #240 (`7bcd307b`), **Nov 30**, three days before the Dec 3 date S12-T4 needed. The fields are in [[Renderer - Design]] § *The light components as built*. Unblocks S12-T4 and S12-T5.
	- **All seven *Decisions I took* stand, with zero reversals for the retro.** Miguel merged the PR without a review conversation, so nothing records a decision he weighed and kept.
	- **No direction field:** a directional or spot light shines along its entity's local -Z, as a `Camera` looks, so the gizmo (S12-T9) turns lights too.
	- **Left open for the lit pass:** whether a spot light's lumens spread over its cone or the full sphere. Nobody has opened the inspector on a light in a running editor yet.
	- The apps' duplicated `configureSimulation` registrations grew by three lines each, as the PR said they would ([[Backlog]], *Code sweep leftovers: apps*).
- [x] **S12-D2** · Engine assets and the renderer's settings asset · P1 · 🟢 Deep · 4-6h: vault `d4b38d5`, **Nov 30**, a day ahead of plan. Engine assets are read in place from the repository's `engine/assets/`, enter the index as a second root, stay out of the browser and show in pickers, and a project names each settings asset in `[settings]` ([[Project - Design]] § *Engine assets* and § *Settings in the manifest*, [[Resources - Design]] § *Engine assets in the index*). The cut made Story B five cards and unblocks S12-T13 (the lane's) and S12-T14. The sprint is now about one slot over, so S12-T11 and then S12-T10 move to Sprint 13 if it gets tight.
	- **Two clauses had no referent:** a development editor's `<exe dir>/engine` is not filled at all, because the editor mounts the repository's `engine/` in place and only a shipped editor gets a copy. The bake needed no ADR-025 §6 amendment, because its roots already include settings assets.
	- **Miguel asked whether mounting all of `engine/` shows the shaders.** The mount can reach the module sources, but only the index lists files, and the browser leaves engine records out. Pickers keep listing engine assets, at his call.
	- **Nothing can edit the settings asset yet:** that waits on *Design the asset edit path* ([[Backlog]]), so `projects/dev` commits its asset by hand in S12-T1.
	- *Retro:* Claude wrote card names into the rows before the cut existed, so the shader asset's format was first given to S12-T1 instead of S12-T14. It was caught and fixed before the commit.
- [x] **S12-D1** · Triage the renderer's debug tools · P1 · 🟡 Light · 1-2h: vault `c8d4379`, **Nov 27**. The visualizers are product, an E2 row in the [[Capability Map]]'s Editor section beside T3. The view modes and the heat map are tools for building the renderer, not product, so [[Renderer - Brief]] lost its view-modes Should and scenario 5. S12-T7 and S12-T8 are unblocked on this side; Story A still waits on S12-D2.
	- **The clause "whether a shipped game keeps the view modes" had no referent:** no shipping build exists (ADR-011 has one *Release / Shipping* row), and the runtime has no view record. "Not product" answered it, and S12-T8's runtime clause became "none".
	- **The card grew a rule:** after a search of Unreal, Unity, Godot and Bevy, Miguel decided that every renderer feature card says how its work and cost can be seen, on shared tooling built once ([[Renderer - Design]] § *Decided*, *Every feature shows itself*). The stats panel and GL debug groups went to the [[Backlog]]. When GPU zones land is now an open question that amends ADR-013 §8, Miguel's call before Sprint 13's lit pass.
	- **The million cubes trigger had fired unnoticed** with S11-T9. Miguel moved it to scripting (E11), because v1 drove the cubes from scripts.
	- *Retro:* Claude wrote the brief's scenario 5 removal before Miguel had answered that question, taking it from "just for the renderer". A 🟡 triage also absorbed research and a process rule, so it ran well past 1-2h.




%% kanban:settings
```
{"kanban-plugin":"board"}
```
%%