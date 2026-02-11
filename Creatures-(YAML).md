
This page documents the **`Creatures` YAML format** used by **Of Taming and Breeding (OTAB)**.

Creature files allow you to **patch, extend, or remove behavior** of existing Valheim creature prefabs, including:

* AI behavior
* Taming
* Procreation / breeding
* OTAB-specific mechanics (partners, offspring chains, level inheritance, etc.)

Each creature is defined by **one YAML file per prefab**.

---

## File Location

Creature files must be placed inside a `Creatures` directory:

```
Data/<WorldName>/[...]/Creatures/
```

Example:

```
Data/MyWorld/MeadowsPack/Creatures/Boar.yml
```

The filename (without `.yml`) **must match the prefab name**.

---

## Basic Structure

```yaml
Components:
  Character: Patch
  MonsterAI: Patch
  Tameable: Inherit
  Procreation: Inherit

Character:
  ...

MonsterAI:
  ...

Tameable:
  ...

Procreation:
  ...
```

All sections are **optional**, but their behavior depends on the `Components` configuration.

---

## Components Section

The `Components` section controls **how OTAB handles individual Unity components** on the creature prefab.

```yaml
Components:
  Character: Patch
  MonsterAI: Patch
  Tameable: Inherit
  Procreation: Inherit
```

### Available Values

| Value     | Meaning                                              |
| --------- | ---------------------------------------------------- |
| `Patch`   | OTAB actively applies the YAML section to the prefab |
| `Inherit` | Keep the prefab’s original component and values or ignore if it's not present |
| `Remove`  | Remove the component from the prefab (if possible)   |

### Defaults

If `Components` is omitted:

* `Character` → `Patch`
* `MonsterAI` → `Patch`
* `Tameable` → `Inherit`
* `Procreation` → `Inherit`

### Important Rules

* `Character` and `MonsterAI` **cannot be removed**
* `Tameable` and `Procreation` **can be removed**
* If a component is set to `Patch`, **its corresponding section must exist**
* If a section exists but the component is set to `Inherit`, the section is ignored

---

## Character Section

Controls high-level creature behavior and OTAB-specific combat logic.

```yaml
Character:
  Group: Boar
  TamesStickToFaction: true
  TamesCanAttackTames: Never
  TamesCanBeAttackedByTames: Never
  TamesCanAttackPlayer: Never
```

### Fields

| Field                  | Description                                                     |
| ---------------------- | --------------------------------------------------------------- |
| `Group`                | Sets the Valheim character group                                |
| `GroupWhenTamed`                | Sets the Valheim character group after beeing tamed     |
| `TamesStickToFaction`       | Forces the creature to stay loyal to its faction                |
| `TamesCanAttackTames`       | Controls when this creature may attack tamed creatures          |
| `TamesCanBeAttackedByTames` | Controls when tamed creatures may attack this creature          |
| `TamesCanAttackPlayer`      | Controls when this creature may attack players                  |

### `TamesCanAttackTames` / `TamesCanBeAttackedByTames` – Condition Enum

Both fields use the same **`Condition` enum** to describe *under which circumstances* aggression is allowed.

#### Available Values

| Value            | Meaning                                                               |
| ---------------- | --------------------------------------------------------------------- |
| `Never` (0)      | The creature never attacks / is attacked by tamed creatures (default) |
| `Always` (1)     | The creature always attacks / can be attacked by tamed creatures      |
| `WhenStarving` (2) | The behavior applies only while the creature is starving |

### Behavior Semantics

#### `TamesCanAttackTames`

Controls **outgoing aggression**:

* `Never`
  → This creature will **never** attack tamed creatures.

* `Always`
  → This creature may attack tamed creatures **regardless of hunger state**.

* `WhenStarving`
  → This creature may attack tamed creatures **only while hungry and starving**.

> This is a **one-sided behavior**:
> other tamed creatures do **not automatically retaliate** unless their own
> `TamesCanAttackTames` / `TamesCanBeAttackedByTames` settings allow it.

#### `TamesCanBeAttackedByTames`

Controls **incoming aggression**:

* `Never`
  → Tamed creatures will never treat this creature as a valid target.

* `Always`
  → Tamed creatures may attack this creature normally.

* `WhenStarving`
  → Tamed creatures may attack this creature **only while hungry and starving**.

This allows fine-grained asymmetric setups, for example:

* *Hungry skeleton attacks others, but is not attacked back*
* *Defensive animals attack hungry intruders*

If `TamesCanAttackPlayer` is **omitted or set to `Never`**, the creature behaves like vanilla Valheim tames:

