# Changelog

All notable changes to this repo and the **grok.qualityoflife_P.pak** loadout.

The playable pak is **not** stored in git (see `.gitignore`). Builds live under the game `mods` folder and copies under `backup/`.

---

## [2.13.0] — 2026-12-25

### Loadout — Week 264 schema rebuild (Skulk / Orka breeding)

- Rebased on game `data.pak` **25 Dec 2026** (Week **264** / Steam buildid **27490282** / Skulk husbandry)
- Fresh extract `_tools/data_extract_w264` → `data_extract_latest`
- Live was **DIRTY** (missing `Fertility_Serum_Orka` / `_Exotic` recipes + `AnimalCarcass_Orka_Juvenile`); post-rebuild **CLEAN**
- Vaccine III + prior QoL overlays retained; no balance changes
- LKG refreshed; `docs/LAPTOP_SYNC.md` → **v2.13.0**

Game: breedable Skulks (data name **Orka**) + fertility serum + phenotypes/bloodlines.

---

## [2.12.0] — 2026-12-18

### Loadout — Week 263 schema rebuild (Deepground Workshop Armor)

- Rebased on game `data.pak` **18 Dec 2026** (Week **263** / Steam buildid **27435392** / v3.1.1 Workshop Armor)
- Fresh extract `_tools/data_extract_w263` → `data_extract_latest`
- Live was **DIRTY** (missing `Larkwell_Armor_White_*` Deepground set static/template); post-rebuild **CLEAN**
- Vaccine III Chemistry crafts retained; QoL overlays unchanged
- LKG refreshed; `docs/LAPTOP_SYNC.md` → **v2.12.0**

Game: Deepground (ex-Larkwell White) cave Workshop armor — Cave Sickness immunity, weaker Underground debuff, less fall damage; Workshop armor unlock order relaxed; Fortified Glass counts for greenhouse; wolf collar weight capacity; Mills code shown as number; T4 armor stand repair fixes. Next week: Skulk variants/breeding.

---

## [2.11.0] — 2026-12-13

### Loadout — Chemistry Bench Vaccine III crafts

- New **Chemistry Bench** recipes (hard, themed off Medicine Bench pills → tonics):
  - `Grok_Antibiotic_Vaccine_III` → Antibiotic Vaccine III (`Meta_Antibiotic_Vaccine_Charlie`)
  - `Grok_Antipoison_Vaccine_III` → Anti-poison Vaccine III
  - `Grok_Antiparasitic_Vaccine_III` → Anti-parasitic Vaccine III
  - `Grok_Blood_Thinning_Vaccine_III` → Blood Thinning Vaccine III
- Each: **5 pills + 3 tonics + theme mats** + shared lab stack (**8 Composites, 4 Carbon Fiber, 6 Glass, 4 Platinum Ingot, 2 Volatile Substance**), **100 kJ**
- Script note: `scripts/recipe_grok_vaccine_iii.json`
- Schema still Week **262** / buildid **27305688**; LKG refreshed

---

## [2.10.0] — 2026-12-11

### Loadout — Week 262 Ursa / Penned Pals schema rebuild

- Rebased on game `data.pak` **11 Dec 2026** (Week **262** / Steam buildid **27305688** / Ursa + Penned Pals)
- Fresh extract `_tools/data_extract_w262` (303 JSON) promoted to `data_extract_latest`
- Live was **DIRTY** (90+ recipes, 120+ itemables/statics for pets, décor, heavy glass, chain link, bear cub); post-rebuild **CLEAN**
- Notable vanilla rows folded: `Captured_Juvenile_Bear`, birdhouse / fish ponds / trophies / pet bandanas & collars, `Heavy_Glass_*`, `Chain_Link_*`, faux rocks/logs, Forager/Preservation auras
- QoL overlays unchanged (Pete, BLOOM OE, bees, glass, oil 4×, Armour_Stand_T4, dehumidifier, mammoth serum, etc.)
- LKG refreshed; `docs/LAPTOP_SYNC.md` → **v2.10.0**

Game: rideable bears / Wildlife Trader Mills; Penned Pals pack (rabbits, tortoises, foxes, lizards); double XP still running in vanilla.

---

## [2.9.1] — 2026-12-08

### Loadout — Week 260–261 schema rebuild (home)

- Rebased on game `data.pak` **6 Dec 2026** (Steam buildid **27051540**; Week **260** dehumidifier + Week **261** mammoth breeding / anniversary schema)
- Fresh extract `_tools/data_extract_w261` (303 JSON) promoted to `data_extract_latest`
- Home live was still **v2.8.0** / Week 259 → **DIRTY**; post-rebuild **CLEAN**
- New / updated vanilla rows folded through:
  - `Workshop_Dehumidifier` static + template (Workshop Hydrazine dehumidifier — vanilla, no extra QoL)
  - `Fertility_Serum_Mammoth_Arctic` (+ `_Exotic` recipe) — mammoth breeding enabled
  - Mission cub-cage / animal-tracker itemables + `Mesh_Mission_Cub_Cage`, `Mount_Accessory`, `Mission_Keypad`
  - Dropped stale `Chilled_Fish_Platter` / `Fish_Roll` static+template rows
- QoL overlays unchanged (Pete, BLOOM OE, bees, glass, Workshop Repair Kit, stacks/craft/gather, oil 4×, Armour_Stand_T4, etc.)
- Keeps laptop **v2.9.0** (Week 260 / build **26861028**) in history; this home rebuild is the newer schema tip
- LKG refreshed (`backup/qol_KNOWN_GOOD_latest.zip`); `docs/LAPTOP_SYNC.md` bumped to **v2.9.1**

Game patch notes (no QoL balance change required): Workshop Hydrazine Dehumidifier; nailgun / deploy-dupe fixes; mammoth phenotypes + breeding; anniversary / UE5 announcement content in the wild.

---

## [2.9.0] — 2026-11-27

### Loadout — Week 260 schema rebuild (laptop)

