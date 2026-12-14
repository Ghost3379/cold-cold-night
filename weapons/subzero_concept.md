# Subzero Kelvin — Weapon Concept & Engineering Spec

![Subzero Kelvin — Final Concept](subzero-kelvin-concept-final.jpg)

> **Weapon Name:** `Subzero Kelvin`  
> **Pack-a-Punch Name:** `Infused Subzero Kelvin`  
> **Role:** Hero Wonder Weapon *(Cold, Cold Night)*  
> **Visual Lineage:** Sleek **Ray Gun Mark II** long-pistol silhouette (stripped of 90s retro sci-fi antennas/fins) × **Winter's Howl** frosted cryo-cylinders × **Arkham Origins Mr. Freeze** twin cryo-nozzles × **Swiss Alpine & Cryogenic Lab Engineering**

---

## 1. Semi-Physics & How It Works

Instead of magic "freeze ray" handwaving, the **`Subzero Kelvin`** operates like a real Swiss cryogenic laboratory prototype pushed past the edge of physics by **Frozen Divinium**:

```mermaid
flowchart LR
    Card["Rear Cryo-Card / Cartridge<br/>Pressurized Cryo-Divinium + Power Cell"]
    Peltier["Twin Side Peltier Elements<br/>Cold Inside (< 0 K) / Warm Fins Outside"]
    Dial["Rear Circular Kelvin Dial<br/>Deep Blue (< 0 K) → Red-Orange (Warm Spike)"]
    TopIntake["Top Nozzle (RMB ADS)<br/>Turbine Vacuum Siphon Intake"]
    BottomEmitter["Bottom Nozzle (LMB Fire)<br/>Single-Shot Cryo-Accelerator Bore"]

    TopIntake -.->|"Siphons Frozen Divinium"| Card
    Card --> Peltier
    Peltier --> Dial
    Dial --> BottomEmitter
```

