# icarusmodder

Personal **single-pak** quality-of-life loadout for [Icarus](https://store.steampowered.com/app/1149460/Icarus/).

**One file in the game mods folder:**

`grok.qualityoflife_P.pak`  
→ `Icarus\Content\Paks\mods\`

No Icarus Mod Manager. No multi-pak stack. **Pete’s Beacon Teleport always wins** on shared data.

See **[AGENTS.md](./AGENTS.md)** for build rules, backups, and smoke tests.

---

## What’s in `grok.qualityoflife_P.pak`

Everything below is **folded into that one pak**. Path conflicts between sources were resolved by merging into one table per path (or were never in conflict).

| Feature | Origin | What it does |
|---------|--------|----------------|
| **Pete’s Beacon Teleport** | laanp | Craftable teleport remote + blueprints/UI. Core feature — must never break. |
| **10× stacks / 25% weight** | Deyvid-style itemable | Higher `MaxStack`, lower `Weight` on inventory items (carry more per slot; lighter packs). **Not** harvest yield. |
| **Crafting cost & speed ~50%** | Crafting Cost + Speed pack | Cheaper recipe inputs and faster craft times on processor recipes; Pete’s craft recipe kept. |
| **2× gather tools** | Tool damage table | ×2 mining / felling / reaping / skinning efficiency + ×2 felling damage (trees). **Does not** raise combat `Melee_Damage`. |
| **2× shovel dig (dirt/snow)** | Digging rewards on shovels | ×2 dig yield feel via `BaseDiggingRewards_+%` on shovel rows only. |
| **Waste Not** | CritFail / AgentKush | Mining secondaries become useful (ores/exotics/etc. instead of waste stone where configured). |
| **Armor ~2.5×** | Deyvid | Stronger armor protection values. |
| **Food buffs balanced ~2.5×** | Deyvid | Stronger consumable buffs. |
| **Saddles & backpacks** | Deyvid | Balanced carry capacity on saddles/backpacks. |
| **Wood fuel ×10** | Deyvid | Wood burns much longer as fuel. |
| **No water-wheel junk** | laanp | Water wheels do not accumulate junk (`Waterwheel` inventory slot template). |
| **Deep mining drills** | QoL | **2× production** on biofuel + **oil** + electric drills; **ice borer** fixed via deposit cycle (see below). Fuel burn stays vanilla (biofuel + refined oil). |
| **Always-on solar & wind** | Unlimited Energy–style | `AlwaysActive` on solar + wind energy rows so they keep producing without sun/wind gates (data approach). |
| **Wind turbine no damage** | QoL | `Wind_Turbine` `IsInvulnerable_?` so storm/overclock wear (and other damage) can’t cut output — with AlwaysActive = uninterrupted wind power. |
| **Faster battery charge** | QoL | 2× `ResourceFlowRate` on basic + T4 battery racks (fill/throughput). |
| **Olympus ores (Li / U / Ruby)** | olympus_ore_overhaul | Cave spawn weights + dense metal → uranium; see below. |
| **Composter biofuel turbo** | QoL | Shared Composter recipes: **~10× biofuel per craft**, materials quartered (min 1). Electric + basic metal composters. |
| **Small pouches 12 slots** | QoL | Small + Small Red/Green/Blue pouches: **6 → 12** slots (shared `Pouch_Generic` inventory). |
| **Immortal bees** | QoL | Queen + workers: `UnitsProvided` **×10,000** vs vanilla (queen 360k→3.6B, workers 180k→1.8B) — effectively never burn out. |
| **Stasis bag hotbar unlock** | QoL | Full stasis bags (body in bag): remove `Traits.Equippable.FocusLock` so hotbar **1–0** (Pete) works while carrying. Carcasses unchanged. |
| **+150% experience (2.5×)** | QoL | All `ExperienceGranted` events ×2.5 (chop/mine/craft/kill/missions). Faster leveling on restart; combat untouched. |
| **Ice Box efficiency** | QoL | Ice fuel ~**10×** longer (`GenerationRate` 0.1); food spoil ~**5×** slower in-box (`IceBox_Spoil_Rate` -2500). |
| **Electric fridge spoil** | QoL | `Refrigerator_Spoil_Rate` **-5000** (5× QoL Ice Box / was vanilla -1000). |
| **Deep Freeze 50 slots** | QoL | `Deep_Freeze` inventory **24 → 50** slots. |
| **Gustav S5 Envirosuit craft** | QoL | Crafting Bench: **40 Leather + 40 Fiber + 20 Fur + 12 Bone + 8 Rope** → Xigo "Gustav" S5 (`Envirosuit_Tier4`). |
| **Cool building toughness** | QoL | Stone Brick / Clay Brick / Scoria / Scoria Brick / Aluminium / Limestone / Stone: **400k HP** (100× concrete) + **BuildingTier 8** (concrete-class storms/stability). |
| **Reinforced Glass** | QoL | Tempered/Reinforced Glass pieces: **4000 HP** + **BuildingTier 8** (= Concrete). Reinforced Glass Door **1500** HP. |
| **Queen Bee immortal** | QoL | Breeding + fuel: queen never dies (`Max_Durability` 2e9 + fuel UnitsProvided ×10k). Worker breed rate still ~20 min (BP). |
| **Décor DLC packs @ Carpentry** | QoL | Unlock Interior Decorations / Art Deco / Industrial Furniture / Creature Comforts / Homestead (**163** recipes) at **Carpentry Bench** only — no DLC ownership. Mission recipes and talent-only progression untouched. |
| **Workshop textiles crafts** | QoL | **Electric Textiles Bench**: Patcher II, Protection Module, Explorer Backpack, Culinex Backpack, Inaris "Reaper" Sickle (T4 mats). |
| **Larkwell Oxygen Tank** | QoL | **Manufacturer**: Oxygen Tank + T5 mats → Larkwell Martinez Oxygen Tank. |
| **Vaccine III crafts** | QoL | **Chemistry Bench**: Antibiotic / Anti-poison / Anti-parasitic / Blood Thinning Vaccine III — 5 pills + 3 tonics + theme mats + Composites/Carbon Fiber/Glass/Platinum/Volatile (hard). |
| **Workshop Repair Kit** | QoL | **Manufacturer**: Steel/Composites/Electronics/Epoxy/screws/carbon → Workshop Repair Kit. |
| **Organic Extractor BLOOM** | QoL | Gen **5M**×ratio **100**, fuel **5M**; NR **10M**; Fiber/meats/plants **100M** biofuel each. Redeploy Extractor after update. |

| **Advanced Deep Ore Scanner** | QoL | Workshop Advanced scanner (`Meta_Scanner_DeepOre`) at **Machining / Fabricator / Manufacturer**. See `docs/ADVANCED_DEEP_ORE_SCANNER.md`. |
| **Crop growth +500% (6×)** | QoL | All farm `TimeToNextState` ÷6 — corn ~10 min, wheat ~5 min base. |
| **Fireplace charcoal factory** | QoL | **1 Stick → 100 Charcoal** on Fireplace/Campfire (`Grok_Fireplace_Stick_Charcoal`). Potbelly fuel rate left vanilla. |
| **Windmill queue 10** | QoL | Windmill crafting queue **10** (was 5). |
| **Wood → Tree Sap ×5** | QoL | `Tree_Sap_Wood`: 1 Wood → **5** Tree Sap (Material Processor / Mortar). |
| **Cave Clay (all maps)** | QoL | `Clay_Ore_Dense` in every cave system at **5× uranium** weight — Homestead clay on Olympus etc. |
| **Elysium cave ores** | QoL | Elysium caves/gorge/pools: **U / Li / Ruby / Clay** at Olympus weights (20/20/20/100). |
| **Deep Ore Scanner 10× range** | QoL | Scanner BP `MaxScanningRange` **300 m → 3000 m** (basic + Advanced). Our pak only. |
| **Pump Jack + oil refinery 4×** | QoL | `Pump_Jack` crude **4000** (ratio **1.0**, ~4k power = 4-well area); Crude Oil Refiner crude/refined/energy flow **4000** so barrels fill at that rate. |

Optional text/script files from authors may sit inside the pak; the game loads the **data tables + Pete assets**.

### Deep mining (current values — reset from vanilla originals)

| Setting | Biofuel deep drill | Oil deep drill | Ice borer / Super Cooled Ice | Electric deep drill | Notes |
|---------|--------------------|----------------|------------------------------|---------------------|--------|
| **Speed** `BaseDeepMiningDrillSpeed_+%` | **+100%** | **+100%** (was vanilla +50) | *(does not drive ice rate — BP ignores it)* | **+166%** | Oil matches biofuel QoL. |
| **Deposit cycle** `D_OreDeposit.MiningTimeSeconds` | n/a (ore veins) | n/a | **Super_Cooled_Ice + Frozen_Wood: 30 → 0.1** (~**300×**) | n/a | Real ice-borer yield lever. |
| **Fuel burn** `GenerationRatio` | **0.75** biofuel (vanilla) | **0.75** refined oil (vanilla) | shared biofuel gen | N/A | Leave vanilla. |

Intent: ore drills ~2×; **ice actually farmable** via deposit time (not the useless drill-speed stat on the ice borer).

### Power (current values)

| Setting | Value | Notes |
|---------|--------|--------|
| **SolarPanel** `AlwaysActive` | **true** | Same idea as water wheels; from web “Unlimited Energy” EXMOD pattern |
| **WindTurbine** `AlwaysActive` | **true** | Same |
| **Wind_Turbine** `IsInvulnerable_?` | **1** | No durability loss from storms/overproduction (or other damage); keeps full output |
| **Battery** `ResourceFlowRate` | **3000** (was 1500) | 2× fill/throughput |
| **Battery_T4** `ResourceFlowRate` | **20000** (was 10000) | 2× fill/throughput |

Table: `data/Traits/D_Energy.json` (full current game table + these edits only).

### Olympus cave ores (current values)

From `examples/olympus_ore_overhaul` pattern, merged into live voxel tables:

| Change | Detail |
|--------|--------|
| **Uranium** | `Metal_Dense` primary → **`Uranium_Raw`** (normal iron `Metal_Normal` unchanged). Waste Not secondary on dense metal kept as **`Meta_Resource`**. |
| **Lithium** | `Lithium_Ore_Dense` weight **20** in Arctic / Desert / Conifer caves |
| **Ruby** | `Ruby_Ore_Dense` weight **matches `Metal_Dense`** in every region that has uranium dense nodes (Olympus caves **20**, plus Prometheus / Elysium gorge tables) |
| **Dense metal nodes** | Also weight **20** in those three Olympus cave tables (now mine as uranium) |

Tables: `D_VoxelSetupData` (merged with Waste Not) + **`D_VoxelDistributionRegion`** (new path).  
**Note:** dense-iron voxels become uranium **everywhere** that type is used, not only Olympus.

---

## Conflicts

### Multi-pak (before the single pack)

These **fought** when left as separate paks (whole-file override):

| Shared table | Who fought | Winner if both installed |
|--------------|------------|---------------------------|
| `D_ProcessorRecipes.json` | Crafting Cost vs Pete | Last pak alphabetically |
| `D_Itemable.json` | Stacks/weight vs Pete | Last pak alphabetically |

**Resolution:** one merged `grok.qualityoflife_P.pak` — Pete rows preserved, then QoL applied.

### Current single-pack layout

| Path | Role | Multi-source conflict inside grok? |
|------|------|-------------------------------------|
| Pete blueprints / mesh / UI | Teleport | No (unique) |
| `D_Itemable` | Stacks/weight + Pete items | Merged once |
| `D_ProcessorRecipes` | Craft QoL + Pete recipe | Merged once |
| `D_ItemsStatic` | Pete + shovel dig + deep-drill speed % | Merged once |
| `D_Generator` | Wood fuel ×10 + biofuel deep-drill burn only | Merged once (not power gens except wood trait rows) |
| `D_ToolDamage` | 2× gather tools | Additive unique path |
| `D_InventoryInfo` | Water-wheel junk | **No conflict** — QoL had no inventory table; pure add |
| `D_Energy` | Always-on solar/wind + 2× batteries | **No conflict** — additive path |
| `D_VoxelSetupData` | Waste Not + uranium on `Metal_Dense` | Merged once |
| `D_VoxelDistributionRegion` | Olympus Li / U / Ruby cave weights | Additive path |
| `D_Transmutable` | Queen + worker bee fuel units ×10,000 | Additive path (full table + Queen_Bee / Bee edits) |
| Armor / food / saddles | Other QoL | Unique paths |

**laanp-NoWaterWheelJunk** vs existing grok content: **zero path overlap** before merge. Safe additive include.

**Rule:** never install a second `*_P.pak` that ships the same `data/...` path next to grok.

---

## Install

1. Close Icarus.
2. Put **only** `grok.qualityoflife_P.pak` in  
   `...\Icarus\Content\Paks\mods\`
3. Remove old individual mod paks for the same features.
4. Smoke test: **teleport → stacks → craft → gather → dig / water wheel → deep drill**.

Backups: repo `backup/` (gitignored), including `qol_KNOWN_GOOD_latest.zip` after a clean session (production restore pointer).

---

## Repo layout

| Path | Purpose |
|------|---------|
| `AGENTS.md` | Agent/build defaults (Pete first, `backup/`, single pak) |
| `exmod_to_pak.py` | Helper: EXMOD → pak (offline) |
| `paks/` | Local source paks (gitignored) |
| `backup/` | Zips / built pak copies (gitignored) |
| `_tools/` | UnrealPak / extracts (gitignored) |

Mod binaries (`*.pak`, `*.exmod`, `*.exmodz`, …) are **not** committed.

---

## Version

See **[CHANGELOG.md](./CHANGELOG.md)** for release notes. Tags track repo + documented loadout state.

The playable pak is **not** in git; it is built locally and lives under the game `mods` folder (restore from `backup/qol_KNOWN_GOOD_latest.zip` if needed).

**Prod:** only `grok.qualityoflife_P.pak` in `Paks\mods`. After a verified good session, refresh `backup/qol_KNOWN_GOOD_latest.zip` from that live file.

**Current documented loadout (v2.12.0):** **Vaccine III @ Chemistry Bench** (Antibiotic / Anti-poison / Anti-parasitic / Blood Thinning — hard pill+tonic+lab mats); **Workshop Repair Kit @ Manufacturer**; **Organic Extractor BLOOM**; **Queen Bee immortal**; **Reinforced Glass = Concrete**; **Larkwell Martinez Oxygen Tank @ Manufacturer**; **Electric Textiles Workshop crafts**; schema **Week 263** / **18 Dec 2026** build **27435392** (Deepground / Larkwell White Workshop armor + Ursa schema) (vanilla bear cub, Penned Pals pets/décor, Heavy Glass, Chain Link, Workshop Dehumidifier, mammoth serum, Armour_Stand_T4); **Décor DLC packs unlocked @ Carpentry Bench (163)**; **Cool buildings 400k HP + tier 8**; **Gustav S5 Envirosuit at Crafting Bench**; **Deep Freeze 50 slots**; **Oil Deep-Mining Drill speed +100**; **Pump Jack + Crude Oil Refinery 4× (4000)**; **Deep Ore Scanner 10× range (3 km)**; **Elysium caves U/Li/Ruby/Clay**; Cave Clay 5× U; Windmill queue 10; wood→sap ×5; Fireplace stick→100 charcoal; crop growth 6×; Adv Deep Ore Scanner craft; Fridge -5000; Ice Box; +150% XP; bees; beacon stacks; ruby=uranium; wind AlwaysActive+invuln; stasis unlock; ice 0.1s; drills; solar/batteries; Olympus Li/U/Ruby; compost; pouches 12; Pete; stacks/weight/craft. Laptop: `docs/LAPTOP_SYNC.md`. **One pak only.**
