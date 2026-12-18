# Cold, Cold Night — BO3 Custom Zombies Map Design Plan

> **Working Title:** `Cold, Cold Night`  
> **Setting:** Scuol-Tarasp, Graubünden, Switzerland (Engadin Alps)  
> **Game:** Call of Duty: Black Ops III (Custom Zombies / Mod Tools)  
> **Status:** Early Concept & Planning  

```text
SCUOL-TARASP, SWITZERLAND
HOTEL BELAVAL — 29.12.2018, 21:35
-9°C
```
*(Easter eggs: `29.12.` = creator's birthday; `21:35` [9:35 PM] = **Group 935**; `-9°C` = **Division 9**!)*

---

## 1. Premise & Core Concept

You wake up as a guest in **Hotel Belaval**, right next to the **Scuol-Tarasp Rhätische Bahn (RhB)** train station and the **Motta Naluns gondola (funicular/cable car)** valley station. A freezing midnight blizzard has hit, the town is overrun by the undead, and the entire valley is in a total blackout.

Your ultimate goal is simple: **escape Scuol aboard the red Rhätische Bahn train.**

The catch: **the train has zero power.** All of the town's electricity has been mysteriously siphoned and rerouted straight up the mountain. To get home alive, you must get the gondola running, ascend into the peaks, uncover the secret underground lab draining the grid, survive its **Frozen Kryo-Divinium** experiments, extract the compound from a mutated boss *without killing it*, reroute power back to Scuol, and repair the train for a final alpine escape.

### Tone, Atmosphere & References
- **Atmosphere:** Freezing alpine night, drifting snow, warm yellow emergency lights vs. icy cyan cryo-glow, towering dark Engadin mountains, wooden chalet architecture colliding with cold concrete bunker tech.
- **Audio & Mood Inspiration:** **Damned 3 (BO3)** — slow, ambient, melancholic synth/piano dread blended with howling mountain wind, creaking gondola cables, and humming underground cryo-machinery.
- **Map Design Inspiration:** **Wanted** by **Zeroy** — cohesive, grounded town atmosphere, bespoke custom assets, strong environmental storytelling, and an unforgettable train-escape climax.
- **Iconic Swiss Touches:** Red Rhätische Bahn (RhB) train & overhead catenary, Scuol-Tarasp station signage, Motta Naluns gondola cabins, alpine hotel lobby/balconies.
- **Easter Egg Inspiration:** *Batman: Arkham Origins – Cold, Cold Heart* (organic cryogenic compound lore, cryo-lab aesthetics, hidden Mr. Freeze / cryo-chamber nods).

### Frozen Kryo-Divinium & Element 115 Lore (Keeping Scuol Authentic)
- **Scuol Village Stays Realistic:** Hotel Belaval, Scuol-Tarasp Station, the RhB train, and the gondola have **no open Element 115 pools**—the village looks like real snowy Switzerland plunged into a midnight blackout.
- **Origin of the 115 (The Ruined Origins Robot in The Badlands):** Hidden behind a mountain ridge out of sight from Scuol lies **The Badlands**, where a **ruined Origins Giant Robot** broke free / leaked raw **Element 115**.
- **The Collapsed Mineshaft & Badlands Mixing Chamber:**
  - Deep inside the **Underground Cryo-Lab**, an inaccessible, **broken-down lore mineshaft** hints at how the scientists originally tunneled out toward The Badlands.
  - Right next to the ruined Origins Robot sits a **smaller Field Mixing Chamber**—built intentionally away from the main lab for safety while scientists **gathered intel on the robot** (scaffolding, floodlights, research clipboards) and mixed its raw Element 115 with their **organic cryogenic compound** to synthesize **Frozen Kryo-Divinium**.
- **Why Frozen Kryo-Divinium Doesn't Auto-Pack-a-Punch Everything:** Frozen Kryo-Divinium acts as a specialized supercooled fuel/catalyst—it only reacts with cryo-engineered or 115-resonant hardware (`Subzero Kelvin`, the `Kryogat` conversion kit, the `Ice Staff` freezer crystal, Lab `Quick Revive`, and `Ms. Frozen`'s containment core). Regular weapons still use **Pack-a-Punch** at Motta Naluns.

