# After Effects AEP & Effects Builder — Agent Skill

An open-source, battle-tested **Agent Skill (`SKILL.md`)** for building production-ready **Adobe After Effects (`.aep`) projects, 3D motion graphics, native effect rigs, and customizable templates** via pure ES3 ExtendScript and After Effects MCP tools.

Compatible with **Antigravity**, **Claude Code**, **Cursor**, **Gemini CLI**, and any agent supporting the `SKILL.md` standard.

## What's Included

- **`skills/after-effects-aep-builder/SKILL.md`** — Core workflow for designing clean `.aep` folder structures, 1-click logo-swap rigs, control nulls (`Checkbox`/`Slider` theme switchers), Light ↔ Dark showcase wipes, and multi-aspect (16:9 + 9:16) deliverables.
- **`references/extendscript-gotchas.md`** — Real-world After Effects CC 2020–2027 ExtendScript pitfalls and exact fixes (`ADBE Calder` / Advanced 3D renderer naming, `ADBE Bevel Styles` plural matchName, 39-character effect name limit, parenting transform order, `ADBE Fill` vs `ADBE Tint`, `ADBE Text Range Shape` Square vs Ramp Up, `APC Shatter` property indices, and `ADBE Fractal Noise` GPU VRAM bleed).
- **`references/effects-and-3d-recipes.md`** — Zero-plugin native AE recipes:
  - 3D Clear Glass + Organic Liquid Ink Fill (`CC Glass` pillow bump map + `Turbulent Displace` + `Roughen Edges` + `Radial Wipe` rim chase)
  - 4-Layer Multi-Bevel Porcelain & 18K Champagne-Gold 3D Text + Live 3D Mirror Reflections
  - PBR `.glb` 3D Model Import & Exact `512 px/m` Scaling in AE Advanced 3D
  - Curled 3D Flying Paper Reveal (`CC Page Turn` + 3D cast shadows + camera Depth of Field)
  - Light ↔ Dark Diagonal Glow Wipe Showcase Rig

## Installation

### Option 1 — CLI (`npx skills`)
```bash
npx skills add ArimokaDesigns/after-effects-aep-builder-skill
```

### Option 2 — Manual Install
Copy the `skills/after-effects-aep-builder/` folder into your agent's skills directory:
- **Antigravity / Global Agents:** `~/.agents/skills/after-effects-aep-builder/`
- **Claude Code:** `~/.claude/skills/after-effects-aep-builder/`
- **Project-local:** `<your-workspace>/.agents/skills/after-effects-aep-builder/`

## Created By

**Arimoka Designs**
- YouTube: https://www.youtube.com/@ArimokaDesigns
- Contact: designsanimo@gmail.com

## License

MIT License — see [LICENSE](LICENSE).
