---

kanban-plugin: board

---

## 📥 Backlog

- [ ] Full backlog → [[Backlog]]


## Story A: Lighting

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

- [ ] **S13-T12** · The startup load opens an existing `Startup.tescene` · P2 · 🤖 Auto · not before S13-T11 is in Done


## Story G: Prepare Sprint 14

- [ ] **S13-D3** · Prepare Sprint 14 · P1 · 🟠 Moderate · 2-3h · Tue Dec 22
- [ ] **S13-P1** · Check Sprint 14's cut · P2 · 🤖 Auto · report-only · not before S13-D3 is in Done


## 🔨 In Progress



## 👀 Review / Demo

- [ ] **S13-T11** · Move every core component into `core/components/` · P2 · 🤖 Auto: #271, branch `S13-T11/core-components`, opened Mon Dec 14 by the morning fire. Green on `linux-debug` here (1694 of 1694). Three commits: the move; the six component tests moved to `tests/components/`, which the card did not name (revert it to keep them where they were); and the lights grouped under `components/light/` at Miguel's review (Dec 14). The design notes' and Backlog's paths already follow.


## ✅ Done: Sprint 13

- [x] **S13-T3** · The surface reads the whole standard material · P1 · 🟠 Moderate · 2-3h: #269 (`98ce54e6`), **Dec 12**, the same day as S13-T2. The forward stage reads every input of the standard material, and view modes show roughness, metallic, occlusion and the mapped normal ([[Lighting - Design]] § *The surface as built*). S13-T4 now waits on nothing.
	- **Two of the card's clauses changed at `/card-start`:** the card's one struct became two, because ADR-029 §1 gives a surface metallic and the Metallic view needs it. The Base Colour view mode was dropped, because Unlit already shows the base colour. The note's open question became a decision: emissive is in cd/m². Its other half, whether import reads the emissive strength, had been answered in code since #203.
	- **The back-face flip exposed a bug in [[Renderer - Design]]'s row *A mirrored instance*:** a double-sided bucket had no mirrored twin, so `gl_FrontFacing` was backwards on a mirrored double-sided instance. Three new buckets fix it, so E2 now has twelve pipelines.
	- **Not done:** the four Khronos test scenes and their captures are not in `projects/dev`, although the card's `done:` clause required them. S13-T4's MetalRoughSpheres capture needs them.
	- *Retro:* the session's review caught three defects before merge: a shader that did not compile, a normal map sampled with no texture, and `packed`, a GLSL reserved word. The merged `Forward.teshader` was built before the last two edits, so it still holds the stub `toShadingInputs`. Nothing reads that function before S13-T4, which rebuilds the asset. The PR has no review conversation.

- [x] **S13-T2** · The material's specular value · P2 · 🟠 Moderate · 2-3h: #268 (`2ee67649`), **Dec 12**, the sprint's first day, two days before its planned Mon Dec 14. `.tematerial` version 2 stores `specular` as its last field, and the GPU record carries it at byte 84 ([[Lighting - Design]] § *Decided: the lit model*). S13-T3 now waits on nothing.
	- **The design note disagreed with the card:** its row said a version 1 file reads 0.5, written before ADR-016 §4's Dec 11 amendment. `/card-start` caught it; the code refuses version 1 as the card says, and the row now matches.
	- **The dev project's 50 materials were rewritten by a byte patch**, not a re-import: no path re-imports a model, and a re-import would mint new IDs. Putting `specular` last made the patch a version change plus 0.5f appended. The one-off script was not committed.
	- **The assimp question is answered:** v6.0.5 passes both glTF extensions through, and import ignores them on purpose. The note's open question became a *Decided* row, with the two traps a later reader would hit.
	- *Retro:* the PR has no review conversation, because the review ran in the session and found no defects. Its body still says the assimp finding is "to be recorded at card close" and has no verification section; CI was green on every leg.
- [x] **S13-T1** · The HDR image and GPU zones · P1 · 🟢 Deep · 4-6h: #267 (`ea44f329`), **Dec 11**, a week ahead of its plan and the day before the sprint opened. Views draw an `Rgba16F` image that a final pass tonemaps and encodes ([[Lighting - Design]] § *The image*). S13-T3 now waits only on S13-T2, and S13-T14 only on S13-T11.
	- **The GPU zones landed against the note as written.** It said "one per pass on the ordered pass list"; the GL device now opens one per render pass on a literal site record, so the grid and the shapes share the view's zone. The first proposal used runtime names, which ADR-013 §6 forbids, and was caught before any code. CI's private-plumbing guard predated ADR-013 §8's amendment and had to name the two client headers.
	- **Scope grew at `/card-start`:** Miguel added the tonemap choice in `.terenderer` with a scene-view preview, and *None* at review. *Retro:* the headline (an HDR image, exposure, one curve and the zones) was a light card. Three folded Backlog entries, the scope above, and a heavier `/card-start` choice (the scene view's exposure through the snapshot) made it 🟢, and each should have been its own card ([[Planning Workflow - Artifact Gate]] § *A card keeps to its headline*).
	- **Caught before merge:** PBR Neutral's desaturation was 0.5, not 0.15, which the final-pass case would have failed; the snapshot passed `hasMainCamera` as `findMainCamera`'s warning flag, which inverted it and crashed about 120 editor cases; and the startup re-import exposed a read past `#endif` in the shader importer, there since #244, now fixed.
	- *Retro:* the PR body still says "Final test run: <fill in>". No Tracy capture of the three zones and no side-by-side view of the four curves has been seen yet.
- [x] **S13-T10** · The renderer's stats panel and GL debug groups · P1 · 🤖 Claude · 2-3h: #266 (`d8887e32`), **Dec 11**, the day before the sprint opened, on an extra lane fire. The counts are one view's with a view count, the record rides on `RenderTiming`, and debug names are fields of the buffer and pass descriptions ([[Renderer - Design]] § *The stats record and debug names*). Story D ends here, and S13-T1 now waits on nothing.
	- **Review reversed one decision:** the lane's separate `ClientApp::requestMainFrameWithin` became a `withinSeconds` argument on `requestMainFrame`, defaulting to 0. The other decisions in the PR stood.
	- **Review added scope:** the panel samples its stats every 0.25 s whatever input does, through a timed wait on main, and the window title lost FPS and TPS, because it refreshed only when main woke. TPS is now shown nowhere.
	- *Retro:* the PR body ends with a "Generated by Claude Code" line, against `CLAUDE.md` rule 10. The squashed commit carries no trailer. The PR's only review comment is the inline one above; the two scope changes were asked for outside the PR.




%% kanban:settings
```
{"kanban-plugin":"board"}
```
%%