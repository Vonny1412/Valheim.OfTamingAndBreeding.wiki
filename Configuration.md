This page documents all configuration sections of  
`Vonny1412.OfTamingAndBreeding.cfg`.  

The structure below matches the exact section names used in the config file.  

Clients automatically receive all synchronized gameplay values from the server.  
Client-only UI settings are not synchronized.  

---

## UI - Hovertext

These settings control the display of creature and egg hover text.  
They affect visual presentation only and do not change gameplay logic.  

```
[UI - Hovertext]
```

### ShowConsumeItems

Show consumeable items in creature hover text.

### ShowLovePoints

Display accumulated love points in the creature hover text.

### ShowPregnancyTimer

Display remaining pregnancy time in the hover text.

### ShowFedTimer

Display fed/starving timer in hover text.

### ShowHungryTimer

If enabled, the timer is also shown while the creature is hungry (negative remaining time).

### ShowSeconds

Include seconds in hover timers.  

* `false` → days / hours / minutes
* `true` → days / hours / minutes / seconds

### UseIngameTime

Controls how timer values are formatted.  

* `true` → uses Valheim in-game time
* `false` → uses real-time seconds

### ColorGood / ColorNormal / ColorBad

Defines the colors used for hover text states.  

* **Good** → positive or healthy states
* **Normal** → neutral information
* **Bad** → warnings or critical states

Accepted formats:

* Hex values (`#RRGGBB`)
* Unity-supported color names

---

## UI - Hud

These settings control percentage displays shown in the HUD.

```
[UI - Hud]
```

### ShowEggGrowProgress

Display egg growth progress as a percentage next to the egg name.

### ShowTamingProgress

Display taming progress as a percentage next to the creature name.

### ShowOffspringGrowProgress

Display offspring growth progress as a percentage next to the creature name.

### ProgressPrecision

Controls rounding precision of all percentage displays.

Lower values result in smoother percentage updates.

Accepted values:

```
1, 0.5, 0.25, 0.2, 0.1, 0.05,
0.025, 0.02, 0.01, 0.005,
0.0025, 0.002, 0.001
```

Display-only setting — does not affect gameplay logic.

---

## Server - Data

Controls how OTAB resolves world data folders inside the `Data/` directory.  

These settings are read on world/server start and are **not synchronized**.  

```
[Server - Data]
```

### DefaultWorldDirectory

Defines the fallback world folder name used when no folder matching the current world name exists.

Default value:

```
default
```

If OTAB cannot find: `Data/<WorldName>/`  
it will automatically use: `Data/<DefaultWorldDirectory>/`  

**Important Notes:**

* This setting is read on world/server start.
* Changing it requires a restart.
* The fallback folder is only used if **no matching world folder exists**.
* OTAB never loads multiple world folders at the same time.

The underscore (`_`) prefix is used to exclude:  

* files
* category folders (`Creatures`, `Eggs`, etc.)
* pack folders

However:  

> World folders directly inside `Data/` are never excluded by prefix.

`Data/_default/` is still treated as a valid fallback folder.  

The underscore exclusion system only applies to content folders below the world level.  

---

## Server - Cache

These settings control OTAB’s world data caching system.  

Cache settings are marked as **Advanced** in the in-game Configuration Manager.  
Enable the **Advanced** checkbox to make them visible.  

Important:

* Cache settings are **not synchronized**
* They are **read on world/server start**
* Changing them requires a restart

```
[Server - Cache]
```

---

### WriteClientCacheFile

Allow clients to create and use a local OTAB cache file.

* `true` → clients reuse cached data on reconnect
* `false` → data is always requested from the server

Disabling increases network traffic.

---

### WriteServerCacheFiles

Write debug files on the server:

* cleaned YAML data
* unencrypted cache file

Useful for debugging and data cleanup.

---

### CacheFileName

Defines the cache file name used on the client.

This is not a file path.
It must not contain folders or file extensions.

Example:

```
CacheFileName = local-{world}-{seed}
```

Results in:

```
BepInEx/cache/Vonny1412.OfTamingAndBreeding/local-NewWorld-Seed.cache
```

#### Supported placeholders

* `{world}` → world name
* `{seed}` → world seed

Use a unique name per server to avoid cache collisions.

---

### CacheFileCryptKey

Key used to obfuscate the cache file.

Important:

* The key is sent from server to client
* This is NOT secure encryption
* Do NOT use real passwords

Purpose:

* Discourage casual inspection
* Make creature behavior less easily spoiled

---

## Server - Gameplay

Server-authoritative gameplay rules.

These settings are synchronized to all clients.
Clients cannot override them.

```
[Server - Gameplay]
```

---

### DefaultStarvingGraceFactor

Global fallback value for `StarvingGraceFactor`.  

This value is used when:  

* a creature is **not modified by OTAB**, or
* the creature’s YAML does **not define `StarvingGraceFactor`**

Calculation:  

