<p align="center">
  <img src="docs/images/banner.jpg" alt="Relief Forge 3.0 — Turn any photo, coin, sculpture, filigree, or 2D artwork into a carvable bas-relief locally on your GPU.">
</p>

<p align="center">
  <b>Turn any picture into a carvable 3D bas-relief — 100% locally on your GPU.</b><br>
  Full 16-bit height maps (with LightBurn / fibre laser ablation curves), watertight binary STLs, silicone mould boxes and lithophanes for CNC routers, fibre/CO₂/diode lasers, 3D printers and casting.<br>
  <b>Free &amp; offline · No cloud uploads · No subscriptions · No per-image credits.</b>
</p>

<p align="center">
  <a href="https://github.com/SnazzyGaz/Relief-Forge/releases/latest"><b>⬇ Download v3.0.0 (Windows · Linux · macOS)</b></a> ·
  <a href="https://snazzygaz.itch.io/relief-forge"><b>Itch.io Storefront</b></a> ·
  <a href="docs/GUIDE.md"><b>📖 User Guide</b></a> ·
  <a href="docs/LASER_AND_CNC.md"><b>🔥 Laser &amp; CNC Playbook</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#licence">Licence</a>
</p>

---

## What's New in v3.0.0

- **Studio Mode + Pro Mode:** Starts in **Studio Mode** with 5 adaptive dials for Coins &amp; Medallions, 2D Logos &amp; Badges, and Sculptures &amp; Portraits. Switch between **Studio** and **Pro** in the sidebar at any time without losing edits to access all 43 sliders, Tone Curve, Pre/Post layers, and depth/normal views.
- **12 Built-In Languages:** Added Italiano, Polski, Русский, Bahasa Indonesia, and 한국어 alongside English, Deutsch, Español, Français, Português (BR), 简体中文, and 日本語 across menus, tooltips, Process Sim, and the 3D view.
- **Background Startup Loading:** Model decryption and initialization run off the UI thread with lower startup RAM usage. Runs the bundled v12 local GPU relief engine.
- **UI &amp; Stability Fixes:** One-click Subject Mask toggle with expandable Mask Tools, fixed `Ctrl+Z` Undo mask state handling, prevented double-click generation collisions, fixed GPU recovery fallback, and fixed Polish/Russian 3D Viewer pluralization.

---

## About the Engine

Relief Forge runs a proprietary fine-tuned model built on the MoGe-2 architecture, trained specifically on a high-res orthographic relief dataset (coins, plaques, sculptures, portraits, and emblems) to output flat-plane depth, surface normals, and subject cutouts in one local pass. Both the model and the sculpting tools are actively worked on and keep improving over time.

---

## Across Every Maker Niche

Drop almost anything in — real outdoor photos with busy backgrounds, dark dramatic portraits, metallic challenge coins, knife scales &amp; filigree, ornate stonework, wildlife carvings, pet portraits, classical statues, mechanical bevels, or flat 2D logos &amp; vectors — and **Relief Forge 3.0** predicts orthographic depth, sculptural surface normals, and an automatic **Smart Subject** cutout in one local pass.

<p align="center">
  <img src="docs/images/niche-showcase.jpg" alt="Relief Forge across six maker niches: busy outdoor photos, moody portraits, challenge coins, wood CNC plaques, 2D vectors, pet keepsakes, 8K resin panels and classical marble.">
</p>

---

## Built for Real Machines

Whether you cut hardwoods on a 3-axis CNC, deep-engrave brass &amp; steel on a fibre laser, print 8K resin relief masters for silicone casting, or carve heirloom pet keepsakes — Relief Forge exports true **16-bit greyscale PNGs** (65,536 height levels, zero 8-bit stair-stepping) and **watertight millimetre-scaled STLs** straight into **Vectric Aspire / VCarve, Carveco, LightBurn, EZCAD, Fusion 360, Blender, Chitubox, Lychee, OrcaSlicer &amp; PrusaSlicer**.

<p align="center">
  <img src="docs/images/demo-coin-depth.png" alt="One-click conversion from an input Kraken coin image to a 16-bit greyscale depth map in Relief Forge for LightBurn, EZCAD, and CNC.">
