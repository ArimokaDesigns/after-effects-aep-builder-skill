# After Effects ExtendScript Gotchas & Exact MatchNames (CC 2020–2027)

Battle-tested pitfalls discovered while building automated `.aep` rigs in After Effects.

## 1. Renderer MatchNames (Classic 3D vs Advanced 3D vs C4D)
- **Advanced 3D (AE 24–27+):** `"ADBE Calder"` (does **not** contain the word `"advanced"`).
- **Cinema 4D:** `"ADBE Ernst"`
- **Classic 3D:** `"ADBE Advanced 3d"` (counter-intuitively, this is Classic 3D).
- **Rule:** Always set `comp.renderer = "ADBE Calder"` *before* accessing 3D Text Geometry Options (`Extrusion Depth`, `Bevel Style`) or importing `.glb` PBR models.

## 2. 3D Text Geometry & Material MatchNames
- Bevel Style is **plural**: `"ADBE Bevel Styles"` (`1 = None`, `2 = Angular`, `3 = Convex`, `4 = Concave`). Writing singular `"ADBE Bevel Style"` throws.
- Bevel Depth: `"ADBE Bevel Depth"`
- Extrusion Depth: `"ADBE Extrsn Depth"`
- In Advanced 3D (`ADBE Calder`), `"ADBE Reflection Coefficient"` and `"ADBE Glossiness Coefficient"` are **hidden** and throw if written — Advanced 3D derives reflections automatically from `"ADBE Metal Coefficient"` + `"ADBE Specular Coefficient"` + `"ADBE Shininess Coefficient"` + an `LightType.ENVIRONMENT` HDRI light.

## 3. Parenting Order Trap (Inverted Animations)
- When executing `child.parent = parentNull` at `comp.time = 0`, AE preserves the child's current visual world transform by baking the **inverse** of `parentNull`'s `t = 0` transform onto the child.
- **Rule:** Always keep `parentNull` at neutral identity (`Position`, `Rotation = [0, 0, 0]`, `Scale = [100, 100, 100]`) while parenting all children, and **only add keyframes to `parentNull` afterward**.

## 4. Effect Name 39-Byte Limit
- AE truncates/rejects `layer.effect("...")` names longer than **39 bytes**.
- Keep Expression Control names short and clean (e.g., `"Dark Theme"`, `"Glow Intensity"`, `"Shadow Opacity"`).

## 5. Safe Effect Property Access
- **2D Rotation:** Always use `"ADBE Rotate Z"` (not `"ADBE Rotation"`, which returns `null`).
- **Simple Choker:** Param 1 is `View` (`1..2`), Param 2 is `Choke Matte` — use `eff.property("Choke Matte")` by name.
- **Fill (`ADBE Fill`):** Param 1 is `Fill Mask`, Param 2 is `All Masks`, Param 3 is `Color` — use `eff.property("Color")`. Note that `ADBE Fill` Opacity controls the entire layer's alpha (0 = invisible), NOT blend-with-original. To conditionally recolor text/layers for Light vs Dark themes, use **`ADBE Tint`** (`Map Black To`, `Map White To`, and `Amount to Tint` `0..100`).
- **Hue/Saturation (`ADBE HUE SATURATION`):** Uses a custom Channel Control blob rather than simple numeric indices. For keyframeable saturation/lightness via script, prefer **`ADBE Vibrance`** or **`ADBE Color Balance (HLS)`**.
- **Shatter (`APC Shatter`):** MatchName is `"APC Shatter"` (not `"ADBE Shatter"`). `property(1)` (`View`): `1 = Rendered`, `2 = Wireframe`, `3 = Wireframe + Forces`. `property(49)` (`Camera System`): `1 = Camera Position`, `2 = Corner Pins`, `3 = Comp Camera`.

## 6. Text Animator Range Selector Direction
- For a clean left-to-right text reveal that starts **100% hidden** and ends **100% visible**:
  - Set `ADBE Text Opacity = 0` inside Animator Properties.
  - Set `ADBE Text Range Shape = 1` (**Square** — not Ramp Up, which leaves trailing characters visible at `t = 0`!).
  - Animate `ADBE Text Percent Start` from `0` → `100` (with `End = 100`).

## 7. Shape Layer Group Z-Order
- Inside a single Shape Layer's `ADBE Root Vectors Group`, **Group 1 renders ON TOP of Group 2**.
- Example (YouTube Play Button): Add `PlayTri` (white triangle) as Group 1 and `Pill` (red rounded rectangle) as Group 2.

## 8. `ADBE Fractal Noise` GPU VRAM Bleed (AE 27+)
- `Fractal Type = 2` (`Turbulent Smooth`) can occasionally bleed 3D scene silhouettes into background noise textures on some GPUs.
- **Fix:** Use `Fractal Type = 1` (`Basic`) for metallic/brushed studio backdrops.

## 9. Layer Reordering Invalidates Property Handles
- Calling `layer.moveToBeginning()` can invalidate previously cached `Property` references on that layer. Always re-fetch `comp.layer("...").effect("...")` after reordering layers.
