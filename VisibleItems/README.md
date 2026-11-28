# Visible Items (`visible_items`)

A **Cataclysm: Dark Days Ahead (Experimental)** graphical mod by **Medkar** for the **UltiCa (`UltimateCataclysm`)** tileset.

Makes helmet-mounted NVGs, standalone optical/AR head rigs, and firearms carried on slings, back holsters, or tactical vests visibly render on your character sprite.

Repository & releases: https://github.com/SleepyJoe2137/medkars-cdda-mods

---

## How It Works

`Visible Items` uses item enchantments, hidden marker mutations, and Event/Recurring `effect_on_condition` (`EOC`) rules to dynamically equip and remove zero-weight, zero-encumbrance `AURA`-layer overlay items whenever you wear, take off, stow, or toggle supported gear. All overlays clean up automatically when items are removed or destroyed.

---

## Features

### 1. Helmet-Mounted Night Vision Goggles (Raised vs. Active)
Renders mounted NVGs in either a **raised** position (worn on helmet, off) or **lowered/active** position (turned on) with separate male and female UltiCa sprites:
- **Military Night Vision Goggles** (`military_nvg` / `military_nvg_on`)
- **Panoramic NVGs** (`advanced_gpnvg` / `advanced_gpnvg_on`)
- **Enhanced NVGs** (`enhanced_nvg` / `enhanced_nvg_on`)

**Compatible Helmets & Suits**:
- `helmet_army`, `tac_helmet`, `tac_fullhelmet`, `flight_helmet` / `flight_helmet_on`, `airsoft_helmet`, `helmet_motor_modified`
- `combat_exoskeleton_light`, `combat_exoskeleton_medium`, `combat_exoskeleton_heavy`
- `robofac_hardshell_armor` / `robofac_hardshell_armor_on` (from **Hub 01 Hardshell**)

### 2. Standalone Optical & AR Headgear (Off vs. Active + Item Icons)
Adds item icons (`visible_nvgs_items.png`) and off/active male & female worn sprites (`visible_nvgs_worn.png`) for:
- `goggles_nv` / `goggles_nv_on`
- `goggles_ir` / `goggles_ir_on`
- `military_vis_aug_system` / `military_vis_aug_system_on`
- `robofac_head_rig` / `robofac_head_rig_nv`
- `robofac_head_rig_ar` / `robofac_head_rig_ar_on`

### 3. Slung & Holstered Firearms (327 Vanilla Weapons across 20 Archetypes)
Renders stowed firearms visibly on your character (`visible_guns_worn.png`) across three carry positions depending on the carrier worn/attached:

| Carry Position | Supported Carriers & Mod Attachments |
| :--- | :--- |
| **Back** | `shoulder_strap` (back sling), `back_holster` |
| **Front** | `shoulder_strap_front` (front sling gunmod), `single_sling` |
| **Vest** | `load_bearing_vest_sling`, `heavy_load_bearing_vest_sling`, `heavy_load_bearing_vest_breacher`, `survivor_vest` |

**Supported Visual Archetypes (20 total)**:
- Black AR / Carbine (`20` guns), FDE AR / Carbine (`4`), Battle Rifle (`4`)
- Wood AK (`2`), Modern AK (`3`)
- Wood Rifle (`40`), Synthetic Rifle (`20`), Military Bullpup (`8`), Sci-Fi / Energy (`8`), Sniper / AMR (`18`), Light Machine Gun (`9`)
- Wood Shotgun (`16`), Double Shotgun (`6`), Tactical Shotgun (`19`)
- Tactical SMG (`15`), Classic SMG (`4`), Compact / PDW (`109`)
- Grenade Launcher (`11`), Rocket Launcher (`7`, back only), Flamethrower (`4`, back only)

---

## Installation

1. Extract the `VisibleItems/` folder into your C:DDA `data/mods/` (or user `mods/`) directory so `modinfo.json` is at `<mods>/VisibleItems/modinfo.json`.
2. Set your tileset to **UltiCa (`UltimateCataclysm`)**.
3. Enable **Visible Items** when creating a world.

---

## License

Licensed under **CC BY-SA 3.0**. See the repository root `LICENSE` for details.