</p>

<p align="center">
  <img src="docs/images/geisha-cycles-clay.jpg" alt="Raw untextured 16-bit bas-relief displacement exported from Relief Forge and rendered objectively in Blender Cycles.">
</p>
<p align="center"><sub><i>Objective 16-bit geometry proof: raw displacement straight out of Relief Forge rendered untextured in Blender Cycles (zero manual sculpting).</i></sub></p>

<p align="center">
  <img src="docs/images/insitu-workshop.jpg" alt="Simulated physical outcomes visualised from Relief Forge height maps and STLs across CNC walnut milling, fibre laser brass coins, blackened steel plaques, 8K SLA resin masters and cherry wood pet keepsakes.">
</p>
<p align="center"><sub><i>Simulated physical workshop outcomes visualised from real Relief Forge height maps and STLs.</i></sub></p>

---

## Live 3D Showroom — 50+ Preview Finishes

Inspect your carving at true millimetre dimensions across stone, metal, wood, and resin finishes with raking directional studio lighting — rendered live inside Relief Forge with zero external renderer.

<p align="center">
  <img src="docs/images/mascot-materials.jpg" alt="Live 3D Showroom showing the same Relief Forge carving across five finishes: Walnut Satin, Oak Satin Oil, Aged Bronze, Carrara Marble and Amber Resin.">
</p>

---

## Download

