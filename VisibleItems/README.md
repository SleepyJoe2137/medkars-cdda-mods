# Visible Items
A graphical mod for Cataclysm: Dark Days Ahead (Experimental) using the UltiCa tileset

In vanilla Cataclysm, night vision goggles clipped to a helmet and rifles hanging off a sling disappear into your inventory instead of showing up on your character. Visible Items fixes that by rendering helmet-mounted NVGs, standalone optical and AR headgear, and firearms carried on slings, back holsters, or vest rigs directly on your sprite.

Everything runs through zero-weight, zero-encumbrance overlay items managed automatically by Effect-on-Condition rules. Overlays appear when you equip, stow, or toggle supported gear and clean themselves up when the item is removed or dropped.

HELMET-MOUNTED NIGHT VISION

Supported goggles render in a raised position on the helmet when turned off and flip down over the eyes when active, with separate male and female UltiCa sprites:
- Military Night Vision Goggles (military_nvg)
- Panoramic NVGs (advanced_gpnvg)
- Enhanced NVGs (enhanced_nvg)

Supported helmets and suits:
- Army helmet, tactical helmet, full tactical helmet, flight helmet, airsoft helmet, modified motorcycle helmet
- Light, medium, and heavy combat exoskeletons
- Hub 01 hardshell armor (from Hub 01 Hardshell)
- Hub 01 hazardous excursion suit (from Noosphere: Anomaly Fields & Artifacts)

STANDALONE OPTICAL AND AR HEADGEAR

Adds ground item sprites along with separate off and active worn sprites (male and female) for:
- Night vision goggles (goggles_nv)
- IR goggles (goggles_ir)
- Military visual augmentation system (military_vis_aug_system)
- Hub 01 head rig (robofac_head_rig, NV and AR variants)

SLUNG AND HOLSTERED FIREARMS

Renders stowed guns across 327 vanilla firearms grouped into 20 visual archetypes, placed in three carry positions depending on what you are using:

1) Back carry - Back rifle slings (shoulder_strap) and back holsters (back_holster).
2) Front carry - Front rifle slings (shoulder_strap_front) and single-point slings (single_sling).
3) Vest carry - Load-bearing vest slings, heavy vest slings, breacher rigs, and survivor vests.

Archetypes covered include black and FDE ARs/carbines, battle rifles, wood and modern AKs, wood and synthetic rifles, military bullpups, sci-fi/energy rifles, sniper rifles and AMRs, LMGs, wood/double/tactical shotguns, classic and tactical SMGs, compact PDWs, grenade launchers, and back-slung rocket launchers and flamethrowers.

INSTALLATION

Extract the VisibleItems folder into your Cataclysm mods directory (data/mods/ or user mods/), make sure your tileset is set to UltiCa (UltimateCataclysm), and enable Visible Items when creating a world.

Licensed under CC BY-SA 3.0. See the repository root LICENSE file for details.
