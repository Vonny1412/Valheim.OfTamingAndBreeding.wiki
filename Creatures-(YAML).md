This page documents the `Creatures` YAML format used by **Of Taming and Breeding (OTAB)**.  

Each creature is defined by one YAML file per prefab.  
The filename (without `.yml`) must match the prefab name.  

Example:  

```
Data/MyWorld/MeadowsPack/Creatures/Boar.yml
```

---

## YAML Structure

```yaml
Components:
  Character: Patch
  MonsterAI: Patch
  Tameable: Inherit
  Procreation: Inherit
Character:
  Group:
  GroupWhenTamed:
  FactionWhenTamed: 
  TamedCanAttackPlayer: Default
  TamedCanBeAttackedByPlayer: Default
  TamedCanAttackTamed: Default
  TamedCanBeAttackedByTamed: Default
  TamedCanAttackWild: Default
  TamedCanBeAttackedByWild: Default
  TamedCanAttackGroup: Default
  TamedCanBeAttackedByGroup: Default
  TamedCanAttackFaction: Default
  TamedCanBeAttackedByFaction: Default
MonsterAI:
  ConsumeItems:
    - Prefab:
      FedDurationFactor:
  ConsumeRange:
  ConsumeSearchRange:
  ConsumeSearchInterval:
  ConsumeAnimation:
  TamedStayNearSpawn:
Tameable:
  TamingTime:
  TamingSpeedMultiplierRange:
  TamingBoostMultiplier:
  FedDuration:
  Commandable:
  Interactable:
  StarvingGraceFactor:
  RequireGlobalKeys:
Procreation:
  UpdateInterval:
  TotalCheckRange: 
  Partner:
    - Prefab:
      Weight:
  PartnerRecheckSeconds:
  PartnerCheckRange: 
  PregnancyChance:
  PregnancyDuration:
  RequiredLovePoints:
  ExtraSiblingChance:
  MaxSiblingsPerPregnancy:
  ProcreateWhileSwimming:
  MaxCreatures:
  MaxCreaturesCountPrefabs:
  Offspring:
    - Prefab:
      Weight:
      NeedPartner:
      NeedPartnerPrefab:
      LevelUpChance:
      MaxLevel:
      SpawnTamed:
```

Sections are optional.  
Behavior depends on the `Components` configuration.  

---

## Components

Controls how OTAB handles Unity components.  

```yaml
Components:
  Character: Patch
  MonsterAI: Patch
  Tameable: Inherit
  Procreation: Inherit
```

* `Character` and `MonsterAI` cannot be removed.
* `Tameable` and `Procreation` can be removed (if possible).
* If a component is set to `Patch`, the matching section must exist.
* If a section exists but the component is set to `Inherit`, the section is ignored.

### Values

| Value   | Meaning                       |
| ------- | ----------------------------- |
| Patch   | Apply YAML data               |
| Inherit | Keep original prefab behavior |
| Remove  | Remove component (if allowed) |

Defaults if omitted:  

* Character → Patch
* MonsterAI → Patch
* Tameable → Inherit
* Procreation → Inherit

---

## Character

```yaml
Character:
  Group:
  GroupWhenTamed:
  FactionWhenTamed:
  TamedCanAttackPlayer: Default
  TamedCanBeAttackedByPlayer: Default
  TamedCanAttackTamed: Default
  TamedCanBeAttackedByTamed: Default
  TamedCanAttackWild: Default
  TamedCanBeAttackedByWild: Default
  TamedCanAttackGroup: Default
  TamedCanBeAttackedByGroup: Default
  TamedCanAttackFaction: Default
  TamedCanBeAttackedByFaction: Default
```

### Fields

