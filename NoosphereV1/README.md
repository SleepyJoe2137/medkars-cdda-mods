# Noosphere: Anomaly Fields & Artifacts

A S.T.A.L.K.E.R.-inspired content mod for **Cataclysm: Dark Days Ahead (Experimental)** built for the **UltiCa (`UltimateCataclysm`)** tileset.

It adds anomaly fields out in the wilderness where you probe hazards with steel bolts, hunt out-of-phase nether artifacts with a Hub 01 detector, suit up in a modular SKAT-9 excursion chassis, and deal with a few new contractors and a surplus quartermaster hanging around Hub 01.

---

## Features

### Anomaly Fields & Ambient Hazards
- **Six wilderness overmap specials**: Thermal Vent Field, Caustic Mire, Static Clearing, Irradiated Deadzone, Gravitational Distortion Field, and rare mixed Poly-Anomalous Scars. Each spawns in rotated organic shapes (circular, crescent, bi-lobe) with irregular interiors and fuzzy dirt/dead-grass borders.
- **Hidden trigger radii & bolt probing**: Every anomaly rolls a hidden trigger radius of 0, 1, or 2 tiles with identical visuals. Conductive metal objects (`CONDUCTIVE` flag, like steel throwing bolts) discharge the exact same radius, giving you roughly 6 to 9 seconds to slip past or grab an artifact before it snaps back.
- **Ambient environmental threats**: Active pockets continuously emit hazards even between triggers: hot air around thermal vents, drifting toxic gas around caustic mires, ambient radiation leaks in irradiated zones, occasional static flickers, and heavy-gravity stamina drag in grav fields.

![Caustic anomaly mire](../docs/noosphere/caustic_mire.jpg)
![Poly-anomalous scar](../docs/noosphere/poly_anomalous_scar.jpg)

### Artifacts & Detector Loop
- Each field hides 1 to 2 invisible artifact nodes tied into CDDA's procedural nether artifact system (`relic_procgen_data`), with themed thermal, chemical, electro, rad, and grav pools.
- Switch on the **Hub 01 artifact detector** to get distance-scaled beeps and compass bearings within 15 tiles. Walking within 3 tiles pulls the artifact into phase on the ground.
- Artifacts carry passive and active effects while held in your pack or pouch (`ench_has: "HELD"`), keep vanilla resonance tradeoffs (`resonant: true`), have a real trade value (`150 USD` post-apoc), and can be turned in to the Hub 01 intercom for **3 Hubcoin** each (no intro quest required once you have one in hand).
- **Portal storms re-seed cleared fields**, so old scars stay worth checking after a storm rolls through.

### Hub 01 Excursion Suit (SKAT-9 Pattern)
- Modular environmental chassis sold by Hub 01 for **10 Hubcoin** (`500 USD`), designed to take Hub 01's ablative armor pieces (mantle, skirt, helmet) plus refit SKAT-9 vambraces and greaves that tuck cleanly under the suit sprite without visual override.
- Three-well multimag system: `BATTERY_HEAVY` tool batteries, `gasfilter_med` PAPR canisters, and a refillable compressed-air internal tank (`noosphere_internal_air_tank`, refillable with a hand pump / `PRESSURIZATION 1`).
- Active PAPR and SCBA modes grant `GAS_PROOF`, `ELECTRIC_IMMUNE`, `RAD_PROOF`, and `+30` climate control.
- Includes a `HELMET_FRONT_ATTACHMENT` NVG shroud (compatible with **Visible Items**) and a transparent `HELMET_HEAD_ATTACHMENT` flashlight rail.
- Bundles a standalone port of the **camouflage netting cloak** (`noosphere_cloak_camonet`, `+30` stealth modifier on grass, dirt, shrubs, and forest tiles) so you don't need `hubhardshell` installed.

### Hub 01 Quest, Contractors & Quartermaster
- **Contract (`Anomalous Field Sampling`)**: Unlocks on the Hub 01 intercom after completing one Hub 01 mission. Issues a detector and starter pouch of bolts, pays 4 Hubcoin on turn-in, and lets you keep the detector (2 Hubcoin for a replacement if you lose it).
- **Artifact Hunter mercenaries**: Two contractors camped by pitched canvas tents outside Hub 01's parking lot, plus rotating off-duty hunters in the Ancilla Bar (veteran, field trader, and a 14 Hubcoin hireable follower). Varied merc kits (ballistic SKAT-9, SKAT-9 with NVGs, Hub 01 ballistic rig, or freelance army gear with gas masks and optional camo netting). Off-duty hunters and traders wear their rifles on slings.
- **Quartermaster Arthur "Artie" Kowalski**: Former Massachusetts National Guard supply sergeant running a sandbagged, roofed metal conex stall outside Hub 01 (appears Day 20 or after 1 Hub 01 mission). Sells Western/US surplus rifles, `.308`/`.30-06`/`5.56`/`9mm`/12ga ammo, optics, medical kits in proper boxes/bottles, tool batteries, filters, air tanks, hand pumps, `military_nvg`, and camo netting. No artifacts and no Hub detectors.

![Artie Kowalski's surplus shack](../docs/noosphere/artie_shack.png)
![Starter Artifact Hunter campfire camp](../docs/noosphere/hunter_camp.jpg)
![Off-duty Artifact Hunter in the Ancilla Bar](../docs/noosphere/ancilla_bar_hunter.png)

### Starting Profession & Scenario
- **Artifact Hunter** (8 points, open to any general scenario): Starts with a loaded ballistic SKAT-9 suit (no NVGs, no Hubcoin), charged detector, bolt pouch, barreled AR-15, full IFAK, and a bottle of Prussian blue tablets.
- **Hub 01 Perimeter** (0 points): Starts right outside Hub 01 so you can jump straight into anomaly hunting.

---

## UltiCa Spritesheet Showcase

![NoosphereV1 UltiCa Spritesheet Showcase](../docs/noosphere/sprites_showcase.png)

Raw tileset sheets:
- [gfx/noosphere_items_32x32.png](gfx/noosphere_items_32x32.png) — SKAT-9 ground piles, gear, anomaly tiles (armed/cooldown), and artifacts
- [gfx/noosphere_worn_32x36.png](gfx/noosphere_worn_32x36.png) — SKAT-9 worn overlays (male/female, OFF/ON)
- [gfx/cloak_camonet_item.png](gfx/cloak_camonet_item.png) and [gfx/cloak_camonet_worn.png](gfx/cloak_camonet_worn.png) — Camouflage netting cloak

---

## Installation

1. Extract `NoosphereV1/` into your `<C:DDA folder>/data/mods/` (or user `mods/`) directory.
2. Set your tileset to **UltiCa (`UltimateCataclysm`)** in **Options → Graphics → Tileset**.
3. Enable **Noosphere: Anomaly Fields & Artifacts** when creating a world (or add `"noosphere_v1"` to your world's `mods.json`).
4. Optional: Enable **Visible Items** alongside it if you want helmet-mounted NVGs to show up on the SKAT-9 suit.