* tamed creatures never attack players
* no change to vanilla safety rules

#### `TamesCanAttackPlayer`

Controls **tamed creature → player aggression**.

* `Never`
  → The creature will **never** treat players as enemies.

* `Always`
  → The creature may treat players as enemies at all times.

* `WhenStarving`
  → The creature may treat players as enemies **only while hungry and starving**.

#### Important Notes

* This rules applies **only if the creature is tamed**
* Players are **never considered tamed**
* Vanilla Valheim filters (group, faction, aggravated state, etc.) are **still respected**
* OTAB temporarily adjusts the internal tame-state **only during enemy evaluation**, ensuring full compatibility

> In other words:
> **OTAB extends Valheim’s logic instead of replacing it.**

### Examples

#### Hungry Skeleton That Turns Aggressive

```yaml
Character:
  TamesCanAttackTames: WhenStarving
  TamesCanBeAttackedByTames: Never
Tameable:
  FedDuration: 600
  StarvingGraceMultiplier: 5
```

* Skeleton is peaceful while fed
* Becomes hostile toward other tamed creatures when hungry
* Other tames will **not** retaliate automatically

#### Permanent Inter-Tame Aggression

```yaml
Character:
  TamesCanAttackTames: Always
  TamesCanBeAttackedByTames: Always
```

* Full friendly-fire enabled
* Useful for cursed, chaotic, or hostile tames

#### Defensive Animals Against Hungry Intruders

```yaml
Character:
  TamesCanAttackTames: Never
  TamesCanBeAttackedByTames: WhenStarving
Tameable:
  FedDuration: 600
  StarvingGraceMultiplier: 5
```

* Creature itself never attacks
* Other tames may attack it **if it is hungry**

#### Hungry Creature That Turns on Its Owner

```yaml
Character:
  TamesCanAttackPlayer: WhenStarving
Tameable:
  FedDuration: 600
  StarvingGraceMultiplier: 5
```

* Creature is friendly while fed
* Becomes hostile toward players when hungry
* Stops attacking again once fed

### Interaction between Aggression Rules

* `TamesCanAttackTames` controls **tame → tame**
* `TamesCanAttackPlayer` controls **tame → player**
* These rules are evaluated independently
* Asymmetric setups are fully supported

Example:

```yaml
Character:
  TamesCanAttackTames: WhenStarving
  TamesCanAttackPlayer: Never
Tameable:
  FedDuration: 600
  StarvingGraceMultiplier: 5
```

→ Hungry creature attacks other tames,
→ but **never** attacks players.

---

## MonsterAI Section

Controls feeding behavior and search parameters.

```yaml
MonsterAI:
  ConsumeRange: 2
  ConsumeSearchRange: 10
  ConsumeSearchInterval: 4
  ConsumeItems:
    - Prefab: Raspberry
      FedDurationMultiply: 1.2
```

### ConsumeItems

Each entry defines **valid food** for the creature.

| Field                 | Description                                       |
| --------------------- | ------------------------------------------------- |
| `Prefab`              | Item prefab name                                  |
| `FedDurationMultiply` | Multiplier applied to fed duration (OTAB feature) |

Notes:

* `ConsumeItems: null` → keep original food list
* `ConsumeItems: []` → creature eats nothing

---

### AnimalAI Compatibility (Pseudo-MonsterAI)

Some creatures in Valheim do **not** use `MonsterAI`, but instead rely on `AnimalAI`.

To ensure consistent behavior, **OTAB automatically creates a pseudo-MonsterAI** for such creatures **when the `MonsterAI` component is patched**.

#### How it works

* If a creature has **`AnimalAI` but no `MonsterAI`**
* and `Components.MonsterAI` is set to `Patch`
* OTAB injects an **internal MonsterAI-compatible wrapper**

This pseudo-MonsterAI:

* Reproduces Valheim’s **original consume behavior**
* Fully supports:

  * `ConsumeItems`
  * `ConsumeRange`
  * `ConsumeSearchRange`
  * `ConsumeSearchInterval`
* Behaves identically to native `MonsterAI` for feeding logic

#### What this means for YAML authors

* You can safely use the `MonsterAI` section **for animals and monsters alike**
* No special handling is required in YAML
* OTAB automatically selects the correct implementation at runtime

In short:

> **MonsterAI YAML works universally — regardless of whether the prefab uses MonsterAI or AnimalAI internally.**

---

## Tameable Section

Controls taming behavior.

