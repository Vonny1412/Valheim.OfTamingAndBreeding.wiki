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

Effects:
  RemoveEffects:
  DebugEffects:

Components:
  Character:
  Growup:

Character:
  Name:
  Scale:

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
  RemoveEffects:
```

If the offspring prefab **does not exist**, OTAB can create it by cloning an existing prefab.

* If the prefab already exists, `Clone` is ignored.
* If the prefab does not exist, `Clone.From` is required.

---

## Effects

### Effects.RemoveEffects

Remove specific effects from the cloned prefab.  
Effects are removed by matching their prefab name.  

Currently supported components:
* `FootStep`

If an effect name does not exist, it is ignored.  
To list available effects for a prefab, you can enable debug output (see below).  

### Effects.DebugEffects

Prints all removable effect prefab names of the cloned prefab to the console/log.  
Use this to identify names for `Clone.RemoveEffects`.  
No changes are made to the prefab.  

---

## Components

```yml
Components:
  Character: Patch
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

* `Character: Patch`
* `Growup: Inherit`

### Rules

* `Character` **cannot be removed**
* `Growup` **can be removed**
* If a component is set to `Patch`, the matching section must exist.
* If a section exists but the component is set to `Inherit`, the section is ignored.

---

## Character

```yml
Character:
  Name: $my_baby_name
  Scale: 0.6
```

Defines the offspring’s visible identity and scaling behavior.  

### Fields

| Field                 | Description                                     |
| --------------------- | ----------------------------------------------- |
| `Name`                | Override display name (can be localization key) |
| `Scale`               | Scales the offspring model                      |

### Scaling Behavior

If `Scale` is not `1`:  

* Model is scaled
* Visual effects are scaled
* Animation speed is adjusted
* Death effects are cloned once so they can be scaled independently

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
* `TamesStickToFaction`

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
  TamesStickToFaction: false
```

This separation ensures that offspring configuration remains focused on growth and baby behavior, while faction and grouping logic belongs to the adult creature definition.

---

## Minimal Examples

### Growing offspring

```yml
Components:
  Character: Patch
  Growup: Patch

Character:
  Scale: 0.6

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
  Character: Patch
  Growup: Remove

Character:
  Scale: 0.5
```
