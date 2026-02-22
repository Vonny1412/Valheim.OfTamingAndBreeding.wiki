This page documents the `Offsprings` YAML format used by **Of Taming and Breeding (OTAB)**.  

One YAML file corresponds to **one offspring prefab**.  
The filename (without `.yml`) must match the prefab name.  

Example:  

```
Data/MyWorld/Offsprings/Boar_piggy.yml
```

---

## YAML Structure

```yml
Clone:
  From:
  Name:
  Scale:
  MaxHealthFactor:
  RemoveEffects:
  DebugEffects:

Components:
  Growup:

Growup:
  GrowTime:
  InheritTame:

  Grown:
    - Prefab:
      Weight:
```

All sections are optional.
Behavior depends on the `Components` configuration.

---

## Clone

```yml
Clone:
  From: Boar
  Name: $mini_piggy
  Scale: 0.25
  MaxHealthFactor: 0.25
  RemoveEffects:
  DebugEffects:
```

If the offspring prefab **does not exist**, OTAB can create it by cloning an existing prefab.

* If the prefab already exists, `Clone` is ignored.
* If the prefab does not exist, `Clone.From` is required.

### Fields

| Field                 | Description                                     |
| --------------------- | ----------------------------------------------- |
| `From`                | Name of the prefab to clone from                |
| `Name`                | Override display name (can be localization key) |
| `Scale`               | Scales the offspring model                      |
| `MaxHealthFactor`     | Scales the base prefab’s maximum health         |
| `RemoveEffects`       | List of effects to be removed from the cloned prefab |
| `DebugEffects`        | Print out names of removeable effects           |

### Scaling Behavior

If `Scale` is not `1`:  

* Model is scaled
* Visual effects are scaled
* Animation speed is adjusted
* Death effects are cloned once so they can be scaled independently

### Clone.RemoveEffects

Remove specific effects from the cloned prefab.  
Effects are removed by matching their prefab name.  

Currently supported components:
* `FootStep`

If an effect name does not exist, it is ignored.  
To list available effects for a prefab, you can enable debug output (see below).  

### Clone.DebugEffects

Prints all removable effect prefab names of the cloned prefab to the console/log.  
Use this to identify names for `Clone.RemoveEffects`.  
No changes are made to the prefab.  

---

## Components

```yml
Components:
  Growup: Inherit
```

Controls how OTAB handles the prefab’s components.  

### Values

| Value   | Meaning                               |
| ------- | ------------------------------------- |
| Patch   | Apply YAML data (only fields you set) |
| Inherit | Keep original prefab values           |
| Remove  | Remove component (if allowed)         |

### Default Values

* `Growup: Inherit`

### Rules

* `Growup` **can be removed**
* If a component is set to `Patch`, the matching section must exist.
* If a section exists but the component is set to `Inherit`, the section is ignored.

---

## Growup

Controls whether and how the offspring grows into one or more adult prefabs.  

```yml
Growup:
  GrowTime: 3600
  InheritTame: true

  Grown:
    - Prefab: Boar
      Weight: 1
```

### Fields

| Field         | Description                                          |
| ------------- | ---------------------------------------------------- |
| `GrowTime`    | Time in seconds until growth                         |
| `InheritTame` | If true, the grown creature inherits the tamed state |
| `Grown`       | Weighted list of possible grown prefabs              |

* Global growing time can be adjusted by the config "GlobalGrowTimeFactor".

---

### Growup.Grown

```yml
Grown:
  - Prefab: Boar
    Weight: 1
```

Defines possible adult prefabs.  

* One entry is selected using **weighted random selection**
* The selection is stored internally and not re-rolled every update
* Valheim’s native growup logic is used after OTAB builds the weighted list

---

## Offspring Prefab Guarantees

Regardless of YAML configuration, OTAB enforces the following rules for offsprings:

* `ItemDrop` is removed (offsprings are never items)
* `Procreation` is removed (offsprings cannot breed)
* `Tameable` is removed (offsprings cannot be explicitly tamed)
* `CharacterDrop` is removed (no loot drops)
* `MonsterAI` is removed (no hostile monster behavior)
* `AnimalAI` is ensured (always passive behavior)

This guarantees that offsprings behave as passive baby creatures and do not interfere with adult systems.

---

## Offspring Character Limitations

The following `Character` fields are **not supported in Offspring YAML files**:

* `Group`
* `TamedStickToFaction`

If you want to modify these properties, you must create an additional file under:

```
Data/MyWorld/Creatures/<PrefabName>.yml
```

Example:

```yml
Components:
  Character: Patch

Character:
  Group: boar
  TamedStickToFaction: false
```

This separation ensures that offspring configuration remains focused on growth and baby behavior, while faction and grouping logic belongs to the adult creature definition.

---

## Minimal Examples

### Growing offspring

```yml
Components:
  Growup: Patch

Growup:
  GrowTime: 2400
  InheritTame: true
  Grown:
    - Prefab: Boar
      Weight: 1
```

### Permanent offspring (never grows up)

```yml
Components:
  Growup: Remove
```
