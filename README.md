# Cold, Cold Night

> A custom **Call of Duty: Black Ops III Zombies** map set in the freezing alpine village of **Scuol-Tarasp, Switzerland**.

```text
SCUOL-TARASP, SWITZERLAND
HOTEL BELAVAL — 29.12.2018, 21:35
-9°C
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

## Hero Wonder Weapon Preview — `Subzero Kelvin`

<p align="center">
  <img src="weapons/subzero-kelvin/subzero-kelvin-concept-final.jpg" alt="Subzero Kelvin — Final Concept Sheet" width="95%">
</p>

*Full engineering breakdown & 3D modeling checklist: [`weapons/subzero-kelvin/subzero_concept.md`](weapons/subzero-kelvin/subzero_concept.md)*

---

## Project Files

| File / Folder | Purpose |
| :--- | :--- |
| [`plan.md`](plan.md) | Full design bible, gameplay systems, boss fight, and production milestones *(contains full spoilers)* |
| [`STORY.md`](STORY.md) | Character backstories and chapter-by-chapter narrative flow driving the Easter Egg progression |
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

---

## AI Disclosure

In the interest of full transparency:
- **Antigravity AI** was used as a creative partner for brainstorming, structuring documentation, and fleshing out gameplay ideas and pipelines.
- **Nano Banana** was used strictly to generate **visual concept art** and iterate on visual experiments (based on original hand-drawn sketches and real-life Scuol reference photos).
- **All actual creation is handmade:** every final 3D model (Fusion 360 / Blender), map layout, Radiant level build, and playable mod asset is crafted by hand—concept renders are used purely as design references, not shipped as final in-game assets.

---

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see the [`LICENSE`](LICENSE) file for full details.

---

## Concept Art Prompt Archive

<details>
<summary><strong>Subzero Kelvin — Final Concept Art Prompt (Click to Expand)</strong></summary>

```text
Ultra-sharp AAA FPS weapon concept sheet ("Subzero Kelvin") on a dark neutral charcoal studio background, realistic PBR materials, NO text or watermarks.

LAYOUT:
- Top-center main view: Flat left-facing orthographic side-profile view (unobstructed, ready to trace directly in CAD / Fusion 360 / Blender).
- Bottom-right inset (non-overlapping): 3/4 perspective hero view.
- Bottom-left inset (non-overlapping): Detached ultra-slim rear Cryo-Divinium Cartridge ("Cryo-Card") magazine prop.

SILHOUETTE & DESIGN LINEAGE:
- Sleek, compact, non-bulky Swiss precision long-pistol silhouette inspired by the Ray Gun Mark II, stripped of all 1990s retro sci-fi clutter (NO front radar antennas/rings, NO tall lollipop sight, NO rear dial bars/rods, NO curved retro shark-fin arch, NO neon green).
- Palette & Materials: Matte bead-blasted dark gunmetal titanium and brushed 316L cryo-steel chassis, bare metallic oxygen-free copper cryo-tubing and cooling accents, matte-black textured rubberized cryo-polymer pistol grip and bottom foregrip, frosted borosilicate glass chambers glowing icy-cyan with Frozen Divinium, subtle white hoarfrost on cold junctions, forged brushed hardened steel blades.

KEY COMPONENTS:
1. Caged Differentiated Twin Nozzles (Compact & Recessed):
   - Two compact stacked industrial gunmetal nozzles tucked tightly inside a sleek open-frame machined gunmetal protective muzzle cage.
   - TOP NOZZLE (Vacuum Siphon Intake): Slightly beveled circular intake with dark metallic diagonal/radial turbine stator vanes recessed inside and faint icy mist drawn inward.
   - BOTTOM NOZZLE (Cryo-Orb Firing Barrel): Tighter focused CNC firing bore glowing intense icy-cyan inside.
2. Dead-Center Angular "Pick-Knife":
   - One sturdy, forged brushed-steel angular "pick-knife" bolted dead-center into a reinforced rectangular gunmetal mount block directly beneath the muzzle cage (aligned strictly on the vertical symmetry plane in both views).
   - Straight horizontal rear section beneath the lower nozzle, kinking sharply upward at a crisp CNC angle to a piercing tip (NO soft curve).
   - Inner/top edge (facing the lower nozzle): Completely smooth, ground-sharp beveled steel edge (zero teeth).
   - Outer/bottom edge: Continuous bold rugged serrated ice-sawing teeth running along both the horizontal bottom and angled front-bottom edges up to the tip.
3. Mid-Body Cryo Core, Side Peltiers & Foregrip:
   - Upper recessed frosted borosilicate glass Frozen Divinium cylinder with gunmetal clamping bands and bare metallic copper cryo-pipes looping cleanly to the rear compressor.
   - Dual angled mid-rear frosted icy-cyan Cryo-Card chamber windows framed in brushed titanium.
   - Flush side Peltier thermoelectric cooler module with machined dark-gunmetal micro-cooling fins and bare copper busbar backing plates mounted on the flank right above a sculpted matte-black insulated lower foregrip cradle.
   - Low-profile tactical micro-aperture sight with a subtle pale-cyan reticle on top behind the muzzle cage, plus a small glowing cyan status indicator LED behind the cage.
4. Angular Chamfered Kelvin Thermal Dial (Zero Green!):
   - Circular rear Kelvin dial housed in a crisp 45-degree faceted CNC-chamfered dark-gunmetal cowling (NO soft rounded arch).
   - 6 smoked semi-transparent colored glass segments going left to right with ZERO green or teal: Deep Cobalt Blue (far left), Sapphire Blue, Cool Neutral White, Soft Yellow, Amber-Orange, Deep Red-Orange (far right).
   - Lighting rule: Only the single far-left Deep Cobalt Blue segment pointed at by the metallic dial arrow is brightly backlit; the remaining 5 segments are unlit semi-transparent tinted glass.
5. Ultra-Slim Rear Cryo-Card & Under-Grip Ice-Saw Pommel:
   - Ultra-slim, flat, wafer-thin machined gunmetal & copper Cryo-Card with a thin recessed glowing icy-cyan Frozen Divinium window seated nearly flush in a compact rear slot behind the dial (and shown detached at an angle in the bottom-left inset).
   - Under the heel of the matte-black pistol grip: a compact forged brushed-steel curved serrated ice-saw pommel claw.
```

</details>