- Rebased on game `data.pak` **27 Nov 2026** (Week **260** / Steam buildid **26861028** / changelog **V3.0.38.160489**)
- Fresh extract `_tools/data_extract_w260` (303 JSON, new `AI/D_CaveCreatureConfig.json`) promoted to `data_extract_latest`
- Laptop live pak was still the **25 Sep 2026** file (v1.23.2). This rebuild reapplies the full documented loadout on Week 260 vanilla. Pete rows only; obsolete vanilla names from the old Pete table (Smoker, Cobalt, Electric Motor, and similar) were not copied back
- Vanilla Week 260 rows kept: **Workshop Hydrazine Dehumidifier** (no extra QoL — Workshop Ren item, not a craft gate), **Fish Paste Lure** recipe, **Roaster**, **Armor Stand T4**, Heavy Glass / Chain Link stability left vanilla
- QoL balance unchanged from v2.8.0 (Pete, stacks/craft/gather, BLOOM OE, bees, glass, buildings, oil 4×, décor 163 @ Carpentry, scanner 10×)
- Textile and Larkwell craft counts were not in git (`rebuild.py` is local to the home PC). This pak uses:
  - Electric Textiles Bench: **8 Steel Ingot, 6 Composites, 4 Electronics, 4 Epoxy, 8 Aluminium Screw, 2 Carbon Fiber** for Patcher II, Protection Module, Explorer Backpack, Culinex Backpack, Inaris "Reaper" Sickle
  - Manufacturer Larkwell tank: **1 Oxygen Tank, 10 Composites, 8 Electronics, 6 Titanium Ingot, 4 Carbon Fiber, 8 Steel Screw**
- Backup: `backup/qol_before_20261127_162506.zip`
- Installed on the laptop at `C:\Program Files (x86)\Steam\steamapps\common\Icarus\...`
- LKG not refreshed — in-game smoke still open (teleport → stacks → craft → gather)

Game patch notes (no extra QoL balance change): Hydrazine Dehumidifier (Workshop, caveworm / cavesickness / counts as a fire); Nailgun repair/upgrade fix; deploy-item duplication fix; Fish Paste Lure alteration unlocked. Next week: 5th anniversary, Mammoth phenotypes and breeding.

---

## [2.8.0] — 2026-11-24

### Loadout — Week 259 schema rebuild + laptop handoff refresh

- Rebased on game `data.pak` **20 Nov 2026** (Week **259** / Steam buildid **26636089** / game version **v3.0.37.160033**)
- Fresh extract `_tools/data_extract_w259` (303 JSON, new `Paintings/D_PaintColours.json`) promoted to `data_extract_latest`
- Live was **DIRTY** (missing powered armor stand + Roaster rename); post-rebuild **CLEAN**
- New / renamed vanilla rows folded through:
  - `Armour_Stand_T4` static + template; recipe `Armor_Stand_T4` @ Fabricator/Manufacturer (120 Aluminium, 4 Electronics, 60 Steel Screw, 8 Composites); talent `Armor_Stand_T4`; energy `Advanced_Armor_Stand`
  - `Item_Roaster` / processing `Roaster` (replaces `Item_Smoker_T4` / `Smoker_T4`)
- QoL overlays unchanged (Pete, BLOOM OE, bees, glass, Workshop Repair Kit, stacks/craft/gather, oil 4×, etc.)
- Docs: `docs/LAPTOP_SYNC.md` rewritten as full handoff for Perryville (build steps, current version, backlog)
- LKG refreshed (`backup/qol_KNOWN_GOOD_latest.zip`)

Game patch notes (no QoL balance change required): Tier 4 powered Advanced Armor Stand (repairs stored armor ~1 durability / 2s when powered); workshop animal corpse/skin variation fixes. Next week: Hydrazine-Powered Dehumidifier (Workshop). Coming: Icarus 5-year anniversary.

---

## [2.7.0] — 2026-11-14

### Loadout — Week 258 schema rebuild

- Rebased on game `data.pak` **14 Nov 2026** (Week **258** / Steam buildid **26613838** / game version **v3.0.36.159996**)
- Fresh extract `_tools/data_extract_w258` (302 JSON) promoted to `data_extract_latest`
- Shared QoL tables were **DIRTY** vs live (missing Workshop Lantern + bear/spore rows); post-rebuild **CLEAN**
- New vanilla rows folded through: `Workshop_Lantern` (static + template, 7.5 kJ battery), `Item_Captured_Juvenile_Bear`, `AnimalCarcass_Bear_Mount`, `PlantMinion_Spore_Spores`, `Milk_Glass_Bottle_Full`, `AuraEffect_FearsomePresence` / `GrantedAura_FearsomePresence`, FeatureLevel `PenPals`
- QoL overlays unchanged (Pete, BLOOM OE, bees, glass, Workshop Repair Kit, stacks/craft/gather, oil 4×, etc.)
- LKG refreshed (`backup/qol_KNOWN_GOOD_latest.zip`)

Game patch notes (no QoL balance change required): Inaris / Workshop battery lantern (360° light); Raptor collision cleanup; boss damage numbers visible farther; Spelunking leftover cleanup; Strange Troop accepts legendary flamethrower. Next week: Advanced Armor Stand (preview).

---

## [2.6.0] — 2026-11-06

### Loadout — Week 257 schema rebuild

- Rebased on game `data.pak` **6 Nov 2026** (Week **257** / Steam buildid **26425211** / game version **v3.0.35.159586**)
- Fresh extract `_tools/data_extract_w257` (302 JSON) promoted to `data_extract_latest`
- Shared QoL tables post-diff **CLEAN**; new vanilla rows folded through: `Item_NPC_Rancher`, `Item_Fertility_Serum_Mammoth_Arctic`, `PlantMinion_Ranged_Needles`, `Rancher` processing, Workshop Lantern icon
- QoL overlays unchanged (Pete, BLOOM OE, bees, glass, Workshop Repair Kit, stacks/craft/gather, oil 4×, etc.)
- LKG refreshed (`backup/qol_KNOWN_GOOD_latest.zip`)

Game patch notes (no QoL balance change required): Spelunking mission rework (mining hut / lower ore / no Ti-Pt delivery / on-world tools); caveworm/landshark/sandworm size fixes; quest-marker and drop-pod softlock fixes. Next week: battery-powered Workshop Lantern.

---

## [2.5.0] — 2026-10-30

### Loadout — Week 256 schema rebuild