### Design Philosophy: Casual-Friendly, Fair Challenge (No Guide Required!)
- **Target Pacing:**
  - **Main Quest Only:** ~**40 minutes** (focused, zero filler).
  - **Full 4-Player Co-Op Run (All 4 Wonder Weapons + Main Quest):** ~**1.75 hours** (~105 min) of relaxed, fun co-op.
  - **First-Timer Friendly:** Solvable and beatable on a player's **1st or 2nd try** without needing a YouTube tutorial.
- **Readable Without a Guide:** Every Main Quest & Wonder Weapon step is grounded in clear **environmental clues**—no "press `F` on 12 invisible rocks" or cryptic Morse code.
  - Physical **heavy power cables** guide the player's eye from the dead RhB train → Gondola Valley Station → Mountain Station → Underground Cryo-Lab.
  - Clear visual/audio feedback on every step (lights flipping red → green, glowing slots on the Gondola/Train consoles, distinct chime/spark cues, numbered/lit Lab Servers for the `Subzero Kelvin`).
- **Fun, Fair Difficulty:** Challenging enough to feel earned, without unfair tight-corridor cheap downs or bullet-sponge frustration.
  - Good training loops in each major zone (Hotel Courtyard, RhB Platform, Mountain Overlook, Cryo-Lab Main Floor).
  - Telegraphed attacks, solid cover, and **Max Ammo** drops during **Ms. Frozen's** phases so players never get unfairly soft-locked.
  - Relaxed perk setup (e.g., generous perk cap or no perk limit + Der Wunderfizz).

---

## 2. World & Zone Flow

```mermaid
flowchart TD
    Spawn["Hotel Belaval (Spawn)<br/>Guest rooms, lobby, snowy courtyard"]
    Station["Scuol-Tarasp RhB Station<br/>Dead red train on tracks, village blackout"]
    PowerRoom["Valley Power Room (Power Switch)<br/>Restores minimal power + Grid Map reveals drain to Motta Naluns"]
    ValleyGondola["Gondola Valley Station<br/>Now powered on minimal grid — board gondola"]
    GondolaRide["Gondola Ascent<br/>Vertical cable car ride up to Motta Naluns"]
    MountainStation["Mountain Station (La Motta / Motta Naluns)<br/>Unlocks Pack-a-Punch + PistenBully garage conduits"]
    CryoLab["Underground Cryo-Lab<br/>Frozen Kryo-Divinium, Cryo-Syringe & Subzero Kelvin"]
    BossArena["Cryo Containment Chamber<br/>Ms. Frozen Boss (Nora Vogt) → Cure Quest"]
    TrainFinale["Scuol-Tarasp Station (Full Power!)<br/>Nora restores village grid → 3122 Piz Tambo Escape"]

    Spawn --> Station
    Station --> PowerRoom
    PowerRoom --> ValleyGondola
    ValleyGondola --> GondolaRide
    GondolaRide --> MountainStation
    MountainStation --> CryoLab
    CryoLab --> BossArena
    BossArena -.->|"Power restored + Train Part → Descend to valley"| TrainFinale
```

---

## 3. Main Easter Egg Quest & Story Progression

The full chapter-by-chapter Main Quest walkthrough, character dialogue, boss fight beats, and escape sequence live in **[`STORY.md`](STORY.md)** so the story and Easter Egg stay in one single source of truth.

---

## 4. Playable Characters (4-Crew Crossover — 2M / 2F)

Four complete strangers from four different crews who happen to be in **Hotel Belaval's** restaurant on **29.12.2018**—**Jessica Rose** singing an ambient evening solo on stage while the other three eat dinner—when the **`21:35` blackout** hits:
1. **Captain John Price** *(Modern Warfare)* — Battle-worn SAS veteran just trying to enjoy one quiet winter vacation in Switzerland.
2. **Edward Richtofen** *(Primis)* — Eccentric German doctor quietly investigating a rogue Group 935 / Division 9 signature in Scuol.
3. **Jessica Rose** *(Shadows of Evil)* — Cabaret performer hired to sing a solo evening lounge set at Hotel Belaval.
4. **Scarlett Rhodes** *(Chaos)* — Tough-as-nails investigator tracking rumors of something hidden beneath the Engadin peaks.

---

## 5. Gameplay Systems (To Be Designed)

