# Subzero Kelvin — Weapon Concept & Engineering Spec

![Subzero Kelvin — Final Concept](subzero-kelvin-concept-final.jpg)

> **Weapon Name:** `Subzero Kelvin`  
> **Pack-a-Punch Name:** `Infused Subzero Kelvin`  
> **Role:** Hero Wonder Weapon *(Cold, Cold Night)*  
> **Visual Lineage:** Sleek **Ray Gun Mark II** long-pistol silhouette (stripped of 90s retro sci-fi antennas/fins) × **Winter's Howl** frosted cryo-cylinders × **Arkham Origins Mr. Freeze** twin cryo-nozzles × **Swiss Alpine & Cryogenic Lab Engineering**

---

## 1. Semi-Physics & How It Works

Instead of magic "freeze ray" handwaving, the **`Subzero Kelvin`** operates like a real Swiss cryogenic laboratory prototype pushed past the edge of physics by **Frozen Kryo-Divinium**:

```mermaid
flowchart LR
    BotIntake["Bottom Nozzle (Hold R)<br/>Under-Barrel Turbine Siphon Intake"]
    Peltier["Twin Side Peltier Elements<br/>Cold Inside (< 0 K) / Warm Fins Outside"]
    Card["Rear Cryo-Card / Cartridge<br/>Pressurized Kryo-Divinium + Power Cell"]
    Dial["Rear Circular Kelvin Dial<br/>Deep Blue (< 0 K) → Red-Orange (Warm Spike)"]
    TopEmitter["Top Nozzle (LMB Fire)<br/>Single-Shot Cryo-Orb Barrel (Sight-Aligned)"]

    BotIntake -.->|"Siphons into Peltier Cooling Zone"| Peltier
    Peltier --> Card
    Card --> Dial
    Dial --> TopEmitter
```