- Rebased on game `data.pak` **30 Oct 2026** (Week **256** / Steam buildid **26313227** / game version **v3.0.34.159385**)
- Vanilla pass-through preserved: Alteration Bench HP **750**, Advanced Alteration Bench HP **1500** + non-flammable; Larkwell Frag Grenade Bundle itemable; removed DNT Jungle Monkey carcass
- QoL overlays unchanged (Pete, BLOOM OE, bees, glass, Workshop Repair Kit, stacks/craft/gather, oil 4×, etc.)
- `rebuild.py` asserts Week 256 Alteration Durable rows + `Item_Meta_Frag_Larkwell_Set`
- LKG refreshed (`backup/qol_KNOWN_GOOD_latest.zip`)

Game patch notes (no QoL balance change required): tech-tree search focus, Field Guide → tech tree button, autonomous spawn density fix (floaters/bees no longer starve natural spawns), railing snap to ramps, bestiary point pass for some bosses. Next week: Spelunking mission rework.

---

## [2.4.13] — 2026-10-28

### Loadout — Workshop Repair Kit @ Manufacturer

- `Grok_Workshop_Repair_Kit` → `Meta_Repair_Item` (Workshop Repair Kit)
- Bench: **Manufacturer**
- Cost: 10 Steel Ingot, 6 Composites, 8 Electronics, 8 Epoxy, 16 Aluminium Screw, 4 Carbon Fiber
- LKG refreshed

---

## [2.4.12] — 2026-10-27

### Loadout — Organic Extractor BLOOM

- OE `GenerationRate` **5,000,000** + `GenerationRatio` **100**; fuel flow **5,000,000**
- Natural Oil Refiner gen/fuel **10,000,000**
- Fiber/meat/plants/seed path **UnitsProvided 100,000,000** each
- Energy still **1500**; pickup/redeploy Extractor after restart if UI still shows +500/min
- LKG refreshed

---

## [2.4.11] — 2026-10-27

### Loadout — Organic Extractor compost-tier overproduce

- Yields: meat/plants/fiber **500,000** biofuel each; Seed_Oil path **1,000,000** (vs compost QoL 1000/craft)
- Accepts **Fiber, Stick, Wood, Wheat, Guano** + all edible meats
- OE gen/fuel **50,000**; Natural Oil Refiner **100,000**; energy stays **1500**
- LKG refreshed

---

## [2.4.10] — 2026-10-27

### Loadout — Queen Bee breeding immortality

- `Queen_Bee` `Max_Durability` **100 → 2_000_000_000** (Breeding Center no longer kills the queen after ~10 workers)
- Fuel `UnitsProvided` stays **×10,000** (already live)
- Worker spawn interval unchanged (~**0.05/min** / ~20 min — BP-locked; 10 min not available via JSON)
- LKG refreshed

---

## [2.4.9] — 2026-10-26

### Loadout — Reinforced Glass matches Concrete toughness

- `Tempered_Glass_Building` HP **2500 → 4000** (= `Concrete_Building`)
- `Glass_Tempered` stability → Concrete_General + **BuildingTier 8**
- `Glass_Door_Reinforced` → `Deployable_1500` (= Concrete Door); window stays 1000 (already > Concrete Window)
- LKG refreshed

---

## [2.4.8] — 2026-10-23

### Loadout — Organic Extractor accepts all edible meats @ 9000

- Allow-list: raw / cooked / dried / smoked meat types (not pie/stew/lure/attachments)
- Each points at `Spoiled_Meat` transmute (**9000** biofuel)
- Seed_Oil + Spoiled_Plants still accepted
- LKG refreshed

---

## [2.4.7] — 2026-10-23

### Loadout — Spoiled meat 10× yield; revert OE energy

- `Spoiled_Meat` `UnitsProvided` **900 → 9000** (10× biofuel per meat; global transmutable)
- `Organic_Extractor` energy **5000 → 1500** (energy test halved pulse to ~1475)
- Gen/fuel 5000 + Natural Refiner 10000 unchanged
- LKG refreshed

---

## [2.4.6] — 2026-10-23

### Loadout — Organic Extractor energy 5000 (throughput test)

- `Organic_Extractor` `D_Energy` `ResourceFlowRate` **1500 → 5000** (test if energy capped ~486/s pulse)
- Prior fuel/gen 5000 + Natural Refiner 10000 unchanged; no `D_RefinedOil` NR row
- LKG refreshed
- **Superseded:** energy reverted in 2.4.7

---

## [2.4.5] — 2026-10-23

### Loadout — Organic fuel flows 5000 / Natural Refiner 10000

- `Organic_Extractor` fuel `ResourceFlowRate` **→ 5000** (was default 1000 UI ceiling) + `GenerationRate` **5000**
- `Natural_Oil_Refiner` fuel ingest + `GenerationRate` **→ 10000**
- Energy gauges and `D_RefinedOil` left vanilla (no fake NR row)
- LKG refreshed

---

## [2.4.4] — 2026-10-23

### Loadout — Organic Extractor 10× biofuel (extractor-only)

- `Organic_Extractor` `GenerationRate` **500 → 5000** only
- Natural Oil Refiner, energy/fuel flows, `D_RefinedOil`, and barrel slots left **vanilla** (avoids 2.4.x tank-fill break)
- LKG refreshed

---

## [2.4.3] — 2026-10-23

### Loadout — Revert organic oil chain to vanilla

- Organic Extractor + Natural Oil Refiner rates/flows restored to **vanilla** (needles/tank fill broken by QoL overrides)
- Removed non-vanilla `Natural_Oil_Refiner` row from `D_RefinedOil`
- Oil refiner storage slots back to **5**
- Pump Jack + Crude Oil Refiner **4×** unchanged
- LKG refreshed

---

## [2.4.2] — 2026-10-23

### Loadout — Fix Organic Extractor 1500 energy cap

- Root cause of “refiner only producing 1500”: `Organic_Extractor` `D_Energy` `ResourceFlowRate` was still vanilla **1500**
- `Organic_Extractor` energy + fuel flow **→ 5000** (match GenerationRate)
- `Natural_Oil_Refiner` `GenerationRate` **→ 10000** (was default 1000; converts biofuel→oil for 2 extractors)
- Fuel/refined/energy flows stay **10000**; slots stay **25**
- LKG refreshed
- **Superseded by 2.4.3 revert**