```yaml
Components:
  Tameable: Patch

Tameable:
  TamingTime: 1800
  FedDuration: 600
  Commandable: true
  StarvingGraceMultiplier: 5
```

### Fields

| Field         | Description                                 |
| ------------- | ------------------------------------------- |
| `TamingTime`  | Time in seconds required to tame            |
| `FedDuration` | Base fed duration (food may modify this)    |
| `Commandable` | Allows player commands (follow, stay, etc.) |
| `StarvingGraceMultiplier` | Additional hungry grace period multiplier before a creature becomes starving |

### Important

* `Tameable: Patch` **requires** a `Tameable` section
* OTAB does **not** rely on Valheim’s minimal defaults
* Tameable without data is considered invalid

---

### Taming & Feeding Disable Semantics

OTAB supports **explicitly disabling taming and/or feeding behavior** without removing the `Tameable` component itself.

This is required for creatures that:

* must remain **commandable**
* use `Tameable` internally for AI reasons
* but **must not be tameable or feedable** in gameplay

#### Value Semantics

Both `TamingTime` and `FedDuration` follow the same rule set:

| Value     | Meaning                                                                 |
| --------- | ----------------------------------------------------------------------- |
| **`> 0`** | Feature enabled (normal behavior)                                       |
| **`= 0`** | Feature enabled, but duration is zero (instant or mod-defined behavior) |
| **`< 0`** | Feature **explicitly disabled**                                         |

#### Disabled Behavior (`< 0`)

If a value is **negative**, OTAB treats the feature as *logically disabled*:

##### `TamingTime < 0`

* Creature **cannot be tamed**
* All taming logic is disabled
* Taming progress is blocked
* Taming-related hover text is removed
* Creature may still be **commandable** if enabled

##### `FedDuration < 0`

* Creature **cannot eat**
* Feeding timers are disabled
* Hungry state is suppressed
* Feeding-related hover text is removed
* Consume logic is fully skipped

> ⚠️ Important:
> OTAB does **not** remove the `Tameable` component in this case.
> This allows command handling and internal AI logic to continue working.

#### Why This Exists

Some OTAB creatures:

* internally use `Tameable`
* but are **not intended to be tameable**
* or should never show *“wild”*, *“hungry”*, or taming UI

Using negative values allows OTAB to:

* preserve required backend components
* while keeping the **gameplay semantics correct**
* and avoiding misleading UI information

#### Example: Commandable but Not Tameable

```yaml
Components:
  Tameable: Patch

Tameable:
  TamingTime: -1
  FedDuration: -1
  Commandable: true
```

Result:

* Creature is **never tameable**
* Cannot be fed
* Shows no “wild”, “hungry”, or taming status
* Still accepts **follow / stay** commands

#### Design Guarantee

> **UI always reflects actual gameplay rules.**

If OTAB disables taming or feeding,
the hover text and interaction hints are adjusted accordingly.

### Hunger & Starving Aggression

OTAB distinguishes between **Hungry** and **Starving** states.

* **Hungry** → The fed timer has expired.
* **Starving** → The creature has been hungry long enough that OTAB’s `WhenStarving` aggression rules may apply.

`StarvingGraceMultiplier` defines how tolerant a creature is before entering the starving state.

#### Formula

```
StarvingAfter = now + FedDuration × (1 + StarvingGraceMultiplier)
```

Where:

* `FedDuration` is the creature’s current fed duration (after food modifiers).
* `StarvingGraceMultiplier` defines additional hungry tolerance measured in fed-duration units.

#### Default

```yaml
StarvingGraceMultiplier: 5
```

With vanilla `FedDuration: 600`, this results in:

```
600 × (1 + 5) = 3600 seconds
```

= **two in-game days** before the creature becomes starving.

#### Value Semantics

| Value | Result                                                        |
| ----- | ------------------------------------------------------------- |
| `0`   | Creature becomes starving immediately after fed timer expires |
| `> 0` | Additional grace period proportional to fed duration          |
| `< 0` | Not recommended (may produce undefined behavior)              |

---

### Interaction with `WhenStarving`

The `StarvingGraceMultiplier` only matters if one of the following is enabled:

* `TamesCanAttackPlayer: WhenStarving`
* `TamesCanAttackTames: WhenStarving`
* `TamesCanBeAttackedByTames: WhenStarving`

---

## Procreation Section

Controls breeding, partners, offspring selection, and advanced OTAB features.

