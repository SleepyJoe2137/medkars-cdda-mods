# Medkar's C:DDA Mods

A collection of **Cataclysm: Dark Days Ahead (Experimental)** mods built for the **UltiCa (`UltimateCataclysm`)** tileset.


---

## Downloads & Releases


| Mod | Latest Release | Direct Download | Target | Details |
| :--- | :--- | :--- | :--- | :--- |
| **Noosphere: Anomaly Fields & Artifacts** | [`noosphere-v1.0.0`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/tag/noosphere-v1.0.0) | [`NoosphereV1-v1.0.0.zip`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/download/noosphere-v1.0.0/NoosphereV1-v1.0.0.zip) | C:DDA Experimental + UltiCa | [Mod README](NoosphereV1/README.md) |
| **Visible Items** | [`visible-items-v1.0.0`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/tag/visible-items-v1.0.0) | [`VisibleItems-v1.0.0.zip`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/download/visible-items-v1.0.0/VisibleItems-v1.0.0.zip) | C:DDA Experimental + UltiCa | [Mod README](VisibleItems/README.md) |
| **Hub 01 Hardshell** | [`hubhardshell-v1.0.0`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/tag/hubhardshell-v1.0.0) | [`hubhardshell-v1.0.0.zip`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/download/hubhardshell-v1.0.0/hubhardshell-v1.0.0.zip) | C:DDA Experimental + UltiCa | [Mod README](hubhardshell/README.md) |

---

## Installation

1. Download the `.zip` archive(s) from the table above (or from the [Releases](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases) page).
2. Extract the mod folder(s) (`NoosphereV1/`, `VisibleItems/`, and/or `hubhardshell/`) into your Cataclysm: Dark Days Ahead mods directory:
   - `<C:DDA folder>/data/mods/` (or your user `mods/` folder)
