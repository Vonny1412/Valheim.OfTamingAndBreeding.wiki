
This page documents the **`Eggs` YAML format** used by **Of Taming and Breeding (OTAB)**.

Egg files define item properties (name, stack size, tinting, etc.) and how an egg **hatches** into one or more possible prefabs.

One YAML file corresponds to one egg prefab.

---

## File Location

Egg files must be placed inside an `Eggs` directory:

`Data/<WorldName>/Eggs/`

Example:

`Data/MyWorld/Eggs/ChickenEgg.yml`

The filename (without `.yml`) must match the egg prefab name.

---

## Basic Structure

```yml
Clone:
  From: ChickenEgg   # optional (only needed if the prefab does not exist)

Components:
  Item: Patch
  EggGrow: Patch

Item:
  ...

EggGrow:
  ...

```

---

## Clone Section (Optional)

If the egg prefab **does not exist**, OTAB can create it by cloning an existing item prefab.

```yml
Clone:
  From: ChickenEgg
```

* If the prefab already exists, `Clone` is ignored.
* If the prefab does not exist, `Clone.From` is required.

---

## Components Section

The `Components` section controls whether OTAB patches the existing egg or keeps the original behavior.

```yml
Components:
  Item: Patch
  Floating: Patch
  EggGrow: Patch
```

### Values

| Value     | Meaning                                                                                      |
| --------- | -------------------------------------------------------------------------------------------- |
| `Patch`   | OTAB applies the YAML section and overwrites the corresponding values (only fields you set). |
| `Inherit` | OTAB keeps the prefab’s original values and ignores the YAML section.                        |

### Notes

* `Item` component is **required** and **cannot be removed**.
* `Inherit` only makes sense for eggs that are already proper Valheim egg prefabs (e.g. `ChickenEgg`, `AsksvinEgg`).
* For custom eggs created via `Clone` (or non-egg prefabs like `Wood`), you normally want `Patch`.

> **Use `Inherit` only for eggs that are already eggs in vanilla Valheim (e.g. ChickenEgg, AsksvinEgg). For cloned/custom eggs, use `Patch`.**

---

## Item Section

Defines the egg as an item (name, stack size, tooltip, tinting, etc.).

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

| Field          | Description                                                     |
| -------------- | --------------------------------------------------------------- |
| `Name`         | Item name (can be localization key)                             |
| `Description`  | Item description (can be localization key)                      |
| `ItemType`     | Valheim item type (string enum, e.g. `Misc`, `Consumable`, ...) |
| `Weight`       | Item weight                                                     |
| `Value`        | Trader value                                                    |
| `Teleportable` | Whether the item can be teleported                              |
| `MaxStackSize` | Maximum stack size                                              |
| `MaxQuality`   | Maximum quality level                                           |

### ⚠️ Important: `MaxStackSize` for Upgradeable Eggs

If an egg item is **upgradeable** (i.e. has quality levels and can be upgraded at a crafting station),
its `MaxStackSize` **must be set to `1`**.

```yml
Item:
  MaxQuality: 3
  MaxStackSize: 1
```

#### Why this is required

Valheim allows **upgrading an entire item stack at once**,
but only charges the **upgrade cost for a single item**.

This means:

* `MaxStackSize: 20`
* Egg is upgradeable
* Upgrade costs 1 item

→ **All 20 eggs are upgraded for the price of 1**

This behavior is part of vanilla Valheim and **cannot be changed safely**.

#### Recommendation

For any egg that is intended to:

* have quality levels
* transfer quality to the spawned prefab
* or be upgradeable in any way

**Always use:**

```yml
Item:
  MaxQuality: 3
  MaxStackSize: 1
```

This prevents unintended mass-upgrades and keeps progression balanced.

### Tinting

The following fields tint the prefab visuals:

* `ItemTintRgb`
* `ParticlesTintRgb`
* `LightsTintRgb`

`LightsScale` scales light range (use `0` to disable lights).
`DisableParticles` disables particle renderers.

> Note: Tinting (ItemTintRgb) also affects the item icon (a tinted icon is generated automatically).

#### Tinting Value Formats

OTAB supports **two equivalent formats** for all `*TintRgb` fields:

##### 1) RGB integer values

```yml
ItemTintRgb: 152, 217, 95
```

* Values range from `0` to `255`
* Order is **Red, Green, Blue**

##### 2) Hex color value

```yml
ItemTintRgb: "#ffcc00"
```

* Standard 6-digit hex format (`#RRGGBB`)
* Case-insensitive

#### Supported Fields

The following fields accept **both formats**:

* `ItemTintRgb`
* `ParticlesTintRgb`
* `LightsTintRgb`

#### Notes

* Both formats produce **identical results**
* Choose whichever is more readable for your use case
* Internally, all values are normalized to RGB

> **Tip:**
> Hex colors are usually more convenient when copying values from color pickers,
> while RGB values can be easier to tweak numerically.

