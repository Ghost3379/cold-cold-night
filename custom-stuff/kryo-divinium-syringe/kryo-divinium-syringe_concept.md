# Kryo-Divinium Syringe — Tactical Cryo Auto-Injector

> **Reusable Core Map Tool Concept & Engineering Spec** — *Cold, Cold Night* (BO3 Custom Zombies, Scuol-Tarasp)

<p align="center">
  <img src="kryo-divinium-syringe-final.jpg" alt="Kryo-Divinium Syringe — Final Concept Sheet" width="95%">
</p>

---

## 1. Identity & Design Direction
- **Role:** Core reusable map-wide extraction & injection tool *(same clean design philosophy as the **Bucket in *Zetsubou no Shima***—one shared tool powering quests, upgrades, and perks with zero tedious chores)*.
- **Visual Inspiration:** **Batman's tactical auto-injector syringe** (*Batman: Arkham Asylum / Arkham Knight*) engineered in the exact Swiss Underground Cryo-Lab hardware family as the **`Subzero Kelvin`** and **`Ms. Frozen`**'s `V1p4` suit.
- **Materials & Ergonomics:**
  - **Armored Faceted CNC Casing:** Matte dark-gunmetal titanium rectangular/octagonal body with hex fasteners—built tough for field use, not a fragile glass medical syringe.
  - **Top Finger-Flange & Knurled Thumb Plunger:** Wide angular top guard and cylindrical knurled thumb plunger cap.
  - **3 Horizontal Fill-Level Slits (= 3 Uses Per Refill!):** Recessed illuminated front slits glowing icy-cyan serve as a diegetic **3-dose charge meter**—each injection turns off one bar (`3 → 2 → 1 → 0`), and at `0/3` the bars go dark, the plunger stays pressed down, and the needle retracts until refilled.
  - **Side Frosted Peek Windows:** Narrow recessed side slots revealing the frosted borosilicate **Frozen Kryo-Divinium** fluid chamber inside.
  - **Lower-Handle Peltier Element:** Miniature flush thermoelectric **Peltier cooler** (machined dark-gunmetal micro-cooling fins + thin bare copper busbar trim) integrated right into the lower handle area—keeping the internal Frozen Kryo-Divinium subzero while keeping the outer handle **warm in the player's hand**!
  - **Cryo-Collar & Retractable Needle:** Bare metallic copper finned cooling collar with white hoarfrost at the lower taper and a heavy-gauge stainless extraction/injection needle *(extended when charged, retracted cleanly when empty)*.

---

## 2. How to Obtain & Refill (Co-Op Friendly)
- **Pickup Location:** Located on a **supply table inside the Underground Cryo-Lab** showing **4 syringes visually laid out in a tray** *(one for each character)*—and scripted as an **infinite pickup** for any player who doesn't currently hold one *(so late-joining teammates in co-op can always grab their own syringe!)*.
- **Capacity (3 Doses Per Refill):** Holding **3 charges** per refill (matching the **3 glowing horizontal indicator bars**, just like the *Zetsubou* Bucket's 3 water uses!) cuts down tedious backtracking between quests.
- **Refill Stations:** Refill back to `3/3` with **Frozen Kryo-Divinium** at piped cryo-vats inside the **Underground Cryo-Lab** or at the **Badlands Field Mixing Chamber** *(near the ruined Origins Giant Robot)*.

---

## 3. Map-Wide Uses (`has_frozen_divinium`)
- **Fuel `Subzero Kelvin`:** Inject Frozen Kryo-Divinium into the Lab Prototype Workbench before running the Lab Server power sequence.
- **Forge `Kryogat`:** Inject into the frosted reservoir flask on the **`Kryogat Conversion Kit`** workbench to upgrade the Blundergat.
- **Refuel Lab `Quick Revive`:** Refresh **3 more Quick Revive purchases per player** in the Underground Cryo-Lab after the initial 3 buys run out.
- **Side Quests & Shrines:** Power cryo-relays and optional co-op Wonder Weapon steps *(e.g. `Ice Staff` / `Alpine Spirit Bow`)*.

---

## 4. Production Checklist
- [x] Concept v1 — Arkham-style 3-view CAD sheet (Charged / Side Profile / Empty)
- [x] Lock final concept art (`custom-stuff/kryo-divinium-syringe/kryo-divinium-syringe-final.jpg`) — added flush lower-handle **Peltier cooler** & archived prompt in [`../../README.md`](../../README.md)
- [ ] Model in **Fusion 360** → export to BO3 via **Blender 4.2 + `pv_blender_cod`** *(super clean CNC chamfered geometry!)*

