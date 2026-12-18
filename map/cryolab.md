# Underground Cryo-Lab — Room Breakdown & Architecture Plan

> **Location:** Beneath `La Motta` (Motta Naluns Mountain Station) — entered via the **PistenBully Garage → `SERVICE ONLY` Workshop → Grenade-Breached Hidden Stairway**  
> **Signature Architectural Feature:** **BO1/BO3 *Moon*-Style Pressurized Automatic Sliding Lab Doors** separating distinct, purpose-built rooms *(clear overhead signage above every airlock door so the whole facility is readable without a guide!)*.

---

## 1. Visual Vibe & Door Mechanic
- **Moon-Style Sliding Doors:** Heavy industrial pressurized airlock/lab doors (inspired by *Moon*'s Biodome/Labs sliding doors) that hiss with cold mist and slide open smoothly as players approach *(once unlocked/powered)*.
- **Design Goal:** Every room behind a Moon door has **one clear gameplay purpose**—zero empty filler hallways or confusing identical rooms.

```mermaid
flowchart TD
    Stairs["Hidden Concrete Stairway<br/>(from Grenade-Breached Workshop)"]
    Hub["Main Lab Hub / Central Corridor<br/>Moon Sliding Doors · Vulture Aid (TBA) · Collapsed Badlands Mineshaft"]
    SubzeroRoom["Room 1: Subzero Kelvin Room<br/>Prototype Workbench & Lab Servers"]
    SyringeRoom["Room 2: Syringe & Kryo-Gel Room<br/>4-Syringe Table · Kryo-Gel Pool · Refuelable Quick Revive"]
    StaffGatRoom["Room 3: Staff & Kryogat Bay<br/>Ice Crystal Synthesizer (3 Loads) + Staff Holder + Kryogat Conversion Bench"]
    BossRoom["Room 4: Cryo-Containment Chamber<br/>Nora Vogt Cryosleep Pod · Boss Arena · Containment Tanks · Power Reroute"]

    Stairs --> Hub
    Hub <-->|"Moon Door"| SubzeroRoom
    Hub <-->|"Moon Door"| SyringeRoom
    Hub <-->|"Moon Door"| StaffGatRoom
    Hub <-->|"Moon Door"| BossRoom
```

*(Exact floorplan geometry, loop connections between rooms, and buyable door costs: **TBA**.)*

---

## 2. Purpose-Built Rooms

### Central Hub / Main Corridor
- **Entry Point:** Concrete stairwell descending from behind the blown-open metal locker in the `SERVICE ONLY` PistenBully maintenance workshop.
- **Moon Doors:** Connects out to each specialized lab room via pressurized automatic sliding doors.
- **Lore & Perks:**
  - Inaccessible **collapsed mineshaft** hinting at how the scientists originally tunneled toward **The Badlands** / ruined Origins Robot.
  - Houses **Cryo-Thermal Vulture Aid** *(exact hub/corridor spot: **TBA**)*.

### Room 1 — `Subzero Kelvin` Room *(Weapon R&D)*
- **Primary Purpose:** Home of the **`Subzero Kelvin` Prototype Workbench**.
- **Gameplay:** Inject **Frozen Kryo-Divinium** using the `Kryo-Divinium Syringe` → activate the **Lab Servers** in sequence to surge power into the bench → servers spark and burn out → claim the **`Subzero Kelvin`** ([`subzero_concept.md`](../custom-stuff/subzero-kelvin/subzero_concept.md)).
- **Details:** Server placements *(all inside this room vs. spread across the Lab)*: **TBA**.

### Room 2 — Syringe & Frozen Kryo-Divinium Gel Room *(Bio-Cryo Supply Lab)*
- **Primary Purpose:** Supply hub for the map's core reusable tool, cryo-fuel, and **Quick Revive**.
- **Gameplay:**
  - **Supply Table:** Visually displays **4 `Kryo-Divinium Syringes`** laid out in a tray *(scripted as an infinite co-op pickup for any player without one)* ([`kryo-divinium-syringe_concept.md`](../custom-stuff/kryo-divinium-syringe/kryo-divinium-syringe_concept.md)).
  - **Frozen Kryo-Divinium Gel Pool:** Contained glowing cryo-gel pool where players refill their 3-dose `Kryo-Divinium Syringe` back to **`3/3`**.
  - **Refuelable Quick Revive *(Locked Placement)*:** Positioned right inside this room alongside the **Kryo-Gel Pool**—instantly teaching players *(zero guide needed!)* that they can use their syringe to refuel Quick Revive for 3 more buys after it runs out!
- **Lore Touch:** Bio-cryogenic gel samples, specimen jars, and subtle *Cold, Cold Heart* / **Nora Vogt** research notes (**TBA**).

### Room 3 — Ice Staff & `Kryogat` Bay *(Synthesis & Conversion Workshop)*
- **Primary Purpose:** Houses both the **`Ice Staff`** crystal synthesis setup and the **`Kryogat`** conversion bench in one clean workshop room.
- **Gameplay:**
  - **Ice Crystal Synthesis Machine *(Crystal Shell)*:** Inject **all 3 loads** of Frozen Kryo-Divinium *(1 full `3/3` syringe)* and start the machine → wait a few rounds for the **Ice Crystal** to form ([`ice-staff_concept.md`](../custom-stuff/ice-staff/ice-staff_concept.md)).
  - **Ice Staff Holder *(Same Room)*:** Positioned right beside the crystal shell so players can immediately assemble their 3 Badlands Origins Robot parts + crystal and claim the classic *Origins* **`Ice Staff`**.
  - **`Kryogat` Conversion Kit Workbench:** Assemble the **Cooling Case** + **Cryo-Motor**, place the Mystery Box **Blundergat** inside, inject the **Kryo-Divinium Syringe**, and claim the **`Kryogat`** ([`kryogat_concept.md`](../custom-stuff/kryogat/kryogat_concept.md)).

### Room 4 — Cryo-Containment / Cryosleep Chamber *(Chapter 4 Boss Room)*
- **Primary Purpose:** **Ms. Frozen (Nora Vogt / `N-O-R-A`)** awakening & boss encounter ([`ms-frozen_concept.md`](../custom-stuff/ms-frozen/ms-frozen_concept.md)).
- **Unlocking the Moon Boss Door *(Zetsubou Dual-Canister Style — Also Teaches the Boss Loop!)*:**
  - Flanking the heavy pressurized Moon door sit **2 Cryo-Lock Canisters** *(inspired by Zetsubou no Shima's dual power setup)*.
  - For each canister: **`Hold R`** with the **`Subzero Kelvin`** to siphon Frozen Kryo-Divinium → **shoot (`LMB`) the canister** to prime it → **immediately inject your `Kryo-Divinium Syringe`** into the canister port!
  - Repeating this on **both canisters** unlocks the Moon airlock door—**preventing players from ever soft-locking or entering the boss fight without the `Subzero Kelvin` & `Kryo-Divinium Syringe`**, while naturally teaching the exact siphon-and-shoot-canister combo right before **Ms. Frozen**!
- **Gameplay:**
  - Malfunctioning **cryosleep cooling pod** where players free Nora.
  - Open training-friendly chamber with cover for dodging her single-flap Kryo-Blaster & pneumatic air-burst dashes.
  - **Lab Containment Tanks** around the room where players shoot siphoned Frozen Kryo-Divinium (`Subzero Kelvin` `Hold R` → `LMB`) until Nora stabilizes.
  - **Power Grid Reroute Console** *(restores power back down to Scuol after Chapter 5's cure)*.

---

## 3. Still To Decide (`TBA`)
- [ ] Exact room-to-room loop connections *(so no room is a dead-end death trap!)*
- [ ] Exact spots for **Vulture Aid**, **Mystery Box**, and **Mule Kick Weapon Stash** inside the Lab
- [ ] Chapter 5 **Cure for Nora** station *(dedicated Medical/Cure room behind another Moon door, or inside Room 2?)*
- [ ] Cryo-vent / liquid nitrogen corridor trap placement