| Field                         | Type         | Default | Required | Description                                                         |
|-------------------------------|--------------|---------|----------|---------------------------------------------------------------------|
| `Group`                       | string       | ""      | no       | Character group while wild.                                         |
| `GroupWhenTamed`              | string       | null    | no       | Character group after taming.                                       |
| `FactionWhenTamed`            | string       | null    | no       | Character faction after taming.                                     |
| `TamedCanAttackPlayer`        | string(enum) | Default | no       | Controls hostility toward players.                                 |
| `TamedCanBeAttackedByPlayer`  | string(enum) | Default | no       | Controls incoming hostility from players.                          |
| `TamedCanAttackTamed`         | string(enum) | Default | no       | Controls hostility toward other tamed creatures.                   |
| `TamedCanBeAttackedByTamed`   | string(enum) | Default | no       | Controls incoming hostility from tamed creatures.                  |
| `TamedCanAttackWild`          | string(enum) | Default | no       | Controls hostility toward wild creatures.                          |
| `TamedCanBeAttackedByWild`    | string(enum) | Default | no       | Controls incoming hostility from wild creatures.                   |
| `TamedCanAttackGroup`         | string(enum) | Default | no       | Controls hostility toward its own group.                           |
| `TamedCanBeAttackedByGroup`   | string(enum) | Default | no       | Controls incoming hostility from its own group.                    |
| `TamedCanAttackFaction`       | string(enum) | Default | no       | Controls hostility toward its own faction.                         |
| `TamedCanBeAttackedByFaction` | string(enum) | Default | no       | Controls incoming hostility from its own faction.                  |

### FactionWhenTamed

`FactionWhenTamed` uses Valheim’s `Character.Faction` enum values:  

* Players
* AnimalsVeg
* ForestMonsters
* Undead
* Demon
* MountainMonsters
* SeaMonsters
* PlainsMonsters
* Boss
* MistlandsMonsters
* Dverger
* PlayerSpawned
* TrainingDummy

### Hostility

All `TamedCan*` options use:  

* `Default`
* `Never`
* `Force`
* `WhenFed`
* `WhenHungry`
* `WhenStarving`

Important Notes:  

* These options only apply while the creature is tamed.
* `Default` means OTAB does not override this interaction and vanilla behavior may still apply.
* `Force`, `WhenFed`, `WhenHungry`, `WhenStarving`, and `Never` are OTAB overrides.
* If one of those override conditions is relevant, OTAB will not fall back to vanilla behavior for that interaction.
* `Never` is a hard OTAB denial for the relevant interaction.
* All hostility options are independent and can be asymmetric.
* `TamedCanBeAttackedBy...` may indirectly cause hostility, because allowing one side to be attacked can make the other side treat it as a valid enemy.
* For creature-vs-creature checks, OTAB evaluates relationship priority in this order: `Group` → `Faction` → `Tamed` → `Wild`.
* For `Tamed vs Tamed` interactions outside shared group or faction handling, OTAB temporarily adjusts the internal tame-state during enemy evaluation to preserve vanilla compatibility.

> **Important:** `Default` means OTAB does not interfere and vanilla behavior may still apply.
>  
> `Force`, `WhenFed`, `WhenHungry`, `WhenStarving`, and `Never` are explicit OTAB rules.  
> If one of them is relevant, OTAB handles that interaction directly and does not fall back to vanilla behavior.

**Simplified behavior:**

```text
Default -> OTAB does not decide, vanilla may decide
Force   -> OTAB allows hostility
WhenX   -> OTAB allows hostility only if the condition is met
Never   -> OTAB blocks hostility
```

**More detailed:**

```text
if no relevant OTAB override applies:
    return Vanilla

if Player vs Tamed:
    return PlayerConditionResult

if Creature vs Creature:
    if SameGroup:
        return GroupCondition and (not BothTamed or TamedCondition)

    if AlliedFaction:
        return FactionCondition and (not BothTamed or TamedCondition)

    if BothTamed:
        if TamedCondition:
            return Vanilla(with target treated as not tamed)
        else:
            return false

    if one side is tamed and the other is wild:
        return WildCondition

    return Vanilla
```

---

## MonsterAI

```yaml
MonsterAI:
  ConsumeItems:
    - Prefab:
      FedDurationFactor:
  ConsumeRange:
  ConsumeSearchRange:
  ConsumeSearchInterval:
  ConsumeAnimation:
  TamedStayNearSpawn:
```

### Fields

| Field                   | Type         | Default | Required | Description                                               |
|-------------------------|--------------|---------|----------|-----------------------------------------------------------|
| `ConsumeItems`          | list(object) | null    | no       | Allowed food items. Use `[]` to clear the default list.   |
| `ConsumeRange`          | float        | 2.0     | no       | Distance required to consume food.                        |
| `ConsumeSearchRange`    | float        | 5.0     | no       | Radius used to search for food.                           |
| `ConsumeSearchInterval` | float        | 10.0    | no       | Time in seconds between food searches.                    |
| `ConsumeAnimation`      | string       | null    | no       | Name of custom animation when eating.                     |
| `TamedStayNearSpawn`    | bool         | null    | no       | If true, the creature stays near its spawn point.         |

