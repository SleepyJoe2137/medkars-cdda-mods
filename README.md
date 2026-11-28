![Medkar's C:DDA Mods](docs/images/banner.png)

# Medkar's C:DDA Mods

A collection of **Cataclysm: Dark Days Ahead (Experimental)** mods built for the **UltiCa (`UltimateCataclysm`)** tileset by **Medkar**.

Both mods work standalone or together — `Visible Items` includes built-in helmet NVG overlay compatibility for the **Hub 01 hardshell armor** from `Hub 01 Hardshell`.

---

## Downloads & Releases

Each mod is versioned and packaged independently so you can install either one or both:

| Mod | Latest Release | Direct Download | Target | Details |
| :--- | :--- | :--- | :--- | :--- |
| **Hub 01 Hardshell** | [`hubhardshell-v1.0.0`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/tag/hubhardshell-v1.0.0) | [`hubhardshell-v1.0.0.zip`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/download/hubhardshell-v1.0.0/hubhardshell-v1.0.0.zip) | C:DDA Experimental + UltiCa | [Mod README](hubhardshell/README.md) |
| **Visible Items** | [`visible-items-v1.0.0`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/tag/visible-items-v1.0.0) | [`VisibleItems-v1.0.0.zip`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/download/visible-items-v1.0.0/VisibleItems-v1.0.0.zip) | C:DDA Experimental + UltiCa | [Mod README](VisibleItems/README.md) |

---

## Installation

1. Download the `.zip` archive(s) from the table above (or from the [Releases](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases) page).
2. Extract the mod folder(s) (`hubhardshell/` and/or `VisibleItems/`) into your Cataclysm: Dark Days Ahead mods directory:
   - `<C:DDA folder>/data/mods/` (or your user `mods/` folder)
3. Verify that `modinfo.json` sits directly inside `<mods>/hubhardshell/modinfo.json` and/or `<mods>/VisibleItems/modinfo.json`.
4. Ensure your tileset is set to **UltiCa (`UltimateCataclysm`)** in **Options → Graphics → Tileset**.
5. Enable **Hub 01 Hardshell** and/or **Visible Items** during world creation (or add them to your world's `mods.json`).

---

## 1. Hub 01 Hardshell

![Hub 01 Hardshell Showcase](docs/images/hubhardshell-showcase.png)

Adds high-end Hub 01 tactical armor, a craftable stealth camouflage netting layer, a starting profession, trader inventory, and NPC loadouts — all with male/female UltiCa sprites.

- **Hub 01 Hardshell Armor (`robofac_hardshell_armor`)**: Full-body suit (`15.14 kg`, `18 L`) combining rigid/layered Kevlar, carbide, thermo-resin, quenched steel, and level-4 ballistic glass with built-in climate control (`ench_climate_control_all`), watch/alarm, glare protection, and flashlight + front NVG attachment pockets.
  - **Cyclonic Air Scrubber Mode**: Powered by the custom rechargeable **Hub 01 hardshell battery pack (`hardshell_battery`, 1000 capacity)**; grants `RAD_PROOF` and `ELECTRIC_IMMUNE` (`environmental_protection: 10`).
  - **Full Rebreather Mode**: Uses battery + rebreather cartridges/regenerators; grants `REBREATHER`, `GAS_PROOF`, `IRRITANT_IMMUNE`, and `ACID_IMMUNE` (`environmental_protection: 40`).
- **Camouflage Netting (`cloak_camonet`)**: Oversize belted outer layer granting **`+30` `STEALTH_MODIFIER`** on grass, dead grass, tall grass, dirt, forest floors, young trees, bamboo, shrubs, and forest overmap tiles. Autolearned at **Tailoring 2** (3 h craft, reversible).
- **Armored Mercenary (`hubmerc`)**: 12-point starting profession equipped with a charged Hub 01 hardshell + mounted `military_nvg`, camouflage netting, under-armor, tactical pouches, marine combat knife, and a modular M4A1.
- **Hub 01 Trade & NPC Loadouts**: Extends `robofac_basic_trade` (armor, battery packs, air cartridges, soda lime filler, camonet, charged `military_nvg`) and outfits `NC_ROBOFAC_MERC_1_worn`, `NC_ANCILLA_GRUNT_worn`, `NC_ANCILLA_GRUNT_CHOP_SHOP_worn`, and `NC_ANCILLA_BOSS_CHOP_SHOP_worn`.

Read the full breakdown in [hubhardshell/README.md](hubhardshell/README.md).

---

## 2. Visible Items

![Visible Items - NVGs & Headgear](docs/images/visible-items-nvg.png)

Makes night vision goggles, infrared/AR headgear, and slung firearms visibly render on your character in **UltiCa** via lightweight, zero-weight `AURA`-layer visual overlays synced automatically by Effect-On-Condition (`EOC`) rules.

### NVGs & Optical Headgear
- **Helmet-Mounted NVGs (Raised vs. Active)**:
  - `military_nvg` (Night Vision Goggles)
  - `advanced_gpnvg` (Panoramic NVGs)
  - `enhanced_nvg` (Enhanced NVGs)
  - Supported on vanilla `helmet_army`, `tac_helmet`, `tac_fullhelmet`, `flight_helmet`, `airsoft_helmet`, `helmet_motor_modified`, `combat_exoskeleton_light/medium/heavy`, and **`robofac_hardshell_armor`** (from *Hub 01 Hardshell*).
- **Standalone Headgear (Off vs. Active + Item Icons)**:
  - `goggles_nv` / `goggles_nv_on`
  - `goggles_ir` / `goggles_ir_on`
  - `military_vis_aug_system` / `military_vis_aug_system_on`
  - `robofac_head_rig` / `robofac_head_rig_nv`
  - `robofac_head_rig_ar` / `robofac_head_rig_ar_on`

### Slung Firearms (327 Vanilla Weapons, 20 Archetypes)

![Visible Items - Slung Firearms](docs/images/visible-items-guns.png)

Automatically renders weapons stowed in **back slings/holsters** (`shoulder_strap`, `back_holster`), **front/single-point slings** (`shoulder_strap_front`, `single_sling`), and **load-bearing vest slings** (`load_bearing_vest_sling`, `heavy_load_bearing_vest_sling`, `heavy_load_bearing_vest_breacher`, `survivor_vest`) across 20 visual archetypes (including Black/FDE ARs, AKs, battle rifles, sniper rifles, LMGs, shotguns, SMGs, grenade launchers, rocket launchers, flamethrowers, sci-fi energy weapons, and compact PDWs).

Read the full breakdown in [VisibleItems/README.md](VisibleItems/README.md).

---

## Compatibility & Synergy

- **Target Version**: Cataclysm: Dark Days Ahead **Experimental** (modern `ITEM` + `subtypes` and `effect_on_condition` schema).
- **Tileset**: Requires **UltiCa (`UltimateCataclysm`)** (`mod_tileset` compatibility).
- **Cross-Mod Integration**: Using both mods together allows `military_nvg`, `advanced_gpnvg`, and `enhanced_nvg` mounted on the **Hub 01 hardshell armor** to render in both raised and lowered states.

---

## License

This repository and both mods are licensed under the **Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0)** license. See [LICENSE](LICENSE).
