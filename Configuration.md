This page documents the settings in `Vonny1412.OfTamingAndBreeding.cfg`.  
These settings control **data caching, synchronization behavior, and gameplay policies**.  
Clients automatically receive all required values from the server and should **not** modify them.  

---

## Cache Settings

Klar 🙂

## (a) Cache-Beschreibungen glattziehen

Ziel: gleiche Tonalität, keine „not synced“-Stichworte mitten drin, und klar: **nur beim Serverstart relevant**, **Advanced**.

Vorschlag (1:1 austauschbar):

* **WriteClientCacheFile**
  **"Allow clients to create and use a local OTAB cache file. This setting is read on world/server start and is not synchronized during runtime."**

* **WriteServerCacheFiles**
  **"Write debug output on the server (cleaned YAML and an unencrypted cache file). This setting is read on world/server start and is not synchronized during runtime."**

* **CacheFileName**
  **"Template for the cache file name (server-resolved). Supports placeholders like {world} and {seed}. Read on world/server start and not synchronized during runtime."**

* **CacheFileCryptKey**
  **"Key used to obfuscate the cache contents. This is NOT secure encryption—do NOT use real passwords or personal secrets. Read on world/server start and not synchronized during runtime."**

Wenn du es noch kürzer willst, kann man den letzten Satz überall auf denselben Satz reduzieren:
**"Not synchronized; requires world/server restart."**

---

## (b) Wiki-Hinweis (kurz & verständlich)

**Cache settings are Advanced**
OTAB’s cache options are marked as **Advanced** in the in-game Configuration Manager. Enable the **Advanced** checkbox to make them visible.

**Important notes**

* Cache settings are **not synchronized** and are **read on world/server start**. Changing them while the server is running has no effect—restart the world/server.
* `CacheFileCryptKey` only **obfuscates** the cache file and is **not secure encryption**. Do not use real passwords.

```
[Cache]

(admin only) WriteClientCacheFile = false
(admin only) WriteServerCacheDebugFiles = false
(admin only) CacheFileName = MyServer
(hidden) CacheFileCryptKey = MySecretKey
```

> The cache system is used to synchronize **world data** (creatures, eggs, offsprings and behavior rules) from the server to clients.

### WriteClientCacheFile

```
WriteClientCacheFile = false
```

Controls whether clients store a local cache file.  

* `true`: Clients save the received data to disk and reuse it on reconnect.
* `false`: Clients always request the data from the server. No cache file is written; all data stays in memory.

This should be set to true on Server.  
Disabling the cache increases network traffic.  

### WriteServerCacheDebugFiles

```
WriteServerCacheDebugFiles = false
```

Write debug files when creating cache file on server side.  
This should also be set to true on Server.  
Saving these debug files is a good way to cleanup the yaml data.

### CacheFileName

```
CacheFileName = local-{world}-{seed}
```

Defines the **name of the cache file on the client**.  

This value **does NOT need to match** the world name or the `Data` folder name.  
Its purpose is to prevent cache collisions when connecting to multiple servers.  

This value is **not a file path**.  
It is used internally to construct the client-side cache location.  
You should only set the name itself, without folders or file extensions.  

Example: `CacheFileName = OTABTestServer` will result in following cache file:  
-> `BepInEx/cache/Vonny1412.OfTamingAndBreeding/OTABTestServer.cache`  

**Recommendation:**  
Use a unique name per server (e.g. server name or identifier).  

#### CacheFileName Placeholders

`CacheFileName` supports **dynamic placeholders** that are resolved on the server.

Available placeholders:

* `{world}`
  Replaced with the current Valheim world name
* `{seed}`
  Replaced with the world seed name

The resolved value is then used as the **cache file name on the client**.

##### Examples

`CacheFileName = local-{world}-{seed}`  
-> `BepInEx/cache/Vonny1412.OfTamingAndBreeding/local-NewWorld-E95BmcBNP5.cache`

`CacheFileName = Private_{seed}`  
-> `BepInEx/cache/Vonny1412.OfTamingAndBreeding/Private_E95BmcBNP5.cache`

### CacheFileCryptKey

```
CacheFileCryptKey = MySecretKey
```

Encryption key used to encrypt the cache file.

Important notes:

* The key is sent from server to client during connection
* The key is **obfuscated**, not securely encrypted
* Do **NOT** use private passwords or secrets

This feature exists only to:

* discourage casual inspection of cache files
* make spoiling creature behavior harder

It is **not** intended as strong security.

---

## Hover & UI Settings

```
[HoverText]

HoverShowSeconds = false
HoverUseIngameTime = true

HoverColorGood = #00FF00
HoverColorNormal = #EEEEEE
HoverColorBad = #FFA500
```

