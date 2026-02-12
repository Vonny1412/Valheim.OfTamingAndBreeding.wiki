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
* Conditional aggression (e.g. only when starving)

This enables scenarios like:

* Territorial animals that tolerate others — until food runs out
* Dangerous tames that require management
* Creatures that are safe companions *most of the time*

### Example: Deathsquito

For aggressive creatures like Deathsquitos, OTAB can be configured so that:

* They are tameable
* They follow normal behavior when fed
* They may attack players **only when starving**

This keeps them dangerous without making them uncontrollable.

---

## Starvation as a Behavioral State (Not Just Hunger)

OTAB introduces a distinction between **Hungry** and **Starving**.

Vanilla Valheim only tracks whether a creature is fed or not.
OTAB extends this with an additional state:

* **Hungry** → fed timer expired (vanilla state)
* **Starving** → hungry long enough that behavioral rules may change

This allows hunger to become a **situational modifier**, not an immediate punishment.

## Grace Period Model

Starvation does not begin immediately after the fed timer expires.

Instead, each creature defines a:

```yaml
StarvingGraceMultiplier: 5
```

Starving is calculated as:

```
StarvingAfter = now + FedDuration × (1 + StarvingGraceMultiplier)
```

This means:

* Hunger begins when the fed timer ends
* Starvation begins only after an additional grace period
* The grace period scales naturally with the creature’s fed duration

Example with vanilla values:

* `FedDuration: 600`
* `StarvingGraceMultiplier: 5`

→ Starvation occurs after 3600 seconds (two in-game days)

This makes starvation:

* Predictable
* Proportional to feeding frequency
* Adjustable per creature

---

## Starvation Is Independent of Taming Restrictions

Starvation timing is updated whenever a creature consumes food.

Importantly:

* Starvation state does **not** depend on `RequireFoodDroppedByPlayer`
* Any consumed food affects starvation timing
* Player-dropped restrictions only control:

  * Taming progression
  * Reproduction eligibility
  * Fed timer reset logic

This separation ensures:

* Behavioral realism is preserved
* Taming remains intentional
* Starvation cannot be exploited via feeding edge cases

A starving creature that finds food will calm down —
regardless of who originally dropped it.

---

## MonsterAI vs AnimalAI: Different Responses to Starvation

Starvation affects AI types differently.

### MonsterAI Creatures

For creatures using `MonsterAI`:

* Starving aggression may trigger combat (`WhenStarving`)
* If combat blocks feeding behavior,
  OTAB allows food consumption to override combat
* If food is successfully consumed, combat may end naturally

This prevents deadlock scenarios such as:

> Creature attacks because it is starving  
> Combat prevents eating  
> Creature remains permanently aggressive  

Instead, food can break the aggression cycle.

### AnimalAI Creatures

Creatures using `AnimalAI` retain their natural behavior:

* They may flee
* They may panic

This preserves:

* Instinct-driven prey behavior
* Natural variation between creature types

As a result:

* Monsters appear driven by hunger
* Animals appear driven by instinct

The difference is intentional.

---

## Starvation as a Composable Modifier

Starvation by itself does nothing.

It only has gameplay impact if paired with rules such as:

```yaml
TamesCanAttackPlayer: WhenStarving
TamesCanAttackTames: WhenStarving
```

This makes starvation a **behavioral trigger**, not a hardcoded penalty.

A creature can:

* Become aggressive when starving
* Remain socially restricted
* Lose privileges
* Potentially suffer health penalties (optional future extensions)

Starvation is not a script.

It is a condition other systems may react to.

---

## Why This Design Matters

The goal is not to punish players for forgetting to feed creatures.

The goal is to create creatures that:

* React differently under stress
* Change behavior situationally
* Can be calmed intentionally
* Require attention without constant micromanagement

Feeding becomes:

* A management tool
* A social stabilizer
* A behavioral reset mechanism

Not merely a timer.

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

