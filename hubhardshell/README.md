# Hub 01 Hardshell (`hubhardshell`)

A **Cataclysm: Dark Days Ahead (Experimental)** mod by **Medkar** for the **UltiCa (`UltimateCataclysm`)** tileset.

Adds full-body Hub 01 hardshell armor, a craftable woodland camouflage netting outer layer, a starting mercenary profession, Hub 01 trader inventory, and updated Hub 01 / Ancilla NPC loadouts with custom UltiCa item and worn sprites.

Repository & releases: https://github.com/SleepyJoe2137/medkars-cdda-mods

---

## Features

### 1. Hub 01 Hardshell Armor (`robofac_hardshell_armor`)
- **Full-Body Protection**: Covers `eyes`, `mouth`, `head`, `torso`, `arm_l/r`, `hand_l/r`, and `foot_l/r` (including soles) using rigid/layered Kevlar, carbide, thermo-resin, quenched steel, rubber soles, and level-4 ballistic glass.
- **Specs**: `15,140 g`, `18 L`, `STURDY`, `WATERPROOF`, `RAINPROOF`, `PADDED`, `UNBREAKABLE_MELEE`, `SUN_GLASSES`, `SWIM_GOGGLES`, `WATCH`, `ALARMCLOCK`, and passive climate control (`ench_climate_control_all`).
- **Attachment Pockets**: Dedicated flashlight pocket (`HELMET_HEAD_ATTACHMENT`) and front night vision pocket (`HELMET_FRONT_ATTACHMENT`).
- **Power & Rebreather**:
  - Powered by **Hub 01 hardshell battery pack (`hardshell_battery`)** (`1000` battery capacity, `RECHARGE`).
  - Accepts `REBREATHER_CART` cartridges / O2 regenerators.
- **Two Active Modes**:
  1. **Activate armor + cyclonic air scrubber (`robofac_hardshell_armor_on`)**: Grants `RAD_PROOF`, `ELECTRIC_IMMUNE`, `THERMOMETER`, `GLARE 1`, and `environmental_protection: 10`.
  2. **Activate armor + rebreather (`robofac_hardshell_armor_rebreather_on`)**: Extends scrubber mode with `REBREATHER`, `GAS_PROOF`, `IRRITANT_IMMUNE`, `ACID_IMMUNE`, and `environmental_protection: 40`.
- **UltiCa Sprites**: Male and female worn sprites for both inactive and active states (`hardshell.png`).

### 2. Camouflage Netting (`cloak_camonet`)
- **Stealth Bonus**: Passively grants **`+30` `STEALTH_MODIFIER`** while worn on `t_grass`, `t_grass_dead`, `t_grass_long`, `t_dirt`, `t_forestfloor`, `t_tree_young`, `t_bamboo_tall`, any `SHRUB` terrain, or `forest` / `forest_thick` overmap tiles.
- **Layering**: `BELTED`, `OVERSIZE`, `HOOD`, `NONCONDUCTIVE`, `WATER_FRIENDLY` (`1,175 g`, `3 L`, low encumbrance `2` on arms/draped legs) — fits comfortably over full-body armor like the Hub 01 hardshell.
- **Craftable**: Autolearned recipe using **Tailoring 2** (`tailoring_cotton_patchwork_simple` x11, `3 h` craft time, reversible in `45 m`).
- **UltiCa Sprites**: Custom item icon (`cloak_camonet_item.png`) and male/female worn overlays (`cloak_camonet_worn.png`).

### 3. Armored Mercenary Profession (`hubmerc`)
- **Cost**: `12` points (`BG_survival_story_SOLDIER` background).
- **Loadout**: Charged Hub 01 hardshell armor (with `hardshell_battery` + charged `military_nvg` inside), `cloak_camonet`, under-armor, rucksack, large leg pouch (`army_mags_m4`), holster, marine combat knife in sheath, canteen, multitool, diving watch, and a modular M4A1 (`556_mk318`, `shoulder_strap`, `holo_sight`).
- **Skills & Proficiencies**: Levels in `gun`/`rifle`/`melee` (4), `pistol`/`stabbing`/`dodge`/`firstaid`/`throw`/`mechanics`/`electronics` (3), `survival`/`swimming` (2), plus combat/weapon proficiencies.

### 4. Hub 01 Trader & NPC Loadouts
- **Hub 01 Trade (`robofac_basic_trade`)**: Stocks `robofac_hardshell_armor`, `hardshell_battery`, `rebreather_cartridge_air`, `rebreather_filler_soda_lime`, `cloak_camonet`, and `charged_military_nvg`.
- **Updated NPC Item Groups**: Outfits `NC_ROBOFAC_MERC_1_worn`, `NC_ANCILLA_GRUNT_worn`, `NC_ANCILLA_GRUNT_CHOP_SHOP_worn`, and `NC_ANCILLA_BOSS_CHOP_SHOP_worn` with charged Hub 01 hardshell armor.

---

## Installation

1. Extract the `hubhardshell/` folder into your C:DDA `data/mods/` (or user `mods/`) directory so `modinfo.json` is at `<mods>/hubhardshell/modinfo.json`.
2. Set your tileset to **UltiCa (`UltimateCataclysm`)**.
3. Enable **Hub 01 Hardshell** when creating a world.
4. *(Optional)* Pair with **Visible Items** from the same repository so helmet-mounted NVGs on the Hub 01 hardshell render visibly on your character.

---

## License

Licensed under **CC BY-SA 3.0**. See the repository root `LICENSE` for details.