| Edition | Download | Notes |
|---|---|---|
| **Windows Installer** *(recommended)* | [`Relief-Forge-3.0.0-windows-setup.exe`](https://github.com/SnazzyGaz/Relief-Forge/releases/latest) | One-click install with Start Menu &amp; Desktop shortcuts + automatic update notifications |
| **Windows Portable** | [`Relief-Forge-3.0.0-windows-portable.zip`](https://github.com/SnazzyGaz/Relief-Forge/releases/latest) | Unzip and run anywhere — no installation required |
| **Linux x64 AppImage** | [`Relief-Forge-3.0.0-linux-x86_64.AppImage`](https://github.com/SnazzyGaz/Relief-Forge/releases/latest) | `chmod +x` and run on Ubuntu, Fedora, Arch, Mint, SteamOS, etc. (Vulkan/WebGPU GPU + native CPU fallback) |
| **macOS Apple Silicon (M1–M4)** | [`Relief-Forge-3.0.0-macos-arm64.dmg`](https://github.com/SnazzyGaz/Relief-Forge/releases/latest) | Drag to Applications, then run `xattr -cr "/Applications/Relief Forge.app"` once in Terminal (unsigned indie build; runs on Metal WebGPU) |

> **100% Free / Pay What You Want.** Also available on [Itch.io](https://snazzygaz.itch.io/relief-forge). Everything runs offline on your own machine — zero accounts, zero telemetry, zero per-image fees. Everything you export (16-bit PNGs, STLs, normal maps) is yours to keep and sell, including for commercial workshop production.

### System Requirements
- **OS:** Windows 10/11 (64-bit), Linux x86_64 (`AppImage`), or macOS Apple Silicon (`M1–M4` `.dmg`)
- **GPU:** Any DirectX 12 / Metal / Vulkan / WebGPU-capable graphics card recommended for fast generation (automatic multi-threaded native CPU fallback included)
- **Zero setup:** The unified relief engine is bundled inside the app — launch, drop an image, and go.

---

## Inside Relief Forge 3.0

### 1 · Smart Subject Background Cutout
No more tedious manual masking on busy outdoor or studio photos. **Smart Subject** isolates the foreground statue, coin, portrait, or pet cleanly with a live **Background cutoff** slider, automatic speck cleanup, and optional **Keep / Remove** touch-up painting.

<p align="center">
  <img src="docs/images/app-smart-subject.png" alt="Relief Forge Smart Subject cleanly isolating an outdoor bronze eagle statue from a palace facade and trees.">
</p>

### 2 · Live 3D Showroom (Samurai &amp; Challenge Coins)
Dial in real millimetre width, relief depth, base thickness, and finishes live — with instant 3-tier GPU scaling (`Eco` / `Balanced` / `Studio`) so orbiting stays silky smooth on laptops and desktop workstations alike.

<p align="center">
  <img src="docs/images/app-3d-coin.png" alt="Relief Forge Live 3D Showroom displaying the Coin & Medallion preset on a Brass Kraken challenge coin.">
</p>

<p align="center">
  <img src="docs/images/app-3d-samurai.png" alt="Relief Forge Live 3D Showroom displaying a Samurai Skull relief in Antique Silver.">
</p>

### 3 · Machine Process Sim ("Check Before You Clamp Stock")
Simulate what your real **CNC router bit** (ball-nose, tapered ball-nose, V-bit, flat or bull-nose with stepover ridges), **fibre / CO₂ / diode laser**, or **FDM / SLA resin printer** can actually reproduce — highlighting unreachable crevices in red before you waste hardwood or brass blanks.

<p align="center">
  <img src="docs/images/app-process-sim.png" alt="Relief Forge Process Sim showing a 3 mm ball-nose reach analysis on a 180 mm Baroque Lion carving.">
</p>

---

## Features

**Generation &amp; Cutout**
- **Single-pass unified relief engine**: predicts orthographic depth, sculptural surface normals and subject mask together — crisp relief detail anchored cleanly to true front-to-back volume without bowling or skewing
- **Three quality levels**: **Fast** (`1024 px`), **High** (`2048 px`) and **Ultra** (`3072 px`) with automatic tiled detail passes and seam-free stitching
- **Smart Subject masking**: automatic transparency, chroma backdrop, or AI **Smart Subject** cutout with live **Background cutoff**, speck fill, edge smoothing, and **Keep / Remove** paint brush
- **Right-click clipboard workflow**: right-click any 2D preview (Height map, Shaded, Normals, Depth, Mask) to **Copy image (`Ctrl+C`)** or **Save PNG…** straight into your workflow

**Sculpting (Studio &amp; Pro Modes)**
- **Studio Mode** *(default)*: 5 adaptive dials tailored automatically to **Coins &amp; Medallions**, **2D Logos &amp; Badges**, or **Sculptures &amp; Portraits**, plus a one-click Subject Mask toggle and expandable Mask Tools
- **Pro Mode &amp; Presets**: switch anytime from the top of the sidebar (without losing edits) for **8 purpose-built Recommended presets** (*Anchored · all-rounder*, *Bas-Relief · 6–10 mm*, *Shallow Relief · 3–6 mm*, *Coin &amp; Medallion*, *Portrait &amp; Pet*, *Statue &amp; High Relief*, *2D Art, Badge &amp; Crest*, *Neutral · base only*) plus **Decide for me…** side-by-side comparison
- **Shape, finish &amp; edge tools**: depth anchoring, relief compression, field &amp; ring levelling, detail EQ, crease deepening, interactive height curve, soft edge roll-off, **Rim lock** for even 360° coin edges, and **Mould draft** for clean silicone/resin release
- **Touch-up brush &amp; layers**: Raise / Lower / Smooth brushwork, Pre/Post height layers, custom preset export/import, and full **Undo / Redo** (`Ctrl+Z` / `Ctrl+Y`)

**Exports (Built for CAM, Lasers &amp; Slicers)**
- **16-bit &amp; 8-bit greyscale PNG** height maps with **LightBurn / Fibre Laser material ablation curves** (*Linear*, *Brass/Bronze*, *Steel/Titanium*, *CO₂ Slate*, *Hardwood*), **Zero-floor background clamp**, **Invert**, and live pass estimator
- **Watertight binary STL** in exact millimetres with optional backing plate, **silicone pour box**, **mould invert/mirror mode**, and **print-bed tiling**
- **Lithophane STL** with interactive backlit and 3D preview
- **Normal map PNG** (OpenGL tangent-space)
- **`.relief` project files** bundling your image, maps, settings and brushwork into one portable file, with automatic session restore

---

## Documentation

| Guide | What's inside |
|---|---|
| **[User Guide (`docs/GUIDE.md`)](docs/GUIDE.md)** | Complete walkthrough of Generate, Sculpt, Smart Subject, 3D Showroom, Process Sim, Exports, `.relief` projects, keyboard shortcuts, and GPU troubleshooting. |
| **[Laser, CNC &amp; 3D Printing Playbook (`docs/LASER_AND_CNC.md`)](docs/LASER_AND_CNC.md)** | Shop-ready recipes for **LightBurn 3D Sliced**, **EZCAD**, **CO₂/Diode slate &amp; hardwood**, **Vectric Aspire / VCarve / Carveco**, **8K SLA resin**, **silicone moulds**, and **lithophanes**. |
| **In-App Quick Guide (`?` / `F1`)** | Press **`F1`** or click **`?`** next to *Save* inside Relief Forge anytime for quick recipes, laser tips, shortcuts, and licence info. |

---

## Quick Start in 3 Steps

| Step | What to do |
|---|---|
| **1 · Generate** | Drop any photo, coin, sculpture, or 2D artwork into Relief Forge, choose **Fast**, **High**, or **Ultra**, and click **Generate Relief**. |
| **2 · Sculpt &amp; Check** | Adjust the **Studio Mode** dials — or switch to **Pro** for presets (**Decide for me…**) and all 43 sliders — spin it in **3D**, and verify tool reach in **Process sim**. |
| **3 · Export** | Save a **16-bit PNG** (with optional LightBurn laser curve + zero-floor clamp) or a **watertight STL** (for CNC CAM, SLA/FDM slicers, or casting moulds). |

### Recommended Niche Starting Recipes

| What you're making | Starting Preset | Typical Real-World Depth | Best Export |
|---|---|---|---|
| **Brass / Silver Challenge Coin** *(Fibre Laser)* | **Coin &amp; Medallion** + *Rim lock* | `40–55 mm` wide · `1.5–3.0 mm` deep | **16-bit PNG** *(Brass/Steel curve + Zero-floor)* |
| **Hardwood CNC Wall Plaque** *(Walnut / Oak)* | **Anchored · all-rounder** or **Bas-Relief · 6–10 mm** | `180–300 mm` wide · `8–18 mm` deep | **16-bit PNG** *(Linear)* or **Watertight STL** |
| **CO₂ / Diode Slate Coaster or Wood Panel** | **Shallow Relief · 3–6 mm** | `95–180 mm` wide · `0.5–4.0 mm` deep | **16-bit PNG** *(Slate / Hardwood curve)* |
| **8K Resin Relief Panel / Silicone Mould** | **Statue &amp; High Relief** + *Mould draft* | `100–180 mm` wide · `8–16 mm` deep | **Watertight STL** *(+ optional Pour Box)* |
| **2D Logo / Vector / Tattoo Crest** | **2D Art, Badge &amp; Crest** | `80–160 mm` wide · `3–8 mm` deep | **16-bit PNG** or **Watertight STL** |
| **Carved Pet or Family Keepsake** | **Portrait &amp; Pet** | `140–200 mm` wide · `6–12 mm` deep | **Watertight STL** or **16-bit PNG** |

---

## Tips for Best Results

- **Always use 16-bit PNG for CNC and fibre lasers.** Standard 8-bit greyscale only has 256 levels and leaves visible contour stair-stepping on smooth cheeks, domes, and shallow bevels.
- **Check Process sim before cutting.** Red highlights show narrow crevices your chosen ball-nose or laser beam cannot reach — ideal for picking the right finishing bit before clamping stock.
- **Keep coins &amp; crests uncropped.** Leaving a little breathing room around circular coin rims and wingtips lets `Rim lock` and `Smart Subject` lock onto clean edges all the way around.
- **Save `.relief` projects** so you can revisit presets, materials, and exports anytime without re-generating.

---

## Licence

**Relief Forge** © 2026 Garyck Arntzen. Free to use. All rights reserved: no copying, modification or redistribution of the application without permission. Provided as is, without warranty. **The reliefs, 16-bit height maps, and STLs you create with Relief Forge are 100% yours — including for commercial work.** See [LICENSE](LICENSE).

<p align="center">
  <img src="docs/images/logo.svg" alt="Relief Forge" width="44">
</p>