---

## [2.4.1] — 2026-10-23

### Loadout — Natural Refiner matched to 2 Organic Extractors

- `Natural_Oil_Refiner` fuel / refined / energy flow **20000 → 10000** (equals 2 × Organic Extractor 5000)
- Extractor 10× and 25 storage slots unchanged from v2.4.0
- LKG refreshed

---

## [2.4.0] — 2026-10-23

### Loadout — Organic oil chain speed + Natural Refiner slots

- `Organic_Extractor` `GenerationRate` **500 → 5000** (10× biofuel)
- `Natural_Oil_Refiner` biofuel ingest / refined output / energy flow **1000 → 20000** (20×; retuned in 2.4.1)
- Natural Oil Refiner storage **5 → 25** slots (shared `Crude_Oil_Refiner` inventory row; crude refiner gets 25 too)
- LKG refreshed

---

## [2.3.1] — 2026-10-23

### Loadout — Larkwell Martinez Oxygen Tank at Manufacturer

- `Grok_Larkwell_Oxygen_Tank` → Larkwell Martinez Oxygen Tank (T5 mats; upgrades from Oxygen Tank)
- Stripped NewFrontiers feature gate on item template
- LKG refreshed

---

## [2.3.0] — 2026-10-23

### Loadout — Workshop gear at Electric Textiles Bench

- New `Electric_Armor_Bench` crafts (T4 mats, no workshop/DLC gates):
  - `Grok_Patcher_II_Module` → Patcher II
  - `Grok_Protection_Module` → Protection Module (stripped NewFrontiers on item)
  - `Grok_Explorer_Backpack` → Explorer Backpack
  - `Grok_Culinex_Backpack` → Culinex Backpack
  - `Grok_Inaris_Reaper_Sickle` → Inaris "Reaper" Sickle
- LKG refreshed

---

## [2.2.0] — 2026-10-22

### Loadout — Week 255 schema rebuild

- Rebased on game `data.pak` **22 Oct 2026** (Week **255** / Steam buildid **26134651**)
- Picks up **Rifle Turret** (`Turret_Rifle_Precision`), **Coconut Fish Curry**, fish food set, bandage poultice, new XP/skin events, Armor Stand T4, etc.
- Vanilla removed `Item_Crab_Head` / explosive sniper workshop bundle rows — assert updated
- Re-applied full QoL stack (décor@Carpentry 163, buildings 400k/tier8, oil 4000, drills, Pete, scanner 10×, …)
- LKG refreshed

---

## [2.1.0] — 2026-10-16

### Loadout — Décor DLC packs unlocked at Carpentry Bench

- Unlocked **163** pack recipes (no DLC session / talent / feature gates): `Decorations_Pack_1`, `Art_Deco_Pack`, `Industrial_Furniture_Pack`, `Creature_Comforts`, `Homestead`
- All forced to **Carpentry Bench** / T4 only (geodes, furniture, paintings, homestead décor, creature comforts)
- Stripped FeatureLevel on pack ItemTemplate outputs; removed `Grok_Gilded_Framed_Painting` (vanilla paintings unlocked)
- Skipped mission recipes; left normal talent-only progression alone
- LKG refreshed

---

## [2.0.0] — 2026-10-16

### Release — current live QoL loadout (major)

Major tag for the single-pak loadout as of this date. Includes:

- Week 252 schema base; Pete; stacks/weight/craft; scanner 10×; Pump Jack/refiner 4000; oil+bio drills +100; cool buildings 400k HP + BuildingTier 8; Deep Freeze 50; Gustav at Crafting Bench; Gilded Framed Painting unlocked without Decorations DLC; Elysium ores; farm/XP/ice/drills/power QoL

No new balance change in this tag — version bump of the known-good live pack.

---

## [1.25.5] — 2026-10-16

### Loadout — Gilded Framed Painting without Interior Decorations DLC

- New `Grok_Gilded_Framed_Painting` (no `Decorations_Pack_1` / talent / Galileo gates)
- Craft at **Manufacturer** / Fabricator / Carpentry → `Painting_Gold_Wood`
- QoL costs: **25 Refined Wood, 2 Refined Gold, 5 Fiber, 2 Paints**
- Stripped Galileo from `Painting_Gold_Wood` ItemTemplate
- LKG refreshed

---

## [1.25.4] — 2026-10-16

### Loadout — Gilded Framed Painting at Manufacturer

- `Painting_Gold_Wood` recipe sets: **+Fabricator +Manufacturer** (still Carpentry Bench)
- Same inputs: Refined Wood / Refined Gold / Fiber / Paints
- LKG refreshed

---

## [1.25.3] — 2026-10-15

### Loadout — Cool building mats = concrete-class storms + 100× HP

- `Max_Durability` **400,000** (100× concrete 4000) on: Stone Brick, Clay Brick, Scoria, Scoria Brick, Aluminium (`Iron_Building`), Limestone, Stone
- `BuildingTier` **8** + concrete stability stats on `Stone_*`, `Clay_Brick_*`, `Iron_*` (Limestone already used `Concrete_General`)
- Aesthetic materials no longer lose to concrete on storms / integrity
- LKG refreshed

---

## [1.25.2] — 2026-10-14

### Loadout — Craft Gustav S5 Envirosuit at Crafting Bench

- New recipe `Grok_Gustav_Envirosuit` → **Xigo "Gustav" S5 Envirosuit** (`Envirosuit_Tier4`)
- **Crafting Bench** (also Machining / Fabricator / Manufacturer): **40 Leather, 40 Fiber, 20 Fur, 12 Bone, 8 Rope**
- Crafting-Bench-tier mats only (no electronics / alloys)
- LKG refreshed

---

## [1.25.1] — 2026-10-08

### Loadout — Deep Freeze 50 slots

- `Deep_Freeze` `StartingSlots` **24 → 50** (`D_InventoryInfo`)
- LKG refreshed

---

## [1.25.0] — 2026-10-05

### Loadout — Week 252 schema rebuild

