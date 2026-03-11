OTAB uses a small set of **behavior conditions** to control aggression, interaction and social relationships between creatures.

These conditions are intentionally simple.
Complex behavior emerges from **how they are combined**, not from individual rules.

This page documents the **exact semantics** of those conditions and how OTAB resolves enemy relationships at runtime.

---

# Aggression Conditions

The following aggression conditions exist:

* `Never`
* `Always`
* `WhenFed`
* `WhenHungry`
* `WhenStarving`

These conditions are **always evaluated from the perspective of the creature that owns the field**.

For example:

```
CanAttackPlayer: WhenStarving
```

means:

> This creature is allowed to attack players **only when it is starving**.

It does **not** describe the player's state.

---

# Hunger and Starvation Semantics

OTAB distinguishes between three feeding states:

* **Fed** → fed timer active
* **Hungry** → fed timer expired
* **Starving** → hungry long enough to exceed the starvation threshold

Starvation is therefore a **delayed state**, not an immediate consequence of hunger.

Because of this distinction:

* `WhenHungry`
* `WhenStarving`

represent **very different behavioral situations**.

---

# Starvation Behavior and Combat Priority

When a creature becomes **starving**, OTAB forces a behavioral priority change:

> Starving creatures will **always prioritize consuming food on the ground**, even if they are currently engaged in combat.

This rule exists to prevent deadlock scenarios such as:

```
Creature becomes starving
→ starvation triggers aggression
→ creature enters combat
→ combat prevents eating
→ starvation aggression never ends
```

Allowing food consumption to interrupt combat ensures that starvation can **naturally resolve itself**.

Once food is consumed:

* the starvation timer is refreshed
* the creature is no longer starving
* aggression conditions depending on starvation are no longer valid

---

# Starvation vs `RequireFoodDroppedByPlayer`

The configuration option:

```
RequireFoodDroppedByPlayer
```

only controls whether consumed food is allowed to trigger the **Fed timer**.

It **does not affect starvation timing**.

This means that even if a creature consumes food that was **not dropped by a player**:

* the starvation timer is refreshed
* the creature is no longer starving
* the creature may still remain **hungry**

This separation ensures that starvation behavior remains **biologically believable**, while taming mechanics remain **player-driven**.

---

# Example: `CanAttackPlayer: WhenStarving`

Consider the configuration:

```
CanAttackPlayer: WhenStarving
```

In this situation:

* the creature behaves normally while fed
* it becomes potentially hostile once starvation begins

However, this aggression is **relatively controllable**.

A player can interrupt the aggression by dropping food nearby.

The sequence becomes:

1. creature detects food
2. starvation forces food priority
3. creature consumes food
4. starvation resets
5. aggression condition becomes false

As a result, the creature stops attacking.

---

# Behavior of `WhenHungry`

Using:

```
CanAttackPlayer: WhenHungry
```

creates a much more dangerous situation.

A creature that is **hungry but not starving** still has sufficient energy to prioritize combat behavior.

In this state:

* the creature may **ignore food on the ground**
* combat continues normally

Aggression triggered by `WhenHungry` therefore tends to persist until:

* the creature dies
* the opponent dies
* the opponent becomes unreachable
* combat disengages naturally

This reflects the idea that a creature which is **hungry but not starving** still has enough strength to fight rather than forage.

---

# MonsterAI vs AnimalAI

Starvation-driven aggression primarily affects creatures using **MonsterAI**, because these creatures are capable of entering combat.

Creatures using **AnimalAI** typically react differently:

* they may panic
* they may flee
* they may ignore combat entirely

This preserves the natural behavioral differences between:

* predators
* prey animals

Monster behavior appears **driven by hunger**, while animals remain **instinct-driven**.

---

# Enemy Resolution Model

OTAB evaluates hostility using a custom **IsEnemy resolution system**.

Importantly, aggression rules are **not symmetrical**.

Each creature defines its own behavioral permissions independently.

This means that the relationship between two creatures is determined by **combining both rule sets**.

---

# Asymmetrical Aggression

Example:

Creature **A**

```
CanBeAttackedByTamed: Never
```

Creature **B**

```
CanAttackTamed: Always
```

Result:

**Creature B will attack creature A.**

The reason is that the final enemy decision considers the **combined rule set** rather than evaluating each rule in isolation.

---

Another example:

Creature **A**

```
CanBeAttackedByTamed: Always
```

Creature **B**

```
CanAttackTamed: Never
```

Result:

**Creature B will still attack creature A.**

In this situation creature **A effectively permits hostility**, allowing the relationship to resolve as hostile even though creature **B would not normally initiate it on its own.

---

# Simplified Enemy Resolution Model

The following pseudocode illustrates the general resolution order used by OTAB.

This model is **simplified for documentation purposes** and does not exactly mirror the implementation.

```
if NeverEver:
    return false

if Player vs Tamed:
    return ConditionResult

if Creature vs Creature:
    if SameGroup and GroupCondition and (not BothTamed or TamedCondition):
        return true

    else if SameFaction and FactionCondition and (not BothTamed or TamedCondition):
        return true

    else if BothTamed and TamedCondition:
        return Vanilla(with target treated as not tamed)

    else:
        return Vanilla

otherwise:
    return Vanilla
```

This layered evaluation allows OTAB to extend hostility logic **without completely replacing vanilla behavior**.

---

# Interaction Conditions

Interaction conditions control whether a player can interact with a creature.

Supported interaction conditions include:

* `Always`
* `WhenFed`
* `WhenNotStarving`

Possible interactions include:

* petting
* commanding
* renaming

---

# `Interactable: WhenFed`

If a creature uses:

```
Interactable: WhenFed
```

then interaction is only allowed while the creature is **fed**.

Once the creature becomes **hungry**, interaction becomes unavailable.

This affects:

* petting
* commanding
* renaming

The intention is to ensure that the hunger system has **visible gameplay consequences**.

---

# Command Loss when Hunger Begins

If a creature that is currently following the player becomes **hungry**, OTAB resets active command states.

The following states are cleared:

* follow target (`"... follows you"`)
* patrol target (`"... stays"`)

This ensures that hungry creatures cannot remain permanently bound to player commands.

---

# `TamedStayNearSpawn`

After losing commands, creature behavior depends on the configuration:

```
TamedStayNearSpawn
```

If this option is **enabled**, and the creature is still within a reasonable distance of its spawn location, it will return to the area around its spawn point.

The distance check is based on:

```
m_randomMoveRange × <multiplier>
```

The multiplier is configurable and determines how far creatures may roam before returning.

---

# When Creatures Are Too Far Away

If a creature is:

* too far from its spawn location
* or `TamedStayNearSpawn` is disabled

the creature will simply **wander randomly**.

This behavior reflects a simple assumption:

A creature that is

* hungry or starving
* refusing interaction
* far from its home territory

may simply **not be able to find its way back on its own**.
