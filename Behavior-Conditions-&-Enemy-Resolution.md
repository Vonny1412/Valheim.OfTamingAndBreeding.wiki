OTAB uses a small set of **behavior conditions** to control hostility, interaction, and social relationships between creatures.

These conditions are intentionally simple.  
Complex behavior emerges from **how they are combined**, not from individual rules.

This page documents the **exact semantics** of those conditions and how OTAB resolves enemy relationships at runtime.

---

## Hostility Conditions

The following hostility conditions exist:

* `Default`
* `Never`
* `Force`
* `WhenFed`
* `WhenHungry`
* `WhenStarving`

These conditions are **always evaluated from the perspective of the creature that owns the field**.

For example:

```yaml
TamedCanAttackPlayer: WhenStarving
```

means:

> This creature is allowed to attack players **only when it is starving**.

It does **not** describe the player's state.

---

## Meaning of the Conditions

### `Default`

`Default` means OTAB does **not** override that interaction.

If no other relevant OTAB rule takes ownership of the interaction, vanilla behavior may still decide the result.

Use `Default` when a creature has **no special behavior** for that relationship.

### `Force`

`Force` means OTAB explicitly allows hostility for that interaction.

If the rule is relevant, OTAB will treat the interaction as hostile and will **not** fall back to vanilla behavior.

### `Never`

`Never` means OTAB explicitly blocks hostility for that interaction.

If the rule is relevant, OTAB will treat the interaction as **non-hostile** and will **not** fall back to vanilla behavior.

### Conditional Values

The conditional values are:

* `WhenFed`
* `WhenHungry`
* `WhenStarving`

These are explicit OTAB override rules.

That means:

* if the condition is met, OTAB allows hostility
* if the condition is not met, OTAB denies hostility
* vanilla behavior is **not** used as fallback for that interaction

So for example:

```yaml
TamedCanAttackPlayer: WhenStarving
```

means:

* starving → may attack
* not starving → may **not** attack
* OTAB has already decided, so vanilla is not asked to decide instead

---

## Hunger and Starvation Semantics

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

## Starvation Behavior and Combat Priority

When a creature becomes **starving**, OTAB forces a behavioral priority change:

> Starving creatures will **always prioritize consuming food on the ground**, even if they are currently engaged in combat.

This rule exists to prevent deadlock scenarios such as:

```text
Creature becomes starving
→ starvation triggers hostility
→ creature enters combat
→ combat prevents eating
→ hostility by starvation never ends
```

Allowing food consumption to interrupt combat ensures that starvation can **naturally resolve itself**.

Once food is consumed:

* the starvation timer is refreshed
* the creature is no longer starving
* hostility conditions depending on starvation are no longer valid

---

## Starvation vs `RequireFoodDroppedByPlayer`

The configuration option:

```yaml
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

## Example: `TamedCanAttackPlayer: WhenStarving`

Consider the configuration:

```yaml
TamedCanAttackPlayer: WhenStarving
```

In this situation:

* the creature behaves normally while fed
* it becomes potentially hostile once starvation begins

However, this hostility is **relatively controllable**.

A player can interrupt the hostility by dropping food nearby.

The sequence becomes:

1. creature detects food
2. starvation forces food priority
3. creature consumes food
4. starvation resets
5. hostility condition becomes false

As a result, the creature stops attacking.

---

## Behavior of `WhenHungry`

Using:

```yaml
TamedCanAttackPlayer: WhenHungry
```

creates a much more dangerous situation.

A creature that is **hungry but not starving** still has sufficient energy to prioritize combat behavior.

In this state:

* the creature may **ignore food on the ground**
* combat continues normally

Hostility triggered by `WhenHungry` therefore tends to persist until:

* the creature dies
* the opponent dies
* the opponent becomes unreachable
* combat disengages naturally

This reflects the idea that a creature which is **hungry but not starving** still has enough strength to fight rather than forage.

---

## MonsterAI vs AnimalAI

Starvation-driven hostility primarily affects creatures using **MonsterAI**, because these creatures are capable of entering combat.

Creatures using **AnimalAI** typically react differently:

* they may panic
* they may flee
* they may ignore combat entirely

This preserves the natural behavioral differences between:

* predators
* prey animals

Monster behavior appears **driven by hunger**, while animals remain **instinct-driven**.

---

## Enemy Resolution Model

OTAB evaluates hostility using a custom **IsEnemy resolution system**.

Importantly, hostility rules are **not symmetrical**.

Each creature defines its own behavioral permissions independently.

This means that the relationship between two creatures is determined by **combining both rule sets**.

---

## Asymmetrical Hostility

Example:

Creature **A**

```yaml
TamedCanBeAttackedByTamed: Never
```

Creature **B**

```yaml
TamedCanAttackTamed: Force
```

Result:

**Creature B will not attack creature A**, because `Never` is an explicit OTAB denial for that relevant interaction.

---

Another example:

Creature **A**

```yaml
TamedCanBeAttackedByTamed: Force
```

Creature **B**

```yaml
TamedCanAttackTamed: Default
```

Result:

**Creature B may attack creature A**, depending on the rest of the relationship context.

`Force` means creature **A** explicitly allows that interaction.  
`Default` means creature **B** does not override it on its own.

Because hostility is resolved from the combined rule set, incoming and outgoing settings can still produce hostility even when only one side actively overrides the default behavior.

---

## Relationship Priority

For creature-vs-creature checks, OTAB resolves relationships in this priority order:

1. **Same Group**
2. **Allied Faction**
3. **Both Tamed**
4. **Tamed vs Wild**
5. **Vanilla fallback** (only if no relevant OTAB override took ownership of the interaction)

This means that higher relationship layers take priority over lower ones.

For example:

* group rules take priority over faction rules
* faction rules take priority over generic tamed rules
* tamed-vs-wild rules are only used when neither side shares group or faction handling

---

## Special Case: Inter-Tamed Group and Faction Hostility

Hostility between **tamed creatures that belong to the same group or faction**
requires **two separate permissions**.

This is intentional and prevents accidental hostility between tamed creatures.

To allow hostility between tamed members of the same group or faction, both of the following must allow it:

* the relationship rule (`TamedCanAttackGroup` or `TamedCanAttackFaction`)
* the general tamed-vs-tamed rule (`TamedCanAttackTamed`)

Example:

```yaml
TamedCanAttackGroup: Force
TamedCanAttackTamed: Force
````

