# Relief Forge — User Guide

> **Applies to Relief Forge v3.0.x (Unified v12 Local GPU Engine)**
> Turn any photo, challenge coin, sculpture render, stoneware, filigree, or 2D vector into a carvable 3D bas-relief — 100% offline on your GPU.

For dedicated machine settings (**LightBurn 3D Sliced**, **EZCAD**, **Vectric Aspire / VCarve**, **Carveco**, **SLA/FDM**, and **silicone moulds**), see the companion **[Laser, CNC & 3D Printing Playbook](LASER_AND_CNC.md)**.

---

## Contents

1. [Installation & System Requirements](#1-installation--system-requirements)
2. [Choosing Good Source Images](#2-choosing-good-source-images)
3. [Step 1 · Generate](#3-step-1--generate)
4. [Step 2 · Sculpt](#4-step-2--sculpt)
5. [Inspecting Your Relief (2D, Live 3D & Process Sim)](#5-inspecting-your-relief-2d-live-3d--process-sim)
6. [Step 3 · Export](#6-step-3--export)
7. [Project Files (`.relief`) & Session Restore](#7-project-files-relief--session-restore)
8. [Keyboard Shortcuts & Power Tips](#8-keyboard-shortcuts--power-tips)
9. [Troubleshooting](#9-troubleshooting)
10. [Licence & Commercial Use](#10-licence--commercial-use)

---

## 1. Installation & System Requirements

### Editions
| Edition | Best for | Notes |
|---|---|---|
| **Windows Installer** (`Relief-Forge-*-windows-setup.exe`) | Most Windows users | One-click install with Start Menu & Desktop shortcuts and notify-first update checks. |
| **Windows Portable** (`Relief-Forge-*-windows-portable.zip`) | USB drives / locked-down PCs | Unzip anywhere and launch `Relief Forge.exe`. No installation required. |
| **Linux x64 AppImage** (`Relief-Forge-*-linux-x86_64.AppImage`) | Ubuntu, Fedora, Arch, Mint, SteamOS | `chmod +x Relief-Forge-*.AppImage` and run (or `--appimage-extract-and-run` if FUSE2 isn't installed). |
| **macOS Apple Silicon** (`Relief-Forge-*-macos-arm64.dmg`) | Mac M1 / M2 / M3 / M4 | Drag to Applications, then run `xattr -cr "/Applications/Relief Forge.app"` once in Terminal to clear Gatekeeper (unsigned indie build). Uses Metal WebGPU. |

### Requirements
- **OS:** Windows 10/11 (64-bit), Linux x86_64, or macOS Apple Silicon (ARM64)
- **GPU:** Any DirectX 12 / Metal / Vulkan / WebGPU-capable graphics card (NVIDIA, AMD, Apple Silicon, or Intel) is recommended for fast generation. Automatic multi-threaded native CPU fallback is included if no hardware GPU is available.
- **Zero setup:** The **Unified v12 Relief Engine** is bundled inside the app. There are no Python environments, no external model downloads, no accounts, and no cloud connections required.
- **12 built-in languages:** Switch between English, Deutsch, Español, Français, Italiano, Português (BR), Polski, Русский, Bahasa Indonesia, 简体中文, 日本語, and 한국어 anytime from the top bar.

### Privacy & Offline Guarantee
All relief generation, 3D rendering, and exports run **100% locally** on your machine — including on air-gapped workshop PCs with zero internet access. Your images, height maps, and STLs never leave your PC. There is zero telemetry, zero tracking, and zero per-image credits; packaged builds only check GitHub Releases for app updates when online (silently skipped when offline).

---

## 2. Choosing Good Source Images

The **v12 Unified Engine** works straight on real-world photos, glossy metallic coins, intricate filigree & stonework, portraits, pets, mechanical bevels, classical statues, and flat 2D logos/vectors.

A few quick habits unlock the cleanest possible carvings:
- **Leave breathing room around the edges.** Avoid cropping circular coin rims, wingtips, or horns right against the frame — a small margin lets **Smart Subject** and **Rim lock** wrap cleanly all the way around.
- **Higher resolution = finer micro-detail.** Sharp 1000–3000 px inputs hold hair, engraving, and coin lettering much cleaner than heavily compressed thumbnails.
- **Clean backgrounds help, though they aren't required.** Transparent PNGs and solid chroma backdrops cut out automatically with razor edges; busy outdoor or studio photos are handled by **Smart Subject**.
- **2D vectors & logos work out of the box.** High-contrast black-and-white emblems, heraldry, and tattoo designs are automatically domed into smooth, carvable pillow reliefs.

---

## 3. Step 1 · Generate

1. **Drop an image** into the *Source image* box (or anywhere on the window), or click **Open** (`Ctrl+O`) to load a saved `.relief` project.
2. **Choose a Quality level:**
   - **Fast (`1024 px`)** — Quick iteration and layout checks (seconds on a mid-range GPU).
   - **High (`2048 px`)** — Best everyday balance of speed and sculptural detail *(recommended default)*.
   - **Ultra (`3072 px`)** — Maximum micro-detail for large CNC plaques, high-res 8K resin masters, and ornate medallions.
3. Click **Generate Relief**. In one pass, Relief Forge computes orthographic depth, high-frequency tiled detail, sculptural surface normals, and the **Smart Subject** cutout mask, then automatically moves you to **Step 2 · Sculpt**.

---

## 4. Step 2 · Sculpt

### Studio Mode vs Pro Mode
Use the **`Studio | Pro`** switch at the top of the sidebar anytime — switching never discards your edits:
- **Studio Mode** *(default)*: Auto-detects whether your image is a **Coin / Medallion**, **2D Logo / Badge**, or **Sculpture / Portrait** and gives you **5 tailored dials** plus a one-click **Subject Mask** toggle (click **Tools ▾** to open the full Mask Tools).
- **Pro Mode**: Unlocks the full pipeline of presets, all 43 fine-tuning sliders, interactive **Tone Curve**, Pre/Post layers, **Decide for me…**, and raw depth/normal diagnostic views.

In **Pro Mode**, cards in the Sculpt sidebar run in **top-to-bottom pipeline order** (jump to any card using the sticky **Pipeline** bar at the top):

`Mask → Base → Pre → Shape → Finish → Post → Touch → Edges → Out`

Every slider starts at *"no effect"* (changed values glow teal). Hover any slider for a plain-English tooltip, and **double-click its numeric readout** to reset that slider to default.

### Presets & `Decide for me…`
Start from the **Preset** dropdown at the top of Sculpt:

| Preset | Best for |
|---|---|
| **`Anchored · all-rounder`** *(default)* | Everyday starting point with balanced mid-detail, automatic plane & dome levelling, and zero peak clipping. |
| **`Bas-Relief · 6–10 mm`** | Classic sculptural low relief for CNC wood, resin, and cast plaques — compresses steep cliffs without flattening faces. |
| **`Shallow Relief · 3–6 mm`** | Ultra-shallow CNC panels, slate/wood laser reliefs, and thin prints that still read clearly under room light. |
| **`Coin & Medallion`** | Mint-clean coins, medals, and tokens: glass-smooth level field, even 360° rim, crisp lettering without haloing. |
| **`Portrait & Pet`** | Natural rounded faces, eyes, lips, glasses frames, and fur with silky skin transitions. |
| **`Statue & High Relief`** | Maximum front-to-back volume for deeper 12–25+ mm statues, busts, and classical drapery. |
| **`2D Art, Badge & Crest`** | Crisp graphic edges and bold linework for heraldry, vector logos, tattoos, and engravings. |
| **`Neutral · base only`** | Blank canvas — raw unified engine height map with every shaping slider zeroed. |

- **Not sure which preset fits?** Click **`Decide for me…`** to test the Recommended presets on your image, score them, and pick from a side-by-side visual grid.
- **Custom presets:** Click **Save…** to store your favourite slider stack, or **Export / Import** `.json` preset packs (per-image background cutoff stays untouched when switching presets).

### Background & Mask
Controls how the subject separates from the background:
- **Off · keep background** — The entire rectangular image becomes relief (great for full-bleed stone panels or scenic plaques).
- **Auto** — Automatically chooses **Transparency** → **Chroma / flat colour** → **Smart Subject**.
- **Smart Subject** — AI foreground isolation with a live **Background cutoff** slider, speck cleanup, and soft feathering.
- **Chroma / flat colour** — Click **Pick colour** and sample the backdrop directly on the image.
- **Transparency / Depth slice / Custom upload** — Use an alpha channel, depth threshold, or your own B&W mask PNG.
- **Paint mask (`Keep` / `Remove`)** — Paint directly on the **Mask** view to refine tricky spots by hand. Use `[` and `]` to resize the brush, hold `Shift` to paint the opposite mode, and press `Esc` to exit.

### Base & Pre Layers
- **Base height map** defaults to `Normals · anchored to depth` in Recommended presets — combining razor-sharp normal detail with true front-to-back orthographic volume so faces and objects never bowl or tilt.
- **Pre layers** let you blend additional height maps or patterns *before* Shape and levelling run.

### Shape & Finish
- **Shape** adjusts depth anchoring size, overall volume vs fine normal gain, macro compression, and field / plane / dome / ring levelling.
- **Finish** controls detail EQ (`Fine`, `Mid`, `Broad`), crease deepening, denoising, gamma, and the interactive **Height curve** (click to add control points, drag to shape low/mid/high heights, double-click to remove, or use one-click `Linear`, `S`, `Lift lows`, and `Tame peaks`).

### Post Layers & Touch-Up Brush
- **Post layers** blend textures or overlays *after* Shape & Finish (before Touch-up and Edges).
- **Touch-up brush** lets you sculpt directly on the **Height map** or **Shaded** view with **Raise**, **Lower**, **Smooth**, and **Erase** — plus **Range** targeting (`All heights`, `Lows`, `Mid`, `Highs`), just like dodge & burn in a photo editor. Press `T` to toggle touch-ups on/off for quick before/after checks.

### Edges & Output
- **Edges** *(requires an active mask)* adds clean edge roll-off, **Rim lock** for level 360° challenge coin rims (**double-click** its readout to auto-detect rim width), and **Mould draft** to slope vertical cliffs so silicone/resin casts release cleanly.
- **Output** includes **Stretch output to full range** (pure black floor to pure white peak), **Invert**, and **Mirror for mould** (flips exported PNGs, STLs, and 3D preview left-to-right while keeping 2D brushes aligned).

---

## 5. Inspecting Your Relief (2D, Live 3D & Process Sim)

Use the top view bar to inspect every stage:
- **Inputs:** `Image` · `Depth` · `Depth tiles` · `Normals` · `Mask`
- **Result:** `Height map` · `Shaded` · `3D`
- **Side check:** `Process sim`

### Right-Click Any 2D View
Right-click any 2D preview (or press `Ctrl+C`) to **Copy image** straight to your clipboard or **Save PNG…** instantly.

### Live 3D Showroom
- Inspect your relief at true millimetre width, depth, and base thickness across **50+ physical finishes** (metals, hardwoods, marble/stone, ceramics, resins, patinas, enamel fill, and laser burn) with interactive raking studio light.
- Choose GPU preview quality (**Eco / Balanced / Studio**) to keep orbiting silky smooth on both laptops and desktop GPUs.

### Process Sim ("Check Before You Clamp Stock")
- Simulates what your real **CNC router bit** (ball-nose, tapered ball-nose, V-bit, flat, or bull-nose including stepover ridges), **fibre / CO₂ / diode laser**, or **FDM / SLA resin printer** can physically reproduce at your target dimensions.
- Switch between **Picture** (colour-coded error overlay where **red = crevices your bit cannot reach**) and live **3D** preview.
- Save your own shop bits and lasers under **My tools** (and export/import `relief-forge-tools.json`).

---

## 6. Step 3 · Export

### Height Map (`16-bit PNG` / `8-bit PNG`)
- **Always prefer `16-bit PNG` for CNC routers and fibre lasers.** 16-bit carries **65,536 height levels** versus just 256 in 8-bit, eliminating visible stair-step contour rings on smooth faces, domes, and shallow bevels.
- **Output curve:**
  - `Linear (CNC / standard)` — Pure linear depth for Vectric, Carveco, Blender, and standard CAM.
  - `Fibre laser · Brass / Bronze coin` & `Steel / Titanium` — Compensates non-linear deep-valley laser ablation and shows a live estimated LightBurn pass count based on your STL relief depth.
  - `CO₂ / Diode · Slate & stone` & `Hardwood` — Tunes mid-to-shadow tone response for crisp stone engraving and char-free hardwood carving.
- **Zero-floor background clamp:** Forces near-zero background pixels to exact `0` so **LightBurn 3D Sliced** skips empty background air passes cleanly (auto-enabled whenever you select a laser output curve).
- **Invert height map:** Flips dark/light on PNG export for laser setups where bright = deepest cut.

### 3D Model (`Watertight Binary STL`)
- Set exact **Panel width**, **Relief depth**, **Backing plate**, and **Mesh spacing** (`0.2 mm` balanced default; `0.1 mm` fine or `Pixel-exact` for macro coins/resin).
- **Silicone pour box:** Automatically wraps your relief in leak-proof mould walls and floor with customizable clearance, wall thickness, and top silicone cover.
- **Split to fit print bed:** Automatically tiles oversized panels to your printer's exact X × Y build volume and bundles the pieces into a single ZIP.

### Lithophane STL
- Opens an interactive **Lithophane** studio with live **Backlit (flat)** and **3D** subsurface-scattering preview, lighting angle controls, min/max plastic thickness, frame border, and nozzle smoothing.

### Normal Map PNG
- Exports an OpenGL tangent-space normal map for game engines, Blender, or 3D shading workflows.

---

## 7. Project Files (`.relief`) & Session Restore

- Click **Save** (`Ctrl+S`) to bundle your source image, generated depth/normal/mask maps, all Sculpt sliders, custom curves, layers, and brushwork into a single portable `.relief` file.
- Click **Open** (`Ctrl+O`) — or drop a `.relief` file anywhere onto the app window — to jump straight back into **Sculpt** without re-running GPU generation.
- Relief Forge also **auto-saves** your last active session locally and offers **Restore last session** on the next launch.

---

## 8. Keyboard Shortcuts & Power Tips

| Shortcut / Action | What it does |
|---|---|
| `F1` | Open / close the in-app **Quick Guide & About** modal |
| `Ctrl+O` / `Ctrl+S` | Open / Save a `.relief` project |
| `Ctrl+Z` / `Ctrl+Y` *(or `Ctrl+Shift+Z`)* | Undo / Redo Sculpt settings |
| `Ctrl+C` or Right-click 2D canvas | Copy active 2D view to clipboard or Save PNG |
| `[` and `]` | Decrease / increase Mask or Touch-up brush size |
| Hold `Shift` while painting | Temporarily invert brush (`Keep ↔ Remove`, `Raise ↔ Lower`) |
| `T` | Toggle Touch-up brushwork on / off |
| `Esc` | Exit active brush mode or close dialogs |
| **Double-click slider value** | Reset that slider to default *(on Rim lock, auto-detects coin rim width)* |

---

## 9. Troubleshooting

### Engine says CPU fallback or GPU errored mid-run
1. Click **`Engine ▾`** in the top-left sidebar.
2. On Windows desktop builds, toggle **`Use DirectML instead of WebGPU`** (or vice versa) and click **`Restart engine`**.
3. If a driver reset occurred during a heavy Ultra pass, click **`Recover GPU & reload model`** without losing your open project.

### Visible stair-step contour rings on curved metal or wood
- Check that you exported **16-bit PNG** (not 8-bit) and that your CAM/laser software imports it at full 16-bit precision.
- In LightBurn, ensure **3D Sliced** image mode is selected with adequate pass count (`128–256` passes for deep brass coins).

### Background still shows slight noise around a busy photo
- Switch to the **Mask** view in the top bar (the **Background & mask** card highlights automatically).
- Nudge **Background cutoff** slightly upward, or grab the **Remove** brush to tidy up isolated spots in seconds.

### Very dark shadows or harsh reflections in a raw photo
- While v12 handles specular metal and dramatic portraits cleanly, extreme pitch-black shadows with zero visible pixels cannot invent missing detail. Brightening shadows slightly in a photo editor before dropping the image into Relief Forge will immediately reveal sharper surface detail.

---

## 10. Licence & Commercial Use

**Relief Forge** © 2026 Garyck Arntzen. All rights reserved.

- **Free to use** for both **personal and commercial work**.
- **You own 100% of your outputs** — every 16-bit height map, STL, lithophane, normal map, and physical piece you carve, laser, print, or cast is yours to keep and sell.
- No copying, modification, reverse-engineering, or redistribution of the Relief Forge application without written permission. See [`LICENSE`](../LICENSE) and [`THIRD_PARTY_NOTICES.md`](../THIRD_PARTY_NOTICES.md).