- Rebased on game `data.pak` **1 Oct 2026** (Week **252** / Steam buildid **25621870** / changelog **3.0.30.158174**)
- Picks up vanilla gaps vs prior Sep extract: **Sandhorn Horn** (`Flightless_Tank_Horn` + `Resin_Flightless_Tank_Horn` → 300 Organic Resin), `CreatureBait_Kiwi` / `Creature_Bait_Kiwi`, `Prop_Glass_Display_Cabinet`, `AntiRadiation_Tonic`, settlement meshables, `MineLead` XP; drops removed vanilla `Electric_Motor` / `Cobalt_Ore` static rows
- Crop water/fertilize base XP now vanilla **150** (was 100) → with QoL ×2.5 → **375** granted
- Re-applied full QoL stack: Pete, scanner 10×, Pump Jack/refiner **4000**, oil+bio drills **+100**, electric **+166**, Elysium ores, farm 6×, ice 0.1s, stacks/craft/etc.
- Field Guide subcategory work is vanilla-only (no QoL table change)
- LKG refreshed

---

## [1.24.3] — 2026-09-29

### Loadout — Oil Deep-Mining Drill speed = biofuel

- `Deep_Mining_Drill_Oil` `BaseDeepMiningDrillSpeed_+%` **50 → 100** (same QoL as biofuel deep drill)
- Fuel `Deep_Mining_Oil_Drill` `GenerationRatio` left **0.75** vanilla; inventory slots unchanged
- LKG refreshed

---

## [1.24.2] — 2026-09-29

### Loadout — Oil 4× (4-well area): jack + refiner

- Root cause of slow barrels: jack at 1000 still hit the **refiner’s vanilla 1000** crude/refined/energy flow ceiling
- `Pump_Jack` `GenerationRate` **1000 → 4000**, `GenerationRatio` **1.0** (~4k power ≈ 4 wells)
- Added `D_CrudeOil` + `D_RefinedOil`; `Crude_Oil_Refiner` `ResourceFlowRate` **4000** (intake + barrel fill)
- `D_Energy` `Crude_Oil_Refiner` `ResourceFlowRate` **4000**
- LKG refreshed

---

## [1.24.1] — 2026-09-29

### Loadout — Pump Jack one-jack = one refinery

- `Pump_Jack` in `D_Generator`: `GenerationRate` **200 → 1000**, `GenerationRatio` **0.2 → 1.0**
- One Pump Jack fully feeds one Crude Oil Refiner (vanilla needed ~5); power draw stays ~**1000**
- Rebuild overlay keeps the same values on schema rebuilds
- LKG refreshed

---

## [1.24.0] — 2026-09-29

### Release — Deep Ore Scanner 10× range (minor)

- Formal minor tag for the live single-pak loadout that includes **Deep Ore Scanner 10× range**
- `BP_ActionableBehaviour_Scanner_DeepOre` `MaxScanningRange` **300 m → 3000 m** (basic + Advanced inherit)
- Assets under `assets/scanner_range/`; rebuild copies them into `grok.qualityoflife_P.pak`
- Schema base: **25 Sep 2026** build **25494131** (from 1.23.2) plus Elysium cave ores and prior QoL
- One pak only; third-party research under `Extracted Mods/` stays local (gitignored)
- LKG: `backup/qol_KNOWN_GOOD_latest.zip`

---

## [1.23.3] — 2026-09-29

### Loadout — Deep Ore Scanner range 10×

- Baked into **our** pak only: `BP_ActionableBehaviour_Scanner_DeepOre` `MaxScanningRange` **300 m → 3000 m**
- Applies to basic **and Advanced** deep ore scanners (Advanced inherits base BP)
- Assets under `assets/scanner_range/`; rebuild copies them in
- No third-party paks
- LKG refreshed

---

## [1.23.2] — 2026-09-25

### Loadout — Sep 25 schema rebase (laptop)

- Rebased live grok pak on game `data.pak` **25 Sep 2026** (Steam buildid **25494131**)
- Picks up vanilla rows the 17 Sep home pak lacked: `Electric_Seed_Extractor`, `Creature_Bait_Kiwi`, plus new item/mesh/modifier/consumable rows
- Applied **v1.23.1** Elysium cave/gorge/geothermal U **20** / Li **20** / Ruby **20** / Clay **100** (was incomplete on the 17 Sep binary)
- Pete recipe/item/assets kept; portable beacons still `MaxStack` 100
- Prod: Perryville `mods\grok.qualityoflife_P.pak` only

---

## [1.23.1] — 2026-09-23

### Loadout — Elysium caves full QoL ores

- All Elysium **caves / gorge / geothermal pools**: Uranium (`Metal_Dense`) **20**, Lithium **20**, Ruby **20**, Clay **100** (Olympus baseline)
- Was incomplete (many caves missing U/Li/ruby; clay-only in places)
- New Elysium OW: hunt unexplored caves for voxels
- LKG refreshed

---

## [1.23.0] — 2026-09-22

### Loadout — Week 250 schema rebuild (Electric Seed Extractor)

- Rebased on game `data.pak` **Sep 22** (Week **250** / Steam buildid **25290513**)
- Closes gaps: `Electric_Seed_Extractor`, `Item_Workshop_Lantern`, settlement meshables, Meta seed consumables, etc.
- Re-applied full QoL stack (Pete, clay caves, XP 2.5×, farm 6×, Ice Box/Fridge, ruby=U, Adv scanner, Fireplace charcoal, Windmill queue 10, sap ×5, …)
- LKG refreshed

---

## [1.22.5] — 2026-09-13

### Loadout — Clay in every cave (5× uranium)

- Added `Clay_Ore_Dense` voxel (`ResourceType: Clay`) — Homestead clay without swamp map lock
- Injected into **24** cave/abyss/gorge regions at **5× Metal_Dense (uranium)** weight (Olympus caves **100** vs U/ruby **20**)
- Pickaxe cave clay on Olympus / Styx / Prometheus / Elysium / Arkadia cave systems
- Does not spawn swamp sledgehammer clay cubes (those stay map props)
- LKG refreshed

---

## [1.22.4] — 2026-09-13

### Loadout — Windmill queue 10; wood→sap ×5

