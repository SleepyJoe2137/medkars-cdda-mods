# Medkar's C:DDA Mods

A collection of **Cataclysm: Dark Days Ahead (Experimental)** mods built for the **UltiCa (`UltimateCataclysm`)** tileset.


---

## Downloads & Releases


| Mod | Latest Release | Direct Download | Target | 
| :--- | :--- | :--- | :--- | 
| **Noosphere: Anomaly Fields & Artifacts** | [`noosphere-v1.4.0`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/tag/noosphere-v1.4.0) | [`NoosphereV1-v1.4.0.zip`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/download/noosphere-v1.4.0/NoosphereV1-v1.4.0.zip) | C:DDA Experimental + UltiCa |
| **Visible Items** | [`visible-items-v1.0.0`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/tag/visible-items-v1.0.0) | [`VisibleItems-v1.0.0.zip`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/download/visible-items-v1.0.0/VisibleItems-v1.0.0.zip) | C:DDA Experimental + UltiCa |
| **Hub 01 Hardshell** | [`hubhardshell-v1.0.0`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/tag/hubhardshell-v1.0.0) | [`hubhardshell-v1.0.0.zip`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/download/hubhardshell-v1.0.0/hubhardshell-v1.0.0.zip) | C:DDA Experimental + UltiCa |
| **Better Gunplay** | [`better-gunplay-v1.0.1`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/tag/better-gunplay-v1.0.1) | [`BetterGunplay-v1.0.1.zip`](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases/download/better-gunplay-v1.0.1/BetterGunplay-v1.0.1.zip) | C:DDA Experimental |

---

## Installation

