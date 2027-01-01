# Native After Effects 3D & Effects Cookbook

Proven, production-tested recipes for high-end motion graphics in After Effects.

## 1. Universal 3D Clear Glass + Organic Liquid Ink Fill (Zero Plugins)
Works automatically on **any** transparent PNG/AI/SVG logo placed in `01_SWAP_YOUR_LOGO`:
1. **`03_GLASS_BUMP_MAP`:** Fill `01_SWAP_YOUR_LOGO` white → `Simple Choker (5)` → `Fast Box Blur (18, 3 iterations)` → Alpha Matte back to `01_SWAP_YOUR_LOGO`. Creates a smooth domed pillow heightmap.
2. **`04_INK_FILL_MATTE`:** Black background + 5 staggered expanding white ellipses (`0% → 300%`) + Adjustment Layer with `Turbulent Displace` (`Amount 115, Size 52, Complexity 6`, animated `Evolution`) + `Roughen Edges` (`Border 48, Edge Sharpness 2.6, Scale 68`) + final white solid fade-in (`4.0s → 4.5s`) to guarantee 100% coverage.
3. **`05_COLORED_RIM_CHASE`:** `01_SWAP_YOUR_LOGO` with `Radial Wipe` (`100% → 0%`, `Feather 22`), Inverted-Alpha-Matted by a `Simple Choker (22)` copy of the logo. Extracts a full-color 22px rim around both outer and inner cutouts automatically.
4. **3D Extrusion Stack:** 18 Z-stacked 3D slices (`Z = +45` down to `+2.5`, step `2.5px`) of a comp combining frosted white glass (`38%`), `05_COLORED_RIM_CHASE`, and Luma-Matted ink fill.
5. **Specular Glass Coat:** `01_SWAP_YOUR_LOGO` on top in `Screen` blend mode with **`CC Glass`** (`Bump Map = 03_GLASS_BUMP_MAP`, `Property = Luminance`, `Height = 48`, `Softness = 12`, `Specular = 100`, `Roughness = 0.036`) + subtle `CC Light Sweep`.
6. **Glass → Flat Resolve:** Fade out the 3D slices, floor shadow, and `CC Glass` coat (`5.6s → 6.6s`) while crossfading in the crisp flat vector logo.

## 2. 4-Layer Multi-Bevel Porcelain & 18K Champagne-Gold 3D Text + Live Mirror Reflection
Creates cinema-grade grooved metallic typography in `ADBE Calder` (Advanced 3D) while staying 100% editable:
- **Layer 1 (Front Cap, `Z = 0`):** Pure porcelain white (`[1.0, 0.995, 0.98]`), `Convex Bevel = 16`, `Extrusion = 20`, `Ambient = 92, Diffuse = 96, Specular = 100, Shininess = 96, Metal = 6`.
- **Layers 2–4 (3 Stepped Gold Ribs, `Z = +24, +43, +62` leaving 4px shadow grooves):**
  - Use **pale 18K champagne gold** (`[0.95, 0.82, 0.52]` / `[0.85, 0.70, 0.38]`) with **`Metal = 92–94%`**, `Ambient = 44`, `Diffuse = 68`, `Shininess = 96` — avoid saturated yellow, which renders like flat plastic.
  - Link each gold rib's `Source Text` via expression to the editable front text layer so editing one layer updates all 4 layers automatically.
- **Live 3D Mirror Reflection:** Duplicate the bottom row parented to the same 3D rotation pivot with `Scale = [100, -100, 100]`, `Opacity = 26%`, masked by a soft feathered floor-color fade solid.

## 3. PBR `.glb` Models in AE Advanced 3D (`ADBE Calder`)
- **Exact Import Scale Law:** After Effects Advanced 3D imports `1.0 Three.js / glTF meter = 512.0 AE pixels` at `100%` layer scale.
  - To target `P` AE pixels per meter, set layer scale to `(P / 512.0) * 100`.
- **Luxury 18K Gold PBR Recipe (for `.glb` export):**
  - Brushed gold: `color: 0xeed088, metalness: 0.95, roughness: 0.19` (zero yellow emissive).
  - Mirror gold: `color: 0xf7e1a4, metalness: 0.98, roughness: 0.08`.
- **Lighting Balance in Advanced 3D:** Lights sum linearly with HDRI environment light. For moody dark scenes, keep `ENV` at `35–45%` and key/rim lights at `45–70%`. For bright champagne-pearl studio scenes, use neutral-white studio HDRI at `115–125%` with neutral-ivory key/bounce lights (`[1.0, 0.96, 0.88]`).

## 4. Curled 3D Flying Paper Reveal (Zero Plugins)
- Layer 16–20 3D matte paper precomps (`Fractal Noise` Basic grain at 12% opacity) over the logo.
- Apply **`CC Page Turn`** (`Back Page = None` to expose `Paper Color` on curled undersides) animating `Fold Position` diagonally across each sheet as it lifts off (`Position X/Y/Z` + 3D tumbling).
- Enable `Casts Shadows = ON` on every paper layer, `Accepts Shadows = ON` on the floor and hero logo, add a soft overhead Spot Light (`Shadow Darkness = 38%, Diffusion = 42px`), and enable **3D Camera Depth of Field** (`Focus Distance` expression-locked to `Math.abs(thisLayer.transform.position[2])`) for creamy foreground fly-past blur.

## 5. Light ↔ Dark Live Diagonal Wipe Showcase Rig
Keep the template comp clean for downloaders, and build a separate `YouTube_Showcase` comp:
1. Place the Light master comp on bottom and a synchronized Dark duplicate pass on top.
2. Apply **`ADBE Linear Wipe`** (`Wipe Angle = -74°`, `Feather = 18`, `Transition Completion: 100% → 0%` over `1.35s`) to the Dark pass.
3. Sync a thin 10px diagonal Shape Layer bar (`Rotate Z = 16°`, `Blending Mode = Add`, `Glow Radius = 48, Intensity = 1.6`) across the exact wipe coordinates to create a gleaming golden light blade slicing Light into Dark live.