- `Windmill` `QueueSize` **5 → 10**
- `Tree_Sap_Wood`: **1 Wood → 5 Tree Sap** (was 2; Material Processor + Mortar & Pestle)
- LKG refreshed

---

## [1.22.3] — 2026-09-12

### Loadout — Fireplace stick→charcoal; revert Potbelly 100×

- **Reverted** Potbelly `GenerationRate` to vanilla **2500** (100× fuel burn did not speed charcoal byproduct)
- New recipe `Grok_Fireplace_Stick_Charcoal`: **1 Stick → 100 Charcoal** on **Campfire** recipe set (powers **Fireplace**; campfires see it too — no Fireplace-only set in data)
- RequiredMillijoules **100**; tracked in `scripts/recipe_grok_fireplace_stick_charcoal.json`
- LKG refreshed

---

## [1.22.2] — 2026-09-12

### Loadout — Potbelly Stove 100× fuel burn (reverted in 1.22.3)

- Attempted `GenerationRate` 250000 — **no visible charcoal rate change** (fuel burn demand-capped); rolled back

---

## [1.22.1] — 2026-09-12

### Loadout — crop growth +500% (6×)

- Added `Farming/D_FarmingGrowthStates.json`: all `TimeToNextState` ÷ **6** (+500% growth speed)
- Corn ~60 min → **~10 min**; wheat ~30 min → **~5 min** (base; plot/water bonuses still stack)
- Homestead/Mendel farming wait cut for restart play
- LKG refreshed

---

## [1.22.0] — 2026-09-11

### Loadout — Week 249 schema rebuild (Inaris Powerbank)

- Rebased on game `data.pak` **Sep 10 ~17:15** (Week **249** / Steam buildid **25226979**)
- Closes shared-table gaps: `Meta_Powerbank`, `Item_Crab_Head`, Ground Dragon XP/meshes, tame Conifer Wolf carcass, alloy/ore meshes, etc.
- Re-applied full QoL stack (Pete, stacks/weight, craft 50%, XP 2.5×, Ice Box/Fridge, ruby=uranium, Adv scanner 3 benches, bees, drills, …)
- LKG refreshed

---

## [1.21.9] — 2026-09-10

### Loadout — Adv scanner on Fab/Manufacturer + laptop sync docs

- `Grok_Advanced_Deep_Ore_Scanner` RecipeSets: **Machining_Bench + Fabricator + Manufacturer**
- Tracked: `docs/ADVANCED_DEEP_ORE_SCANNER.md`, `docs/LAPTOP_SYNC.md`, `scripts/recipe_*.json`, `scripts/ensure_adv_deep_ore_scanner.py`
- After `git pull` on laptop, tell Grok: **update to latest changes** (see `docs/LAPTOP_SYNC.md`)
- LKG refreshed

---

## [1.21.8] — 2026-09-10

### Loadout — Advanced Deep Ore Scanner at Machining Bench

- New recipe `Grok_Advanced_Deep_Ore_Scanner` → outputs workshop **`Meta_Scanner_DeepOre`** (Advanced Deep Mining Ore Scanner)
- Bench: **Machining Bench** only (extended to Fab/Manufacturer in 1.21.9); no talent/Ren gate
- Cost (QoL 50% already applied): Aluminium 4, Electronics 4, Gold Wire 10, Steel Screw 10, Copper Wire 20, Glass 2; 5000 mJ
- Same item/BP as orbital Advanced scanner (ore-type toggle)
- LKG refreshed

---

## [1.21.7] — 2026-09-10

### Loadout — electric fridge spoil buff

- `Refrigerator_Spoil_Rate` `BaseInventorySpoilRate_+%` **-1000 → -5000** (**5×** QoL Ice Box at -2500)
- Ice Box values unchanged (rate 0.1 / spoil -2500)
- LKG refreshed

---

## [1.21.6] — 2026-09-10

### Loadout — Ice Box efficiency

- `Ice_Box` generator `GenerationRate` **1 → 0.1** (~**10×** ice fuel duration; Ice Box only)
- `IceBox_Spoil_Rate` `BaseInventorySpoilRate_+%` **-500 → -2500** (~**5×** longer food preserve vs prior icebox; approximate)
- Added full `D_ModifierStates` to the pak for the spoil modifier
- LKG refreshed

---

## [1.21.5] — 2026-09-09

### Loadout — +150% experience (2.5×)

- `D_ExperienceEvents`: all nonzero `ExperienceGranted` values ×**2.5** (+150% XP)
- `D_Experience` trait overrides: nonzero `GainedExperience` ×**2.5**
- Intent: 5th character start-over — cut re-grind, keep early helplessness
- Examples: ChopTree 100→250, MineStone 30→75, Easy_Mission 5000→12500
- LKG refreshed

---

## [1.21.4] — 2026-09-08

### Loadout — revert oil barrel backpack experiment

- Restored `Mesh_Oil_Barrel` to **vanilla** (`EquipBackMesh` + `EquipBackActor` / dedicated back slot)
- 1.21.3 backpack attempt failed in-game; rolled back
- LKG refreshed

---

## [1.21.3] — 2026-09-08

### Loadout — oil barrel in backpack (reverted in 1.21.4)

- Attempted: remove `EquipBackMesh` / `EquipBackActor` so Oil Barrel uses backpack inventory
- **Failed in play** — do not reapply without a different approach

---

## [1.21.2] — 2026-09-07

### Loadout — portable beacons stack again

- `Item_Portable_Beacon`: `MaxStack` **100**, `Weight` **0** (laanp Pete w248 parity; laptop behavior)
- Home Week 248 rebuild had left vanilla non-stacking beacons; fixed and locked into `rebuild.py`
- Pete teleport remote unchanged
- LKG refreshed: `backup/qol_KNOWN_GOOD_latest.zip`

---

## [1.21.1] — 2026-09-04

### Loadout — ruby parity with uranium

- `Ruby_Ore_Dense` weight now **equals `Metal_Dense`** in every distribution region that spawns uranium dense nodes (11 regions): Olympus Arctic/Desert/Conifer **20**, plus Prometheus cave clusters and Elysium Tundra Gorge
- Olympus Arctic ruby **3 → 20**; Desert/Conifer gained ruby **20** (were missing)
- Intent: stop buying rubies from orbit — same rarity footprint as uranium nodes
- Existing worlds may need Deep Cycler / new cave voxels to see new ruby pockets

