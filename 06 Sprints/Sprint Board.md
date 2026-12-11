---

kanban-plugin: board

---

## 📥 Backlog

- [ ] Full backlog → [[Backlog]]


## Story A: Lighting

- [ ] **S13-T1** · The HDR image and GPU zones · P1 · 🟠 Moderate · 2-3h · after S13-T10
- [ ] **S13-T2** · The material's specular value · P2 · 🟠 Moderate · 2-3h
- [ ] **S13-T3** · The surface reads the whole standard material · P1 · 🟠 Moderate · 2-3h · after S13-T1 and S13-T2
- [ ] **S13-T4** · The lit model and the sun · P1 · 🟢 Deep · 4-6h · after S13-T3
- [ ] **S13-T5** · Local lights · P1 · 🟠 Moderate · 2-3h · after S13-T4 and S13-T10
- [ ] **S13-T13** · Cubemaps in the device · P2 · 🟠 Moderate · 2-3h
- [ ] **S13-T14** · `SkyLight` and the sky background · P1 · 🟠 Moderate · 2-3h · after S13-T1 and S13-T11


## Story B: The null device

- [ ] **S13-T6** · The null device · P2 · 🟢 Deep · 4-6h · after S13-T11


## Story C: Background tasks

- [ ] **S13-T7** · Background tasks report their progress · P3 · 🤖 Claude · 4-6h · not before S13-T11 is in Done
- [ ] **S13-T8** · The task toasts and the Background Tasks window · P3 · 🟠 Moderate · 2-3h · after S13-T7
- [ ] **S13-T9** · Cancel a background task · P3 · 🟠 Moderate · 2-3h · after S13-T8 and S13-T6


## Story D: The renderer shows its cost



## Story E: Camera paths

- [ ] **S13-D1** · Cinematics brief · P1 · 🟡 Light · 1-2h
- [ ] **S13-D2** · Design camera paths · P1 · 🟠 Moderate · 2-3h · after S13-D1


## Story F: The lane's cards

- [ ] **S13-T11** · Move every core component into `core/components/` · P2 · 🤖 Auto · first scheduled fire, Mon Dec 14
- [ ] **S13-T12** · The startup load opens an existing `Startup.tescene` · P2 · 🤖 Auto · not before S13-T11 is in Done


## Story G: Prepare Sprint 14

- [ ] **S13-D3** · Prepare Sprint 14 · P1 · 🟠 Moderate · 2-3h · Tue Dec 22
- [ ] **S13-P1** · Check Sprint 14's cut · P2 · 🤖 Auto · report-only · not before S13-D3 is in Done


## 🔨 In Progress



## 👀 Review / Demo

- [ ] **S13-T10** · The renderer's stats panel and GL debug groups · P1 · 🤖 Claude · PR #266 (`S13-T10/renderer-stats`) · review and merge before S13-T1 starts; accept or reverse the 7 decisions in the PR


## ✅ Done: Sprint 13





%% kanban:settings
```
{"kanban-plugin":"board"}
```
%%