This page documents the `Eggs` YAML format used by **Of Taming and Breeding (OTAB)**.

One YAML file corresponds to **one egg prefab**.  
The filename (without `.yml`) must match the egg prefab name.  

Example:  

```
Data/MyWorld/Eggs/GiraffeEgg.yml
```

---

## YAML Structure

```yml
Clone:
  From:
  Name:
  Description:
  ItemType:
  Scale:
  Weight:
  Teleportable:
  CustomIconName:
  ItemTintRgb:
  ParticlesTintRgb:
  LightsTintRgb:
  LightsScale:
  DisableParticles:
Components:
  Item:
  Floating:
  EggGrow:
Item:
  MaxStackSize:
  MaxQuality:
  ScaleByQuality:
  ScaleWeightByQuality:
Floating:
  WaterLevelOffset:
EggGrow:
  GrowTime:
  UpdateInterval:
  RequireNearbyFire:
  RequireUnderRoof:
  RequireCoverPercentige:
  RequireAnyBiome:
    - <Biome>
  RequireLiquid:
  RequireLiquidDepth:
  RequireGlobalKeys:
  Grown:
    - Prefab:
      Weight:
      Tamed:
      ShowHatchEffect:
```

All sections are optional.  
Behavior depends on the `Components` configuration.  

---

## Clone

```yml
Clone:
  From:
  Name:
  Description:
  ItemType:
  Scale:
  Weight:
  Teleportable:
  CustomIconName:
  ItemTintRgb:
  ParticlesTintRgb:
  LightsTintRgb:
  LightsScale:
  DisableParticles:
```

If the egg prefab **does not exist**, OTAB can create it by cloning an existing item prefab.  
If the prefab already exists, `Clone` is ignored.  

### Fields

| Field                  | Type   | Default | Required | Description                                                                 |
|------------------------|--------|---------|----------|-----------------------------------------------------------------------------|
| `From`                 | string | —       | yes      | Prefab to clone from.                                                       |
| `Name`                 | string | null    | no       | Item name (localization key allowed).                                       |
| `Description`          | string | null    | no       | Item description (localization key allowed).                                |
| `ItemType`             | string | null    | no       | Valheim item type (string enum, e.g. `Misc`, `Consumable`).                 |
| `Scale`                | float  | 1       | no       | Scale of the cloned prefab.                                                 |
| `Weight`               | float  | 1.0     | no       | Item weight.                                                                |
| `Teleportable`         | bool   | true    | no       | Whether the item can be teleported.                                         |
| `CustomIconName`       | string | null    | no       | File name of a custom icon located in the Icons directory (without file extension). |
| `ItemTintRgb`          | string | null    | no       | RGB tint applied to the item model and icon.                                |
| `ParticlesTintRgb`     | string | null    | no       | RGB tint applied to particle systems.                                       |
| `LightsTintRgb`        | string | null    | no       | RGB tint applied to light components.                                       |
| `LightsScale`          | float  | 1.0     | no       | Multiplier for light range (`0` disables lights).                           |
| `DisableParticles`     | bool   | false   | no       | Disables particle renderers.                                                |

### Tinting

The following fields tint visuals:

* `ItemTintRgb`
* `ParticlesTintRgb`
* `LightsTintRgb`

`LightsScale` scales light range (use `0` to disable lights).
`DisableParticles` disables particle renderers.

Tinting also affects the item icon (a tinted icon is generated automatically).

#### Tint value formats

All `*TintRgb` fields support **two equivalent formats**:

**RGB integer values**

```yml
ItemTintRgb: 152, 217, 95
```

**Hex color**

```yml
ItemTintRgb: "#ffcc00"
```

Both formats produce identical results.

---

## Components

```yml
Components:
  Item: Inherit
  Floating: Inherit
  EggGrow: Patch
```

Controls whether OTAB patches the egg prefab or keeps the original behavior.  

### Values

| Value   | Meaning                               |
| ------- | ------------------------------------- |
| Patch   | Apply YAML data (only fields you set) |
| Inherit | Keep original prefab behavior         |
| Remove  | Remove component (if allowed)         |

### Notes

* If a component is set to `Patch`, the matching section must exist.
* If a section exists but the component is set to `Inherit`, the section is ignored.
* `Floating` and `EggGrow` can be removed (if allowed). `Item` cannot.

