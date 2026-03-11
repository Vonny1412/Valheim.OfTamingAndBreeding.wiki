OTAB introduces a collection of **independent, composable behavior rules**
that together allow creatures to feel more **alive, reactive and situational** —
without hardcoding assumptions about how a creature *must* behave.

This page explains the **design philosophy** behind OTAB’s behavior systems
and how these systems shape creature behavior.

For the exact rule semantics, condition evaluation and enemy resolution logic,
see **Behavior Conditions & Enemy Resolution**.

---

# Design Goal: Believable, Not Scripted

Vanilla Valheim creatures often behave in ways that are:

* technically correct
* deterministic
* easy to predict
* sometimes unintentionally exploitable

OTAB does not aim to replace vanilla AI.

Instead, it **augments and constrains behavior** in places where predictability
breaks immersion or causes systemic problems.

The goal is not realism for realism’s sake,
but **behavior that players can reason about** and that feels intentional.

---

# Explicit Feeding & Intentional Taming

One core design decision in OTAB is separating:

* *Eating*
* *Being fed*
* *Becoming tame*
* *Being allowed to reproduce*

## Player-Dropped Food as a Trigger

Animals may still eat food they find nearby.

However, only **player-dropped food** is allowed to trigger systems such as:

* taming progression
* reproduction eligibility
* fed timers

This avoids situations such as:

* wolves taming themselves after killing prey
* passive breeding loops from ambient drops
* accidental taming without player intent

Taming and breeding become **explicit player actions**, not environmental accidents.

---

# Weighted Food Search (Less Robotic AI)

Vanilla food search logic is deterministic:

> “Always go to the nearest food.”

OTAB optionally replaces this with a **weighted search system**:

* nearby food has higher weight
* distant food has lower weight
* selection is randomized rather than fixed

The result is subtle but important:

* animals spread out more naturally
* feeding behavior looks less synchronized
* movement appears less mechanical

This change improves perceived behavior quality
without introducing complex or expensive AI logic.

---

# Situational Aggression & Social Rules

OTAB allows fine-grained control over **who can attack whom**, and **when**.

This enables creatures to behave differently depending on their situation.

Examples include:

* territorial animals that tolerate others — until food runs out
* dangerous tames that require management
* creatures that are safe companions most of the time

### Example: Deathsquito

For aggressive creatures like Deathsquitos, OTAB can be configured so that:

* they are technically tameable
* they behave normally while fed
* starvation may cause them to become hostile again

This keeps them dangerous without making them uncontrollable.

---

# Starvation as a Behavioral State

OTAB introduces a distinction between **Hungry** and **Starving**.

Vanilla Valheim only tracks whether a creature is fed or not.
OTAB extends this by allowing hunger to evolve into a more severe state.

The intention is not to punish players for missing a feeding timer,
but to allow hunger to become a **situational modifier**.

A creature that remains hungry long enough may eventually reach a point
where its behavior changes.

This allows hunger to influence:

* aggression
* social tolerance
* interaction permissions
* creature stability

without forcing constant micromanagement.

---

# Behavioral Layers

Creature behavior in OTAB emerges from several **independent behavioral layers**.

Examples include:

* feeding state (fed, hungry, starving)
* social permissions (who may attack whom)
* environmental constraints
* reproduction rules
* interaction permissions

Each system operates independently.

This allows creatures to exhibit complex and situational behavior
without requiring complicated AI scripts.

Instead of a single large behavior system, OTAB relies on
**small rules that combine into larger patterns**.

---

# Environmental Constraints on Reproduction

OTAB allows reproduction rules to depend on **environmental state** —
within the boundaries of what is explicitly implemented.

Currently supported examples include:

* disabling reproduction while swimming

This avoids immersion-breaking situations such as:

* land animals becoming pregnant or giving birth while swimming

The goal is not to simulate biology in detail,
but to prevent situations that feel clearly unintended.

> **Note:**
> Additional constraints such as *solid ground*, *shelter*, or *cover requirements*
> are not implemented at this time but remain possible future extensions.

---

# Partner Binding & Mourning (Behavioral Continuity)

OTAB’s procreation system introduces **partner binding per cycle**.

While technically part of reproduction,
this also has strong behavioral implications.

* creatures do not instantly switch partners
* loss of a partner triggers a mourning phase
* bonded behavior remains stable until a cycle ends

This prevents situations such as:

* rapid partner switching in crowded areas
* mixed offspring outcomes within a single cycle
* unintuitive reproduction behavior

The result is behavior that feels **consistent over time**,
rather than opportunistic.

---

# Independent Systems, Composable Behavior

All behavior systems in OTAB are designed to be:

* independent
* optional
* explicitly configured
* server-authoritative

This allows combinations such as:

* a creature that is tameable but socially aggressive
* a passive breeder that refuses to reproduce while swimming
* a dangerous tame that requires constant feeding
* a peaceful animal that only reproduces under strict conditions

No single rule defines behavior.

Instead, behavior emerges from **how rules interact**.

The exact rule semantics and condition evaluation order are documented in
**Behavior Conditions & Enemy Resolution**.

---

# Why This Design Matters

The goal of OTAB’s behavior systems is not to make creatures stronger or weaker.

The goal is to make them:

* predictable without being boring
* dangerous without being unfair
* manageable without being trivial
* alive without being random

Creature behavior becomes something players **learn, plan around and respect** —
not something they simply exploit or ignore.

---

## Kurze Einschätzung

Mit dieser Struktur hast du jetzt eine **sehr saubere technische Dokumentation**:

```
Creature Behavior & Interaction
        ↓
Behavior Conditions & Enemy Resolution
```

Das entspricht tatsächlich ziemlich genau dem Aufbau vieler Engine-Dokus:

* **Concept page**
* **Mechanics page**
