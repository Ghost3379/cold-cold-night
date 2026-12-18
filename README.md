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
  <img src="custom-stuff/subzero-kelvin/subzero-kelvin-concept-final.jpg" alt="Subzero Kelvin — Final Concept Sheet" width="95%">
</p>

*Full engineering breakdown & 3D modeling checklist: [`custom-stuff/subzero-kelvin/subzero_concept.md`](custom-stuff/subzero-kelvin/subzero_concept.md)*

---

## Project Files

| File / Folder | Purpose |
| :--- | :--- |
| [`PLAN.md`](PLAN.md) | Full design bible, gameplay systems, boss fight, and production milestones *(contains full spoilers)* |
| [`STORY.md`](STORY.md) | Character backstories and chapter-by-chapter narrative flow driving the Easter Egg progression |
| [`map/`](map/) | Map borders & perk layouts ([`MAP-LAYOUT.md`](map/MAP-LAYOUT.md)), Underground Cryo-Lab room plan ([`cryolab.md`](map/cryolab.md)), and raw `.concepts` sketch |
| [`CONTENT-LIST.md`](CONTENT-LIST.md) | Master list of quests, pickup items, perks, Mystery Box weapons, and special Wonder Weapons |
| [`custom-stuff/`](custom-stuff/) | Custom Wonder Weapons, boss character & prop concepts, specs, and modeling refs ([`subzero-kelvin/`](custom-stuff/subzero-kelvin/), [`kryogat/`](custom-stuff/kryogat/), [`kryo-divinium-syringe/`](custom-stuff/kryo-divinium-syringe/), [`ice-staff/`](custom-stuff/ice-staff/), [`alpine-spirit-bow/`](custom-stuff/alpine-spirit-bow/), [`ms-frozen/`](custom-stuff/ms-frozen/)) |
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

### 4. Learning & BO3 Mod Tools Tutorial Playlists
- **BO3 Mapping / Mod Tools Tutorial Playlist #1:** https://youtube.com/playlist?list=PL1rMfOFuHfbNymLALGLkZlqdbWHGiKD_K
- **BO3 GSC Scripting / Mod Tools Tutorial Playlist #2:** https://youtube.com/playlist?list=PL1rMfOFuHfbMzBHibfla9wyCwdfMao0ou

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
- Bottom-left inset (non-overlapping): Detached ultra-slim rear Kryo-Divinium Cartridge ("Cryo-Card") magazine prop.

SILHOUETTE & DESIGN LINEAGE:
- Sleek, compact, non-bulky Swiss precision long-pistol silhouette inspired by the Ray Gun Mark II, stripped of all 1990s retro sci-fi clutter (NO front radar antennas/rings, NO tall lollipop sight, NO rear dial bars/rods, NO curved retro shark-fin arch, NO neon green).
- Palette & Materials: Matte bead-blasted dark gunmetal titanium and brushed 316L cryo-steel chassis, bare metallic oxygen-free copper cryo-tubing and cooling accents, matte-black textured rubberized cryo-polymer pistol grip and bottom foregrip, frosted borosilicate glass chambers glowing icy-cyan with Frozen Kryo-Divinium, subtle white hoarfrost on cold junctions, forged brushed hardened steel blades.

KEY COMPONENTS:
1. Caged Differentiated Twin Nozzles (Compact & Recessed):
   - Two compact stacked industrial gunmetal nozzles tucked tightly inside a sleek open-frame machined gunmetal protective muzzle cage.
   - TOP NOZZLE (Cryo-Orb Firing Barrel — Sight-Aligned): Tighter focused CNC firing bore glowing intense icy-cyan inside, aligned cleanly beneath the top micro-sight.
   - BOTTOM NOZZLE (Under-Barrel Vacuum Siphon Intake): Slightly beveled circular intake with dark metallic diagonal/radial turbine stator vanes recessed inside and faint icy mist drawn inward, feeding into the lower-mid Peltier cooling zone.
2. Dead-Center Angular "Pick-Knife":
   - One sturdy, forged brushed-steel angular "pick-knife" bolted dead-center into a reinforced rectangular gunmetal mount block directly beneath the muzzle cage (aligned strictly on the vertical symmetry plane in both views).
   - Straight horizontal rear section beneath the lower nozzle, kinking sharply upward at a crisp CNC angle to a piercing tip (NO soft curve).
   - Inner/top edge (facing the lower nozzle): Completely smooth, ground-sharp beveled steel edge (zero teeth).
   - Outer/bottom edge: Continuous bold rugged serrated ice-sawing teeth running along both the horizontal bottom and angled front-bottom edges up to the tip.