---

## Item

```yml
Components:
  Item: Patch

Item:
  MaxStackSize: 
  MaxQuality: 
  ScaleByQuality: 
  ScaleWeightByQuality: 
```

### Fields

| Field                  | Type   | Default | Required | Description                                                                 |
|------------------------|--------|---------|----------|-----------------------------------------------------------------------------|
| `MaxStackSize`         | int    | 1       | no       | Maximum stack size.                                                         |
| `MaxQuality`           | int    | 1       | no       | Maximum quality level.                                                      |
| `ScaleWeightByQuality` | float  | 1.0     | no       | Multiplies item weight per quality level.                                   |
| `ScaleByQuality`       | float  | 1.0     | no       | Multiplies model scale per quality level.                                   |

### `MaxQuality` and stacking behavior

Valheim only considers an item’s `quality` when deciding whether two items may stack **if** the item’s `MaxQuality` is greater than `1`.  

**Recommendation**  

* Set `Item.MaxQuality` to the **same value as the maximum creature level** you want this egg to represent.  

**Why this matters**

If `MaxQuality` stays at `1` and you have e.g. one `level 1` egg and one `level 2` egg in your inventory, Valheim may allow stacking them. The resulting stack can end up effectively using the higher quality (level) for both eggs. This is Valheim’s inventory behavior (not an OTAB bug).  

**Fallback**  

If you cannot (or do not want to) match `MaxQuality` to the creature’s maximum level, you can prevent unwanted stacking in two ways:  

* Set `MaxStackSize` to `1`.
* Alternatively, set `MaxQuality` to `2` and leave it at that, even if the creature supports higher levels.
  This ensures that Valheim treats item `quality` as part of the stacking identity, preventing different egg levels from merging.

These approaches are workarounds.  
Matching `MaxQuality` to the actual maximum creature level remains the recommended solution when egg level is stored in `quality`.  

### MaxStackSize for upgradeable eggs

If an egg item is **upgradeable** (has quality levels and can be upgraded via recipe), its `MaxStackSize` should be `1`.

```yml
Item:
  MaxQuality: 3
  MaxStackSize: 1
```

Reason: vanilla Valheim can upgrade an entire stack while charging only once, which would upgrade many eggs for the cost of one.

### Scaling

* `ScaleByQuality` and `ScaleWeightByQuality` affect Valheim’s built-in quality scaling behavior.

---

## Floating

```yml
Components:
  Floating: Patch

Floating:
  WaterLevelOffset: 0.5
```

Controls whether the egg **floats on water** instead of sinking.  

### Fields

| Field             | Type  | Default | Required | Description                                    |
|-------------------|-------|---------|----------|------------------------------------------------|
| `WaterLevelOffset`| float | null     | no      | Vertical offset relative to the water surface. |

Notes:  

* Start with `0.5` and tweak (mesh/pivot/scale differ per prefab).
* This is intentionally trial-and-error.

---

## EggGrow

Controls how the egg hatches over time.  

```yml
EggGrow:
  GrowTime: 1800
  UpdateInterval: 10
  RequireNearbyFire: true
  RequireUnderRoof: false
  RequireCoverPercentige: 0.0
  RequireAnyBiome:
    - Meadows
    - BlackForest
  RequireLiquid: Water
  RequireLiquidDepth: 0.0
  RequireGlobalKeys:
    - defeated_eikthyr
  Grown:
    - Prefab: Chicken
      Weight: 1
      Tamed: true
      ShowHatchEffect: true
```

### Fields