`ConsumeItems: null` → keep vanilla list  
`ConsumeItems: []` → eats nothing  

AnimalAI prefabs are automatically supported.  
If a prefab uses `AnimalAI` instead of `MonsterAI` and `Components.MonsterAI: Patch` is set,  
OTAB injects an internal MonsterAI-compatible wrapper so the `MonsterAI` YAML works for animals and monsters alike.  

#### ConsumeItems Entry

| Field               | Type   | Default | Required | Description                                      |
|---------------------|--------|---------|----------|--------------------------------------------------|
| `Prefab`            | string | null    | yes      | Prefab name of the food item.                   |
| `FedDurationFactor` | float  | 1.0     | no       | Multiplier applied to the feeding duration.     |

#### ConsumeAnimation

To get a list of available animations you can use:  
`ConsumeAnimation: debug`  

---

## Tameable

```yaml
Tameable:
  TamingTime:
  TamingSpeedMultiplierRange:
  TamingBoostMultiplier:
  FedDuration:
  Commandable:
  Interactable:
  StarvingGraceFactor:
  RequireGlobalKeys:
```

* If `Components.Tameable` is set to `Patch`, a `Tameable` section must exist.
* Global taming time can be adjusted by the config "GlobalTamingTimeFactor".
* Global fed duration can be adjusted by the config "GlobalFedDurationFactor".
* Default starving grace factor can be set by the config "DefaultStarvingGraceFactor".

### Fields

| Field                 | Type         | Default | Required | Description                                   |
|-----------------------|--------------|---------|----------|-----------------------------------------------|
| `TamingTime`          | float        | 1800.0  | no       | Time in seconds required to tame.             |
| `TamingSpeedMultiplierRange`  | float        | 60.0  | no       | Radius in meters in which nearby players increase the taming speed. |
| `TamingBoostMultiplier`       | float        | 2.0   | no       | Multiplier applied to taming speed for each additional player within range. |
| `FedDuration`         | float        | 600.0   | no       | Base fed duration in seconds.                 |
| `Commandable`         | bool         | false   | no       | Enables follow / stay commands.               |
| `Interactable`        | string(enum) | Always  | no       | Controls when the creature can be interacted with (pet/command). |
| `StarvingGraceFactor` | float        | null    | no       | Additional hungry tolerance factor.           |
| `RequireGlobalKeys`   | string(enum) | null    | no       | Restricts taming until specific global keys are present. |

### Value Semantics

For `TamingTime` and `FedDuration`:

| Value | Meaning          |
| ----- | ---------------- |
| > 0   | Enabled          |
| = 0   | Instant behavior |
| < 0   | Disabled         |

Negative values disable the feature without removing the component.  

* OTAB does not remove the `Tameable` component when values are negative. This keeps command handling and internal AI logic intact.
* UI and interaction hints are adjusted so they match the disabled gameplay rules.

### Interactable

The field uses:  

* `Never`
* `WhenFed`
* `WhenNotStarving`
* `Always`

Important Notes:  

* Setting `Commandable: true` together with `Interactable: Never` will always block commanding.
* If interaction is blocked, renaming the tame is also blocked.

### StarvingGraceFactor

```
StarvingAfter = FedDuration × (1 + StarvingGraceFactor)
```

Defines additional time before the creature becomes starving.  

### RequireGlobalKeys

Defines one or more global keys that must be present before the creature can be tamed.  

This field supports **OR / AND logic** through a multi-list structure.  

- **Top level entries act as OR conditions.**
- **Comma-separated values inside one entry act as AND conditions.**

A creature becomes tameable when **any top-level entry is satisfied**.

**Example**

```yaml
RequireGlobalKeys:
- defeated_dragon, Season_Winter
- defeated_eikthyr, defeated_gdking, defeated_bonemass
```

> `Season_*` keys are only available if the mod "Seasons" is installed and global keys are enabled in the Seasons configuration.

This means the creature can be tamed if **either** of the following conditions is met:

**Condition 1:**
* Moder has been defeated
* **AND** it is winter

**OR Condition 2:**
* Eikthyr has been defeated
* **AND** The Elder has been defeated
* **AND** Bonemass has been defeated

---

## Procreation

