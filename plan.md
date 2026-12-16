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

The catch: **the train has zero power.** All of the town's electricity has been mysteriously siphoned and rerouted straight up the mountain. To get home alive, you must get the gondola running, ascend into the peaks, uncover the secret underground lab draining the grid, survive its **Frozen Divinium** experiments, extract the compound from a mutated boss *without killing it*, reroute power back to Scuol, and repair the train for a final alpine escape.

### Tone, Atmosphere & References
- **Atmosphere:** Freezing alpine night, drifting snow, warm yellow emergency lights vs. icy cyan cryo-glow, towering dark Engadin mountains, wooden chalet architecture colliding with cold concrete bunker tech.
- **Audio & Mood Inspiration:** **Damned 3 (BO3)** — slow, ambient, melancholic synth/piano dread blended with howling mountain wind, creaking gondola cables, and humming underground cryo-machinery.
- **Map Design Inspiration:** **Wanted** by **Zeroy** — cohesive, grounded town atmosphere, bespoke custom assets, strong environmental storytelling, and an unforgettable train-escape climax.
- **Iconic Swiss Touches:** Red Rhätische Bahn (RhB) train & overhead catenary, Scuol-Tarasp station signage, Motta Naluns gondola cabins, alpine hotel lobby/balconies.
- **Easter Egg Inspiration:** *Batman: Arkham Origins – Cold, Cold Heart* (organic cryogenic compound lore, cryo-lab aesthetics, hidden Mr. Freeze / cryo-chamber nods).

### Frozen Divinium & Element 115 Lore (Keeping Scuol Authentic)
- **Scuol Village Stays Realistic:** Hotel Belaval, Scuol-Tarasp Station, the RhB train, and the gondola have **no open Element 115 pools**—the village looks like real snowy Switzerland plunged into a midnight blackout.
- **Origin of the 115 (The Ruined Origins Robot in The Badlands):** Hidden behind a mountain ridge out of sight from Scuol lies **The Badlands**, where a **ruined Origins Giant Robot** broke free / leaked raw **Element 115**.
- **The Collapsed Mineshaft & Badlands Mixing Chamber:**
  - Deep inside the **Underground Cryo-Lab**, an inaccessible, **broken-down lore mineshaft** hints at how the scientists originally tunneled out toward The Badlands.
  - Right next to the ruined Origins Robot sits a **smaller Field Mixing Chamber**—built intentionally away from the main lab for safety while scientists **gathered intel on the robot** (scaffolding, floodlights, research clipboards) and mixed its raw Element 115 with their **organic cryogenic compound** to synthesize **Frozen Divinium**.
- **Why Frozen Divinium Doesn't Auto-Pack-a-Punch Everything:** Frozen Divinium acts as a specialized supercooled fuel/catalyst—it only reacts with cryo-engineered or 115-resonant hardware (`Subzero Kelvin`, the `Kryogat` conversion kit, the `Ice Staff` freezer crystal, Lab `Quick Revive`, and `Ms. Frozen`'s containment core). Regular weapons still use **Pack-a-Punch** at Motta Naluns.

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
    Spawn["Act 1: Hotel Belaval (Spawn)<br/>Guest rooms, lobby, snowy courtyard"]
    Station["Scuol-Tarasp RhB Station<br/>Dead red train on tracks, village blackout"]
    PowerRoom["Valley Power Room (Power Switch)<br/>Restores minimal power + Grid Map reveals drain to Motta Naluns"]
    ValleyGondola["Gondola Valley Station<br/>Now powered on minimal grid — board gondola"]
    GondolaRide["Gondola Ascent<br/>Vertical cable car ride up to Motta Naluns"]
    MountainStation["Act 2: Mountain Station (Motta Naluns)<br/>Unlocks Pack-a-Punch + reveals power conduits"]
    CryoLab["Act 3: Underground Cryo-Lab<br/>Frozen Divinium, Cryo-Syringe & Subzero Kelvin"]
    BossArena["Act 4: Cryo Containment Chamber<br/>Ms. Frozen Boss — Siphon Divinium (Do Not Kill)"]
    TrainFinale["Act 5: Scuol-Tarasp Station (Full Power!)<br/>Ms. Frozen restores village grid + gives Train Part → Escape"]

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

