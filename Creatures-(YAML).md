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
  GroupWhenTamed:
  FactionWhenTamed: 
  TamedStickToFaction:
  TamedCanAttackTamed:
  TamedCanBeAttackedByTamed:
  TamedCanAttackPlayer:

MonsterAI:
  ConsumeItems:
    - Prefab:
      FedDurationFactor:
  ConsumeRange:
  ConsumeSearchRange:
  ConsumeSearchInterval:
  TamedStayNearSpawn:

Tameable:
  TamingTime:
  FedDuration:
  Commandable:
  StarvingGraceFactor:

Procreation:
  PregnancyChance:
  PregnancyDuration:
  RequiredLovePoints:
  MaxCreatures:
  ExtraSiblingChance:
  MaxSiblingsPerPregnancy:
  PartnerRecheckSeconds:
  ProcreateWhileSwimming:
  MaxCreaturesCountPrefabs:

  Partner:
    - Prefab:
      Weight:

  Offspring:
    - Prefab:
      Weight:
      NeedPartner:
      NeedPartnerPrefab:
      LevelUpChance:
      MaxLevel:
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
  TamedStickToFaction:
  TamedCanAttackTamed:
  TamedCanBeAttackedByTamed:
  TamedCanAttackPlayer:
```

### Fields

| Field                     | Description                       |
| ------------------------- | --------------------------------- |
| Group                     | Character group while wild        |
| GroupWhenTamed            | Character group after taming      |
| FactionWhenTamed          | Character faction after taming    |
| TamedStickToFaction       | Prevents same-faction hostility   |
| TamedCanAttackTamed       | Controls tame → tame aggression   |
| TamedCanBeAttackedByTamed | Controls incoming tame aggression |
| TamedCanAttackPlayer      | Controls tame → player aggression |

`TamedCanAttackTamed`, `TamedCanBeAttackedByTamed`, and `TamedCanAttackPlayer` use:  

* Never
* Always
* WhenStarving

Important Notes:  

* These only apply while the creature is tamed.
* Vanilla Valheim filters (group, faction, aggravated state, etc.) are **still respected**
* OTAB temporarily adjusts the internal tame-state **only during enemy evaluation**, ensuring full compatibility
* Outgoing (`TamedCanAttackTamed`) and incoming (`TamedCanBeAttackedByTamed`) aggression are independent and can be asymmetric.
* `TamedCanAttackTamed` and `TamedCanAttackPlayer` are evaluated independently.

### FactionWhenTamed

`FactionWhenTamed` use Valheim’s `Character.Faction` enum values:  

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

### TamedStickToFaction

Prevents hostility inside same faction between wild vs. tamed creatures.  
A tamed deer with *TamedStickToFaction* set to *true* will never get attacked by wild creatures of same faction.  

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
  TamedStayNearSpawn:
```

### Fields

| Field                 | Description                       |
| --------------------- | --------------------------------- |
| ConsumeItems          | Allowed food items                |
| ConsumeRange          | Distance required to consume food |
| ConsumeSearchRange    | Radius for searching food         |
| ConsumeSearchInterval | Seconds between searches          |
| TamedStayNearSpawn    | If set to true the creature stays near its spawn point |

`ConsumeItems: null` → keep vanilla list  
`ConsumeItems: []` → eats nothing  

AnimalAI prefabs are automatically supported.  
If a prefab uses `AnimalAI` instead of `MonsterAI` and `Components.MonsterAI: Patch` is set,  
OTAB injects an internal MonsterAI-compatible wrapper so the `MonsterAI` YAML works for animals and monsters alike.  

`ConsumeItems.FedDurationFactor` is an OTAB multiplier applied to the creature's fed duration.  

---

## Tameable

```yaml
Tameable:
  TamingTime:
  FedDuration:
  Commandable:
  StarvingGraceFactor:
```

* If `Components.Tameable` is set to `Patch`, a `Tameable` section must exist.
* Global taming time can be adjusted by the config "GlobalTamingTimeFactor".
* Global fed duration can be adjusted by the config "GlobalFedDurationFactor".
* Default starving grace factor can be set by the config "DefaultStarvingGraceFactor".

### Fields

| Field               | Description                    |
| ------------------- | ------------------------------ |
| TamingTime          | Seconds required to tame       |
| FedDuration         | Base fed duration              |
| Commandable         | Enables follow / stay commands |
| StarvingGraceFactor | Additional hungry tolerance    |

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

### StarvingGraceFactor

```
StarvingAfter = FedDuration × (1 + StarvingGraceFactor)
```

Defines additional time before the creature becomes starving.  

---

## Procreation

```yaml
Procreation:
  PregnancyChance:
  PregnancyDuration:
  RequiredLovePoints:
  MaxCreatures:
  ExtraSiblingChance:
  MaxSiblingsPerPregnancy:
  PartnerRecheckSeconds:
  ProcreateWhileSwimming:
  MaxCreaturesCountPrefabs:

  Partner:
    - Prefab:
      Weight:

  Offspring:
    - Prefab:
      Weight:
      NeedPartner:
      NeedPartnerPrefab:
      LevelUpChance:
      MaxLevel:
```

### Root Fields

| Field                    | Description                          |
| ------------------------ | ------------------------------------ |
| PregnancyChance          | Chance per update to start pregnancy |
| PregnancyDuration        | Seconds until birth                  |
| RequiredLovePoints       | Required bonding level               |
| MaxCreatures             | Population cap                       |
| ExtraSiblingChance       | Chance for additional sibling        |
| MaxSiblingsPerPregnancy  | Maximum siblings                     |
| PartnerRecheckSeconds    | Time before abandoning partner       |
| ProcreateWhileSwimming   | Allow breeding in water              |
| MaxCreaturesCountPrefabs | Count multiple prefabs together      |

* Global pregnancy duration can be adjusted by the config "GlobalPregnancyDurationFactor".

---

### Procreation.Partner

```yaml
Partner:
  - Prefab:
    Weight:
```

* If offspring requires a partner (`NeedPartner: true`), the partner list must not be empty.
* Even for same-species breeding, the prefab must be listed explicitly.

#### Fields

| Field             | Description                  |
| ----------------- | ---------------------------- |
| Prefab            | Partner prefab               |
| Weight            | Selection weight             |

Defines valid breeding partners.  

Weights are relative probabilities.  

If partner-based breeding is required, this list must not be empty.  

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
```

* `NeedPartnerPrefab` is only needed when you want to restrict an offspring to a specific partner, despite multiple partners being possible.
* If `NeedPartner` is true and no valid partner is available, no procreation will occur.

#### Fields

| Field             | Description                  |
| ----------------- | ---------------------------- |
| Prefab            | Offspring prefab             |
| Weight            | Selection weight             |
| NeedPartner       | Requires partner             |
| NeedPartnerPrefab | Restrict to specific partner |
| LevelUpChance     | Chance to gain +1 level      |
| MaxLevel          | Maximum level                |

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
