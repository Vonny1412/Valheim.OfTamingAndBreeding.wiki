OTAB introduces a collection of **independent, composable behavior rules**
that together allow creatures to feel more **alive, reactive and situational** —
without hardcoding assumptions about how a creature *must* behave.

This page explains the **design goals** behind OTAB’s behavior systems
and highlights what kinds of behavior can be expressed.

---

## Design Goal: Believable, Not Scripted

Vanilla Valheim creatures often behave in ways that are:

* Technically correct
* Deterministic
* Easy to predict
* Sometimes unintentionally exploitable

OTAB does not aim to replace vanilla AI.
Instead, it **augments and constrains behavior** in places where predictability
breaks immersion or causes systemic problems.

The goal is not realism for realism’s sake,
but **behavior that players can reason about** and that feels intentional.

---

## Explicit Feeding & Intentional Taming

One core design decision in OTAB is separating:

* *Eating*
* *Being fed*
* *Becoming tame*
* *Being allowed to reproduce*

### Player-Dropped Food as a Trigger

With `RequireFoodDroppedByPlayer` enabled:

* Animals may still eat any nearby food
* But **only player-dropped food**:
  * Starts fed timers
  * Advances taming
  * Enables reproduction

This avoids situations like:

* Wolves taming themselves after killing prey
* Passive breeding loops from ambient drops
* Accidental taming without player intent

Taming and breeding become **explicit player actions**, not environmental accidents.

---

## Weighted Food Search (Less Robotic AI)

Vanilla food search logic is deterministic:

> “Always go to the nearest food.”

OTAB optionally replaces this with a **weighted search system**:

* Nearby food has higher weight
* Distant food has lower weight
* Selection is randomized, not fixed

Result:

* Animals spread out more naturally
* Feeding does not look synchronized
* Movement feels less mechanical

This change is subtle, but dramatically improves perceived behavior quality
without adding expensive logic.

---

## Situational Aggression & Social Rules

OTAB allows fine-grained control over **who can attack whom**, and **when**.

Examples include:

* Tamed creatures attacking other tamed creatures
* Tamed creatures attacking players
* Conditional aggression (e.g. only when hungry)

This enables scenarios like:

* Territorial animals that tolerate others — until food runs out
* Dangerous tames that require management
* Creatures that are safe companions *most of the time*

### Example: Deathsquito

For aggressive creatures like Deathsquitos, OTAB can be configured so that:

* They are tameable
* They follow normal behavior when fed
* They may attack players **only when hungry**

This keeps them dangerous without making them uncontrollable.

---
## Environmental Constraints on Reproduction

OTAB allows reproduction rules to depend on **environmental state** —
within the boundaries of what is explicitly implemented.

Currently supported examples include:

* Disabling reproduction while swimming

This avoids immersion-breaking behavior such as:

* Land animals becoming pregnant or giving birth while swimming

The goal is not to simulate biology in detail,
but to prevent situations that feel unintuitive or clearly unintended.

> **Note:**  
> Additional constraints such as *solid ground*, *shelter*, or *cover requirements*
> are **not implemented at this time**, but are considered viable future extensions.

---

## Partner Binding & Mourning (Behavioral Continuity)

OTAB’s procreation system introduces **partner binding per cycle**.

While technically part of reproduction,
this also has strong behavioral implications:

* Creatures do not instantly switch partners
* Loss of a partner triggers a mourning phase
* Bonded behavior remains stable until a cycle ends

This prevents:

* Rapid partner switching in crowded areas
* Mixed offspring outcomes in a single cycle
* Unintuitive reproduction behavior

The result is behavior that feels **consistent over time**, not opportunistic.

---

## Independent Systems, Composable Behavior

All behavior features are:

* Independent
* Optional
* Explicitly configured
* Server-authoritative

This allows combinations such as:

* A creature that is tameable but socially aggressive
* A passive breeder that refuses to reproduce while swimming
* A dangerous tame that requires constant feeding
* A peaceful animal that only reproduces under strict conditions

No single rule defines behavior.
Behavior emerges from **how rules are combined**.

---

## Why This Matters

OTAB’s behavior systems are not about making creatures stronger or weaker.

They are about making them:

* Predictable without being boring
* Dangerous without being unfair
* Manageable without being trivial
* Alive without being random

Creature behavior becomes something players **learn, plan around and respect** —
not something they exploit or ignore.