### Core Map Tool: The **Kryo-Divinium Syringe** *(Reusable Quest Item — Zetsubou Bucket Style)*
- **Full Concept & Spec:** [`custom-stuff/kryo-divinium-syringe/kryo-divinium-syringe_concept.md`](custom-stuff/kryo-divinium-syringe/kryo-divinium-syringe_concept.md)
- **Concept:** A sleek **Arkham-inspired tactical auto-injector** *(with **3 glowing icy-blue fill-level slits = 3 uses/doses per refill** and a lower-handle Peltier cooler keeping it subzero inside & warm outside)*—functioning similarly to the **Bucket in *Zetsubou no Shima*** (one reusable map-wide liquid-carrying tool, minus the tedious plant-watering chores!).
- **How to Get It:** Visually laid out as **4 syringes on a table inside the Underground Cryo-Lab**—scripted as an **infinite pickup** for any player who doesn't have one yet *(so late-joining co-op teammates never get locked out)*, and **refillable with Frozen Kryo-Divinium** at piped Lab cryo-vats or the **Badlands Mixing Chamber** *(near the ruined Origins Robot)*.
- **Why It's Smart (Design + BO3 Scripting):** One shared, easy-to-script mechanic (`has_frozen_divinium`) ties together the **Main Quest**, **Wonder Weapon upgrades**, and **Side Easter Eggs** without HUD clutter or redundant scripting:
  - Fuel the **`Subzero Kelvin`** prototype core.
  - Infuse the **`Blundergat` → `Kryogat`** conversion kit.
  - **Refuel Quick Revive** in the Underground Lab after 3 purchases.
  - Power cryo-relays / side quests (and optional Staff/Bow shrines).

### Wonder Weapons (Core + Co-Op Stretch Goals)

| Slot | Weapon | Scope | Role | Quest / Acquisition |
| :--- | :--- | :--- | :--- | :--- |
| **#1 (Hero)** | **`Subzero Kelvin`** *(PaP: `Infused Subzero Kelvin`)* | **Core** | Icy-orb cryo pistol (insta-kill Rd 25+ & fast splash freeze) + `Hold R` Divinium Siphon + forward ice-pick stab | Inject Frozen Kryo-Divinium at Lab Workbench → activate Lab Servers in sequence → servers burn out, claim weapon |
| **#2** | **`Blundergat` → `Kryogat`** | **Core** | Heavy close-quarters cryo-shotgun *(Mob/Wanted homage)* | Pull `Blundergat` from Box → find **Cryo-Motor** + **Cooling Case** → infuse with **Kryo-Divinium Syringe** |
| **#3** | **Ice Staff** *(Origins classic)* | **Stretch (Co-Op)** | Blizzard AoE & area denial | Find all 3 parts inside the **ruined Origins Robot** (Badlands) → inject **3 loads** of Frozen Kryo-Divinium into the Lab Crystal Synthesizer & wait a few rounds → claim at the nearby Staff Holder in the same room |
| **#4** | **Alpine Spirit Bow** *(Wolf Bow reimagined)* | **Stretch (Co-Op)** | Spectral alpine wolf lane clearer | Find old bow near abandoned ski lift → dip in Frozen Kryo-Divinium → direct-hit zombies for hungry Ghost Wolves → bow breaks → follow howling wolf to hidden cave |

*(Note: Intentionally skipping a Tomahawk / Skull-catching quest to avoid map bloat and keep the Swiss Cryo-Lab identity tight.)*

#### Hero Wonder Weapon: `Subzero Kelvin`
- **Name:** **`Subzero Kelvin`** *(PaP: **`Infused Subzero Kelvin`**)* — Full engineering spec & concept renders in [`custom-stuff/subzero-kelvin/subzero_concept.md`](custom-stuff/subzero-kelvin/subzero_concept.md).
  - *Lore touch:* 0 Kelvin is absolute zero—going **Subzero Kelvin** is physically impossible without **Frozen Kryo-Divinium**, underlining how dangerously far the underground lab pushed the compound.