```yaml
Components:
  Procreation: Patch

Procreation:
  Partner:
    - Prefab: Boar
      Weight: 1

  Offspring:
    - Prefab: Boar_piggy
      Weight: 1
      LevelUpChance: 0.25
      MaxLevel: 3

  PregnancyChance: 0.02
  PregnancyDuration: 1800
  RequiredLovePoints: 3
  MaxCreatures: 5
```

## Partner Selection

Defines **which prefabs can act as partners** during procreation.

```yaml
Procreation:
  Partner:
    - Prefab: Boar
      Weight: 1
```

* Partners are selected dynamically
* Weights are multiplied by nearby creature count
* Partner choice persists and is stored in ZDO

---

### Offspring Selection

```yaml
Offspring:
  - Prefab: Wolf_cub
    Weight: 1
    NeedPartner: true
    NeedPartnerPrefab: Wolf
```

| Field               | Description                               |
| ------------------- | ----------------------------------------- |
| `NeedPartner`       | Whether a partner is required             |
| `NeedPartnerPrefab` | Restricts offspring to a specific partner |
| `LevelUpChance`     | Chance offspring gains +1 level           |
| `MaxLevel`          | Maximum offspring level                   |

### Important Rules

#### 1. Partner list is mandatory for partner-based procreation

If a creature **requires a partner** (`NeedPartner: true`, default):

* The `Partner` list **must not be empty**
* Every valid partner prefab **must be listed explicitly**

Example (Boar breeds with Boar):

```yaml
Partner:
  - Prefab: Boar
```

Even if a creature only breeds with **its own kind**, it **still must appear in the Partner list**.

---

#### 2. `NeedPartnerPrefab` is optional in common cases

Inside the `Offspring` entries:

```yaml
Offspring:
  - Prefab: Boar_piggy
    NeedPartner: true
```

If **no special partner restriction exists**:

* `NeedPartnerPrefab` does **not** need to be set
* Any prefab listed in `Partner` is considered valid

So for the common case:

> *Boar + Boar → Boar_piggy*

this is **fully sufficient**:

```yaml
Partner:
  - Prefab: Boar

Offspring:
  - Prefab: Boar_piggy
```

---

#### 3. When `NeedPartnerPrefab` is required

`NeedPartnerPrefab` is only needed if:

* The offspring requires **a specific partner prefab**
* Even though multiple partners may exist

Example:

```yaml
Offspring:
  - Prefab: Wolf_cub
    NeedPartner: true
    NeedPartnerPrefab: Wolf
```

This means:

> Only a **Wolf** can produce this offspring,
> even if other partners are listed.

---

#### 4. Empty Partner list = no-partner procreation only

An **empty or missing `Partner` list** only makes sense if:

```yaml
Offspring:
  - Prefab: Slime
    NeedPartner: false
```

In this case:

* The creature can procreate **without any partner**
* Self-targeting is used internally
* No partner search is performed

⚠️ **Important:**
If `NeedPartner` is `true` and `Partner` is empty,
**no procreation will ever occur**.

---

### Summary

| Scenario               | Partner list | NeedPartner | NeedPartnerPrefab |
| ---------------------- | ------------ | ----------- | ----------------- |
| Same-species breeding  | required     | true        | not needed        |
| Multiple partner types | required     | true        | optional          |
| Specific partner only  | required     | true        | required          |
| Self / solo breeding   | empty        | false       | ignored           |

---

## OTAB-Specific Procreation Features

### Multiple Offspring (Siblings)

```yaml
ExtraSiblingChance: 0.3
MaxSiblingsPerPregnancy: 2
```

Allows chained births from a single pregnancy.

- `MaxSiblingsPerPregnancy = -1` means unlimited siblings per pregnancy.
- After each birth, `ExtraSiblingChance` is rolled to determine whether another sibling is born.
- If the chance roll fails, the chained birth ends and a completely new procreation cycle starts (new partner and offspring selection).

---


### Partner Persistence

```yaml
PartnerRecheckSeconds: 60
```

Controls how long a creature waits before abandoning a missing partner.

Set to `0` to disable partner loss.

---

### Swimming Rules

```yaml
ProcreateWhileSwimming: false
```

Prevents breeding while swimming.

---

### Population Control

```yaml
MaxCreatures: 6
MaxCreaturesCountPrefabs:
  - Boar
  - Wolf
```

Counts **multiple prefabs together** instead of just partner + offspring.

---

## Notes & Behavior Guarantees

* OTAB **fully replaces** Valheim’s procreation logic when `Procreation` is present
* All partner and offspring decisions are **persistent and network-safe**
* No file watcher is used — changes require a **restart**
* Server is always authoritative

---

## Minimal Example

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
