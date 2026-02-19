This page documents the `Eggs` YAML format used by **Of Taming and Breeding (OTAB)**.

One YAML file corresponds to **one egg prefab**.  
The filename (without `.yml`) must match the egg prefab name.  

Example:  

```
Data/MyWorld/Eggs/ChickenEgg.yml
```

---

## YAML Structure

```yml
Clone:
  From:

Components:
  Item:
  Floating:
  EggGrow:

Item:
  Name:
  Description:
  ItemType:
  Weight:
  MaxStackSize:
  MaxQuality:
  Teleportable:
  Value:

  ItemTintRgb:
  ParticlesTintRgb:
  LightsTintRgb:
  LightsScale:
  DisableParticles:

  Scale:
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
  From: ChickenEgg
```

If the egg prefab **does not exist**, OTAB can create it by cloning an existing item prefab.  

* If the prefab already exists, `Clone` is ignored.
* If the prefab does not exist, `Clone.From` is required.

---

## Components

```yml
Components:
  Item: Patch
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
* `Floating` and `EggGrow` can be removed (if allowed). (`Item` cannot.)

---

## Item

Defines the egg as an item (name, stack size, tooltip, tinting, scaling, etc.).  

```yml
Item:
  Name: $item_chicken_egg
  Description: $item_chicken_egg_description
  ItemType: Consumable
  Weight: 1
  MaxStackSize: 20
  Teleportable: true
  Value: 0

  ItemTintRgb: "#FFFFFF"
  ParticlesTintRgb: "#FFFFFF"
  LightsTintRgb: "#FFFFFF"
  LightsScale: 1
  DisableParticles: false

  Scale: 1.0
  ScaleByQuality: 0.0
  ScaleWeightByQuality: 0.0
```

### Common Fields

| Field          | Description                                                   |
| -------------- | ------------------------------------------------------------- |
| `Name`         | Item name (can be a localization key)                         |
| `Description`  | Item description (can be a localization key)                  |
| `ItemType`     | Valheim item type (string enum, e.g. `Misc`, `Consumable`, …) |
| `Weight`       | Item weight                                                   |
| `Value`        | Trader value                                                  |
| `Teleportable` | Whether the item can be teleported                            |
| `MaxStackSize` | Maximum stack size                                            |
| `MaxQuality`   | Maximum quality level                                         |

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

### Scaling

* `Scale` is handled by OTAB scaling logic.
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

| Field              | Description                               |
| ------------------ | ----------------------------------------- |
| `WaterLevelOffset` | Vertical offset relative to water surface |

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

  Grown:
    - Prefab: Chicken
      Weight: 1
      Tamed: true
      ShowHatchEffect: true
```

Important:  

* Eggs only grow while the **stack size is exactly 1**. Stacked eggs do not progress until separated.

### Fields

| Field                    | Description                                                 |
| ------------------------ | ----------------------------------------------------------- |
| `GrowTime`               | Time in seconds until hatching                              |
| `UpdateInterval`         | Update interval in seconds                                  |
| `RequireNearbyFire`      | Requires nearby fire to progress                            |
| `RequireUnderRoof`       | Requires roof/cover                                         |
| `RequireCoverPercentige` | Required cover percentage (0..1)                            |
| `RequireAnyBiome`        | Only grows if located in any listed biome (OTAB)            |
| `RequireLiquid`          | Only grows in the specified liquid (`Water` / `Tar`) (OTAB) |
| `RequireLiquidDepth`     | Minimum depth below liquid surface required (OTAB)          |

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

Notes:  

* The selected `Grown` entry is chosen **once per egg** and stored internally (persistent, not rerolled every update).
* Egg **item quality is transferred** to the spawned prefab (creature level or item quality, depending on prefab type).

#### Fields

| Field             | Description                               |
| ----------------- | ----------------------------------------- |
| `Prefab`          | Prefab to spawn (creature or item)        |
| `Weight`          | Selection weight (higher = more likely)   |
| `Tamed`           | Whether spawned creatures should be tamed |
| `ShowHatchEffect` | Whether hatch effects should be shown     |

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

Components:
  Item: Patch
  Floating: Patch
  EggGrow: Patch

Item:
  Name: $my_custom_egg
  MaxStackSize: 50
  ItemTintRgb: "#FF66AA"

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