### Scaling

* `Scale` is handled separately (via OTAB scaling logic / quality scaling patches).
* `ScaleByQuality` and `ScaleWeightByQuality` affect Valheim’s built-in quality scaling behavior.

---

## Floating Section (Optional)

`Floating` controls whether the egg **floats on water** instead of sinking.

This is useful for eggs that are meant to hatch while drifting (e.g. water creatures, swamp/tar setups, etc.).

```yml
Components:
  Floating: Patch

Floating:
  WaterLevelOffset: 0.5
```

### Fields

| Field              | Description                                                                                                      |
| ------------------ | ---------------------------------------------------------------------------------------------------------------- |
| `WaterLevelOffset` | Vertical offset relative to the water surface. Higher values place the item slightly higher above the waterline. |

### Notes

* Default starting point is `WaterLevelOffset: 0.5`.
* The “best” value depends on the prefab (mesh/pivot/scale). In practice, different items may need values like `0.52` or `0.74`.
* This setting is intentionally **trial-and-error**: start at `0.5`, then adjust until the egg visually sits right on the surface.

---

## EggGrow Section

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

> Eggs only grow while the stack size is **exactly 1**.
> Stacked eggs will not progress until separated.

### Fields

| Field                    | Description                      |
| ------------------------ | -------------------------------- |
| `GrowTime`               | Time in seconds until hatching   |
| `UpdateInterval`         | Update interval in seconds       |
| `RequireNearbyFire`      | Requires nearby fire to progress |
| `RequireUnderRoof`       | Requires roof/cover              |
| `RequireCoverPercentige` | Required cover percentage (0..1) |
| `RequireAnyBiome`        | Egg only grows if it is located in **any** of the listed biomes (OTAB feature)       |
| `RequireLiquid`          | Egg only grows if it is inside the specified liquid (`Water` / `Tar`) (OTAB feature) |
| `RequireLiquidDepth`     | Minimum depth below liquid surface required (default `0`) (OTAB feature)             |

---

### Environmental Requirements (OTAB)

Egg growth can be restricted by **biome** and/or **liquid**.

#### RequireAnyBiome

```yml
RequireAnyBiome:
  - Swamp
  - Mistlands
```

The egg will only grow if its position is inside **any** of the listed biomes.

Notes:

* Biomes are taken from Valheim’s `Heightmap.Biome` enum.
* Biome checks use Valheim’s own biome detection logic (`Heightmap.FindBiome`).
* If `RequireAnyBiome` is omitted or `null`, biome does not matter.

#### RequireLiquid / RequireLiquidDepth

```yml
RequireLiquid: Water
RequireLiquidDepth: 1.5
```

The egg will only grow if it is inside the specified liquid type.

* `RequireLiquidDepth` specifies how far **below the liquid surface** the egg must be.
* `RequireLiquidDepth: 0` means: *must be in liquid, but does not need to be deep*.
* If `RequireLiquid` is omitted or `null`, liquid does not matter.

Currently supported values:

* `Water`
* `Tar`

> Note: Lava support may be added in a future version.

#### Examples

##### Egg that only hatches in Swamp water

```yml
EggGrow:
  RequireAnyBiome:
    - Swamp
  RequireLiquid: Water
  RequireLiquidDepth: 0.5
  Grown:
    - Prefab: Skeleton
      Weight: 1
      Tamed: true
      ShowHatchEffect: true
```

##### Egg that only hatches in Tar

```yml
EggGrow:
  RequireLiquid: Tar
  RequireLiquidDepth: 0.2
  Grown:
    - Prefab: BlobTar
      Weight: 1
      Tamed: true
      ShowHatchEffect: true
```

---

### Grown List (Required)

`Grown` defines what the egg can hatch into.
OTAB selects one entry using **weighted random selection**.

```yml
Grown:
  - Prefab: Chicken
    Weight: 1
    Tamed: true
    ShowHatchEffect: true
```

> The selected `Grown` entry is chosen **once per egg** and stored internally.
> The result is persistent and will not be re-rolled every update tick.

> The egg's item quality is transferred to the spawned prefab
> (creature level or item quality).

#### Fields

| Field             | Description                                        |
| ----------------- | -------------------------------------------------- |
| `Prefab`          | Prefab that will be spawned (creature or item)     |
| `Weight`          | Weight for random selection (higher = more likely) |
| `Tamed`           | Whether spawned creatures should be tamed          |
| `ShowHatchEffect` | Whether hatch effects should be shown              |

---

## Minimal Example (Patch an existing egg)

```yml
Components:
  Item: Inherit
  Floating: Inherit
  EggGrow: Patch

Floating:

EggGrow:
  GrowTime: 1200
  Grown:
    - Prefab: Chicken
      Weight: 1
      Tamed: true
      ShowHatchEffect: true
```

---

## Minimal Example (Create a new egg via cloning)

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
