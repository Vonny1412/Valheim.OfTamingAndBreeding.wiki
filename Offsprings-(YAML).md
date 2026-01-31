
This page documents the **`Offsprings` YAML format** used by **Of Taming and Breeding (OTAB)**.

Offsprings are special prefabs created for breeding results. They are designed to behave like **passive baby creatures** and can optionally grow into one or more adult prefabs.

One YAML file corresponds to one offspring prefab.

---

## File Location

Offspring files must be placed inside an `Offsprings` directory:

`Data/<WorldName>/Offsprings/`

Example:

`Data/MyWorld/Offsprings/Boar_piggy.yml`

The filename (without `.yml`) must match the offspring prefab name.

---

## Basic Structure

```yml
Clone:
  From: Boar   # optional (only needed if the prefab does not exist)

Components:
  Character: Patch
  Growup: Inherit

Character:
  ...

Growup:
  ...
```

---

## Clone Section (Optional)

If the offspring prefab **does not exist**, OTAB can create it by cloning an existing prefab.

```yml
Clone:
  From: Boar
```

* If the prefab already exists, `Clone` is ignored.
* If the prefab does not exist, `Clone.From` is required.

---

## Components Section

The `Components` section controls how OTAB handles the prefab’s components.

```yml
Components:
  Character: Patch
  Growup: Patch
```

### Values

| Value     | Meaning                                                               |
| --------- | --------------------------------------------------------------------- |
| `Patch`   | OTAB applies the YAML section (only fields you set).                  |
| `Inherit` | OTAB keeps the prefab’s original values and ignores the YAML section. |
| `Remove`  | OTAB removes the component (if possible).                             |

### Notes

* `Character` **cannot be removed**
* `Growup` **is optional** and can be removed

Default values:

* `Character: Patch`
* `Growup: Inherit`

---

## Offspring Prefab Rules (Important)

Regardless of YAML, OTAB enforces the following behavior for offspring prefabs:

* Offsprings are **not items** (any `ItemDrop` is removed if present)
* Offsprings **do not procreate** (`Procreation` removed)
* Offsprings **cannot be explicitly tamed** (`Tameable` removed)
* Offsprings **do not drop loot** (`CharacterDrop` removed)
* Offsprings **do not act as aggressive monsters** (`MonsterAI` removed)
* Offsprings always behave like passive animals (`AnimalAI` is ensured)

This guarantees that offsprings remain “babies” and do not interfere with normal creature systems.

---

## Character Section

Defines the offspring’s visible identity and some OTAB behavior rules.

```yml
Character:
  Name: $my_baby_name
  Group: boar
  TamesStickToFaction: false
  Scale: 0.6
```

### Fields

| Field            | Description                                                              |
| ---------------- | ------------------------------------------------------------------------ |
| `Name`           | Overrides the character display name                                     |
| `Group`          | Sets the Valheim character group                                         |
| `TamesStickToFaction` | OTAB feature: keep faction alignment                                     |
| `Scale`          | Scales the offspring model (and adjusts VFX/animation speed accordingly) |

### Scaling Notes

When `Scale` is not `1`:

* The model is scaled
* VFX are scaled
* Animation speed is adjusted to match the scale
* Death effects are cloned once so they can be scaled independently

---

## Growup Section (Optional)

Controls whether and how an offspring grows into an adult prefab using Valheim’s native `Growup` behavior.

```yml
Components:
  Growup: Patch

Growup:
  GrowTime: 3600
  InheritTame: true
  Grown:
    - Prefab: Boar
      Weight: 1
```

### Fields

| Field         | Description                                                         |
| ------------- | ------------------------------------------------------------------- |
| `GrowTime`    | Time in seconds until growing up                                    |
| `InheritTame` | If true, the grown creature inherits the tamed state                |
| `Grown`       | Required list of possible grown prefabs (weighted random selection) |

### Grown List (Required for Patch)

```yml
Grown:
  - Prefab: Boar
    Weight: 1
```

* OTAB builds a weighted list (`m_altGrownPrefabs`)
* Valheim selects from this list when the offspring grows up

---

## Keeping Offsprings Small Forever

You can disable growth entirely by removing the `Growup` component:

```yml
Components:
  Growup: Remove
```

With `Growup` removed, the offspring will **never grow up** and stays small permanently.

This works because Valheim’s growup logic only runs when a valid `Growup` component exists.

---

## Minimal Example (Growing baby)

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

---

## Minimal Example (Permanent baby)

```yml
Components:
  Character: Patch
  Growup: Remove

Character:
  Scale: 0.5
```