These settings control how timers and status information are displayed in creature and egg hover texts.  
They affect **visual presentation only** and do not change gameplay logic.  

### HoverShowSeconds

Controls whether hover timers include seconds.  

* `false`: Timers are shown in days / hours / minutes.
* `true`: Timers also include seconds.

Useful for testing, debugging or very precise timing feedback.  

### HoverUseIngameTime

Controls how time values are calculated for hover timers.  

* `true`: Timers are formatted using Valheim's in-game day length.
* `false`: Timers use real-world seconds.

Recommended to keep enabled for consistency with in-game progression.  

### HoverColorGood / Normal / Bad

```
HoverColorGood = #00FF00
HoverColorNormal = #EEEEEE
HoverColorBad = #FFA500
```

Defines the colors used for hover text states.

* **Good** – positive or healthy states
* **Normal** – neutral information
* **Bad** – warnings or critical states

Colors can be specified as:

* Hex color values (`#RRGGBB`)
* Named colors supported by Unity

---

## Policy Settings

```
[Policy]

(admin only) HoverShowLovePoints = true
(admin only) HoverShowPregnancy = true
(admin only) HoverShowPregnancyTimer = true
(admin only) HoverShowFedTimer = true
(admin only) HoverShowHungryTimer = true
(admin only) HoverProgressPrecision = 1

(admin only) ShowEggGrowProgress = true
(admin only) ShowTamingProgress = true
(admin only) ShowOffspringGrowProgress = true

(admin only) RequireFoodDroppedByPlayer = true
(admin only) UseBetterSearchForFood = true
(admin only) TamingSlowdownPerStar = 1.0
(admin only) MourningResetsLovePoints = true

```

Policy settings define **server-side gameplay rules**.
Only the server administrator can change them.

### HoverShowLovePoints

Controls whether love points are shown in creature hover text.

### HoverShowPregnancy

Controls whether pregnancy status is shown in creature hover text.

### HoverShowPregnancyTimer

Controls whether the remaining pregnancy time is shown.

### HoverShowFedTimer

Controls whether fed / hungry timers are shown in hover text.

### HoverShowHungryTimer

If enabled, the timer is also shown while the creature is hungry (negative remaining time).

### HoverProgressPrecision

Controls the precision of all progress displays.  
Lower values result in smoother updates but more frequent visual changes.  
This affects display precision only and has no gameplay impact.  

Acceptable values:

```
1, 0.5, 0.25, 0.2, 0.1, 0.05,
0.025, 0.02, 0.01, 0.005,
0.0025, 0.002, 0.001
```

### ShowEggGrowProgress

Displays egg growth progress as a percentage in the hover text.

### ShowTamingProgress

Displays taming progress of wild creatures as a percentage in the hover text.

### ShowOffspringGrowProgress

Displays growth progress of offspring creatures as a percentage in the hover text.

### RequireFoodDroppedByPlayer

Controls whether creatures can be fed using **world-spawned drops**.

* `true`
  Only food **dropped by a player** can:

  * feed tameables
  * progress taming
  * stimulate breeding
* `false`
  World drops are allowed

Example behavior:

* A wild wolf kills a deer
* The deer drops meat
* The wolf eats the meat

If this setting is `true`, that meat **will not** contribute to taming or feeding.

This prevents unintended taming chains and allows controlled ecosystems.

### UseBetterSearchForFood

Replaces Valheim's deterministic food search logic with a weighted system.  

Instead of always choosing the nearest food item, nearby food is weighted  
higher and distant food lower, with randomized selection.  

Result:

* Less robotic movement
* More natural feeding behavior
* No synchronized animal patterns

### TamingSlowdownPerStar

Slows down taming progress based on the creature's star level.  

This does **not** change the base taming time.  
It only reduces how much progress is applied per update.  

Formula:  
```
progress /= (1 + stars × value)
```

Example (base time = 100s, value = 1.0):

* 0★ → 100s
* 1★ → 200s
* 2★ → 300s

Set to `0` to disable this feature.

### MourningResetsLovePoints

Controls whether accumulated love points are reset when a creature  
permanently loses its partner after the mourning period expires.  

* `true`: Love points are reset, starting a fresh bonding process.
* `false`: Existing love points are preserved, allowing faster bonding with a new partner.

Note: This only applies when the mourning period actually expires.  
The duration of the mourning period is controlled per creature via `PartnerRecheckSeconds` in YAML.  
Setting `PartnerRecheckSeconds` to `0` will disable the search for a new partner and also  
the mourning process but may result in less pregnancies if multiple partners  
are possible.  

---

## Notes

* Clients automatically receive all policy and data values
* Editing the config on clients has no effect
* Server is always authoritative
