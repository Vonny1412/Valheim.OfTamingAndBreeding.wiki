## Design Goal: Multi-Stage Creature Progression

OTAB treats **eggs, offsprings and creatures** as part of a single,
explicit **progression pipeline**.

In vanilla Valheim, creatures already progress through a simple
life cycle:

```

Egg → Offspring → Adult Creature

```

OTAB builds on this foundation by allowing additional
**intentional intermediate stages** within that progression.

Instead of always following a single fixed path,
OTAB allows creatures to pass through multiple controlled states.

This enables:

* Indirect taming paths
* Ritual-based acquisition
* Lore-driven creature progression
* Stable, predictable behavior across restarts

Eggs and offsprings are not separate features —
they are **building blocks of the same system**.

---

## Vanilla Foundations (Respected, Not Replaced)

OTAB keeps Valheim’s vanilla mechanics intact where applicable:

* Fire requirements
* Roof requirements
* Cover percentage checks
* Growth timers
* Hatch conditions

If an egg or offspring only uses vanilla-style rules,
it behaves exactly as players expect.

OTAB extends these rules **without breaking the mental model**.

---

## Explicit States Instead of Implicit Transitions

Both eggs and offsprings in OTAB progress through **explicit states**.

Conceptually:

```

Egg (inactive)
→ Growing Egg
→ Hatch Result (Egg / Offspring / Item)
→ Growing Offspring
→ Adult Creature

```

Compared to vanilla, OTAB simply allows **more possible transitions**
between these stages.

Each state:

* Is evaluated server-side
* Is persisted via ZDOs
* Survives restarts without skipping steps

This makes complex designs possible without fragile timing hacks.

---

## Multi-Stage Eggs (Matryoshka Eggs)

OTAB supports eggs that do **not always hatch directly into an offspring**.

Instead, an egg may:

* Hatch into another egg
* Produce an intermediate item
* Start a new grow → hatch cycle

These are often referred to as **Matryoshka eggs**.

### Why This Exists

Some designs require layered progression, for example:

* Ritual chains
* Transformation processes
* Gradual awakenings
* Boss-related progression paths

A single grow timer cannot represent these cleanly.

---

## Ritual Eggs & Player Presence

Some eggs in OTAB are intentionally designed as **ritual-based**.

Unlike normal eggs, these may require:

* Player presence
* Repeated interaction
* Multiple grow/hatch cycles

### Design Difference to Vanilla

Vanilla eggs typically allow the following pattern:

```

Place egg → leave area → return later → egg hatched

```

Ritual and multi-stage eggs intentionally limit this behavior.

If a player leaves:

* The current stage may finish
* The next stage will not progress automatically
* Further interaction is required

This keeps ritual outcomes **intentional**, not passive.

---

## Waking Items (Pseudo-Eggs)

During development, a class of items emerged naturally:
**Waking items**.

These items:

* Behave internally like eggs
* Represent unstable or incomplete states
* Require further progression to resolve

They commonly use the `Waking *` naming convention,
but this is only a convention — not a technical requirement.

Waking items represent:

* Dormant entities
* Interrupted transformations
* Incomplete awakenings

They exist **between item, egg and creature**.

---

## Offsprings as Active Progression Stages

In OTAB, offsprings are **not just small adults**.

They are first-class progression stages.

An offspring can:

* Be tameable while the adult is not
* Require feeding, care or time
* Transition into a different creature
* Permanently remain in its juvenile form

---

## Example: Indirect Abomination Taming

A practical example of this system is the **Abomination**.

* The adult Abomination is **not directly tameable**
* Instead, a ritual egg is created
* That egg hatches into a **Growing Abomination (offspring)**
* This offspring must be tamed while growing
* Only then does it mature into a tamed adult Abomination

This preserves:

* Vanilla creature identity
* Progression balance
* Intentional player effort

Without introducing global “everything is tameable” behavior.

---

## Visual Design Choices

OTAB avoids snapshotting or cloning tinted meshes.

Instead:

* Egg and offspring **icons** may be tinted
* Original models remain unchanged

This keeps assets:

* Compatible with other mods
* Visually consistent
* Easy to extend later

Custom icons are planned but not required.

---

## Design Philosophy Summary

Eggs and offsprings in OTAB are not shortcuts.

They exist to enable:

* Intentional progression
* Ritual-based mechanics
* Multi-stage transformations
* Lore-driven acquisition paths

Without turning creature acquisition into
a passive or purely timer-based system.

Progression in OTAB is meant to be **observed, understood and chosen**.
```
