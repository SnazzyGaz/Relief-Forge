# Relief Forge — Laser, CNC & 3D Printing Playbook

Practical, shop-tested export workflows for turning **Relief Forge v3.0** height maps and STLs into real brass coins, slate coasters, hardwood plaques, resin masters, silicone moulds, and backlit lithophanes.

> **Studio & Pro modes:** You can dial in most pieces straight from **Studio Mode**'s 5 adaptive dials (Coin / Logo / Sculpture) or flip the sidebar toggle to **Pro** whenever you want the exact named presets, **Rim lock**, or **Mould draft** referenced below.

For a full overview of every button and slider inside the app, see the **[User Guide](GUIDE.md)**.

---

## Quick Recipe Matrix

| Project | Starting Preset | Typical Size & Depth | Recommended Export | Key Relief Forge Option |
|---|---|---|---|---|
| **Brass / Bronze Challenge Coin** *(Fibre)* | `Coin & Medallion` | `40–55 mm` · `1.5–3.0 mm` | **16-bit PNG** (`Brass / Bronze` curve) | **Zero-floor clamp** + **Rim lock** |
| **Steel / Titanium Patch or Knife Scale** *(Fibre)* | `Coin & Medallion` or `2D Art, Badge & Crest` | `35–90 mm` · `0.8–2.0 mm` | **16-bit PNG** (`Steel / Titanium` curve) | **Zero-floor clamp** |
| **Slate Coaster / Stone Plaque** *(CO₂ / Diode)* | `Shallow Relief · 3–6 mm` | `95–120 mm` · `0.4–1.0 mm` | **16-bit PNG** (`Slate & stone` curve) | **Zero-floor clamp** |
| **Hardwood Laser Relief** *(CO₂ / Diode)* | `Shallow Relief · 3–6 mm` | `120–220 mm` · `1.5–4.0 mm` | **16-bit PNG** (`Hardwood` curve) | **Zero-floor clamp** |
| **3-Axis CNC Hardwood Plaque** *(Walnut / Oak / Cherry)* | `Anchored · all-rounder` or `Bas-Relief · 6–10 mm` | `180–320 mm` · `8–18 mm` | **16-bit PNG** (`Linear`) or **Watertight STL** | Check **Process sim** first |
| **8K SLA Resin Master / Silicone Mould** | `Statue & High Relief` or `Anchored · all-rounder` | `100–200 mm` · `8–16 mm` | **Watertight STL** (`0.1 mm` spacing) | **Mould draft** + **Silicone pour box** |
| **Pet / Family Portrait Keepsake** | `Portrait & Pet` | `140–200 mm` · `6–12 mm` | **Watertight STL** or **16-bit PNG** (`Linear`) | **Smart Subject** cutout |
| **Backlit Lithophane** *(FDM White PLA)* | `Portrait & Pet` or `Anchored · all-rounder` | `100–160 mm` · `0.8–3.0 mm` thick | **Lithophane STL** | Built-in **Lithophane…** studio |

---

## 1. Fibre Laser Deep Engraving (LightBurn 3D Sliced & EZCAD)

Deep-engraving challenge coins, Zippo lighters, knife scales, and signet medallions on a **MOPA / JPT / Raycus fibre laser** is where Relief Forge's **v12 Unified Engine** and **Laser Export Physics** shine.

### Step-by-Step in Relief Forge
1. **Generate at `High` (2048 px) or `Ultra` (3072 px).** Keep a little breathing room around circular coins so the rim is never clipped.
2. **Apply `Coin & Medallion` preset** *(or `2D Art, Badge & Crest` for flat vector emblems / knife scales)*.
3. **Mask the blank cleanly:** Open **Mask** view and verify **Smart Subject** (or **Chroma / Transparency**) isolates the coin cleanly with no outer background fringe.
4. **Level the coin rim with `Rim lock`:** Under **Edges**, enable **Rim lock** so the outer coin rim stays completely even all 360° around. **Tip:** Double-click the Rim lock width value to auto-detect your coin's rim width.
5. **Export (`Step 3 · Export → Height map`):**
   - Set **Output curve** to **`Fibre laser · Brass / Bronze coin`** (or **`Steel / Titanium`** for hard alloys).
   - Keep **`Zero-floor background clamp`** checked *(auto-enabled when you pick a laser curve)*. This forces near-zero background pixels to exact `0` so LightBurn doesn't waste minutes firing empty background passes.
   - Click **`Save 16-bit PNG…`**.

