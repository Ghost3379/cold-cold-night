# Cold, Cold Night

> A custom **Call of Duty: Black Ops III Zombies** map set in the freezing alpine village of **Scuol-Tarasp, Switzerland**.

```text
SCUOL-TARASP, SWITZERLAND
HOTEL BELAVAL — 02:14 AM
-18°C
```

---

## Overview

You wake up as a guest at **Hotel Belaval** in the middle of a freezing midnight blackout. The village is overrun, the red **Rhätische Bahn (RhB)** train sits lifeless at **Scuol-Tarasp Station**, and all of Scuol's electricity has been mysteriously drained straight up the mountain toward **Motta Naluns**.

Find a way up the gondola, uncover what's hiding beneath the peaks, restore power to the valley, and escape Scuol aboard the train.

---

## Highlights

- **Real-World Swiss Alpine Setting:** Inspired by **Hotel Belaval**, **Scuol-Tarasp Station (RhB)**, and the **Motta Naluns** gondola & mountain station.
- **Casual-Friendly, Readable Design:** Built to be fair, replayable, and solvable in 1–2 tries *without* needing a YouTube tutorial (~40 min Main Quest, ~1.75 h full 4-player co-op run).
- **4-Player Co-Op Arsenal:** Custom Wonder Weapons & upgrades so every teammate can run something unique.
- **No 4-Perk Limit:** 10 thoughtfully tuned perks with custom quality-of-life buffs and shared **Weapon Stashes**.
- **Atmosphere & Inspiration:** Moody *Damned 3* alpine dread meets the grounded town feel of Zeroy's *Wanted* (with subtle *Arkham Origins: Cold, Cold Heart* nods).

---

## Project Files

| File / Folder | Purpose |
| :--- | :--- |
| [`plan.md`](plan.md) | Full design bible, story progression, zone flow, boss fight, and production milestones *(contains full spoilers)* |
| [`MAP-LAYOUT.md`](MAP-LAYOUT.md) | Visual map borders, Lower/Upper section zone breakdown, and perk layout sketches |
| [`CONTENT-LIST.md`](CONTENT-LIST.md) | Master list of quests, pickup items, perks, Mystery Box weapons, and special Wonder Weapons |
| [`weapons/`](weapons/) | Detailed weapon engineering specs, concept sheets, and modeling refs (starting with [`weapons/subzero-kelvin/`](weapons/subzero-kelvin/)) |
| [`refs/`](refs/) | Aerial Google Earth maps, layout sketches, and real-life Scuol reference photography |

---

## Setup & Asset Pipeline (Blender → BO3 Mod Tools)

### 1. What to Install