## 3. Main Easter Egg Quest (5-Act Structure)

### Act 1 — Awakening, Minimal Power & The Motta Naluns Clue
- **Spawn:** Wake up in **Hotel Belaval**. The red **RhB train** sits lifeless on the rear tracks right outside Hotel Belaval / Gondola Valley Station. Fight through the hotel/courtyard toward **Scuol-Tarasp Station**.
- **Classic Power Switch (Valley Power Room):** Flip the main **Power Switch** in the station's Power Room.
  - **Minimal Power Restored & Train Pull-In:** Brings up emergency village lighting, valley Perks, and enough auxiliary power to operate the **Motta Naluns Gondola**. A brief power surge also rolls the red **RhB train** forward from the rear tracks into the **main Scuol-Tarasp platform**, where it sparks and stalls out (not enough grid power—and missing its Traction Core—for full departure).
  - **Visual Story Clue (The Grid Map Screen):** A large **Scuol Power Grid Map** lights up (inspired by the real ski-map display board by the tracks)—showing the village & station stuck on *Minimal Power*, while **all main grid power has been rewired up to Motta Naluns**. This immediately signals to every player (zero guide needed!) to **take the gondola up the mountain**.

### Act 2 — The Ascent & Pack-a-Punch
- **Gondola Unlock (3-Monitor Pictogram Puzzle):** Inside the Gondola Control Room, set **3 numbered monitors (`1`, `2`, `3`)** to match the **randomized pictograms** displayed on 3 numbered reference monitors around the Lower Section → Gondola doors open.
- **Traversal:** Step inside the gondola and press **`F`** to close the doors—the cabin glides upward out of the valley station, smoothly fades to black, and fades back in still moving as it docks inside **`La Motta` (Motta Naluns Mountain Station)** and opens its doors.
- **Reward:** Reaching the Mountain Station unlocks **Pack-a-Punch**.
- **Discovery (PistenBully Garage → Hidden Workshop Breach):** Massive high-voltage cables snake into the **PistenBully *(Pistenraupen)* snowcat garage underneath `La Motta`**, ending at a locked **`SERVICE ONLY`** steel door. Grab the **Service Keycard** off a dead service technician inside one of the parked PistenBullies to enter what looks like a normal maintenance workshop—where the cables disappear straight behind a loose metal locker/cracked wall. **Blow it open with a grenade** to uncover the hidden stairway descending into the **Underground Cryo-Lab**.

### Act 3 — The Underground Cryo-Lab ("Frozen Divinium")
- **Lore Discovery:** Explore the facility to learn why all of Scuol's power was diverted here. Scientists were fusing **Liquid Divinium** (sourced from the ruined Origins Robot in The Badlands) with an experimental **organic cryogenic compound** to create **Frozen Divinium**.
- **Wonder Weapon:** Assemble and unlock the **`Subzero Kelvin`** at the Lab Workbench via the Frozen Divinium Syringe & Lab Server sequence.
- **Access the Core:** Open the main cryo-containment chamber where the experiments went catastrophically wrong.