### Why the Material Output Curve Matters
As a fibre laser digs deeper into a brass or steel cavity, beam defocus and slag re-deposition reduce material removal per pass — meaning a purely linear greyscale map often comes out shallow and muddy in the deepest crevices. Relief Forge's **Brass/Bronze** (`γ = 0.82`) and **Steel/Titanium** (`γ = 0.78`) curves gently lift deep-valley separation so fine lettering, rope borders, and background recesses stay crisp all the way to the bottom.

### LightBurn `3D Sliced` Starting Settings
> *Always run a quick test coupon on scrap stock — exact power, frequency, and speed vary by lens (`F110` vs `F160` vs `F210`) and wattage (`30 W` / `50 W` / `60 W` / `100 W`).*

- **Image Mode:** **`3D Sliced`**
- **Pass Count:**
  - `1.0–1.5 mm` shallow coin / token: **`96–128` passes**
  - `2.0–3.0 mm` deep brass challenge coin: **`160–256` passes**
  - Steel / titanium relief: **`160–256` passes** *(lower depth per pass)*
- **Line Interval / DPI:** `0.02–0.03 mm` (`850–1270 DPI`) matched to your lens spot size.
- **Cross-Hatch / Angle Increment:** Enable angle increment (`15°–33°` per layer) so hatch lines never stack into visible grooves.
- **Clean-Up Passes:** Run a high-speed, low-power / high-frequency cleaning pass every `8–12` layers (or a final polish pass) to clear oxide and slag out of fine lettering and guilloché grooves.
- **Invert check:** Standard LightBurn 3D Sliced treats **white = high (untouched)** and **black = deepest cut**, matching Relief Forge's default export. Only tick **Invert height map** if your EZCAD / custom workflow maps bright pixels to deepest cut.

---

## 2. CO₂ & Diode Lasers (Slate Coasters, Stone & Hardwood)

### Slate & Stone Coasters
- **Preset:** **`Shallow Relief · 3–6 mm`** (or **`2D Art, Badge & Crest`** for crisp heraldry/logos).
- **Export:** **16-bit PNG** with **`CO₂ / Diode · Slate & stone`** output curve + **Zero-floor background clamp**.
- **Why this curve:** Slate engraves very shallowly (`0.4–1.0 mm`) with high visual contrast between raw grey stone and white vitrified top layers; the Slate curve opens mid-to-upper tones so fine details pop without blowing out highlights.
- **Shop tip:** Lightly seal slate with matte clear coat or mineral oil *before* engraving for richer contrast and easy dust wipe-down.

### Hardwood Laser Relief (Walnut, Cherry, Maple, Oak)
- **Preset:** **`Shallow Relief · 3–6 mm`** or **`Bas-Relief · 6–10 mm`**.
- **Export:** **16-bit PNG** with **`CO₂ / Diode · Hardwood`** output curve + **Zero-floor background clamp**.
- **Why this curve:** Eases extreme dark-valley dwell so deep creases don't over-char or widen into burnt troughs.
- **Shop tip:** Use strong air assist, run 2–3 moderate passes rather than 1 scorched pass, and lightly brush with a nylon wheel / mineral spirits after engraving.

---

## 3. CNC Routers (Vectric Aspire / VCarve, Carveco, Fusion 360)

### 16-Bit PNG vs Watertight STL
- **Vectric Aspire / Carveco:** Both import **16-bit PNG (`Linear`)** natively as high-resolution relief components — lightweight, crisp, and effortless to scale to exact Z-height.
- **VCarve Desktop/Pro, Fusion 360, Estlcam, MeshCAM:** Import Relief Forge's **Watertight Binary STL** directly in millimetres with exact **Panel width**, **Relief depth**, and **Backing plate** pre-baked.