3. Ensure your tileset is set to **UltiCa (`UltimateCataclysm`)** in **Options → Graphics → Tileset**.
4. Enable the mod(s) you want during world creation (or add them to your world's `mods.json`).

---

## 1. Noosphere: Anomaly Fields & Artifacts


Brings S.T.A.L.K.E.R.-style anomaly fields and artifact hunting into C:DDA without breaking away from Hub 01's worldbuilding or vanilla balance. Out in the wilderness you'll run into rotating, organic anomaly scars with hidden trigger radii, ambient hazards (heat, toxic gas, radiation, static sparks, heavy gravity), and out-of-phase nether artifacts that only materialize when you get close with a Hub 01 detector.

- **Anomaly Fields & Bolt Probing**: Thermal, Chemical/Caustic, Electrical, Radioactive, Gravitational, and rare mixed scars. Each pocket rolls a hidden `0–2` tile trigger radius with identical tells; conductive metal objects (`CONDUCTIVE`, like steel throwing bolts) discharge the exact same radius for a brief crossing window.
- **Artifacts & Portal Storm Respawns**: Tied into CDDA's procedural `relic_procgen_data` system with themed pools, `ench_has: "HELD"` so carried artifacts actually work, `150 USD` post-apoc base value, and vanilla resonance. Turn them in to the Hub 01 intercom for **3 Hubcoin** anytime you're carrying one. Portal storms re-seed cleared fields.
- **Hub 01 Hazardous Excursion Suit (SKAT-9)**: Modular environmental suit (`10 Hubcoin`) with a 3-well multimag (heavy tool battery, `gasfilter_med` PAPR canister, and hand-pump-refillable compressed air tank), `+30` climate control, `GAS_PROOF` / `ELECTRIC_IMMUNE` / `RAD_PROOF` when sealed, Hub 01 ablative armor slots plus refit limb plates, a transparent flashlight rail, and `VisibleItems` NVG support. Also bundles a standalone port of the camouflage netting cloak (`noosphere_cloak_camonet`).
- **Hub 01 Cast & Starting Options**: Includes the *Anomalous Field Sampling* contract, a pitched campfire camp of Artifact Hunters outside Hub 01, rotating off-duty hunters in the Ancilla Bar (with slung rifles), Quartermaster **Arthur "Artie" Kowalski**'s Western surplus conex outside Hub 01, the 8-point **Artifact Hunter** profession, and the **Hub 01 Perimeter** starting scenario.

Read the full breakdown in [NoosphereV1/README.md](NoosphereV1/README.md).

![Caustic anomaly mire](docs/noosphere/caustic_mire.jpg)
![Poly-anomalous scar](docs/noosphere/poly_anomalous_scar.jpg)
![Artie Kowalski's surplus shack](docs/noosphere/artie_shack.png)
![Starter Artifact Hunter campfire camp](docs/noosphere/hunter_camp.jpg)
![Off-duty Artifact Hunter in the Ancilla Bar](docs/noosphere/ancilla_bar_hunter.png)

### UltiCa Spritesheets

![NoosphereV1 UltiCa Spritesheet Showcase](docs/noosphere/sprites_showcase.png)

Raw sheets: [noosphere_items_32x32.png](NoosphereV1/gfx/noosphere_items_32x32.png) | [noosphere_worn_32x36.png](NoosphereV1/gfx/noosphere_worn_32x36.png)

---

## 2. Visible Items


Makes night vision goggles, infrared/AR headgear, and slung firearms visibly render on your character in **UltiCa** via lightweight, zero-weight `AURA`-layer visual overlays synced automatically by Effect-On-Condition (`EOC`) rules.

### NVGs & Optical Headgear
- **Helmet-Mounted NVGs (Raised vs. Active)**:
  - `military_nvg` (Night Vision Goggles)
  - `advanced_gpnvg` (Panoramic NVGs)
  - `enhanced_nvg` (Enhanced NVGs)
  - Supported on vanilla `helmet_army`, `tac_helmet`, `tac_fullhelmet`, `flight_helmet`, `airsoft_helmet`, `helmet_motor_modified`, `combat_exoskeleton_light/medium/heavy`, and **`robofac_hardshell_armor`** (from *Hub 01 Hardshell*), plus **`noosphere_skat9_suit`** (from *Noosphere: Anomaly Fields & Artifacts*).
- **Standalone Headgear (Off vs. Active + Item Icons)**:
  - `goggles_nv` / `goggles_nv_on`
  - `goggles_ir` / `goggles_ir_on`
  - `military_vis_aug_system` / `military_vis_aug_system_on`
  - `robofac_head_rig` / `robofac_head_rig_nv`
  - `robofac_head_rig_ar` / `robofac_head_rig_ar_on`

<img width="886" height="652" alt="obraz" src="https://github.com/user-attachments/assets/a842a45e-9fc0-4dff-bfc1-671ee277cb8f" />


### Slung Firearms (327 Vanilla Weapons, 20 Archetypes)

[Visible Items - Slung Firearms]

Automatically renders weapons stowed in **back slings/holsters** (`shoulder_strap`, `back_holster`), **front/single-point slings** (`shoulder_strap_front`, `single_sling`), and **load-bearing vest slings** (`load_bearing_vest_sling`, `heavy_load_bearing_vest_sling`, `heavy_load_bearing_vest_breacher`, `survivor_vest`) across 20 visual archetypes (including Black/FDE ARs, AKs, battle rifles, sniper rifles, LMGs, shotguns, SMGs, grenade launchers, rocket launchers, flamethrowers, sci-fi energy weapons, and compact PDWs).

Read the full breakdown in [VisibleItems/README.md](VisibleItems/README.md).

<img width="1600" height="755" alt="obraz" src="https://github.com/user-attachments/assets/e437ed79-45a4-478b-b8c3-86e2e2d00111" />

---

## 3. Hub 01 Hardshell


Adds high-end Hub 01 tactical armor, a craftable stealth camouflage netting layer, a starting profession, trader inventory, and NPC loadouts — all with male/female UltiCa sprites.

- **Hub 01 Hardshell Armor (`robofac_hardshell_armor`)**: Full-body suit (`15.14 kg`, `18 L`) combining rigid/layered Kevlar, carbide, thermo-resin, quenched steel, and level-4 ballistic glass with built-in climate control (`ench_climate_control_all`), watch/alarm, glare protection, and flashlight + front NVG attachment pockets.
  - **Cyclonic Air Scrubber Mode**: Powered by the custom rechargeable **Hub 01 hardshell battery pack (`hardshell_battery`, 1000 capacity)**; grants `RAD_PROOF` and `ELECTRIC_IMMUNE` (`environmental_protection: 10`).
  - **Full Rebreather Mode**: Uses battery + rebreather cartridges/regenerators; grants `REBREATHER`, `GAS_PROOF`, `IRRITANT_IMMUNE`, and `ACID_IMMUNE` (`environmental_protection: 40`).
- **Camouflage Netting (`cloak_camonet`)**: Oversize belted outer layer granting **`+30` `STEALTH_MODIFIER`** on grass, dead grass, tall grass, dirt, forest floors, young trees, bamboo, shrubs, and forest overmap tiles. Autolearned at **Tailoring 2** (3 h craft, reversible).
- **Armored Mercenary (`hubmerc`)**: 12-point starting profession equipped with a charged Hub 01 hardshell + mounted `military_nvg`, camouflage netting, under-armor, tactical pouches, marine combat knife, and a modular M4A1.
- **Hub 01 Trade & NPC Loadouts**: Extends `robofac_basic_trade` (armor, battery packs, air cartridges, soda lime filler, camonet, charged `military_nvg`) and outfits `NC_ROBOFAC_MERC_1_worn`, `NC_ANCILLA_GRUNT_worn`, `NC_ANCILLA_GRUNT_CHOP_SHOP_worn`, and `NC_ANCILLA_BOSS_CHOP_SHOP_worn`.

Read the full breakdown in [hubhardshell/README.md](hubhardshell/README.md).

<img width="246" height="258" alt="obraz" src="https://github.com/user-attachments/assets/07a0db95-bb94-4068-86cb-f3e224f7fea2" />

---

## Compatibility & Synergy

- **Target Version**: Cataclysm: Dark Days Ahead **Experimental** (modern `ITEM` + `subtypes` and `effect_on_condition` schema).
- **Tileset**: Requires **UltiCa (`UltimateCataclysm`)** (`mod_tileset` compatibility).
- **Cross-Mod Integration**: Running **Visible Items** alongside **Noosphere** and/or **Hub 01 Hardshell** allows `military_nvg`, `advanced_gpnvg`, and `enhanced_nvg` mounted on both the **SKAT-9 excursion suit** and the **Hub 01 hardshell armor** to render in raised and lowered states. **Noosphere** includes its own standalone port of the camouflage netting cloak (`noosphere_cloak_camonet`), so `hubhardshell` is not required to run it.

---

## License

This repository and all three mods are licensed under the **Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0)** license. See [LICENSE](LICENSE).