```yaml
Procreation:
  UpdateInterval:
  TotalCheckRange: 
  Partner:
    - Prefab:
      Weight:
  PartnerRecheckSeconds:
  PartnerCheckRange: 
  PregnancyChance:
  PregnancyDuration:
  RequiredLovePoints:
  ExtraSiblingChance:
  MaxSiblingsPerPregnancy:
  ProcreateWhileSwimming:
  MaxCreatures:
  MaxCreaturesCountPrefabs:
  Offspring:
    - Prefab:
      Weight:
      NeedPartner:
      NeedPartnerPrefab:
      LevelUpChance:
      MaxLevel:
      SpawnTamed:
```

### Fields

| Field                      | Type         | Default | Required | Description                                              |
|----------------------------|--------------|---------|----------|----------------------------------------------------------|
| `UpdateInterval`           | float        | 10.0    | no       | Interval in seconds between procreation checks.          |
| `TotalCheckRange`          | float        | 10.0    | no       | Total range used to search for valid partners.           |
| `Partner`                  | list(object) | —       | yes      | List of valid partner prefab entries.                    |
| `PartnerRecheckSeconds`    | float        | null    | no       | Time before abandoning the current partner.              |
| `PartnerCheckRange`        | float        | 3.0     | no       | Distance in meters required to interact with a partner.  |
| `PregnancyChance`          | float        | 0.33    | no       | Chance per update to start pregnancy.                    |
| `PregnancyDuration`        | float        | 60.0    | no       | Time in seconds until birth.                             |
| `RequiredLovePoints`       | int          | 3       | no       | Required bonding level before pregnancy can start.       |
| `ExtraSiblingChance`       | float        | 0.0     | no       | Chance to spawn an additional sibling.                   |
| `MaxSiblingsPerPregnancy`  | int          | 0       | no       | Maximum additional siblings per pregnancy.               |
| `ProcreateWhileSwimming`   | bool         | true    | no       | Allows breeding while swimming (vanilla behavior).       |
| `MaxCreatures`             | int          | 4       | no       | Population cap for this creature type.                   |
| `MaxCreaturesCountPrefabs` | list(string) | empty   | no       | Prefabs counted together for population limit.           |
| `Offspring`                | list(object) | —       | yes      | List of possible offspring prefab entries.               |

* Global pregnancy duration can be adjusted by the config "GlobalPregnancyDurationFactor".

---

### Procreation.Partner

```yaml
Partner:
  - Prefab:
    Weight:
```

Defines valid breeding partners.  

* If offspring requires a partner (`NeedPartner: true`), the partner list must not be empty.
* Even for same-species breeding, the prefab must be listed explicitly.

#### Partner Fields

| Field    | Type   | Default | Required | Description                     |
|----------|--------|---------|----------|---------------------------------|
| `Prefab` | string | —       | yes      | Partner prefab name.            |
| `Weight` | float  | 1.0     | no       | Relative selection weight.      |

---

### Procreation.Offspring

```yaml
Offspring:
  - Prefab:
    Weight:
    NeedPartner:
    NeedPartnerPrefab:
    LevelUpChance:
    MaxLevel:
    SpawnTamed:
```

#### Offspring Fields

| Field               | Type   | Default | Required    | Description                                         |
|---------------------|--------|---------|-------------|-----------------------------------------------------|
| `Prefab`            | string | —       | yes         | Offspring prefab name.                              |
| `Weight`            | float  | 1.0     | no          | Relative selection weight.                          |
| `NeedPartner`       | bool   | true    | no          | Requires a partner for this offspring to spawn.     |
| `NeedPartnerPrefab` | string | null    | no          | Restricts spawning to a specific partner prefab.    |
| `LevelUpChance`     | float  | null    | no          | Chance to gain +1 level on spawn.                   |
| `MaxLevel`          | int    | null    | conditional | Maximum level (required if `LevelUpChance` is set). |
| `SpawnTamed`        | bool   | true    | no          | Spawn the upcoming offspring tamed or not           |

* `NeedPartnerPrefab` is only needed when you want to restrict an offspring to a specific partner, despite multiple partners being possible.
* If `NeedPartner` is true and no valid partner is available, no procreation will occur.
* `SpawnTamed` only has an effect when the selected entry in `Offspring` is an **offspring prefab**.  
* If `Offspring` points to an **egg** (or any other **item prefab**), `SpawnTamed` is ignored.

---

# Minimal Example

```yaml
Components:
  Tameable: Patch
  Procreation: Patch

Tameable:
  TamingTime: 1200

Procreation:
  Offspring:
    - Prefab: Boar_piggy
```