3. Mid-Body Cryo Core, Side Peltiers & Foregrip:
   - Upper recessed frosted borosilicate glass Frozen Kryo-Divinium cylinder with gunmetal clamping bands and bare metallic copper cryo-pipes looping cleanly to the rear compressor.
   - Dual angled mid-rear frosted icy-cyan Cryo-Card chamber windows framed in brushed titanium.
   - Flush side Peltier thermoelectric cooler module with machined dark-gunmetal micro-cooling fins and bare copper busbar backing plates mounted on the flank right above a sculpted matte-black insulated lower foregrip cradle.
   - Low-profile tactical micro-aperture sight with a subtle pale-cyan reticle on top behind the muzzle cage, plus a small glowing cyan status indicator LED behind the cage.
4. Angular Chamfered Kelvin Thermal Dial (Zero Green!):
   - Circular rear Kelvin dial housed in a crisp 45-degree faceted CNC-chamfered dark-gunmetal cowling (NO soft rounded arch).
   - 6 smoked semi-transparent colored glass segments going left to right with ZERO green or teal: Deep Cobalt Blue (far left), Sapphire Blue, Cool Neutral White, Soft Yellow, Amber-Orange, Deep Red-Orange (far right).
   - Lighting rule: Only the single far-left Deep Cobalt Blue segment pointed at by the metallic dial arrow is brightly backlit; the remaining 5 segments are unlit semi-transparent tinted glass.
5. Ultra-Slim Rear Cryo-Card & Under-Grip Ice-Saw Pommel:
   - Ultra-slim, flat, wafer-thin machined gunmetal & copper Cryo-Card with a thin recessed glowing icy-cyan Frozen Kryo-Divinium window seated nearly flush in a compact rear slot behind the dial (and shown detached at an angle in the bottom-left inset).
   - Under the heel of the matte-black pistol grip: a compact forged brushed-steel curved serrated ice-saw pommel claw.
```

</details>

<details>
<summary><strong>Ms. Frozen (Nora Vogt / N-O-R-A V1p4) — Final Concept Art Prompt (Click to Expand)</strong></summary>

```text
Ultra-sharp AAA video game character concept sheet ("Ms. Frozen / Nora Vogt — N-O-R-A Suit V1p4") on a matte dark neutral charcoal studio background (#1A1C1E to #262A2E), realistic PBR materials, restrained studio cold-mist lighting, NO watermarks or floating UI text.

LAYOUT:
- Two full-body hovering 3/4 views side-by-side: front-left 3/4 view on the left, back-right 3/4 view on the right, feet floating cleanly a few inches above the studio floor due to localized Element 115 anti-gravity, consistent left/right equipment across both views.

CHARACTER & SUIT SILHOUETTE:
- Grounded Swiss alpine lab-tech cryo-suit ("V1p4" prototype) worn by Nora Vogt — dark weathered slate-grey quilted cold-weather suit, matte dark-gunmetal armor plates, bare metallic copper cryogenic tubing, brown leather/nylon harness straps, and subtle swirling cold mist. NOT a bulky cartoon supervillain; tragic, functional, visibly unfinished prototype engineering.
- Slim, low-profile dark padded thermal neck gaiter (NO oversized fishbowl-locking metal collar ring).
- Crisp white industrial stenciled markings: "N-O-R-A" across the chest armor and top rear backpack pump, and "V1p4" on the shoulder armor.

KEY COMPONENTS:
1. H2O-Style Full-Face Cryo-Respirator Mask + Integrated Ear Cups:
   - Tight-fitting clear full-face mask (modeled after an H2O full-face swim mask silhouette, NO broken glass dome) showing her pale human face and haunted icy-blue eyes behind the curved visor.
   - Translucent frosted icy-blue inner silicone nose/mouth breather cup with side breather valves.
   - Rugged low-profile matte-gunmetal tactical/industrial ear cups bolted directly onto the left and right sides of the mask frame.
   - Corrugated flexible insulated breathing hose attaching at the top crown of the mask and arching cleanly over her head into the rear backpack cryo-pump.
2. Heavy Winter Gloves, Single-Flap Kryo-Blaster Gauntlet & Firing Controls:
   - Thick, padded insulated dark winter tactical gloves on both hands.
   - RIGHT (Firing) Gauntlet (consistent in both views): Chunky dark-gunmetal mechanical forearm housing with ONLY ONE single hinged armor flap on the top surface flipped open upward revealing a recessed Kryo-Blaster emitter with restrained icy-cyan glow; ONE compact tactical aiming laser module on the outer side with a crisp subtle red emitter lens glint; and a small Ant-Man-style tactile red push-button firing switch mounted on the thumb-facing inner side of her right glove's index (pointer) finger.
   - LEFT Gauntlet (consistent in both views): Clean closed dark-gunmetal forearm guard with NO open flap and NO red laser.
3. Open-Frame Prototype Backpack (3 Visible Systems):
   - Open tubular matte-gunmetal exoskeleton cage exposing prototype internals:
     a) Top rotary cryo-breathing pump (stenciled "N-O-R-A") feeding the overhead mask hose, plus exposed green PCB circuitry and wiring harnesses.
     b) Center main Frozen Kryo-Divinium canister (primary weakpoint): heavily frosted reinforced glass cylinder glowing pale icy-white/cyan with copper plumbing.
     c) Separate smaller Element 115 canister mounted neatly on the right side of the frame: glass vial glowing rich vibrant Call of Duty BO3 electric cobalt-azure blue with dark crystalline 115 chunks (powering her localized anti-gravity hover).
     d) Miniature pneumatic air compressor & small pressure tank with tiny mechanical gauge mounted on the lower-left side of the frame, routing thin dark braided pneumatic hoses neatly down the outer sides of both legs to her boots.
