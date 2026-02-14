This page explains how to install **Of Taming and Breeding (OTAB)** on a server and on clients.

Installation is identical for server and client.  
The difference lies in **where world data is stored and loaded**.  

---

## Requirements

* **BepInEx (Valheim)**
  [https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/](https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/)

* **Jötunn**
  [https://thunderstore.io/c/valheim/p/ValheimModding/Jotunn/](https://thunderstore.io/c/valheim/p/ValheimModding/Jotunn/)

* **YamlDotNet**
  [https://thunderstore.io/c/valheim/p/ValheimModding/YamlDotNet/](https://thunderstore.io/c/valheim/p/ValheimModding/YamlDotNet/)

* *(optional, for Recipes)* **WackysDatabase**
  [https://thunderstore.io/c/valheim/p/WackyMole/WackysDatabase/](https://thunderstore.io/c/valheim/p/WackyMole/WackysDatabase/)

* Same **OTAB version** on server and all clients

---

## Network Compatibility

OTAB uses:  

```
[NetworkCompatibility(CompatibilityLevel.ClientMustHaveMod, VersionStrictness.Minor)]
```

* Clients **must have OTAB installed** to connect to an OTAB server.
* Clients **can connect to servers without OTAB installed**.

If a client has OTAB installed but connects to a server **without OTAB**:  

* All gameplay systems are inactive
* No YAML data is loaded
* No server synchronization occurs
* Vanilla behavior is preserved
* UI-only features may still function locally

In this situation, OTAB behaves passively and does not modify game logic.  

`VersionStrictness.Minor` means:  

* Major and minor version must match
* Patch versions may differ

Example:  

* `1.4.0` ↔ `1.4.3` → allowed
* `1.4.x` ↔ `1.5.x` → not allowed

---

## Mod Installation (Server & Client)

Copy the folder:  

```
Vonny1412.OfTamingAndBreeding
```

into:  

```
BepInEx/plugins/
```

Example:

```
BepInEx/
└── plugins/
    └── Vonny1412.OfTamingAndBreeding/
```

No additional steps are required.  

---

## Client Data

Clients must have:  

```
Vonny1412.OfTamingAndBreeding/
└── Translations/
```

This folder contains base UI translations (hover text, system messages).  

These translations:  

* are **not synchronized**
* must exist locally on every client

World-specific translations inside `Data/.../Translations` are synchronized automatically and do not need to exist on clients.

---

## Server Data

Only the server requires:  

```
Vonny1412.OfTamingAndBreeding/
└── Data/
```

The `Data` folder contains:  

* Creatures
* Eggs
* Offsprings
* Recipes
* World translations

Clients never read YAML files.  
All data is synchronized and cached automatically.  
The server is always authoritative.  

---

## Local Singleplayer

In singleplayer, the game acts as both server and client.  

Therefore, a local installation must contain:  

```
Vonny1412.OfTamingAndBreeding/
├── Data/
└── Translations/
```

---

## World Data Structure

All world data is stored inside:  

```
Vonny1412.OfTamingAndBreeding/Data/
```

Data is organized per world.  

---

## World Directory

Create a folder matching the world name:  

```
Data/
└── MyWorld/
```

World folders are not created automatically.  

To verify the world name:  

```
[Info : Unity Log] Load world: <worldname> (<worldseed>)
```

World names typically match the `.db` filename in:

```
AppData\LocalLow\IronGate\Valheim\worlds_local\
```

---

## Fallback World Directory

If no folder matching the current world name exists, OTAB loads a fallback directory.  

By default:  

```
Data/default/
```

Only one world directory is loaded at a time:  

* Either the world-specific folder
* Or the fallback folder

OTAB never merges multiple world directories.  

---

## Changing the Fallback Directory Name

The fallback directory name is configurable:  

```
[Server - Data]
DefaultWorldDirectory = default
```

Example:  

```
DefaultWorldDirectory = shared
```

OTAB will then use:  

```
Data/shared/
```

This setting is read on world/server start.  
Restart required after changes.  

---

# Data Categories

Inside each world directory, the following subfolders are used:  

* `Creatures`
* `Eggs`
* `Offsprings`
* `Recipes` *(requires WackysDatabase)*
* `Translations`

Example:  

```
Data/
└── MyWorld/
    ├── Creatures/
    ├── Eggs/
    ├── Offsprings/
    ├── Recipes/
    └── Translations/
```

All `.yml` files inside these category folders are loaded.  

---

## Folder Organization (Packs)

Folder depth above category folders does not matter.  

Valid:  

```
Data/MyWorld/MeadowsPack/Creatures/Boar.yml
Data/MyWorld/Pack1/Pack2/Creatures/Boar.yml
```

Invalid (file not directly inside category):  

```
Data/MyWorld/Meadows/Creatures/Extra/Boar.yml
```

Only `.yml` files directly inside a category folder are loaded.  

---

## Excluding Files and Folders

Files and folders can be excluded by prefixing them with `_`.

Exclude file:  

```
Data/MyWorld/Creatures/_Boar.yml
```

Exclude folder tree:  

```
Data/MyWorld/_ExperimentalPack/...
Data/MyWorld/Meadows/_Creatures/...
```

### Scope of the underscore rule

The `_` exclusion rule applies **only inside world directories**.  

Directories directly under `Data/` are never auto-excluded — even if they start with `_`.  

Example:  

```
Data/_TestWorld/
```

is still a valid world directory if configured or selected.  

The fallback directory (e.g. `default`) is therefore not affected by the underscore rule.  

---

# Reloading Data

OTAB does not use a file watcher.  

YAML changes require:  

* Server restart
  or
* World reload

Live reloading is intentionally not supported.  

---

# Data Synchronization Model

* Clients never load YAML
* All data is transferred from server to clients
* Data is cached locally for performance
* Server settings are authoritative

This ensures deterministic multiplayer behavior.