### Act 4 — The Boss Encounter (`Ms. Frozen` / Nora — Subject N-0RA)
- **The Boss:** **`Ms. Frozen`** *(Lab Dossier: **Subject N-0RA — The Frozen Avogadro**)* — a haunting, floating, crystalline cryo-entity inspired by the **Avogadro** (*TranZit* / *Alpha Omega*) fused with an emotional *Arkham Origins: Cold, Cold Heart* (**Nora / Mr. Freeze**) homage.
- **Core Twist — Do NOT Kill Her:** Shoot and **crack the Frozen Divinium Cryo-Canister on her back** to stagger/expose her → **`Hold R`** with the **`Subzero Kelvin`** to siphon the leaking Frozen Divinium → **shoot (`LMB`) into the Lab Containment Tanks** *(emptying the weapon's entire loaded charge in one surge)* until the tanks are filled.
- **The Payoff — Nora Joins the Escape:** Freed from the agonizing Frozen Divinium overload, **Nora thanks the crew**, **reroutes the power back down to all of Scuol**, **gives them the missing RhB Train part**, and **comes back down the mountain WITH the crew**.

### Act 5 & Finale — Electrical Train Riddles, Loudspeaker Holdout & Escape Together
- **Power Returns to Scuol:** The crew and **Nora** return to the newly lit **Scuol-Tarasp Station**. **Nora** enters the **Station Control Room** while the crew installs her train part and solves **electrical riddles inside/on `3122 Piz Tambo`**.
- **Loudspeaker Twist & Final Horde:** Just as the crew thinks they're done, **Nora clicks in over the station loudspeaker** (*"We've got some trouble with the train systems—give me a few minutes!"*), kicking off an intense **final horde defense** on the snowy platform.
- **Escape Together:** Once Nora clears the systems, she sprints out of the Control Room and **boards `3122 Piz Tambo` right alongside Price, Richtofen, Jessica, and Scarlett**—all five escaping Scuol through the alpine tunnel!

---

## 4. Playable Characters (4-Crew Crossover — 2M / 2F)

Four complete strangers from four different crews who happen to be in **Hotel Belaval's** restaurant on **29.12.2018**—**Jessica Rose** singing an ambient evening solo on stage while the other three eat dinner—when the **`21:35` blackout** hits:
1. **Captain John Price** *(Modern Warfare)* — Battle-worn SAS veteran just trying to enjoy one quiet winter vacation in Switzerland.
2. **Edward Richtofen** *(Primis)* — Eccentric German doctor quietly investigating a rogue Group 935 / Division 9 signature in Scuol.
3. **Jessica Rose** *(Shadows of Evil)* — Cabaret performer hired to sing a solo evening lounge set at Hotel Belaval.
4. **Scarlett Rhodes** *(Chaos)* — Tough-as-nails investigator tracking rumors of something hidden beneath the Engadin peaks.

---

## 5. Gameplay Systems (To Be Designed)

### Core Map Tool: The **Frozen Divinium Syringe** *(Reusable Quest Item)*
- **Concept:** A sleek Swiss lab **Cryo-Syringe / Extraction Vial** found in the Underground Lab / Badlands Mixing Chamber that can be **refilled with Frozen Divinium** at the **Badlands Mixing Chamber** *(near the ruined Origins Robot)* or piped cryo-vats in the Lab.
- **Why It's Smart (Design + BO3 Scripting):** One shared, easy-to-script mechanic (`has_frozen_divinium`) ties together the **Main Quest**, **Wonder Weapon upgrades**, and **Side Easter Eggs** without HUD clutter or redundant scripting:
  - Fuel the **`Subzero Kelvin`** prototype core.
  - Infuse the **`Blundergat` → `Kryogat`** conversion kit.
  - **Refuel Quick Revive** in the Underground Lab after 3 purchases.
  - Power cryo-relays / side quests (and optional Staff/Bow shrines).

### Wonder Weapons (Core + Co-Op Stretch Goals)

| Slot | Weapon | Scope | Role | Quest / Acquisition |
| :--- | :--- | :--- | :--- | :--- |
| **#1 (Hero)** | **`Subzero Kelvin`** *(PaP: `Infused Subzero Kelvin`)* | **Core** | Icy-orb cryo pistol (insta-kill Rd 25+ & fast splash freeze) + `Hold R` Divinium Siphon + forward ice-pick stab | Inject Frozen Divinium at Lab Workbench → activate Lab Servers in sequence → servers burn out, claim weapon |
| **#2** | **`Blundergat` → `Kryogat`** | **Core** | Heavy close-quarters cryo-shotgun *(Mob/Wanted homage)* | Pull `Blundergat` from Box → find **Cryo-Motor** + **Cooling Case** → infuse with **Frozen Divinium Syringe** |
| **#3** | **Ice Staff** *(Origins)* | **Stretch (Co-Op)** | Blizzard AoE & area denial | Freeze Divinium canister in Lab Freezer (few rounds) → scavenge 2 parts from a **ruined Origins Robot** at map edge → combine with Ice Crystal |
| **#4** | **Wolf Bow** *(Der Eisendrache)* | **Stretch (Co-Op)** | Spectral alpine wolf lane clearer | Find old bow near abandoned ski lift → dip in Frozen Divinium → direct-hit zombies for hungry Ghost Wolves → bow breaks → follow howling wolf to hidden cave |

*(Note: Intentionally skipping a Tomahawk / Skull-catching quest to avoid map bloat and keep the Swiss Cryo-Lab identity tight.)*

#### Hero Wonder Weapon: `Subzero Kelvin`
- **Name:** **`Subzero Kelvin`** *(PaP: **`Infused Subzero Kelvin`**)* — Full engineering spec & concept renders in [`weapons/subzero-kelvin/subzero_concept.md`](weapons/subzero-kelvin/subzero_concept.md).
  - *Lore touch:* 0 Kelvin is absolute zero—going **Subzero Kelvin** is physically impossible without **Frozen Divinium**, underlining how dangerously far the underground lab pushed the compound.
- **Aesthetic & Silhouette:** Compact, non-bulky **dark-gunmetal & bare-copper Swiss cryo pistol** — refined **Ray Gun Mark II** proportions × **Winter's Howl** frosted Frozen Divinium chambers × **Arkham Origins Mr. Freeze** caged twin nozzles (Top = turbine vacuum intake, Bottom = cryo-orb barrel), **twin side Peltier coolers** (warm outside, subzero inside), **6-segment green-free thermal Kelvin dial**, **ultra-slim rear Cryo-Card**, **dead-center under-cage ice pick**, and **under-grip serrated ice-saw pommel**.
- **Controls:**
  - **`LMB` (Fire):** Fires one supercooled **icy orb with a bluish frost trail** — insta-kills on direct hit up to **Round 25+** *(scaling higher when PaP'd)* and **flash-freezes nearby zombies very fast** (zero self-splash).
  - **`RMB` (Aim):** Clean, normal ADS sight picture (no accidental suction).
  - **`Tap R` (Reload):** Swaps the ultra-slim rear **Cryo-Card** from reserve.
  - **`Hold R` (Vacuum Siphon — No Zoom):** Spins up the Top-Nozzle turbine at full movement speed whenever your weapon isn't full to **siphon Frozen Divinium from zombies** back into your Cryo-Card *(also works on **Ms. Frozen** during the boss fight)*.
  - **`Melee`:** **Forward bayonet stab** with the heavy-duty dead-center under-cage alpine ice pick *(shatters frozen zombies!)*.
- **Pack-a-Punch (`Infused Subzero Kelvin`):** Stronger direct-hit scaling past Round 25+, faster `Hold R` siphon rate, larger Cryo-Card capacity, and wider splash freeze.
- **Quest (Underground Lab):**
  1. Find the **Subzero Kelvin Prototype Workbench** inside the Underground Cryo-Lab.
  2. Fill the prototype chamber with **Frozen Divinium** using your **Cryo-Syringe**.
  3. Locate and activate the **Lab Servers in the correct sequence** to route surge power into the workbench.
  4. Once fully charged, the overloaded servers **spark and burn out**, unlocking the **`Subzero Kelvin`** for pickup!

#### Companion Custom Upgrade: `Blundergat` → `Kryogat`
- **Concept:** Instead of the Acidgat or Magmagat, upgrading the Blundergat with **Frozen Divinium** converts it into the **`Kryogat`** — firing supercooled Divinium icicle buckshot that flash-freezes clusters and leaves crackling cryogenic frost zones on impact.
- **Quest:**
  1. Obtain the **Blundergat** from the Mystery Box.
  2. Find the **Cryo-Motor** and **Cooling Case** around Scuol / the Lab.
  3. Refill your **Frozen Divinium Syringe** in the Underground Lab and inject it at the conversion bench to forge the **`Kryogat`**.

#### Co-Op Stretch Goal #3: `Ice Staff`
- **Quest:**
  1. Fill a **Cryo-Canister** with Frozen Divinium and place it inside the Lab's **Cryo-Freezer** for **a few rounds** to crystallize into the **Ice Crystal**.
  2. While waiting, venture out into the freezing deep-snow **"Badlands"** at the edge of the map *(where **PHD** protects you from freeze damage!)* to explore the **ruined, snow-buried Origins Giant Robot** and scavenge the **2 remaining Staff parts**.
  3. Retrieve the frozen **Ice Crystal** from the freezer and assemble the **Ice Staff**.

#### Co-Op Stretch Goal #4: `Wolf Bow`
- **Quest (Mountain Ski Lift & Alpine Cave):**
  1. Near an **old abandoned ski lift** up on the mountain, find an old weathered **base bow** lying in the snow.
  2. **Dip/infuse the bow in Frozen Divinium**, which awakens a pack of hungry/angry **Ghost Wolves**.
  3. Pick up the bow and land **direct hits on a few zombies**—once marked/weakened, a Ghost Wolf steps in to finish off the rest and appease the pack.
  4. Upon completion, the makeshift bow **snaps and breaks**—one **Ghost Wolf howls** into the night, guiding you through the snow to a **hidden mountain cave** where the true **Wolf Bow** rests.

### Boss Encounter: `Ms. Frozen` *(Subject N-0RA)*
- **Identity:** A Frozen Divinium **Avogadro** — floating, teleporting, wreathed in swirling snow & crystalline ice shards (*Cold, Cold Heart* Nora homage).
- **Attacks & Behavior:** Glides/teleports across the Cryo-Containment Chamber, fires slowing frost-divinium bolts, spawns icy floor hazards and cryo-zombies.
- **3-Phase Siphon Loop:**
  1. Shatter her cryo-barrier (destroying floating cryo-pylons / using Wonder Weapons) to stagger her mid-air.
  2. Hold **`R`** with the **`Subzero Kelvin`** aimed toward her exposed core to siphon 1/3 of the Frozen Divinium out while teammates fend off rushing zombies *(exact fight details TBD)*.
  3. Repeat across 3 escalating phases.
- **Resolution (Non-Lethal):** Freed from the Divinium torment, **Ms. Frozen thanks the crew**, **reroutes the grid power back down to the entire village of Scuol**, and **gifts you the crucial RhB train part** needed to get the locomotive running.

### Perks, Wallbuys & Traps
- **Perk Limit:** **NONE** *(Unlimited perks — casual-friendly!)*
- **Perk Roster (10 Confirmed Perks — No Deadshot):**
  1. **Juggernog** — Classic health boost.
  2. **Speed Cola** — Fast reload & build/interact speed.
  3. **Double Tap 2.0** — Faster fire rate & double bullet damage.
  4. **Stamin-Up** — Faster sprint & mobility across Scuol & the mountain.
  5. **Widow's Wine** — Web-grenade stun & defensive shield on hit.
  6. **Electric Cherry** — Electric shockwave around you when reloading *(ties into the power grid / RhB station theme)*.
  7. **PHD Flopper / Slider *(Cold, Cold Night Buff)*** — Negates fall & explosive damage **AND protects against freeze/cryo damage** (Frozen Divinium pits & the deep-snow **"Badlands"** around the ruined Origins Robot).
  8. **Quick Revive *(Underground Lab — Co-Op Buff + Refuelable)*** — Located inside the **Underground Cryo-Lab**. In multiplayer, grants faster teammate revives **AND 1× self-revive when downed** (losing other perks as normal). Instead of disappearing forever after 3 purchases, players can **refuel the machine with Frozen Divinium** (via the Cryo-Syringe) to refresh **3 more buys per player**.
  9. **Vulture Aid *(Cryo-Thermal Rework)*** — Highlights perks, box, wallbuys, and **Frozen Divinium** through walls; drops ammo/point packets; replaces green Buried mist with **freezing Divinium mist**—stepping inside drops your body temperature so low that **zombies can't sense/feel you**.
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
- [ ] **Old Ski Lift / Zauberteppich:** Pylons/station details for the **Wolf Bow** & **Stamin-Up** spots.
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
  - Implement the reusable **Frozen Divinium Syringe** (`has_frozen_divinium` refill/inject system).
  - Build the **`Subzero Kelvin`** (single-shot cryo + ADS Siphon).
  - Script **`Ms. Frozen`** (3-phase Siphon Boss → thank-you → power reroute + RhB train part) and the **RhB Train Escape** ending.
- [ ] **v1.0 — "Full Zeroy Polish":**
  - Add the **`Blundergat` → `Kryogat`** upgrade quest *(plus optional **Ice Staff** & **Wolf Bow** co-op stretch goals via BO3 community prefabs)*.
  - Custom 3D assets (red RhB locomotive/car, Motta Naluns gondola, Hotel Belaval signage, Cryo-Lab pods, *Cold, Cold Heart* nods).
  - Art pass: falling snow FX, `-9°C` alpine night lighting, *Damned 3*-inspired ambient audio, and playtesting.

