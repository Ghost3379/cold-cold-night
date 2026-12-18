# Alpine Spirit Bow — Weapon Concept & Lore Spec

![Alpine Spirit Bow — Concept v1](alpine-spirit-bow-concept-v1.jpg)

> **Weapon Name:** `Alpine Spirit Bow` *(replaces the Der Eisendrache Wolf Bow with an original Scuol / Engadin relic)*  
> **Scope:** 4-Player Co-Op Stretch Goal *(Weapon #4)*  
> **Visual Lineage:** Inspired by the sweeping recurve silhouette and icy-cyan spirit arrow of the *Der Eisendrache* Wolf Bow—stripped of all yellow-gold/brass shimmer and loud fantasy clutter, reimagined as a **grounded, ancient Swiss alpine relic**.

---

## 1. Lore — The Old Mountain Legend *(Separate From the Kryo-Lab)*

- **Lore:** **TBA** *(an older Engadin/Scuol legend completely separate from the modern Underground Cryo-Lab science—e.g. potentially inspired by real local folklore like the Scuol **Dialas** mountain spirits or **Terra Aspera** winter wolf legends)*.
- **Character Hook:** While **Richtofen** obsesses over the Kryo-Lab science, **Scarlett Rhodes** is drawn to uncovering the old mountain legend behind this bow.

---

## 2. Visual Silhouette & Material Palette

### Stripped Off from the Original *DE* Wolf Bow
- **Zero yellow-gold / brass plating** or greenish-gold metallic shimmer
- No flashy floral gold patterns on the grip
- No overly loud high-fantasy spine spikes or blinding neon bloom

### Kept & Reimagined for *Cold, Cold Night*
| Component | Material | Color / Finish | Notes |
| :--- | :--- | :--- | :--- |
| **Bow Limbs** | Weathered Alpine Larch / Pine | **Dark Grey-Brown Aged Wood** | Grounded mountain craftsmanship with natural grain & frost wear |
| **Wolf-Head Guards & Fittings** | Hand-forged Blackened Iron | **Matte Charcoal / Dark Forged Steel** | Understated sculpted alpine wolf silhouettes framing the riser, dusted with light white frost |
| **Limb Inlays** | Bleached Alpine Bone / Antler | **Muted Ivory / Pale Bone** | Subtle ancient hunter detail—never cartoonish |
| **Grip** | Worn Leather Wrap | **Matte Dark Charcoal Leather** | Clean, practical, zero flashy ornaments |
| **Riser Runes** | Recessed Etched Iron | **Restrained Icy-Cyan Glow** | Very subtle, haunting glow—never overpowering |
| **Spirit Arrow** | Dark Wood / Steel Shaft + Spectral Edge | **Dark Shaft + Subtle Glowing Icy-Cyan Broadhead & Fletching** | Clean luminous cyan edge & frosted cyan feathers with just a whisper of cold mist |

---

## 3. Gameplay & Quest Summary

### Gameplay Feel
- **Uncharged Shot (`Tap LMB`):** Crisp, lethal precision spirit arrow with fast draw.
- **Charged Shot (`Hold LMB`):** Unleashes a **howling icy-cyan spectral alpine wolf & freezing blizzard shockwave** that sweeps down corridors, blasting and flash-freezing entire zombie lines *(keeping the classic Wolf Bow lane-clearing role while staying 100% on-theme for `-9°C` Scuol)*.

### Quest *(Motta Naluns — Old Ski Lift & Hidden Cave)*
1. Near the **old abandoned ski lift / Zauberteppich** wing on Motta Naluns, discover an old weathered **base bow** lying in the snow.
2. **Dip/infuse the bow in Frozen Kryo-Divinium**, awakening a restless pack of hungry **Ghost Wolves**.
3. Pick up the infused bow and land **direct hits on a few zombies**—once marked/weakened, a Ghost Wolf steps in to finish off the rest and appease the pack.
4. Once appeased, the makeshift bow **snaps and breaks**—one **Ghost Wolf lets out a howl** into the night, leaving glowing cyan pawprints in the snow as it guides you to a **hidden mountain cave** where the true **`Alpine Spirit Bow`** awaits.

---

## 4. 3D Modeling & BO3 Pipeline Checklist *(Blender → APE)*

- [x] Initial grounded concept sheet (`custom-stuff/alpine-spirit-bow/alpine-spirit-bow-concept-v1.jpg`)
- [ ] Finalize the bow's **Old Legend** & Pack-a-Punch / Spirit title *(if distinct)*
- [ ] Model bow limbs, blackened iron wolf-head riser, leather grip, and braided bowstring
- [ ] Model standalone **Spirit Arrow** mesh (separate `tag_arrow` / projectile model)
- [ ] Paint PBR textures (aged wood, forged iron, frost mask, subtle emissive cyan runes & broadhead edge)
- [ ] Rig bowstring draw bones & export `.xmodel_bin` via `pv_blender_cod` → BO3 APE