1. Download the `.zip` archive(s) from the table above (or from the [Releases](https://github.com/SleepyJoe2137/medkars-cdda-mods/releases) page).
2. Extract the mod folder(s) (`NoosphereV1/`, `VisibleItems/`, `hubhardshell/`, and/or `BetterGunplay/`) into your Cataclysm: Dark Days Ahead mods directory:
   - `<C:DDA folder>/data/mods/` (or your user `mods/` folder)
3. Ensure your tileset is set to **UltiCa (`UltimateCataclysm`)** in **Options → Graphics → Tileset**.
4. Enable the mod(s) you want during world creation (or add them to your world's `mods.json`).

---

## 1. Noosphere: Anomaly Fields & Artifacts

Brings S.T.A.L.K.E.R.-style anomaly fields and artifact hunting into C:DDA without breaking away from vanilla worldbuilding or balance. Out in the wilderness you will run into organic anomaly scars with hidden trigger radii, ambient hazards (heat, toxic gas, radiation, static sparks, heavy gravity), and out-of-phase nether artifacts that only materialize when you walk close with a Hub 01 detector.

Tossing conductive metal objects (like Hub 01's steel throwing bolts) pops an anomaly and opens a 6 to 9 second crossing window. After completing one contract for Hub 01 you can take *Anomalous Field Sampling* to get the detector, and portal storms re-seed cleared fields. Artifacts turn in to Hub 01 for 3 HGC each, and you can buy belt-clippable containment canisters (2 HGC) to seal a specimen in stasis and shut off its resonance and passive effects on the walk back. Untested field specimens can be unsealed once so you can run them through the analyzer before deciding whether to keep them or re-seal them permanently for turn-in.

There is also a Hub 01 artifact analyzer in the reception room beside the intercom vestibule (also reachable through the intercom). For 2 HGC it runs a differential scan, logs exact resonance and every positive or negative stat change it causes, and prints a physical thermal telemetry slip you can keep and re-read.

For gear, Hub 01 sells the redesigned Hazardous Excursion Suit (10 HGC, 7.4 kg base) built on a breathable CBRN shell with vitals-focused ballistic protection (torso, upper limbs, integrated helmet, elbow/knee pads, composite-toe boots), front/back/side plate pockets, native UPS support, climate control, PAPR and refillable SCBA modes, a flashlight rail, and `VisibleItems` NVG support. Matching polymer-steel (2 HGC), boron-carbide ceramic (6 HGC), and post-tower lightweight UHMWPE-steel (4 HGC) plate sets are sold under the same requisition menu, alongside helmet-mounted recon goggles (4 HGC) and a lightweight kinetic hip exoskeleton (6 HGC). Hub 01 and Artie also stock drop-leg/MOLLE UPS thigh pouches (craftable at Tailoring 2) and UPS conversion kits. Outside Hub 01 you will find campfire artifact hunters, rotating off-duty and hireable hunters in the Ancilla Bar, and Quartermaster Arthur "Artie" Kowalski's Western surplus shack, along with the 8-point Artifact Hunter profession and Hub 01 Perimeter start.

Read the full breakdown in [NoosphereV1/README.md](NoosphereV1/README.md).

<img width="1258" height="939" alt="obraz" src="https://github.com/user-attachments/assets/37773afe-3915-4995-8056-a78417f6db27" />

![Caustic anomaly mire](docs/noosphere/caustic_mire.jpg)
![Poly-anomalous scar](docs/noosphere/poly_anomalous_scar.jpg)
![Hub 01 artifact analyzer](docs/noosphere/artifact_analyzer.png)
![Telemetry slip readout](docs/noosphere/telemetry_slip.png)
![Artie Kowalski's surplus shack](docs/noosphere/artie_shack.png)
![Starter Artifact Hunter campfire camp](docs/noosphere/hunter_camp.jpg)
![Off-duty Artifact Hunter in the Ancilla Bar](docs/noosphere/ancilla_bar_hunter.png)

<img width="256" height="96" alt="noosphere_items_32x32" src="https://github.com/user-attachments/assets/7dd9f6a9-9a96-4cec-8633-9f7af561949e" />


---

## 2. Visible Items

In vanilla Cataclysm, helmet-mounted night vision goggles and slung rifles vanish into your inventory instead of showing up on your character. Visible Items adds zero-weight, zero-encumbrance UltiCa sprite overlays synced automatically via EOCs so your gear actually shows up on your character when equipped, stowed, or switched on.

Helmet-mounted NVGs (`military_nvg`, `advanced_gpnvg`, and `enhanced_nvg`) render flipped up on the helmet when off and lowered over the eyes when active across vanilla helmets (`helmet_army`, `tac_helmet`, `tac_fullhelmet`, `flight_helmet`, `airsoft_helmet`, `helmet_motor_modified`), combat exoskeletons, the Hub 01 hardshell (`robofac_hardshell_armor`), and the Hub 01 excursion suit (`noosphere_skat9_suit`). Standalone optical and AR rigs (`goggles_nv`, `goggles_ir`, `military_vis_aug_system`, and the Hub 01 head rigs) also get item icons and separate off/active worn sprites.

<img width="1152" height="1440" alt="obraz" src="https://github.com/user-attachments/assets/5248d2ab-652a-4cc3-a0f2-452155d664e4" />

Firearms carried on back slings/holsters (`shoulder_strap`, `back_holster`), front/single-point slings (`shoulder_strap_front`, `single_sling`), or vest slings (`load_bearing_vest_sling`, `heavy_load_bearing_vest_sling`, `heavy_load_bearing_vest_breacher`, `survivor_vest`) render across 327 vanilla weapons grouped into 20 visual archetypes (black and FDE ARs, AKs, battle rifles, sniper rifles, LMGs, shotguns, SMGs, PDWs, grenade launchers, rocket launchers, flamethrowers, and energy weapons).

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

## 4. Better Gunplay

Reworks Cataclysm's gunplay so firefights feel snappier and armed NPCs actually behave like shooters instead of standing around or losing track of you the second they loose line of sight. It adds an innate **Firearm Stance** ability in the activation menu (`[`) with **CQB Point-Shooting**, **Standard Ready**, **Braced / Precision**, and a 30-second **Overwatch / Hold Angle** mode that interrupts and snap-aims onto the first hostile stepping into view.

Standing next to walls, trees, or waist-high cover automatically braces you for softer recoil, bullet mitigation, and protection from suppression, while taking gunfire in the open rattles your aim and slows you down. Your own gunfire also suppresses hostile shooters so you can pin them down while repositioning or reloading.

Armed NPCs are split into desperate and trained tiers with a brief first-sight acquisition delay and recoil recovery between shots. Indoors and around corners, hostile bandits hold pre-aimed angles, lay down real-ammo suppressive bursts across contested doorways, push your last known position instead of camping forever, and scramble away from grenades, fire, acid, and gas. Friendly followers get their own fireteam tactics menu under `TALK_FRIEND` (Auto / Smart Fireteam, Hold Cover, Aggressive Flank & Push, Stationary Overwatch, or Vanilla / Off). Base firearm handling and sight dispersion are tightened across handguns, rifles, and shotguns, and 13 select-fire rifles and SMGs gain `2 rd.` / `3 rd.` burst modes.

Read the full breakdown in [BetterGunplay/README.md](BetterGunplay/README.md).

---

## Compatibility & Synergy

- **Target Version**: Cataclysm: Dark Days Ahead **Experimental** (modern `ITEM` + `subtypes` and `effect_on_condition` schema).
- **Tileset**: Requires **UltiCa (`UltimateCataclysm`)** (`mod_tileset` compatibility).
- **Cross-Mod Integration**: Running **Visible Items** alongside **Noosphere** and/or **Hub 01 Hardshell** allows `military_nvg`, `advanced_gpnvg`, and `enhanced_nvg` mounted on both the **Hub 01 excursion suit** and the **Hub 01 hardshell armor** to render in raised and lowered states. **Noosphere** includes its own standalone port of the camouflage netting cloak (`noosphere_cloak_camonet`), so `hubhardshell` is not required to run it.

---

## License

This repository and all four mods are licensed under the **Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0)** license. See [LICENSE](LICENSE).