4. Authentic COBRA Belt Buckle & Pneumatic Anti-Gravity Dash Boots:
   - Real-life AustriAlpin COBRA quick-release tactical belt buckle at her waist (matte-black machined aluminum buckle frame with signature twin warm brass quick-release side ears on black woven nylon webbing).
   - Heavy insulated winter boots fitted with weighted metallic mag-lock clamp soles and compact machined gunmetal/copper directional compressed-air burst nozzles at the ankles and heels (connected to the braided leg hoses, venting subtle wisps of pressurized cold vapor).
```

</details>

<details>
<summary><strong>Kryogat — Final Concept Art Prompt (Click to Expand)</strong></summary>

```text
Ultra-sharp AAA FPS weapon concept sheet ("Kryogat" — Frozen Kryo-Divinium Blundergat Conversion) on a matte dark neutral charcoal studio background (#1A1C1E to #262A2E), realistic PBR materials, restrained studio lighting, NO text or watermarks.

LAYOUT:
- Top main view: Crisp 3/4 left-facing full hero render of the entire Kryogat showing all 4 stacked barrels, frosted muzzles, draped steel chain, slotted icy-cyan Frozen Kryo-Divinium chambers, tarnished dark-pewter ornate receiver, under-barrel cryo pipe/fins, and dark walnut buttstock.
- Bottom-left inset: Clean flat orthographic side-profile view for 3D modeling reference.
- Bottom-right inset: First-person rear-receiver / ADS perspective view mirroring the classic Acidgat/Magmagat viewmodel angle with twin frosted icy-cyan cryo feed lines running along the top tang and forged dark iron rear sights.

DESIGN & MATERIALS:
- Preserves the unmistakable 4-barrel (2x2 stacked) break-action Blundergat silhouette, draped steel mid-barrel chain, ornate sculpted receiver, and weathered dark walnut wood stock (with subtle white frost condensation where the wood meets the metal tang).
- Zero flashy yellow gold, zero neon Acidgat green, zero fiery Magmagat orange: antique scrollwork is weathered tarnished dark pewter and aged blackened iron.
- Front of the 4 heavy dark-blued/gunmetal barrels coated in realistic white hoarfrost, miniature crystalline icicles, and dark forged-steel jagged muzzle prongs emitting subtle wisps of subzero vapor.
- Four slotted mid-barrel cylindrical chambers behind the steel chain house heavily frosted borosilicate glass Frozen Kryo-Divinium vials glowing restrained pale icy-cyan/frost-white.
- Grounded Swiss cryo-lab conversion hardware: compact bare metallic copper cryogenic micro-pipe and finned gunmetal cooling coil tucked cleanly along the under-barrel housing, plus twin frosted icy-cyan feed tubes along the top tang.
```

</details>

<details>
<summary><strong>Kryogat Conversion Kit &amp; Pickup Props — Final Concept Art Prompt (Click to Expand)</strong></summary>

```text
Ultra-sharp AAA 3D prop and machinery concept sheet ("Kryogat Conversion Kit" — Swiss Underground Cryo-Lab counterpart to the Call of Duty Zombies Acidgat Kit) on a matte dark neutral charcoal studio background (#1A1C1E to #262A2E), realistic PBR materials, restrained pale icy-cyan cryo lighting, ZERO neon green, NO garish gold, NO text or watermarks.

LAYOUT:
- Top/center hero view: 3/4 view of the full assembled Kryogat Conversion Kit mounted cleanly on an isolated heavy weathered industrial steel and timber workbench top:
  1. Open Cooling Case (left/center): Heavy gun-length matte dark-gunmetal clamshell cryo-conversion case hinged wide open with 8 recessed circular pale icy-cyan cryo-emitter ports inside the lid (2 rows of 4) and 3 twin icy-cyan clamping indicator pairs along the front latch rim, cradling the 4-barrel Kryogat partially veiled in low rolling subzero vapor.
  2. Frozen Kryo-Divinium Reservoir Flask (right of case): Mounted on a sturdy dark-steel lab ring stand — thick frosted borosilicate glass cylinder filled with pale icy-cyan Frozen Kryo-Divinium, topped with a copper syringe injection port valve feeding a bare copper + frosted flexible cryo-line straight into the right intake manifold of the Cooling Case.
  3. Cryo-Motor Compressor Unit (far right): Compact industrial electric/pneumatic Cryo-Motor bolted to a steel baseplate — matte dark-gunmetal motor housing with bare copper cooling coils, weathered dark-red spoked flywheel and belt pulley, and a small analog pressure gauge.
- Bottom-left inset (non-overlapping): Standalone detached Cryo-Motor pickup prop (3/4 view).
- Bottom-right inset (non-overlapping): Standalone reusable Kryo-Divinium Syringe extraction vial prop (machined dark-gunmetal and bare copper Swiss lab syringe with a frosted glass chamber filled with glowing pale icy-cyan Frozen Kryo-Divinium).
```

</details>

<details>
<summary><strong>Nora Vogt (Cured / Post-Chapter 5) — Final Concept Art Prompt (Click to Expand)</strong></summary>

```text
Ultra-sharp AAA video game character concept sheet ("Nora Vogt — Cured / Post-Chapter 5 Unarmored Look") on a matte dark neutral charcoal studio background (#1A1C1E to #262A2E), realistic PBR studio lighting, NO watermarks or floating UI text.

LAYOUT:
- Two full-body grounded 3/4 views side-by-side (front-left 3/4 on left, back-right 3/4 on right), standing firmly on both feet with zero floating and zero frost/mist.

DETAILS:
- Exact same woman (Nora Vogt) from the armored V1p4 sheet, completely unmasked with healthy pale-warm Swiss skin, clear natural blue-grey human eyes, calm confident expression, and shoulder-length tousled dark wavy hair.
- Wearing ONLY the exact fitted matte dark slate-blue quilted technical cryo-undersuit from underneath her V1p4 armor, with the heavy front zipper modestly partway open at the collar/upper chest and a crisp white "N-O-R-A" stencil on her left upper sleeve.
- Keeps her matte-black AustriAlpin COBRA quick-release tactical belt buckle (twin brass side ears), dark waist & thigh utility pouches with leg harness straps, bare natural human hands, and rugged dark alpine boots — completely stripped of all cryo-armor, mask, ear cups, backpack, gauntlets, gloves, and pneumatic leg hoses.
```

</details>

<details>
<summary><strong>Kryo-Divinium Syringe — Final Concept Art Prompt (Click to Expand)</strong></summary>

```text
Ultra-sharp AAA FPS 3-view CAD prop concept sheet ("Kryo-Divinium Syringe" — tactical Swiss Cryo-Lab auto-injector inspired by Batman's Arkham Asylum/Knight auto-injector) on a matte dark neutral charcoal studio background (#1A1C1E to #262A2E), realistic PBR materials, restrained icy-cyan lighting, ZERO text, ZERO watermarks, ZERO hands.

LAYOUT (3 Clean Non-Overlapping Views):
- Left: 3/4 Charged/Full hero view (knurled plunger up, 3 glowing icy-blue horizontal fill-level slits, frosted side peek window, extended stainless needle).
- Center: Clean flat orthographic side profile (ready to trace directly in Fusion 360 / CAD).
- Right: Empty/Uncharged state (plunger pressed down, 3 unlit dark slits, empty dark glass, needle retracted).

INDUSTRIAL DESIGN & MATERIALS:
- Armored faceted rectangular/octagonal matte dark-gunmetal CNC titanium body with hex fasteners, wide angular flared top finger-flange, and knurled cylindrical thumb plunger cap.
- 3 crisp recessed horizontal illuminated bar slits down the front chamfered spine glowing restrained icy-cyan (diegetic 3-dose charge indicator), flanked by narrow recessed side viewing windows revealing the frosted borosilicate Frozen Kryo-Divinium core inside.
- Flush miniature thermoelectric Peltier cooler module mounted on the lower handle flanks (matching Subzero Kelvin's hardware family: bare metallic copper busbar framing with tiny hex bolts, machined dark-gunmetal micro-cooling fins, and pale ceramic thermal insulator seam trim — keeping the core subzero inside and handle warm outside).
- Lower tapered bare metallic copper finned cryogenic heat-sink collar with realistic white hoarfrost and a heavy-gauge retractable stainless-steel extraction/injection needle.
```

</details>