---

## [1.21.0] — 2026-09-04

### Loadout — post Week 248 schema rebuild

- Rebased on game `data.pak` **Sep 3** (Week **248** / Scoria deep veins + new creatures era; Steam buildid **25030066**)
- Closes gaps from Week 248 shared tables:
  - `Item_Carcass_Axolotl`, `Item_Carcass_Crawler`, `Item_Carcass_Giant_Beetle`, `Item_Carcass_Plant_Minion_Elite`, `Item_Giant_Beetle_Head`
  - `Mesh_Carcass_Axolotl`, `Mesh_Carcass_Crawler`, `Mesh_Carcass_Giant_Beetle`, `Mesh_Carcass_Plant_Minion_Elite`
- Vanilla also dropped `Tropical_Bird` AI row; QoL no longer needs those carcass extras from Week 247
- Re-applied full QoL stack (Pete, stacks/weight, craft 50%, drills, ice 0.1s, wind AlwaysActive+invuln, stasis unlock, bees ×10,000, pouches, voxels, compost, etc.)
- Scoria deep-vein deposits remain vanilla cycle (**40s** `MiningTimeSeconds`) — no Ice_Borer-style override
- Zero missing rows on shared full tables after rebuild; LKG pending in-game smoke

---

## [1.20.0] — 2026-08-31

### Loadout — immortal queens and workers

- `D_Transmutable` **Queen_Bee**: `UnitsProvided` **3,600,000,000** (×10,000 vanilla / ×100 prior QoL)
- `D_Transmutable` **Bee** (workers): `UnitsProvided` **1,800,000,000** (×10,000 vanilla)
- Practical immortality for hive fuel/breeding life; breed *rate* unchanged (still BP 0.05/min)
- LKG refreshed

---

## [1.19.0] — 2026-08-30

### Loadout — post Week 247 schema rebuild (Slinker)

- Rebased on game build **24941209** / `data.pak` **Aug 30** (Week **247** Slinker saddles era)
- Closes gaps from Week 247: `Item_Carcass_Tropical_Bird`, `Item_Tropical_Bird_Head`, `Mesh_Carcass_Tropical_Bird`
- Re-applied full QoL stack (Pete, stacks/weight, craft, drills, ice 0.1s, wind AlwaysActive+invuln, stasis unlock, queen ×100, pouches, voxels, compost, etc.)
- AgentKush EXMOD candidates reviewed and **rejected** (NVG / Survival Attachments / Solar Workshop) under no-risk policy — not merged
- Zero missing rows on shared full tables after rebuild; LKG refreshed

---

## [1.18.0] — 2026-08-30

### Loadout — post Week 246 schema rebuild

- Game `data.pak` refreshed (**Aug 21** / Week **246** Metal Weapon Rack era; build beyond our Aug 15 extract)
- Full-table QoL rebased on latest vanilla so shared overrides no longer hide new rows
- Newly present (examples): **`Weapon_Rack_T3` / `T3_Weapon_Rack_Single`**, `AnimalCarcass_Orka_Mount`, jungle/centipede/slinker carcass itemables+meshes, Kiwi bait/itemable rows
- Re-applied: Pete, stacks/weight, craft 50%, gather 2×, dig 2×, drills, ice 0.1s, wind AlwaysActive+invuln, stasis FocusLock strip, queen ×100, pouches 12, voxels, compost, armor/food/saddles overlays
- Zero missing-from-mod rows on recipes / ItemsStatic / ItemTemplate / Itemable / Meshable after rebuild
- LKG refreshed

---

## [1.17.0] — 2026-08-18

### Loadout — uninterrupted wind power

- `Wind_Turbine`: `IsInvulnerable_? = 1` (no storm/overproduction durability loss)
- Keeps existing `WindTurbine` `AlwaysActive` (already in pack)
- Together: continuous wind power without babysitting repairs
- LKG refreshed after install

---

## [1.16.0] — 2026-08-17

### Loadout — stasis bag no hotbar lock

- Removed `Traits.Equippable.FocusLock` from **10 full stasis bag** items (body-in-bag variants only)
- Allows hotbar **1–0** (e.g. Pete teleporter) while carrying a full stasis bag on **G**
- Animal carcass FocusLock **unchanged**
- LKG refreshed after install

---

## [1.15.0] — 2026-08-16

### Loadout — Super Cooled Ice turbo (sub-second cycle)

- `Super_Cooled_Ice` + `Frozen_Wood` `MiningTimeSeconds`: **1 → 0.1** (~**300×** vs vanilla 30s; ~**600/min** if one unit per cycle)
- Still uses deposit cycle (not drill speed %); Pete-safe full `D_OreDeposit` table
- LKG refreshed after install

---

## [1.14.0] — 2026-08-16

### Loadout — Super Cooled Ice actually faster (real lever)

- **v1.13 failed:** `BaseDeepMiningDrillSpeed_+%` on `Ice_Borer` does **not** change ice yield (still ~2.1/min)
- Real control is `D_OreDeposit` **`MiningTimeSeconds`**:
  - `Super_Cooled_Ice`: **30 → 1** (~30×, ~2/min → ~60/min)
  - `Frozen_Wood`: **30 → 1** (same borer path)
- Full `D_OreDeposit` table added to the pak (only those two rows edited)
- Ice borer still keeps +100 speed stat (harmless); fuel generator unchanged

---

## [1.13.0] — 2026-08-16

### Loadout — ice borer drill-speed attempt (ineffective)

- `Ice_Borer`: `BaseDeepMiningDrillSpeed_+%` **+100** — **did not** raise Super Cooled Ice/min
- Superseded by **v1.14.0** deposit cycle fix

---

## [1.12.0] — 2026-08-15

### Loadout — post-patch schema rebuild