| Field                    | Type         | Default | Required | Description                                                     |
|--------------------------|--------------|---------|----------|-----------------------------------------------------------------|
| `GrowTime`               | float        | 60.0    | no       | Time in seconds until hatching.                                 |
| `UpdateInterval`         | float        | 5.0     | no       | Update interval in seconds.                                     |
| `RequireNearbyFire`      | bool         | false   | no       | Requires nearby fire to progress (Valheim default: true).       |
| `RequireUnderRoof`       | bool         | false   | no       | Requires roof/cover (Valheim default: true).                    |
| `RequireCoverPercentige` | float        | 0.0     | no       | Minimum required cover percentage (0–1) (Valheim default: 0.7). |
| `RequireAnyBiome`        | list(string) | empty   | no       | Only grows if located in any listed biome (OTAB).               |
| `RequireLiquid`          | string       | null    | no       | Only grows in the specified liquid (`Water` / `Tar`) (OTAB).    |
| `RequireLiquidDepth`     | float        | 0.0     | no       | Minimum depth below liquid surface required (OTAB).             |
| `RequireGlobalKeys`      | string(enum) | null    | no       | Restricts egg growing until specific global keys are present.   |
| `Grown`                  | list(object) | —       | yes      | Weighted list of possible grown prefabs.                        |

Important:  

* Eggs only grow while the **stack size is exactly 1**. Stacked eggs do not progress until separated.
* Global growing time can be adjusted by the config "GlobalGrowTimeFactor".

### RequireAnyBiome

```yml
RequireAnyBiome:
  - Swamp
  - Mistlands
```

If omitted or `null`, biome does not matter.  

`RequireAnyBiome` use Valheim’s `Heightmap.Biome` enum values:  

* Meadows
* BlackForest
* Swamp
* Mountain
* Plains
* Mistlands
* AshLands
* DeepNorth
* Ocean

### RequireLiquid / RequireLiquidDepth

```yml
RequireLiquid: Water
RequireLiquidDepth: 1.5
```

* `RequireLiquidDepth` is how far **below the surface** the egg must be.
* `0` means: must be in liquid, depth doesn’t matter.

Supported liquids:

* `Water`
* `Tar`

### RequireGlobalKeys

Defines one or more global keys that must be present before the egg can grow and hatch.  

This field supports **OR / AND logic** through a multi-list structure.  

- **Top level entries act as OR conditions.**
- **Comma-separated values inside one entry act as AND conditions.**

An egg can grow and hatch when **any top-level entry is satisfied**.

**Example**

```yaml
RequireGlobalKeys:
- defeated_dragon, Season_Winter
- defeated_eikthyr, defeated_gdking, defeated_bonemass
```

> `Season_*` keys are only available if the mod "Seasons" is installed and global keys are enabled in the Seasons configuration.

This means the egg can hatch if either of the following conditions is met:

**Condition 1:**
* Moder has been defeated
* **AND** it is winter

**OR Condition 2:**
* Eikthyr has been defeated
* **AND** The Elder has been defeated
* **AND** Bonemass has been defeated

---

### EggGrow.Grown

Defines what the egg can hatch into. OTAB selects one entry using **weighted random selection**.  

```yml
Grown:
  - Prefab: Chicken
    Weight: 1
    Tamed: true
    ShowHatchEffect: true
```

#### Fields

| Field            | Type   | Default | Required | Description                                       |
|------------------|--------|---------|----------|---------------------------------------------------|
| `Prefab`         | string | —       | yes      | Prefab to spawn (creature or item).               |
| `Weight`         | float  | 1.0     | no       | Selection weight (higher values are more likely). |
| `Tamed`          | bool   | true    | no       | Whether spawned creatures should be tamed.        |
| `ShowHatchEffect`| bool   | true    | no       | Whether hatch effects are shown.                  |

Notes:  

* The selected `Grown` entry is chosen **once per egg** and stored internally (persistent, not rerolled every update).
* Egg **item quality is transferred** to the spawned prefab (creature level or item quality, depending on prefab type).

---

## Minimal Examples

### Patch an existing egg

```yml
Components:
  Item: Inherit
  Floating: Inherit
  EggGrow: Patch
EggGrow:
  GrowTime: 1200
  Grown:
    - Prefab: Chicken
      Weight: 1
      Tamed: true
      ShowHatchEffect: true
```

### Create a new egg via cloning

```yml
Clone:
  From: ChickenEgg
  Name: $my_custom_egg
  MaxStackSize: 50
  ItemTintRgb: "#FF66AA"
Components:
  Item: Inherit
  Floating: Patch
  EggGrow: Patch
Floating:
  WaterLevelOffset: 0.66
EggGrow:
  GrowTime: 2400
  Grown:
    - Prefab: Boar
      Weight: 1
      Tamed: true
      ShowHatchEffect: true
```