### Check Reach in `Process sim` Before Clamping Stock
1. Open the **`Process sim`** tab in the top-right bar.
2. Enter your real workpiece **Width**, **Relief depth**, and **Finishing bit** (e.g., `1.5 mm` or `1/16″` tapered ball-nose with `8–10%` stepover).
3. Inspect **red areas** — those are narrow creases too tight for your bit radius. Either switch to a smaller tapered ball-nose (`0.5 mm` / `1.0 mm` tip), slightly widen the plaque, or lower relief depth before you ever cut wood.
4. Click **Save** under **My tools** to store your regular shop endmills and tapered bits for instant one-click checks on future jobs.

### Typical Hardwood Plaque Recipe
- **Wood:** Walnut, Cherry, Hard Maple, or White Oak (`180–300 mm` wide, `8–16 mm` relief depth).
- **Roughing pass:** `6 mm` (`1/4″`) flat endmill leaving `0.8–1.0 mm` machining allowance.
- **Finishing pass:** `1.0 mm` or `1.5 mm` tapered ball-nose at `8–10%` stepover (raster at 45° or across the grain, or offset finish for circular medallions).
- **Finish:** Lightly knock fuzzies with a nylon abrasive bristle disc (220/320 grit), then finish with hardwax oil or satin lacquer.

---

## 4. 3D Printing, Silicone Moulds & Resin Casting

### 8K / 12K SLA Resin Relief Masters
- **Preset:** **`Statue & High Relief`** or **`Anchored · all-rounder`**.
- **Export:** **Watertight STL** with **`0.1 mm · fine`** mesh spacing (or **`Pixel-exact`** for small jewellery/medallions) and `2–3 mm` backing plate.
- **Orientation:** Tilt `30°–45°` back with dense supports on the rear flat face so the front sculpted relief remains completely blemish-free.

### Silicone Moulds & Concrete / Soap / Chocolate / Wax Casting
1. **Add `Mould draft`** *(Sculpt → Edges)*: Slopes steep vertical sidewalls outward slightly so flexible silicone moulds and rigid resin/plaster casts release cleanly without tearing micro-details.
2. **Negative vs Positive Mould:**
   - Printing a **master positive** to pour liquid silicone over? Leave **Invert** and **Mirror for mould** *off*, and tick **`Silicone pour box (walls + floor)`** in STL Export — Relief Forge builds a leak-proof mould box around your master with exact wall clearance, wall thickness, and silicone roof cover.
   - Milling or printing a **direct negative cavity**? Tick **Invert** and **`Mirror for mould`** under **Sculpt → Output** so the final cast reads the right way round.
3. **Oversized Wall Panels:** Tick **`Split to fit print bed`** in STL Export, enter your printer's X × Y bed dimensions, and Relief Forge outputs cleanly tiled watertight STLs in a single ZIP.

---

## 5. Backlit Lithophanes (FDM 3D Printing)

1. Generate your portrait, pet, or landscape and apply **`Portrait & Pet`** or **`Anchored · all-rounder`** (masking optional — choose *Dark (thick)* or *Glows (thin)* background inside the Lithophane dialog).
2. In **Step 3 · Export**, click **`Lithophane…`**.
3. Use the live **3D** preview to check contrast under warm/neutral/daylight backlighting and adjust **Light direction**, **Thinnest** (`0.8 mm`), **Thickest** (`3.0 mm`), and **Frame** (`4 mm`).
4. **Slicer settings:**
   - **Material:** Matte or standard **White PLA**
   - **Orientation:** Stand **upright** (aligned along the Y-axis on bed-slingers for minimal wobble)
   - **Infill / Walls:** **100% infill** (or 999 walls)
   - **Layer height:** **`0.10–0.12 mm`** with a `0.4 mm` nozzle
   - **View from the textured side** with an LED panel or warm bulb behind.