### The 4-Stage Internal Cryo-Cycle
1. **Rear Kryo-Divinium Cartridge ("Card"):**
   - Inserted into the rear receiver (just like the Mk II's battery/magazine).
   - Contains **pressurized Frozen Kryo-Divinium** *(Liquid Divinium / Element 115 already pre-stabilized in the lab's organic cryogenic compound—no separate bulky liquid-nitrogen tank required!)* plus a **high-density micro power cell** that drives the Peltier elements and siphon turbine.
   - Because **`Hold R` Siphoning** refills the cartridge in the field, swapping the rear card only happens on a full reload (`Tap R`) from reserve.
2. **Twin Side Peltier Elements (Thermoelectric Coolers):**
   - Mounted flush on **both the left and right flanks** of the central receiver behind **machined copper/gunmetal heat-sink fins**.
   - **Real Peltier Physics:** Pumps thermal energy **out** of the inner chamber and dumps it to the outside fins:
     - **Inside:** Drives the frosted Borosilicate glass core down past **`0 K`** *(Subzero Kelvin)* to keep the Frozen Kryo-Divinium supercritical.
     - **Outside:** Keeps the outer chassis **warm to the touch**—preventing frostbite on the user's hands and stopping ice from jamming the trigger/sights in Scuol's `-9°C` blizzard *(visual detail: drifting snowflakes subtly steam/sizzle off the warm side fins!)*.
3. **Dynamic Thermal Kelvin Dial (Diegetic Temperature Gauge):**
   - Firing expels a burst of subzero Frozen Kryo-Divinium, causing the internal temperature to **spike warmer briefly** before the twin Peltiers chill it back down.
   - **Color Ramp (Left → Right, NO Green):** `Deep Cobalt Blue` → `Sapphire Blue` → `Cool Neutral White` → `Soft Yellow` → `Amber-Orange` → `Deep Red-Orange`.
   - **Active-Segment Lighting:** All inactive segments appear as **unlit, semi-transparent colored glass**. **Only the single segment the pointer arrow currently points at lights up brightly**—so when you fire, the needle whips rapidly across the arc, lighting each segment one-by-one up to red-orange before sweeping back down into deep blue as the Peltiers cool the core.
4. **Bottom Turbine Intake Nozzle (`Hold R` — Under-Barrel Vacuum Siphon, No Zoom):**
   - Tucked cleanly beneath the firing barrel (right above the Pick-Knife) and aligned straight into the **lower-mid Peltier cooling zone**. Styled as a **beveled precision vacuum intake with recessed dark-metallic radial turbine vanes**. Whenever your Cryo-Card isn't full, **holding `R`** spins up the turbine at full hip-fire movement speed (no ADS zoom-in!) to draw Frozen Kryo-Divinium from zombies *(or **Ms. Frozen**)* straight into the Peltier chiller to **recharge the rear Cryo-Card**.
5. **Top Cryo-Accelerator Nozzle (`LMB` — Precision Fire, Sight-Aligned):**
   - Aligned directly beneath the low-profile micro-sight (minimal height-over-bore and cleanly clear of the under-cage Pick-Knife!) and fed straight from the chilled top frosted cylinder. Fires a single supercooled **icy orb/ball trailing a crisp bluish frost trail**—cold enough to **insta-kill on direct hit up through Round 25+** *(scaling even higher when Pack-a-Punched)* while **flash-freezing nearby zombies rapidly** (completely fixing the BO1 Winter's Howl's sluggishness).
6. **Forward Ice-Pick Bayonet Stab (`Melee`):**
   - Pressing Melee with the **`Subzero Kelvin`** equipped thrusts the weapon **straight forward** to stab with the dead-center under-cage alpine ice pick *(bonus synergy: shatters flash-frozen zombies cleanly!)*.

---

## 2. Visual Silhouette & Geometry Rules

### Stripped Off from the Ray Gun Mark II
- No protruding front radar antennas or concentric rings
- No tall bulky glowing lollipop front iron sight
- No protruding antenna rods/arms sticking out of the back of the circular dial
- No bulbous curved red "shark-fin" arch hugging the rear dial
- No radioactive neon-green glow

### Kept, Reshaped & Added
- **Compact Long-Pistol Proportions:** Keeps the Mk II's sleek, non-bulky pistol-carbine frame—**shortened & balanced** by removing the long front barrel extension, making the stacked twin nozzles noticeably smaller, pulling them all the way back to the front glowing-vent section, and **encasing them inside a sleek open-sided gunmetal protective cage**.
- **Ergonomic Support-Hand Foregrip + Side Peltiers:** Clean matte-black insulated lower foregrip cradle on the underside for the left support hand (gently warmed in the blizzard without gripping bare fins), while the **twin copper/gunmetal Peltier heat-sink modules** flank the mid-upper body right beside the frosted Frozen Kryo-Divinium chamber.
- **Differentiated Stacked Caged Nozzles:** Two compact, recessed industrial gunmetal nozzles stacked inside a machined open-frame protective cage:
  - **Top Nozzle (Emitter):** Tighter, focused **cryo-orb firing bore** glowing intense icy-cyan inside—aligned directly beneath the micro-sight for crisp precision and cleanly clear of the Pick-Knife.
  - **Bottom Nozzle (Under-Barrel Intake):** Slightly beveled vacuum **turbine intake** with recessed dark-metallic radial blades/vanes for **`Hold R` Frozen Kryo-Divinium Siphon**, feeding directly into the lower-mid Peltier cooling chamber.
- **Single Dead-Center Angular "Pick-Knife":** One **thick, sturdy, forged brushed-steel angular "Pick-Knife" bolted DEAD-CENTER directly into a reinforced rectangular gunmetal mount block underneath the muzzle cage** (built rigid for the weapon's custom **forward stab melee animation**!). Instead of a soft curve, the blade runs straight forward beneath the lower nozzle then **kinks sharply upward at an aggressive CNC angle** to a piercing point—with a **smooth, ground-sharp inner/top bevel edge** facing the barrel and **bold serrated ice-sawing teeth along the entire outer/bottom angled edge**.
- **Under-Grip Serrated Ice-Saw Claw:** A **compact curved serrated forged-steel ice-saw / pommel claw** integrated into the bottom heel of the pistol grip *(Swiss mountaineering ice-axe aesthetic—works as a mini ice saw / brutal melee pommel)*.
- **Visible Rear Slide-In Slim Cryo-Card:** Built cleanly into a narrow slot at the rear tail behind the Kelvin dial—an **ultra-slim, flat gunmetal & copper Kryo-Divinium wafer card** with a thin glowing cyan fluid window and flush pull-recess so the reload mechanism is sleek and readable without sticking out like a bulky brick.
- **Angular Chamfered Rear Kelvin Dial:** Keeps the iconic round dial face, while replacing the curved top-left hood with a **crisp, faceted, angular CNC-chamfered gunmetal housing** (zero soft retro curves!). Features 6 unlit **semi-transparent tinted smoked glass segments** (`Deep Cobalt Blue → Sapphire Blue → Neutral White → Soft Yellow → Amber-Orange → Deep Red-Orange`, zero green), where **only the single segment under the pointer needle illuminates brightly**.
- **Functional Diegetic Lights:** Top frosted cylinder = Peltier-cooled cryo buffer; mid-rear angled glass window = Cryo-Card ammo level; tiny front LED behind the cage = 1-LED status light (or omitted for ultra-clean gunmetal).
- **Low-Profile Precision Micro-Sight:** Compact tactical aperture/reflex sight with a crisp pale-cyan reticle for clean single-shot ADS.

---

## 3. Materials & Color Palette *(Dark Gunmetal Stealth + Copper + Cryo Cyan)*

| Component | Material | Color / Finish | Physics Justification |
| :--- | :--- | :--- | :--- |
| **Main Chassis & Shroud** | Bead-blasted Titanium / 316L Cryo-Steel | **Matte Dark Gunmetal** & brushed steel | Austenitic cryo-steel & titanium stay strong below `0 K` without turning brittle |
| **Side Peltier Flanks** | Thermoelectric ceramic modules + finned sinks | **Dark Gunmetal fins + warm copper backing** | Pumps heat outward (warm outside, subzero inside) |
| **Cryo Cooling Tubing** | Oxygen-free bare metallic copper | **Warm Metallic Copper** | Real cryostats use copper for superior ultra-low-temperature thermal conductivity |
| **Subtle Accent Markings** | Precision laser-etched / anodized trim | **Minimal Swiss Red** *(warning ticks/stripes only)* | Crisp Swiss lab instrumentation accent without looking like a toy |
| **Core Tube & Side Window** | Vacuum-jacketed Borosilicate Glass | **Frosted Glass + Glowing Icy Cyan** | Contains supercritical **Frozen Kryo-Divinium** with light white hoarfrost on junctions |
| **Pistol Grip** | Textured rubberized cryo-polymer | **Matte Black** | Thermal insulator protecting the operator's bare hand |
| **Front Ice Picks & Grip Saw** | Forged chrome-moly hardened steel | **Bare Brushed Forged Steel** | Matches real Swiss alpine climbing ice-axe edges |

---

## 4. Gameplay & Quest Summary

- **Controls:**
  - **`LMB` (Fire):** Fires one supercooled **icy orb with a bluish frost trail**—insta-kills on direct hit up to **Round 25+** *(higher when PaP'd)* and **flash-freezes nearby zombies very fast** (zero self-splash).
  - **`RMB` (Aim):** Clean, normal ADS sight picture (zero accidental siphon beam).
  - **`Tap R`:** Normal reload (swaps out the slim rear Cryo-Card from reserve).
  - **`Hold R` (Siphon):** Whenever the weapon isn't full, spins up the **Bottom-Nozzle Under-Barrel Vacuum Intake** at full movement speed (no zoom-in) to siphon Frozen Kryo-Divinium from zombies back into your Cryo-Card *(also works on **Ms. Frozen** during her boss encounter—details TBD)*.
  - **`Melee`:** **Forward bayonet stab** with the heavy-duty dead-center under-cage alpine ice pick *(shatters flash-frozen zombies!)*.
- **Pack-a-Punch (`Infused Subzero Kelvin`):** Faster siphon rate, larger cryo-card capacity, deeper penetration, wider Frozen Kryo-Divinium shatter splash, and hotter-glowing copper Peltier fins / brighter cyan core.
- **How to Obtain (Underground Cryo-Lab):**
  1. Locate the prototype on the **Lab Workbench**.
  2. Inject **Frozen Kryo-Divinium** using your **Cryo-Syringe**.
  3. Activate the **Lab Servers** in the displayed order → servers surge and **burn out**, unlocking the **`Subzero Kelvin`**.

---

## 5. 3D Modeling Checklist *(Blockbench / Blender → BO3 APE)*

- [x] Lock final concept art (`custom-stuff/subzero-kelvin/subzero-kelvin-concept-final.jpg`)
- [ ] Block out main gunmetal chassis + grip + rear cartridge slot
- [ ] Model compact recessed twin Mr. Freeze nozzles
- [ ] Model left & right side **Peltier heat-sink modules** + bare copper cryo-pipes
- [ ] Model frosted top glass cylinder + side Frozen Kryo-Divinium window
- [ ] Model clean chamfered rear **Kelvin Dial** *(separate animated needle bone!)*
- [ ] Model front twin alpine ice picks + under-grip serrated ice-saw claw
- [ ] Model separate **rear Cryo-Card magazine** mesh *(for reload animation)*
- [ ] Export `.obj` / `.fbx` + PBR textures (`color`, `normal`, `roughness/gloss`, `emissive` for cyan core & needle) → BO3 APE

