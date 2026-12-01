---

kanban-plugin: board

---

## 📥 Backlog

- [ ] Full backlog → [[Backlog]]


## Story A: Day 1



## Story B: The engine's shaders are files

- [ ] **S12-T13** · The engine's asset folder · P1 · 🤖 Claude · 2-3h · not before S12-D2 is in Done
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
- [x] **S12-T3** · The light components · P1 · 🤖 Claude · 2-3h: #240 (`7bcd307`), **Nov 30**, two days ahead of its Dec 3 deadline. The three lights are plain components in `core`, and the lane's seven *Decisions I took* stand as written in [[Renderer - Design]] § *The light components as built*. Unblocks S12-T4 and S12-T5.
	- **No decision was reversed.** The PR merged with no review conversation, so nothing records what was weighed and kept; this entry comes from the card, the PR and the diff alone.
	- The apps' duplicated `configureSimulation` registrations grew by three lines each, as the PR said they would ([[Backlog]], *Code sweep leftovers: apps*).
- [x] **S12-P2** · The prep check runs after the prep · P2 · 🤖 Auto: #241 (`5428f15`), **Nov 30**, ahead of S12-D3 on Dec 8. The commands now match [[Planning Workflow - Artifact Gate]] § *Decide first, then plan*. The PR merged with no review conversation.
	- **One commit went past the `done:` clause:** `weekly-review.md` step 6 still named the brief card, which no longer exists, so it now names the prep check. It merged as written.
	- #242, a second PR from the same branch, was opened and closed unmerged on Nov 30.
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