```
StarvingAfter = fedDuration × (1 + factor)
```

Where:  

* `fedDuration` is the creature’s effective fed duration
* `factor` is either:
  * the creature-specific `StarvingGraceFactor`, or
  * this global default value

**Practical Meaning:**

Defines how long a creature remains in the **Hungry** state before entering the **Starving** state.  

* `0` → becomes Starving immediately after fed timer expires
* `> 0` → adds proportional tolerance based on fed duration
* higher values → much longer grace period

Example (FedDuration = 600, factor = 5):  

```
600 × (1 + 5) = 3600 seconds
```

---

### GlobalPregnancyDurationFactor

* Multiplies the base **PregnancyDuration** used for pregnancy progress.
* Increasing the factor slows pregnancy globally.
* This change applies **immediately**, but can instantly finish ongoing pregnancy on the next update.
* If you want to avoid sudden completions, don’t drastically reduce this value while any pregnancy is in progress.

---

### GlobalFedDurationFactor

* Multiplies a creature’s **FedDuration** (how long it stays “fed” after eating).
* Increasing the factor makes animals stay fed longer.
* Decreasing the factor can make animals become **Hungry / Starving earlier** (or immediately if they’re already close to the threshold).
* Safe to change during runtime, but expect immediate state changes (hover text and behavior may update right away).

---

### GlobalTamingTimeFactor

* Multiplies the base **TamingTime** used for taming progress.
* This change applies **immediately**, but can have **surprising effects** because Valheim computes “tameness” based on remaining time relative to `m_tamingTime`:  
  `tameness = (1 - clamp01(remainingTime / tamingTime)) * 100`
* Increasing the factor slows taming globally.
* **Decreasing** the factor can cause animals that are currently being tamed to **finish instantly** on the next taming update tick (because `remainingTime / tamingTime` suddenly becomes small).
* If you want to avoid sudden completions, don’t drastically reduce this value while taming is in progress.

---

### GlobalGrowTimeFactor

Multiplies growth timers for:

* **EggGrow** (egg hatching)
* **Growup** (offspring growing into adult prefabs)

This change applies **immediately**, and can trigger instant growth if the new grow time is below the already elapsed time.

**Why**

* Growup checks: `timeSinceSpawned > growTime`
* EggGrow checks: `nowSeconds > growStart + growTime`

**Practical impact**

* Increasing the factor slows hatching / growing globally.
* **Decreasing** the factor can cause eggs or offsprings to **hatch/grow instantly** on the next update.

**Note**

* Eggs only progress when stack size is **exactly 1** (Valheim behavior).

---

### RequireFoodDroppedByPlayer

Controls whether only player-dropped food contributes to:

* feeding
* taming progress
* breeding stimulation

Prevents ecosystem-based auto-taming chains.

---

### UseBetterSearchForFood

Replaces deterministic food targeting with a weighted system.

Result:

* more natural feeding behavior
* reduced synchronized movement patterns

---

### TamingSlowdownPerStar

Reduces taming progress based on star level.

Formula:

```
progress /= (1 + stars × value)
```

Example (base time = 100s, value = 1.0):

* 0★ → 100s
* 1★ → 200s
* 2★ → 300s

Set to `0` to disable.

---

### MourningResetsLovePoints

If enabled, love points are reset when the mourning period expires.

Does not affect the mourning duration itself.
Mourning timing is controlled via YAML (`PartnerRecheckSeconds`).

---

## Server - Creature Level & Loot Control

Controls OTAB integration with
**Creature Level & Loot Control (CLLC)**.

These weights are relative probabilities.
Higher values increase selection chance.
Setting a weight to `0` disables that source.

```
[Server - Creature Level & Loot Control]
```

---

## Infusion Weights

### Infusion_WeightDirectParent

Weight for inheriting infusion from the direct parent.

### Infusion_WeightCurrentPartner

Weight for inheriting infusion from the current breeding partner.

### Infusion_WeightAnyNearby

Weight for inheriting infusion from nearby eligible creatures within range.

### Infusion_WeightRandomNew

Weight for assigning a completely new random infusion.

### Infusion_WeightNone

Weight for applying no infusion.

### Infusion_SearchRange

Maximum search radius (in meters) for infusion inheritance checks.

---

## Effect Weights

### Effect_WeightDirectParent

Weight for inheriting effect from the direct parent.

### Effect_WeightCurrentPartner

Weight for inheriting effect from the current breeding partner.

### Effect_WeightAnyNearby

Weight for inheriting effect from nearby eligible creatures within range.

### Effect_WeightRandomNew

Weight for assigning a completely new random effect.

### Effect_WeightNone

Weight for applying no effect.

### Effect_SearchRange

Maximum search radius (in meters) for effect inheritance checks.

---

## Final Notes

* Server settings are authoritative
* Clients automatically receive synchronized gameplay values
* UI settings are client-side only
* Cache settings require restart
* CLLC settings require CLLC mod to be installed
