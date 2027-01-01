---
name: after-effects-aep-builder
description: Build production-grade Adobe After Effects (.aep) motion graphics projects, 3D logo reveals, native effect rigs, and customizable templates via pure ES3 ExtendScript and After Effects MCP tools. Use when creating or editing .aep templates, 3D extruded typography, PBR GLB scenes in Advanced 3D, or procedural native AE visual effects.
---

# After Effects `.aep` & Effects Builder

Follow this workflow whenever building an Adobe After Effects project (`.aep`), motion graphics template, logo reveal, or procedural native effect rig.

## 1. Clean `.aep` Template Architecture (Mandatory)

Organize every project into four top-level Project panel folders so end users and editors can customize everything in seconds:

- **`01_EDIT_HERE`** — User-swappable precomps (`01_SWAP_YOUR_LOGO`, `02_EDIT_TEXT`)
- **`02_FINAL_RENDER`** — Clean render-ready master comps (`*_MASTER` 1920×1080, `*_Shorts_9x16` 1080×1920, optional `*_Showcase`)
- **`03_3D_ASSETS`** *(if using `.glb` / `.hdr`)* — Imported 3D models and environment maps
- **`04_RIG_PRECOMPS`** — Procedural mattes, bump maps, extrusion slices, and helper precomps

### Master Control Null (`00_CONTROLS`)
Always place a locked guide/null layer at index 1 of the master comp holding Expression Controls (`Checkbox Control`, `Slider Control`, `Color Control`):
- Keep effect names **strictly under 39 characters** (AE throws an error on `effect("...")` names exceeding 39 bytes).
- Always wrap generated expressions in `try { ... } catch (e) { value; }` so templates never throw expression warnings when users rename or swap layers.
- Support a **1-click Theme Toggle** (e.g., `Dark Theme` checkbox) that switches background ramps, text tint (`ADBE Tint`, never `ADBE Fill` opacity), and floor reflection fades together.

## 2. Pure ES3 ExtendScript Rules

Adobe After Effects ExtendScript is strictly **ECMAScript 3**:
- **Never use:** `let`, `const`, arrow functions (`=>`), template literals, `class`, destructuring, `Array.prototype.map/forEach`, or trailing commas in object/array literals.
- **Always use:** `var`, `function () {}`, classic `for (var i = 0; i < arr.length; i++)` loops, and explicit `try { ... } catch (e) {}` guards for version-dependent properties.
- **Undo Groups:** If executing via an MCP tool that already wraps calls in an undo group, do not nest `app.beginUndoGroup()`/`app.endUndoGroup()`.

## 3. Visual Verification Loop (Non-Negotiable)

Never assume a generated `.aep` looks right without rendering and inspecting key frames:
1. Save the `.aep` first so progress is persisted.
2. Render 4–6 key frames across the timeline (`comp.saveFrameToPng(timeSec, new File(path))`) covering intro, mid-transition, peak FX, text reveal, and final hero lock.
3. Stitch frames into a contact sheet and visually inspect:
   - Framing, headroom, and text legibility (no overlaps on 16:9 or 9:16).
   - 3D camera/parenting direction (confirm transforms didn't invert when parenting).
   - Lighting exposure (avoid summing multiple >100% lights in Advanced 3D).
   - Zero expression errors (`prop.expressionError === ""`).

## 4. Reference Guides

Read these before writing complex ExtendScript or 3D/FX rigs:
- [references/extendscript-gotchas.md](references/extendscript-gotchas.md) — Exact AE CC 2020–2027 matchNames, hidden properties, parenting traps, and GPU bug workarounds.
- [references/effects-and-3d-recipes.md](references/effects-and-3d-recipes.md) — Proven zero-plugin native AE recipes (3D Glass + Liquid Ink, Multi-Bevel 18K Champagne Gold 3D Text, Live 3D Mirror Reflections, PBR `.glb` 512 px/m scaling, Curled Flying Papers, and Light ↔ Dark Wipe Showcases).
