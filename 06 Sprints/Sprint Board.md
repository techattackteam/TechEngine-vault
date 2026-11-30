---

kanban-plugin: board

---

## 📥 Backlog

- [ ] Full backlog → [[Backlog]]


## Story A: Day 1

- [ ] **S12-D2** · Engine assets and the renderer's settings asset · P1 · 🟢 Deep · 4-6h


## Story B: The engine's shaders are files

- [ ] **S12-T1** · The forward shader leaves the code · P1 · 🟢 Deep · 4-6h · after S12-D2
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
- [ ] **S12-T10** · A shortcut system · P2 · 🟠 Moderate · 2-3h · after S12-T9


## Story F: Editor refinement

- [ ] **S12-T11** · The editor scales with the display · P3 · 🟠 Moderate · 2-3h


## Story G: Two designs from the Backlog

- [ ] **S12-D4** · The null render device · P2 · 🟠 Moderate · 2-3h
- [ ] **S12-D5** · How a create shows its progress · P3 · 🟠 Moderate · 2-3h


## Story H: The lane's cards

- [ ] **S12-P1** · Research clustered forward shading · P2 · 🤖 Auto · report-only
- [ ] **S12-T12** · `logs/` is git-ignored · P3 · 🤖 Auto


## Story I: Prepare Sprint 13

- [ ] **S12-D3** · Prepare Sprint 13 · P1 · 🟠 Moderate · 2-3h · week 2, Tue to Thu (planned Tue Dec 8)
- [ ] **S12-P3** · Check Sprint 13's cut · P2 · 🤖 Auto · report-only · not before S12-D3 is in Done


## 🔨 In Progress

- [ ] **S12-D1** · Triage the renderer's debug tools · P1 · 🟡 Light · 1-2h


## 👀 Review / Demo

- [ ] **S12-T3** · The light components · P1 · 🤖 Claude · 2-3h · PR #240, branch `S12-T3/light-components` · Miguel accepts or reverses its seven *Decisions I took*
- [ ] **S12-P2** · The prep check runs after the prep · P2 · 🤖 Auto · PR #241, branch `S12-P2/prep-check-after-prep` · merge before S12-D3 (Tue Dec 8)


## ✅ Done: Sprint 12





%% kanban:settings
```
{"kanban-plugin":"board"}
```
%%