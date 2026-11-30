<p align="center">
  <img src="docs/images/banner.jpg" alt="Relief Forge: turn images into sculptable reliefs. A photo becomes a height map, then a sculptable relief ready for CNC, laser or 3D printing.">
</p>

<p align="center"><b>Turn any picture into a carvable bas-relief.</b><br>
16-bit height maps, watertight STLs, mould pour boxes and lithophanes for CNC, laser engraving, 3D printing and casting — 100% offline on your GPU.</p>

<p align="center">
  <a href="https://github.com/SnazzyGaz/Relief-Forge/releases/latest"><b>Download</b></a> ·
  <a href="#what-it-does">What it does</a> ·
  <a href="#features">Features</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#tips">Tips</a> ·
  <a href="#licence">Licence</a>
</p>

![Relief Forge: carved medallion in the Sculpt step](docs/images/sculpt.png)

---

## What it does

Relief Forge turns an ordinary picture into a **height map**: a greyscale image where **white = high** and **black = low**. CNC routers, fibre lasers and 3D printers read that height map as depth, turning your artwork, render, coin or photo into a raised, carved object — a medallion, badge, plaque, stone panel or statue relief.

Under the hood, Relief Forge runs a single integrated **unified relief engine** trained specifically for bas-relief geometry. In one pass it predicts orthographic depth, sculptural surface normals and subject masking together — then gives you presets and sculpting sliders to dial in the form, a live 3D showroom, a machine **Process sim**, and direct export to 16-bit PNG, STL and more.

**Everything is built in and runs locally on your computer.** No cloud uploads, no subscriptions, no per-image credits, and zero model downloads or setup.

---

## Download