- Game **data.pak** rebuilt after Thursday patch (build `24684690`, ~2026-08-13 evening)
- Full-table QoL tables rebased on post-patch vanilla (not pre-patch live)
- Fixes broken fishing kit icons / missing poles from rod renames:
  - `Item_Carbon_Rod` → **`Item_Carbon_Fishing_Rod`** (with icon)
  - `Item_RadBoss_Rod` → **`Item_RadBoss_Fishing_Rod`**
  - meshes `Mesh_Carbon_Fishing_Rod`, `Mesh_Radboss_Fishing_Rod`
  - recipe + items static **`Carbon_Fishing_Rod`**
- Also picks up other patch rows that stale tables dropped (roast foods, fertility serum, etc.)
- Re-applied: Pete, stacks/weight, craft 50%, gather 2×, dig 2×, drills 2×, energy, voxels, pouches 12, queen bee ×100, armor/food/saddles overlays

---

## [1.11.0] — 2026-08-09

### Loadout — revert action hold time

- Removed `D_CharacterStartingStats.json` (undo **BaseActionHoldTime −50%**)
- That change sped **repair** holds, **not** world pickup
- All other QoL unchanged; LKG refreshed

---

## [1.10.0] — 2026-08-09

### Loadout — faster hold / pickup (reverted in 1.11.0)

- Added `D_CharacterStartingStats.json` with **BaseActionHoldTime_+% = -50**
- Observed: repair holds faster; world pickup unchanged → **rolled back**

---

## [1.9.0] — 2026-08-09

### Loadout — small pouches 2× slots

- `D_InventoryInfo` **`Pouch_Generic`**: `StartingSlots` **6 → 12**
- Applies to **Small Pouch** and **Small Red / Green / Blue** (shared inventory row)
- Itemable descriptions updated to say “12 slot”
- Waterwheel inventory edit preserved; Pete verified; LKG refreshed

---

## [1.8.0] — 2026-08-03

### Full table rebuild from current `data.pak`

- Rebuilt shared full tables from **live game `data.pak`**, then re-applied QoL layers
- **Single Barrel Launcher** present: `Item_Launcher_T2` + `T2_Launcher` recipe (tech tree icons)
- Pete teleport recipe/item/assets preserved
- Re-applied: stacks/weight, craft ~50% cost/speed, compost turbo ×10, tool 2×, dig 2×, drills +100/+166, solar/wind AlwaysActive, batteries 2×, wood fuel, armour 2×, food/saddles overlays, waterwheel, Waste Not + Olympus ores
- LKG refreshed

---

## [1.7.0] — 2026-07-25

### Checkpoint

- Tag current documented loadout line (through compost turbo **v1.6.0** / Olympus ores **v1.5.0** / power **v1.4.0** / drill recovery **v1.3.0**)
- `.gitignore`: ignore `examples/`
- **Known follow-up (done in 1.8.0):** rebuild full shared tables from current `data.pak` for **Single Barrel Launcher**

---

## [1.6.0] — 2026-07-25

### Loadout — composter biofuel turbo

- All **Composter** set biofuel recipes (`Biofuel1`–`10`, `Seed_Biofuel`):
  - **Biofuel output ×10** (`ResourceOutputs.RequiredUnits`)
  - **Input counts ÷4** (minimum 1) — stacks with prior craft-cost reductions
- Affects electric + standard metal composters (same recipe set); wood compost fertilizer recipes untouched
- Pete recipe preserved

---

## [1.5.0] — 2026-07-24

### Loadout — Olympus ores (Li / U / Ruby)

- Merged `olympus_ore_overhaul` into single pak:
  - **`Metal_Dense` → `Uranium_Raw`** (Waste Not exotic secondary kept)
  - Cave weights: **Lithium_Ore_Dense** (Arctic/Desert/Conifer), **Ruby_Ore_Dense** (Arctic only), **Metal_Dense** spawn weight in those caves
- New table path: **`D_VoxelDistributionRegion`**
- Built pak ready under `backup/grok.qualityoflife_P.pak` (install when game unlocked)

### Docs

- README Olympus ore section

---

## [1.4.0] — 2026-07-22

### Loadout (prod pak) — power QoL

- **`D_Energy.json`** added (current vanilla base + edits):
  - **SolarPanel** + **WindTurbine**: `AlwaysActive: true` (Unlimited Energy–style; night/no-wind production intent)
  - **Battery** flow **1500 → 3000**; **Battery_T4** **10000 → 20000** (2× charge/throughput)
- Pete and prior QoL paths unchanged
- LKG refreshed

### Docs

- README power section + feature rows; conflict table includes `D_Energy`

---

## [1.3.0] — 2026-07-20

### Loadout (prod pak) — deep mining recovery

- Reset deep drill **speed from vanilla originals** only:
  - Biofuel: **+100%** (2× bare production)
  - Electric: **+166%** (2× original effective vs +33%)
- Biofuel deep drill **`GenerationRatio` restored to vanilla 0.75** (undid 0.375 fuel cut that correlated with empty tanks / no ore)
- Oil drill, power generators, wood-fuel rows, Pete: unchanged
- LKG refreshed from this prod build

### Docs

- README deep-mining table matches recovery values
- Note: fuel-efficiency experiments deferred until 2× ore is verified in-game

---

## [1.2.0] — 2026-07-17

### Loadout (prod pak)

- Deep mining experiments (middle band / fuel cuts) — **superseded by 1.3.0**
- Docs process: README loadout, AGENTS → README for numbers, LKG pointer

---

## [1.1.0] — 2026-07-15

### Loadout

- Folded **laanp NoWaterWheelJunk** (`D_InventoryInfo` — water wheels no junk)
- Documented single-pak merge of Pete + stacks/weight + craft QoL + tools 2× + dig 2× + Waste Not + Deyvid QoL

### Docs / repo

- README loadout + conflict history
- Ignore `paks/`, mod binaries, `backup/`, `_tools/`

---

## [1.0.0] — 2026-07-14

### Repo

- Initial **AGENTS.md** defaults: single pak, Pete first, backups only in `backup/`, smoke test order
- `exmod_to_pak.py` helper
- `.gitignore` for mod packages and local tooling

### Loadout (established by this point)

- Single `grok.qualityoflife_P.pak` replacing multi-pak stack
- Pete teleport preserved on shared tables
- 2× gather tools, shovel dig rewards, stacks/weight, craft cost/speed, armor/food/saddles/wood fuel, Waste Not
