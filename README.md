<p align="center">
  <img src="docs/images/banner.jpg" alt="Relief Forge 2.7 — Turn any photo, coin, sculpture, filigree, or 2D artwork into a carvable bas-relief locally on your GPU.">
</p>

<p align="center">
  <b>Turn any picture into a carvable 3D bas-relief — 100% locally on your GPU.</b><br>
  Full 16-bit height maps (with LightBurn / fibre laser ablation curves), watertight binary STLs, silicone mould boxes and lithophanes for CNC routers, fibre/CO₂/diode lasers, 3D printers and casting.<br>
  <b>Free &amp; offline · No cloud uploads · No subscriptions · No per-image credits.</b>
</p>

<p align="center">
  <a href="https://github.com/SnazzyGaz/Relief-Forge/releases/latest"><b>⬇ Download v2.7.1 (Windows · Linux · macOS)</b></a> ·
  <a href="https://snazzygaz.itch.io/relief-forge"><b>Itch.io Storefront</b></a> ·
  <a href="docs/GUIDE.md"><b>📖 User Guide</b></a> ·
  <a href="docs/LASER_AND_CNC.md"><b>🔥 Laser &amp; CNC Playbook</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#licence">Licence</a>
</p>

---

## What's New in v2.7.1

- **Cleaner High &amp; Ultra Tiled Depth *(v2.7.1 hotfix)*:** Fixed dark depth artifacts in tiled passes and improved tile blending &amp; border alignment for smoother, more consistent high-res reliefs.
- **Upgraded MoGe-2 Fine-Tune to v12 (*Codename: Maker*):** Improved across all 10/10 benchmarks vs v11 with zero regressions — **61% lower** surface error on 2D logos &amp; badges, **52% lower** on real-world portraits &amp; pets, and **37–49% lower** (**3.8×–4.6×** cleaner depth) on mechanical parts, steps &amp; bevels, while also sharpening laser coins, filigree, and slate.
- **7 Built-In Languages:** Full UI, Process sim, menus, and 3D Showroom in English, Deutsch, Español, Français, Português (BR), 中文 (简体), and 日本語 — switch anytime from the top bar.
- **100% Zero-CDN Offline Across Windows, Linux &amp; macOS:** Local Three.js (`r160`), local `onnxruntime-web` + WASM runtime, and local Manrope &amp; IBM Plex Mono `.woff2` fonts are bundled inside every desktop build — zero external CDN requests even on first launch, plus the Windows portable sandbox fix.
- **What's New on Upgrade &amp; UI Polish:** One-time update summary after upgrading, clean truncation for long autosaved filenames, plus the built-in **Quick Guide &amp; About (`?` / `F1`)** and **[`docs/GUIDE.md`](docs/GUIDE.md)** / **[`docs/LASER_AND_CNC.md`](docs/LASER_AND_CNC.md)**.

---

## About the Engine

Relief Forge runs a proprietary fine-tuned model built on the MoGe-2 architecture, trained specifically on a high-res orthographic relief dataset (coins, plaques, sculptures, portraits, and emblems) to output flat-plane depth, surface normals, and subject cutouts in one local pass. Both the model and the sculpting tools are actively worked on and keep improving over time.

---

## Across Every Maker Niche

Drop almost anything in — real outdoor photos with busy backgrounds, dark dramatic portraits, metallic challenge coins, knife scales &amp; filigree, ornate stonework, wildlife carvings, pet portraits, classical statues, mechanical bevels, or flat 2D logos &amp; vectors — and **Relief Forge 2.7** predicts orthographic depth, sculptural surface normals, and an automatic **Smart Subject** cutout in one local pass.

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
| **Windows Installer** *(recommended)* | [`Relief-Forge-2.7.1-windows-setup.exe`](https://github.com/SnazzyGaz/Relief-Forge/releases/latest) | One-click install with Start Menu &amp; Desktop shortcuts + automatic update notifications |
| **Windows Portable** | [`Relief-Forge-2.7.1-windows-portable.zip`](https://github.com/SnazzyGaz/Relief-Forge/releases/latest) | Unzip and run anywhere — no installation required |
| **Linux x64 AppImage** | [`Relief-Forge-2.7.1-linux-x86_64.AppImage`](https://github.com/SnazzyGaz/Relief-Forge/releases/latest) | `chmod +x` and run on Ubuntu, Fedora, Arch, Mint, SteamOS, etc. (Vulkan/WebGPU GPU + native CPU fallback) |
| **macOS Apple Silicon (M1–M4)** | [`Relief-Forge-2.7.1-macos-arm64.dmg`](https://github.com/SnazzyGaz/Relief-Forge/releases/latest) | Drag to Applications, then run `xattr -cr "/Applications/Relief Forge.app"` once in Terminal (unsigned indie build; runs on Metal WebGPU) |

> **100% Free / Pay What You Want.** Also available on [Itch.io](https://snazzygaz.itch.io/relief-forge). Everything runs offline on your own machine — zero accounts, zero telemetry, zero per-image fees. Everything you export (16-bit PNGs, STLs, normal maps) is yours to keep and sell, including for commercial workshop production.

### System Requirements
- **OS:** Windows 10/11 (64-bit), Linux x86_64 (`AppImage`), or macOS Apple Silicon (`M1–M4` `.dmg`)
- **GPU:** Any DirectX 12 / Metal / Vulkan / WebGPU-capable graphics card recommended for fast generation (automatic multi-threaded native CPU fallback included)
- **Zero setup:** The unified relief engine is bundled inside the app — launch, drop an image, and go.

---

## Inside Relief Forge 2.7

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

**Sculpting &amp; Presets**
- **8 purpose-built Recommended presets** (*Anchored · all-rounder*, *Bas-Relief · 6–10 mm*, *Shallow Relief · 3–6 mm*, *Coin &amp; Medallion*, *Portrait &amp; Pet*, *Statue &amp; High Relief*, *2D Art, Badge &amp; Crest*, *Neutral · base only*) plus **Decide for me…** side-by-side comparison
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
| **2 · Sculpt &amp; Check** | Pick a **Preset** (or click **Decide for me…**), tweak depth &amp; background cutoff if needed, spin it in **3D**, and verify tool reach in **Process sim**. |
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