- **Aesthetic & Silhouette:** Compact, non-bulky **dark-gunmetal & bare-copper Swiss cryo pistol** — refined **Ray Gun Mark II** proportions × **Winter's Howl** frosted Frozen Kryo-Divinium chambers × **Arkham Origins Mr. Freeze** caged twin nozzles (Top = sight-aligned cryo-orb firing barrel, Bottom = under-barrel turbine vacuum intake), **twin side Peltier coolers** (warm outside, subzero inside), **6-segment green-free thermal Kelvin dial**, **ultra-slim rear Cryo-Card**, **dead-center angular under-cage Pick-Knife**, and **under-grip serrated ice-saw pommel**.
- **Controls:**
  - **`LMB` (Fire):** Fires one supercooled **icy orb with a bluish frost trail** — insta-kills on direct hit up to **Round 25+** *(scaling higher when PaP'd)* and **flash-freezes nearby zombies very fast** (zero self-splash).
  - **`RMB` (Aim):** Clean, normal ADS sight picture (no accidental suction).
  - **`Tap R` (Reload):** Swaps the ultra-slim rear **Cryo-Card** from reserve.
  - **`Hold R` (Vacuum Siphon — No Zoom):** Spins up the Bottom-Nozzle under-barrel turbine at full movement speed whenever your weapon isn't full to **siphon Frozen Kryo-Divinium from zombies** back into your Cryo-Card *(also works on **Ms. Frozen** during the boss fight)*.
  - **`Melee`:** **Forward bayonet stab** with the heavy-duty dead-center under-cage alpine ice pick *(shatters frozen zombies!)*.
- **Pack-a-Punch (`Infused Subzero Kelvin`):** Stronger direct-hit scaling past Round 25+, faster `Hold R` siphon rate, larger Cryo-Card capacity, and wider splash freeze.
- **Quest (Underground Lab):**
  1. Find the **Subzero Kelvin Prototype Workbench** inside the Underground Cryo-Lab.
  2. Fill the prototype chamber with **Frozen Kryo-Divinium** using your **Cryo-Syringe**.
  3. Locate and activate the **Lab Servers in the correct sequence** to route surge power into the workbench.
  4. Once fully charged, the overloaded servers **spark and burn out**, unlocking the **`Subzero Kelvin`** for pickup!

#### Companion Custom Upgrade: `Blundergat` → `Kryogat`
- **Full Concept & Spec:** [`custom-stuff/kryogat/kryogat_concept.md`](custom-stuff/kryogat/kryogat_concept.md)
- **Concept:** Instead of the Acidgat or Magmagat, upgrading the Blundergat with **Frozen Kryo-Divinium** converts it into the **`Kryogat`** — firing supercooled Divinium icicle buckshot that flash-freezes clusters and leaves crackling cryogenic frost zones on impact.
- **Quest:**
  1. Obtain the **Blundergat** from the Mystery Box.
  2. Find the **Cryo-Motor** and **Cooling Case** around Scuol / the Lab.
  3. Refill your **Kryo-Divinium Syringe** in the Underground Lab and inject it at the conversion bench to forge the **`Kryogat`**.

#### Co-Op Stretch Goal #3: `Ice Staff` *(Classic Origins Design)*
- **Full Quest & Spec:** [`custom-stuff/ice-staff/ice-staff_concept.md`](custom-stuff/ice-staff/ice-staff_concept.md)
- **Quest:**
  1. Venture out into the freezing deep-snow **"Badlands"** *(where Cryo-Buffed **PHD** protects you from freeze damage!)* and scavenge **all 3 Ice Staff parts** inside/around the **ruined, snow-buried Origins Giant Robot**.
  2. In a dedicated room of the **Underground Cryo-Lab**, inject **all 3 loads of Frozen Kryo-Divinium** *(1 full `3/3` `Kryo-Divinium Syringe`!)* into the **Ice Crystal Synthesis Machine** *(crystal shell)* and start the machine.
  3. Wait **a few rounds** while the machine forms the **Ice Crystal**.
  4. Walk over to the **nearby Ice Staff Holder in the very same room as the crystal shell** to assemble and claim the classic *Origins* **`Ice Staff`**!

#### Co-Op Stretch Goal #4: `Alpine Spirit Bow`
- **Full Concept & Lore Spec:** [`custom-stuff/alpine-spirit-bow/alpine_spirit_bow_concept.md`](custom-stuff/alpine-spirit-bow/alpine_spirit_bow_concept.md) *(grounded Swiss alpine relic tied to an older Engadin legend separate from the Kryo-Lab—zero gold, dark wood & blackened iron, restrained icy-cyan spirit arrow)*.
- **Quest (Mountain Ski Lift & Alpine Cave):**
  1. Near an **old abandoned ski lift** up on the mountain, find an old weathered **base bow** lying in the snow.
  2. **Dip/infuse the bow in Frozen Kryo-Divinium**, which awakens a pack of hungry/angry **Ghost Wolves**.
  3. Pick up the bow and land **direct hits on a few zombies**—once marked/weakened, a Ghost Wolf steps in to finish off the rest and appease the pack.
  4. Upon completion, the makeshift bow **snaps and breaks**—one **Ghost Wolf howls** into the night, guiding you through the snow to a **hidden mountain cave** where the true **`Alpine Spirit Bow`** rests.

### Boss Encounter: `Ms. Frozen` *(Nora Vogt — `N-O-R-A` / Suit `V1p4`)*
- **Full Concept & Suit Spec:** [`custom-stuff/ms-frozen/ms-frozen_concept.md`](custom-stuff/ms-frozen/ms-frozen_concept.md)
- **Identity:** **Nora Vogt**, a geology & cryo-science researcher whose immune system was permanently altered after a mountain snow accident exposed her to trace Element 115 and her own bio-cryogenic gel. Trapped in prototype suit **`V1p4`** and kept in cryosleep by the lab scientists, she wakes up dizzy when the crew frees her from a malfunctioning cooling pod and mistakes them for the scientists.
- **Attacks & Behavior:** Floats continuously via her **separate BO3 Element 115 backpack canister** (*Der Eisendrache* anti-gravity physics), **intercepts frontal gunfire by snapping a short freeze-shot at incoming bullets mid-air** *(just like Jason Todd shooting Batman's Batarang in Arkham Knight!)*, uses short **compressed-air bursts** from her ankle nozzles to rapidly dash/change direction *(creating a fair attack window while her miniature backpack air compressor audibly recharges!)*, and flips open her **single top-flap right Kryo-Blaster gauntlet** (red side laser + index-finger trigger button) to fire slowing frost-divinium bolts and icy floor hazards.
- **Partial-Siphon Boss Loop:**
  1. Target and crack the exposed **Frozen Kryo-Divinium canister** on her open-frame backpack to destabilize her overload.
  2. Hold **`R`** with the **`Subzero Kelvin`** aimed toward her exposed canister to siphon **enough — *NOT all* — Frozen Kryo-Divinium** out *(draining everything would kill her)*, then fire (`LMB`) into nearby **Lab Containment Tanks** while teammates fend off rushing zombies.
  3. Repeat across escalating phases until the containment tanks are full.
- **Resolution (Non-Lethal → Cure Quest):** Once out of overload, Nora's head clears—she stops attacking, asks who the crew are and where the scientists went, and allies with them. In the next chapter, you **help Nora find a cure**, and in exchange she **reroutes the grid power back down to Scuol**, **gives you the missing RhB train part**, and **escapes town with the crew**.

### Perks, Wallbuys & Traps
- **Perk Limit:** **NONE** *(Unlimited perks — casual-friendly!)*
- **Perk Roster (10 Confirmed Perks — No Deadshot):**
  1. **Juggernog** — Classic health boost.
  2. **Speed Cola** — Fast reload & build/interact speed.
  3. **Double Tap 2.0** — Faster fire rate & double bullet damage.
  4. **Stamin-Up** — Faster sprint & mobility across Scuol & the mountain.
  5. **Widow's Wine** — Web-grenade stun & defensive shield on hit.
  6. **Electric Cherry** — Electric shockwave around you when reloading *(ties into the power grid / RhB station theme)*.
  7. **PHD Flopper / Slider *(Cold, Cold Night Buff)*** — Negates fall & explosive damage **AND protects against freeze/cryo damage** (Frozen Kryo-Divinium pits & the deep-snow **"Badlands"** around the ruined Origins Robot).
  8. **Quick Revive *(Underground Lab — Co-Op Buff + Refuelable)*** — Located inside the **Underground Cryo-Lab**. In multiplayer, grants faster teammate revives **AND 1× self-revive when downed** (losing other perks as normal). Instead of disappearing forever after 3 purchases, players can **refuel the machine with Frozen Kryo-Divinium** (via the Cryo-Syringe) to refresh **3 more buys per player**.
  9. **Vulture Aid *(Cryo-Thermal Rework)*** — Highlights perks, box, wallbuys, and **Frozen Kryo-Divinium** through walls; drops ammo/point packets; replaces green Buried mist with **freezing Divinium mist**—stepping inside drops your body temperature so low that **zombies can't sense/feel you**.
  10. **Mule Kick *(QoL Rework + Weapon Stashes)*** — Grants a 3rd weapon slot on this large map with three huge quality-of-life upgrades:
      - **Active Slot Indicator:** The Mule Kick perk icon **glows** whenever your 3rd weapon is currently equipped.
      - **Weapon Stashes:** Lockers/stashes placed around the map let you **reorganize your weapon order** or **leave a weapon for a teammate** to pick up.
      - **Kept on Revive:** When you self-revive or get revived by a teammate, **you keep Mule Kick (and your 3rd weapon)**—no more losing a Pack-a-Punched Wonder Weapon to a single down!
- **Map-Specific Traps:**
  - *[Idea: Overhead RhB catenary electric arc trap at the station]*
  - *[Idea: Cryo-vent / liquid nitrogen corridor trap in the Underground Lab]*
  - *[Idea: Moving snowblower / avalanche / luggage chute trap?]*

### Side Easter Eggs & *Cold, Cold Heart* Nods
- **Cryo-Lab Lore / Props:** *[TBD — frozen containment tube, redacted cryo-suit schematic, "Cold, Cold Heart" visual nod]*
- **Musical Easter Egg:** *[TBD — 3 hidden objects around Scuol/Lab to trigger a custom EE song]*
- **Free Perk / Bonus Side Quests:** *[TBD]*

---

## 6. Scuol Real-Life Reference Photo Checklist (This Week!)

Drop photos into [`refs/`](refs/) as you scout Scuol—these will make Radiant blockouts and custom textures look 10× more authentic:

- [ ] **Hotel Belaval (Spawn) & Parking Lot:** Front facade, lobby/entrance, outdoor bar area, parking lot walkway connecting Hotel Belaval to the station, lighting at night.
- [ ] **Main Scuol-Tarasp RhB Station:** Main station building, platform layout & canopy, yellow/blue Swiss station signs & clocks, tracks & tunnel entrance.
- [x] **Gondola Valley Station (Motta Naluns):** Entrance, boarding bay, concrete canopy/escalator, Selecta machine, gondola exterior/interior (`refs/Village station/`).
- [x] **Mountain Station (`La Motta`) & Overlook:** Top station building, timber-truss exterior, lower garage doors, gondola terminal (`refs/Mountain station/`).
- [ ] **Behind `La Motta` → The Badlands:** Path/terrain behind the mountain restaurant leading out toward the **ruined Origins Robot** & Field Mixing Chamber *(plus clear-weather valley vista if weather clears)*.
- [ ] **Old Ski Lift / Zauberteppich:** Pylons/station details for the **`Alpine Spirit Bow`** & **Stamin-Up** spots.
- [ ] **Close-Up Textures:** Wood chalet planks, stone walls, Swiss warning/electrical signs, snowy pavement/tracks.

---

## 7. BO3 Mod Tools Production Roadmap (Phased Milestones — For Windows PC Later)

Build in **playable milestones** so you get a working map fast instead of burning out on Radiant:

- [ ] **v0.1 — "Scuol Survival" (First Playable Greybox):**
  - Greybox **Hotel Belaval** + **Scuol-Tarasp Station** (static RhB train blockout), zombie spawns, buyable doors, core Perks, Mystery Box, and a temporary Pack-a-Punch.
  - *Goal:* Get comfortable with Radiant/APE/Launcher and play rounds in Scuol early!
- [ ] **v0.2 — "Up the Mountain":**
  - Add **Gondola Valley Station**, working Gondola transport (simple mover/teleporter first → full animated ride later), **Mountain Station** (move PaP here), and the **Underground Cryo-Lab** layout.
- [ ] **v0.3 — "The Core Story":**
  - Implement the reusable **Kryo-Divinium Syringe** (`has_frozen_divinium` refill/inject system).
  - Build the **`Subzero Kelvin`** (single-shot cryo + ADS Siphon).
  - Script **`Ms. Frozen`** (3-phase Siphon Boss → thank-you → power reroute + RhB train part) and the **RhB Train Escape** ending.
- [ ] **v1.0 — "Full Zeroy Polish":**
  - Add the **`Blundergat` → `Kryogat`** upgrade quest *(plus optional **Ice Staff** & **Wolf Bow** co-op stretch goals via BO3 community prefabs)*.
  - Custom 3D assets (red RhB locomotive/car, Motta Naluns gondola, Hotel Belaval signage, Cryo-Lab pods, *Cold, Cold Heart* nods).
  - Art pass: falling snow FX, `-9°C` alpine night lighting, *Damned 3*-inspired ambient audio, and playtesting.