| Tool | Platform | Purpose |
| :--- | :--- | :--- |
| **[Blender 4.2 LTS](https://www.blender.org/download/lts/)** | Linux / Windows | 3D modeling, UV unwrapping, texturing, and rigging *(4.2 LTS is recommended over 5.x for reliable CoD plugin compatibility)* |
| **[`pv_blender_cod`](https://github.com/prov3ntus/pv_blender_cod/releases/latest)** | Blender Add-on | Imports/exports Call of Duty `.xmodel_bin` and `.xmodel_export` directly from Blender 3.x/4.x |
| **BO3 Mod Tools** *(Steam → Tools)* | Windows only | **APE** (Asset Property Editor), **Radiant** (level editor), and **Launcher** (map/mod compiler) |

#### Installing the Blender CoD Add-on (`pv_blender_cod`)
1. Download **`_pv_blender_cod.zip`** from the [latest release](https://github.com/prov3ntus/pv_blender_cod/releases/latest) *(do **not** extract it)*.
2. In Blender 4.2 LTS, open **Edit → Preferences → Add-ons → Install from Disk** and select `_pv_blender_cod.zip`.
3. Enable **`pv_blender_cod`** *(disable any older `io_scene_cod` / `blender-cod` plugins to avoid conflicts)*.

> **Linux note:** `pv_blender_cod` ships a Windows-only `lz4` library. On Linux, install the native `lz4` package into Blender's bundled Python and replace the addon's `PyCoD/lz4` folder with a symlink to it:
> ```bash
> <BLENDER_DIR>/4.2/python/bin/python3.11 -m pip install lz4
> rm -rf ~/.config/blender/4.2/scripts/addons/_pv_blender_cod/PyCoD/lz4
> ln -s <BLENDER_DIR>/4.2/python/lib/python3.11/site-packages/lz4 \
>       ~/.config/blender/4.2/scripts/addons/_pv_blender_cod/PyCoD/lz4
> ```

---

### 1.5 Optional CAD Workflow (Fusion 360 → Blender Bridge)
If modeling mechanical weapons/props in **Fusion 360** instead of Blender:
1. Model cleanly in **`mm`** at real-world ergonomic scale (~380–400 mm for a heavy pistol), keeping different materials and animated parts (`Cryo_Card`, `Dial_Needle`, `Dial_Seg_1..6`, etc.) as **separate Bodies/Components** for fast material assignment later.
2. Export as **`.fbx`** or **`.obj`** with **Low–Medium mesh refinement** (target ~15k–30k triangles for BO3).
3. Import into **Blender 4.2 LTS** as a lightweight bridge: convert scale to BO3 inches (`Ctrl+A → Rotation & Scale`), assign materials/colors & UV unwrap, parent to CoD rig tags, and export `.xmodel_bin` via `pv_blender_cod`.

---

### 2. Exporting from Blender
1. **Scale & Transforms:** BO3 uses **inches** (`1 Radiant unit = 1 inch ≈ 2.54 cm`). Apply scale and rotation (`Ctrl+A → Rotation & Scale`) before exporting.
2. **UVs & Materials:** Ensure every mesh has a clean UV map and simple lowercase material names (e.g. `mtl_subzero_gunmetal`).
3. **Weapon Rigs (for weapons/animated props):** Parent meshes to an armature using CoD tag/bone names (`tag_weapon`, `tag_flash`, `tag_clip`, etc.) with clean vertex weights.
4. Go to **File → Export → CoD XModel (`.xmodel_export` / `.xmodel_bin`)**:
   - Select **`.xmodel_bin`** *(recommended — loads straight into BO3 APE without needing `export2bin.exe`)*, or **`.xmodel_export`** if you prefer converting manually via `<BO3_ROOT>\bin\export2bin.exe`.
5. Export your textures (albedo/color, normal, gloss/specular) as **`.tif`** or **`.png`**.

*(Note: `pv_blender_cod` handles XModels cleanly on Blender 4.x; XAnim export on 4.x is still WIP upstream, so custom viewmodel animations may require Maya + CoDMayaTools or an older exporter.)*

---

### 3. Importing into BO3 Mod Tools (APE → Radiant)
1. **Copy files to your Windows BO3 install:**
   - Place `.xmodel_bin` files in `<BO3_ROOT>\model_export\<project_folder>\`
   - Place texture files in `<BO3_ROOT>\model_export\<project_folder>\textures\` (or `texture_assets\`)
2. **Set up assets in APE** *(open from BO3 Launcher)*:
   - Open or create the map's `.gdt` file.
   - Create **`image`** assets for each texture (color, normal, spec/gloss).
   - Create **`material`** assets matching the Blender material names and assign your images.
   - Create an **`xmodel`** asset, set **File (LOD0)** to your `.xmodel_bin`, verify the materials render cleanly in the preview, and save (`Ctrl+S`).
3. **Use in Radiant / Weapon Files:**
   - **Props & map geometry:** Open **Radiant**, open the Model Browser (`B`), search your `xmodel` name, and drag it into the map.
   - **Custom weapons:** Reference your `xmodel` asset in the weapon's APE **`weapon`** asset (viewModel / worldModel) and include the asset in your map's `.zone` file before compiling in **Launcher**.

---

## Status

**Pre-Production / Planning** — Gathering real-life Scuol location references and finalizing the gameplay design before greyboxing in BO3 Radiant.