| | |
|---|---|
| **Windows installer** *(recommended)* | [`Relief-Forge-*-windows-setup.exe`](https://github.com/SnazzyGaz/Relief-Forge/releases/latest) — one-click installer with Start Menu & Desktop shortcuts |
| **Windows portable** | [`Relief-Forge-*-windows-portable.zip`](https://github.com/SnazzyGaz/Relief-Forge/releases/latest) — unzip and run, no installation needed |

Launch it, drop an image, and generate. The Forge engine warms up automatically in the background and stays ready on your GPU.

### What you need

- **Windows 10 or 11** (64-bit)
- **GPU:** Any DirectX 12 / WebGPU-capable graphics card recommended for fast generation (automatic CPU fallback included)
- **Any input picture:** works straight on real-world photos (portraits, black/dark-furred pets, wildlife, challenge coins with metallic glare, glossy cars, ornate wood & stone carvings), **2D artwork** (vintage engravings, tattoo flash, thin B&W line-art, flat vectors, emblems, inverted seals, ukiyo-e), clean 3D renders, transparent PNGs and studio chroma backdrops

---

## Features

**Making the relief**
- **Single-pass unified engine**: predicts orthographic depth, sculptural surface normals and subject mask together — crisp relief detail anchored cleanly to true front-to-back volume without tilting or bowling
- **Three quality levels**: **Fast** (`1024 px`), **High** (`2048 px`) and **Ultra** (`3072 px`) with automatic tiled passes, flip/shift averaging and patch-grid cleanup built right in
- **Smart background masking**: detects transparency and flat chroma backdrops automatically, or lets you pick a colour, use the AI subject mask, or paint **Keep / Remove** by hand

**Presets**
- **6 purpose-built Recommended presets** tuned specifically for the v2.4 unified relief engine — new images start from *True Sculpt · all-rounder*
- **Decide for me…** runs all Recommended presets on your image and compares them side-by-side with a scored pick
- Save, export and import your own custom presets (leaving per-image edge and mask settings intact)

**Shaping**
- **Shape, finish and edge controls**: depth anchoring, relief compression, field levelling, detail EQ, crease deepening, interactive height curve and soft roll-off to the background
- **Rim lock** for coins and medallions: locks an even rim profile all the way around (double-click to auto-detect width)
- **Mould draft**: slopes steep walls so silicone and resin casts release cleanly
- **Pre/Post layers** to blend additional height maps, a **touch-up brush** (Raise / Lower / Smooth), and full **Undo / Redo** (`Ctrl+Z` / `Ctrl+Y`)

**Checking it**
- **Live 3D showroom** with 50+ physical materials (metals, woods, stone, ceramic, resin, 3D-print plastics), finishes (patina, enamel fill, laser burn, proof coin), real-size scale references, directional lighting, original-image skin view, and a **3-tier 3D Performance Gear** (`Eco (low GPU)` / `Balanced` / `Studio`) with automatic GPU detection for smooth orbiting on integrated laptop GPUs and 4K displays alike
- **Process sim**: simulates what a real CNC bit (ball-nose, tapered ball, V-bit, flat or bull-nose with stepover ridges), FDM/resin printer, or fibre/CO₂/diode laser can actually cut — shown as a colour-coded picture or live in 3D, with a saved library for your own tools

**Saving**
- **16-bit & 8-bit greyscale PNG** height maps (full 16-bit precision for CNC and lasers)
- **Watertight binary STL** in millimetres with optional backing plate, **silicone pour box**, **mould mode** (invert & mirror), and **print-bed tiling**
- **Lithophane STL** with interactive backlit and 3D preview
- **Normal map PNG** (OpenGL tangent-space)
- **`.relief` project files** that bundle your image, maps, settings and brushwork into one file, plus automatic session restore

---

## How it works

| Step | What you do |
|---|---|
| **1 · Generate** | Drop a picture (or open a saved `.relief` project), choose **Fast**, **High** or **Ultra**, and press **Generate Relief**. |
| **2 · Sculpt** | Pick a preset (or click **Decide for me…**), fine-tune shape, edges and brushwork, and inspect the result in **Shaded**, **3D** and **Process sim**. |
| **3 · Export** | Save a 16-bit PNG height map, watertight STL, lithophane STL, normal map, or `.relief` project. |

### Which preset?

Start in the **Recommended** group at the top of the Preset menu:

| Subject | Recommended preset |
|---|---|
| Not sure / general | **True Sculpt · all-rounder**, or press **Decide for me…** |
| Coin or medallion | **Coin & Medallion** |
| Face, glasses, pet or portrait | **Portrait & Pet** |
| Statue, bust or classical drapery | **Statue & High Relief** |
| Badge, crest, logo, tattoo or 2D art | **2D Art, Badge & Crest** |
| Shallow 1–3 mm laser, watch gears, fossils or carved panel | **Shallow Laser & CNC Panel** |
| Starting from scratch | **Neutral · base only** |

![Relief Forge 3D showroom: carved medallion rendered in Aged Bronze](docs/images/3d.png)

![Process sim: a 3 mm ball-nose on a 150 mm relief, red where the bit cannot reach](docs/images/process-sim.png)

---

## Tips

- **Input quality still helps, even with the v2.4 engine.** The integrated engine handles real-world photos, eyeglasses/sunglasses glare, vintage sepia portraits, mechanical watch gears, chrome hardware, challenge coins with specular glare, dark fur, wildlife, ornate carvings, and flat 2D artwork (engravings, tattoo flash, vectors, manga/comics, line-art) out of the box — while a sharp, evenly lit subject on transparency or studio chroma gives the cleanest possible cutout.
- **Matte stone look for hero pieces.** For extreme reflections or pitch-black shadows where fine detail isn't visible in the raw photo, converting to matte white stone first still unlocks the ultimate sculpted ceiling.
- **Use 16-bit PNG for CNC and fibre lasers.** 8-bit height maps have only 256 levels and show visible stair-stepping on smooth curves.
- **Check Process sim before cutting.** Red highlights show narrow crevices your chosen bit cannot reach, letting you plan a smaller finishing / rest-pass bit before you clamp stock to the bed.
- **Save `.relief` projects** so you can revisit presets, brushwork and exports later without re-running generation.

---

## Licence

**Relief Forge** © 2026 Garyck Arntzen. Free to use. All rights reserved: no copying, modification or redistribution of the application without permission. Provided as is, without warranty. The reliefs, height maps and STLs you create with it are yours — including for commercial work. See [LICENSE](LICENSE).

<p align="center">
  <img src="docs/images/logo.svg" alt="Relief Forge" width="44">
</p>
