---

kanban-plugin: board

---

## 📥 Backlog

- [ ] Full backlog → [[Backlog]]


## Story A: Close E2

- [ ] **S15-T1** · Check generated tangents · P1 · 🟠 Moderate · 2-3h
- [ ] **S15-T2** · Mesh bounds, and `F` frames the real size · P1 · 🤖 Claude · 3-4h · not before S15-T1 is in Done
- [ ] **S15-T3** · Measure Bistro · P1 · 🟠 Moderate · 2-3h · after S15-T2
- [ ] **S15-T4** · Choose the default curve · P1 · 🟡 Light · 1h · after S15-T3
- [ ] **S15-T5** · Record E2's internal demo · P1 · 🟡 Light · 1-2h · after S15-T1 to S15-T4


## Story B: TAA

- [ ] **S15-D3** · Design TAA · P2 · 🟢 Deep · 4-6h


## Story C: Open E2b

- [ ] **S15-D2** · Design compute shaders as assets · P1 · 🟠 Moderate · 2-3h
- [ ] **S15-T6** · Compute and buffer read-back in the device · P1 · 🟠 Moderate · 2-3h


## Story C2: Many lights

- [ ] **S15-T17** · The depth pre-pass · P1 · 🟠 Moderate · 2-3h
- [ ] **S15-T11** · Light tiles and depth bins · P1 · 🟢 Deep · 4-6h · after S15-T6 and S15-D2's build card
- [ ] **S15-T12** · The light views · P1 · 🟡 Light · 1-2h · after S15-T11
- [ ] **S15-T15** · Copy the selection over a grid · P1 · 🟠 Moderate · 2-3h
- [ ] **S15-T19** · Build and measure Bistro at night · P1 · 🟠 Moderate · 1-2h · after S15-T3, S15-T11, S15-T15 and S15-T17


## Story C3: Many objects

- [ ] **S15-T13** · Group draws once per packet, and interpolate on the GPU · P1 · 🟢 Deep · 4-6h · after S15-T6 and S15-D2's build card
- [ ] **S15-T14** · Cull instances per view on the GPU · P1 · 🟢 Deep · 3-4h · after S15-T13 and S15-T2
- [ ] **S15-T18** · See the culling from outside · P2 · 🟡 Light · 1-2h · after S15-T14
- [ ] **S15-T16** · Build and measure the room · P1 · 🟠 Moderate · 1-2h · after S15-T14, S15-T15 and S15-T17


## Story D: Lane cards from the Backlog

- [ ] **S15-T7** · Component registration reads its own tag · P3 · 🤖 Auto · 1-2h
- [ ] **S15-T8** · Two missing editor tests · P3 · 🤖 Auto · 1h · not before S15-T7 is in Done
- [ ] **S15-T9** · The delete warning counts every user of a file · P3 · 🤖 Auto · 1h
- [ ] **S15-T10** · Reorder root entities in the hierarchy · P3 · 🤖 Claude · 2-3h · not before S15-T2 is in Done


## Story E: Prepare Sprint 16

- [ ] **S15-D4** · Prepare Sprint 16 · P1 · 🟠 Moderate · 2-3h · Tue Jan 12
- [ ] **S15-P1** · Check Sprint 16's cut · P2 · 🤖 Auto · report-only · not before S15-D4 is in Done


## 🔨 In Progress



## 👀 Review / Demo



## ✅ Done: Sprint 15

- [x] **S15-D1** · Design E2b's clusters, depth pre-pass and culling · vault `1bbe324` · 2026-12-29 · The clusters in the title were not designed: Miguel took a bit mask per screen tile and per depth bin, which drops no lights and is what Unity URP and Godot ship. That left two of the report's six questions, occupied clusters and the cap, with no referent. He kept to raster techniques with no temporal cleanup, and reversed one proposal: the depth pre-pass comes in E2b, not E3 ([[Renderer - Design]] § *Many lights: tiles and depth bins*, § *The depth pre-pass*). The card's "copies of the reference models" could not hold 60 fps before mesh LOD, so the brief now asks for a room of small meshes, and Bistro or Sponza as the second scene. Written and then dropped: a bug card for turning meshes that shrink, because `S15-T13` fixes it, and a freeze switch, replaced by Miguel's idea of culling the scene view with the game camera. ADR-028 §5 was amended before the measurement it asked for: the only timing is a stand-alone copy of the CPU steps, so `S15-T16` gives the first real one. Retro: two research agents disagreed on what Unity and Godot ship, and our own report had Godot wrong; reading the engines' source settled it. Persson, Doom Eternal and idTech 6 stay unread. Nothing to see: a design card. Unblocks `S15-D3`, and Stories C2 and C3 with `S15-T6` and `S15-D2`; Story C stays open with those two.




%% kanban:settings
```
{"kanban-plugin":"board"}
```
%%