### The 4-Stage Internal Cryo-Cycle
1. **Rear Cryo-Divinium Cartridge ("Card"):**
   - Inserted into the rear receiver (just like the Mk II's battery/magazine).
   - Contains **pressurized Frozen Divinium** *(Liquid Divinium / Element 115 already pre-stabilized in the lab's organic cryogenic compound—no separate bulky liquid-nitrogen tank required!)* plus a **high-density micro power cell** that drives the Peltier elements and siphon turbine.
   - Because **ADS-Siphoning** refills the cartridge in the field, swapping the rear card only happens on a full reload from reserve.
2. **Twin Side Peltier Elements (Thermoelectric Coolers):**
   - Mounted flush on **both the left and right flanks** of the central receiver behind **machined copper/gunmetal heat-sink fins**.
   - **Real Peltier Physics:** Pumps thermal energy **out** of the inner chamber and dumps it to the outside fins:
     - **Inside:** Drives the frosted Borosilicate glass core down past **`0 K`** *(Subzero Kelvin)* to keep the Frozen Divinium supercritical.
     - **Outside:** Keeps the outer chassis **warm to the touch**—preventing frostbite on the user's hands and stopping ice from jamming the trigger/sights in Scuol's `-18°C` blizzard *(visual detail: drifting snowflakes subtly steam/sizzle off the warm side fins!)*.
3. **Dynamic Thermal Kelvin Dial (Diegetic Temperature Gauge):**
   - Firing expels a burst of subzero Frozen Divinium, causing the internal temperature to **spike warmer briefly** before the twin Peltiers chill it back down.
   - **Color Ramp (Left → Right, NO Green):** `Deep Cobalt Blue` → `Sapphire Blue` → `Cool Neutral White` → `Soft Yellow` → `Amber-Orange` → `Deep Red-Orange`.
   - **Active-Segment Lighting:** All inactive segments appear as **unlit, semi-transparent colored glass**. **Only the single segment the pointer arrow currently points at lights up brightly**—so when you fire, the needle whips rapidly across the arc, lighting each segment one-by-one up to red-orange before sweeping back down into deep blue as the Peltiers cool the core.
4. **Top Turbine Intake Nozzle (`RMB` — Aim + Auto-Siphon):**
   - Sits directly beneath the low-profile micro-sight, feeding straight into the frosted upper cylinder. Styled as a **beveled precision vacuum intake with recessed radial turbine vanes**. When your sight tracks a zombie (or **Ms. Frozen's** core), it draws a cryo-siphon stream straight back into the chamber to **recharge the rear Cryo-Card**.
5. **Bottom Cryo-Accelerator Nozzle (`LMB` — Precision Fire):**
   - Tight, focused **cryogenic accelerator bore** aligned cleanly with the lower barrel/hand axis for minimal recoil—launching a razor-accurate, piercing single-shot cryo-bolt (zero self-splash, instant freeze & shatter, infinite damage scaling).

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
- **Ergonomic Support-Hand Foregrip + Side Peltiers:** Clean matte-black insulated lower foregrip cradle on the underside for the left support hand (gently warmed in the blizzard without gripping bare fins), while the **twin copper/gunmetal Peltier heat-sink modules** flank the mid-upper body right beside the frosted Frozen Divinium chamber.
- **Differentiated Stacked Caged Nozzles:** Two compact, recessed industrial gunmetal nozzles stacked inside a machined open-frame protective cage:
  - **Top Nozzle (Intake):** Slightly flared vacuum **turbine intake** with recessed radial blades/vanes for **ADS Frozen Divinium Siphon** (feeding directly into the top frosted glass cylinder).
  - **Bottom Nozzle (Emitter):** Tighter, focused **cryo-accelerator firing bore** glowing intense icy-cyan inside.
- **Single Centered Under-Cage Ice Pick:** One sturdy, centered, forged-steel serrated alpine ice-axe pick bolted solidly onto the bottom center rail of the muzzle cage (stronger and cleaner than twin dangling picks).
- **Under-Grip Serrated Ice-Saw Claw:** A **compact curved serrated forged-steel ice-saw / pommel claw** integrated into the bottom heel of the pistol grip *(Swiss mountaineering ice-axe aesthetic—works as a mini ice saw / brutal melee pommel)*.
- **Visible Rear Slide-In Slim Cryo-Card:** Built cleanly into a narrow slot at the rear tail behind the Kelvin dial—an **ultra-slim, flat gunmetal & copper Cryo-Divinium wafer card** with a thin glowing cyan fluid window and flush pull-recess so the reload mechanism is sleek and readable without sticking out like a bulky brick.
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
| **Core Tube & Side Window** | Vacuum-jacketed Borosilicate Glass | **Frosted Glass + Glowing Icy Cyan** | Contains supercritical **Frozen Divinium** with light white hoarfrost on junctions |
| **Pistol Grip** | Textured rubberized cryo-polymer | **Matte Black** | Thermal insulator protecting the operator's bare hand |
| **Front Ice Picks & Grip Saw** | Forged chrome-moly hardened steel | **Bare Brushed Forged Steel** | Matches real Swiss alpine climbing ice-axe edges |

---

## 4. Gameplay & Quest Summary

- **Controls (Zero Mode-Switching):**
  - **`LMB`:** Fast, crisp **single-shot semi-auto** piercing bolt (infinite damage scaling, instant freeze & shatter, zero self-splash, tight ammo pool).
  - **`RMB`:** Full crisp ADS sight picture—automatically engages the **Frozen Divinium Siphon** when tracking a zombie or **Ms. Frozen's** exposed core to refill ammo.
- **Pack-a-Punch (`Infused Subzero Kelvin`):** Faster siphon rate, larger cryo-card capacity, deeper penetration, wider Frozen Divinium shatter splash, and hotter-glowing copper Peltier fins / brighter cyan core.
- **How to Obtain (Underground Cryo-Lab):**
  1. Locate the prototype on the **Lab Workbench**.
  2. Inject **Frozen Divinium** using your **Cryo-Syringe**.
  3. Activate the **Lab Servers** in the displayed order → servers surge and **burn out**, unlocking the **`Subzero Kelvin`**.

---

## 5. 3D Modeling Checklist *(Blockbench / Blender → BO3 APE)*

- [x] Lock final concept art (`weapons/subzero-kelvin-concept-final.jpg`)
- [ ] Block out main gunmetal chassis + grip + rear cartridge slot
- [ ] Model compact recessed twin Mr. Freeze nozzles
- [ ] Model left & right side **Peltier heat-sink modules** + bare copper cryo-pipes
- [ ] Model frosted top glass cylinder + side Frozen Divinium window
- [ ] Model clean chamfered rear **Kelvin Dial** *(separate animated needle bone!)*
- [ ] Model front twin alpine ice picks + under-grip serrated ice-saw claw
- [ ] Model separate **rear Cryo-Card magazine** mesh *(for reload animation)*
- [ ] Export `.obj` / `.fbx` + PBR textures (`color`, `normal`, `roughness/gloss`, `emissive` for cyan core & needle) → BO3 APE