In this configuration the creature may attack **tamed members of its own group**.

---

### Why Two Rules Are Required

Group and faction rules describe **social relationships**, while `TamedCanAttackTamed`
controls whether tamed creatures are allowed to attack each other **at all**.

Without the `TamedCanAttackTamed` permission, OTAB assumes that tamed creatures should **not attack other tamed creatures**, even if a group or faction rule would otherwise allow it.

For example:

```yaml
TamedCanAttackGroup: Force
```

alone **does not enable hostility** between tamed creatures of the same group.

---

### Design Limitation

It is **not possible** to configure a creature so that it attacks **only tamed members of its own group**, while ignoring all other tamed creatures.

For example, the following behavior cannot be expressed:

```
attack tamed creatures of the same group
but ignore other tamed creatures
```

This restriction exists because the `Tamed` relationship layer is evaluated **before** the specific group or faction hostility is finalized.

Allowing such behavior would create ambiguous hostility states between rule layers.

---

### Recommended Solution

If different behavior is required after taming, it is usually better to change the creature’s group instead.

Example:

```yaml
Group: fuling
GroupWhenTamed: fulingtraitor
```

This cleanly separates:

* wild creatures
* tamed creatures

and avoids conflicting hostility rules.

---

## Simplified Enemy Resolution Model

The following pseudocode illustrates the general resolution order used by OTAB.

This model is **simplified for documentation purposes** and does not exactly mirror the implementation.

```text
if a relevant OTAB rule says Never:
    return false

if Player vs Tamed:
    if relevant player rule exists:
        return player rule result
    else:
        return Vanilla

if Creature vs Creature:
    if SameGroup:
        if relevant group rule exists:
            return GroupCondition and (not BothTamed or TamedCondition)
        else:
            return Vanilla

    if AlliedFaction:
        if relevant faction rule exists:
            return FactionCondition and (not BothTamed or TamedCondition)
        else:
            return Vanilla

    if BothTamed:
        if relevant tamed rule exists:
            if TamedCondition:
                return Vanilla(with target treated as not tamed)
            else:
                return false
        else:
            return Vanilla

    if one side is tamed and the other is wild:
        if relevant wild rule exists:
            return WildCondition
        else:
            return Vanilla

return Vanilla
```

A more practical way to read it is:

```text
Default -> OTAB does not decide, vanilla may decide
Force   -> OTAB allows hostility
WhenX   -> OTAB allows hostility only if the condition is met
Never   -> OTAB blocks hostility
```

If a relevant non-`Default` rule is used, OTAB does **not** fall back to vanilla for that interaction.

---

## Interaction Conditions

Interaction conditions control whether a player can interact with a creature.

Supported interaction conditions include:

* `Never`
* `WhenFed`
* `WhenNotStarving`
* `Always`

Possible interactions include:

* petting
* commanding
* renaming

---

## `Interactable: WhenFed`

If a creature uses:

```yaml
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

## Command Loss when Hunger Begins

If a creature that is currently following the player becomes **hungry**, OTAB resets active command states.

The following states are cleared:

* follow target (`"... follows you"`)
* patrol target (`"... stays"`)

This ensures that hungry creatures cannot remain permanently bound to player commands.

---

## `TamedStayNearSpawn`

After losing commands, creature behavior depends on the configuration:

```yaml
TamedStayNearSpawn
```

If this option is **enabled**, and the creature is still within a reasonable distance of its spawn location, it will return to the area around its spawn point.

The distance check is based on:

```text
m_randomMoveRange × 10
```

The multiplier is currently hardcoded and may be added as an option in the configuration later.

---

## When Creatures Are Too Far Away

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