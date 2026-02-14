This page explains how to install **Of Taming and Breeding** on a **server** and on **clients**.

The installation itself is intentionally simple.
The main difference between server and client is **where data is stored, loaded, and synchronized**.

---

## Requirements

* **BepInEx (Valheim)**  
  [https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/](https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/)  

* **Jötunn**  
  [https://www.nexusmods.com/valheim/mods/1138](https://www.nexusmods.com/valheim/mods/1138)  
  [https://thunderstore.io/c/valheim/p/ValheimModding/Jotunn/](https://thunderstore.io/c/valheim/p/ValheimModding/Jotunn/)  

* **YamlDotNet**  
  [https://thunderstore.io/c/valheim/p/ValheimModding/YamlDotNet/](https://thunderstore.io/c/valheim/p/ValheimModding/YamlDotNet/)  
  [https://www.nexusmods.com/valheim/mods/1491](https://www.nexusmods.com/valheim/mods/1491)  

* *(optional, for recipes)* **WackysDatabase**  
  [https://www.nexusmods.com/valheim/mods/1825](https://www.nexusmods.com/valheim/mods/1825)  
  [https://thunderstore.io/c/valheim/p/WackyMole/WackysDatabase/](https://thunderstore.io/c/valheim/p/WackyMole/WackysDatabase/)  

* Same **OTAB mod version** on server and all clients  

---

## Basic Installation (Server & Client)

Both **server and client** install the mod in the same way:

Copy the folder `Vonny1412.OfTamingAndBreeding` into the BepInEx `plugins` directory.  
Example:  
```
BepInEx/
└── plugins/
    └── Vonny1412.OfTamingAndBreeding/
```

That is all that is required for the mod itself.

---

## Translations (Required on Client)

**Clients** must have the following folder:

```
Vonny1412.OfTamingAndBreeding/
└── Translations/
```

This folder contains the mod’s **base/public translations** (UI strings like hover text and messages).  

These plugin translations are **not synchronized over the network** and must exist locally on each client.  

**Note:** World-specific translations inside the server `Data/.../Translations` folder **are synchronized** (as part of the server data) and do **not** need to exist on clients.

---

## Server Data Folder (Server Only)

Only the **server** needs the `Data` folder:

```
Vonny1412.OfTamingAndBreeding/
└── Data/
```
This folder contains all **creature, egg, offspring, recipe, and data-specific translations** for the world.  

Clients **do not** need this folder.  
All data is synchronized from the server and cached automatically — **including translations inside the Data folder**.  

The `Data` folder must be located **next to the mod DLL**, inside the mod folder itself.  
In other words, `Data` and `Translations` must both be placed directly inside:  
`Vonny1412.OfTamingAndBreeding/`

---

## Local Singleplayer Worlds

In **local singleplayer worlds**, the game effectively acts as **server and client at the same time**.

Because of this, a local singleplayer installation requires **both**:

* the **server-side data**
* and the **client-side translations**

### Required Setup for Local Singleplayer

A local singleplayer setup must include:

```
Vonny1412.OfTamingAndBreeding/
├── Data/
└── Translations/
```

* The `Data` folder is required because the local game instance acts as the **server** and loads all YAML definitions.
* The `Translations` folder is required because the local game instance also acts as the **client** and needs the base/public UI translations.

In other words:
**Local singleplayer worlds need everything that a dedicated server and a client would need combined.**

---

## World-Specific Data Structure

Inside the `Data` folder, data is organized **per world**.

### World Folder

Create a folder matching the **world name**:

```
Data/
└── MyWorld/
```

World folders are **not created automatically** and must be created manually.

If you are unsure about the exact world name, check the BepInEx console or the log file.
Valheim prints the world name when loading a world, for example:

```
[Info   : Unity Log] Load world: <worldname> (<worldseed>)
```

If no matching world folder is found, OTAB will log a warning.

The world name usually matches the `.db` file name found in:

```
AppData\LocalLow\IronGate\Valheim\worlds_local\
```

### Default World Fallback

If no folder matching the current world name exists, OTAB can load a **fallback world directory**.  

By default this folder is named:  

```
Data/
└── default/
```

If no matching world folder exists, OTAB loads `default` automatically.  

**Important**  

* Only **one** world directory is loaded at a time
* Either the world-specific folder **or** the fallback folder
* OTAB never merges multiple world folders

### Changing the Fallback Folder Name

The fallback directory name can be changed in the config:  

```
[Server - Data]
DefaultWorldDirectory = default
```

You may rename it to any folder name you prefer.  

Example:  

```
DefaultWorldDirectory = shared
```

Then OTAB will use:

```
Data/shared/
```

as the fallback instead of `Data/default/`.  

⚠️ This setting is read on world/server start.  
Changing it requires a restart.  

---

## Data Categories

Inside each world folder, the following directories are used:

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
    └── Offsprings/
```

All `.yml` files inside these folders are loaded.

---

## Reloading Data Changes

For performance reasons, the mod does **not** use a file watcher.

Changes to YAML files are **only applied after a server restart or world reload**.
Live reloading of data files is intentionally not supported.

---

## Using Subfolders (Packs)

You can freely organize your data using **packs**, **themes**, or **modular structures**.

Example:

```
Data/MyWorld/MeadowsPack/Creatures/Boar.yml
Data/MyWorld/GreydwarfPack/Creatures/Greydwarf.yml
```

This works because the `.yml` files are located **directly inside** a
`Creatures`, `Eggs`, or `Offsprings` folder.

### Important Rule

Only `.yml` files **directly inside** one of the category folders are loaded.

❌ **Invalid** (`Boar.yml` **is not** directly under `Creatures`)

```
Data/MyWorld/Meadows/Creatures/Extra/Boar.yml
```

✅ **Valid** (`Boar.yml` **is** directly under `Creatures`)

```
Data/MyWorld/Pack1/Pack2/Creatures/Boar.yml
```

The folder depth **above** `Creatures`, `Eggs`, or `Offsprings` does not matter.

---

## Excluding Files and Folders

Files and folders can be excluded by prefixing them with an underscore (`_`).

### Exclude a Single File

```
Data/MyWorld/Creatures/_AwesomeDeer.yml
```

### Exclude an Entire Directory Tree

```
Data/MyWorld/MeadowsPack1/_Creatures/...
```

or even:

```
Data/MyWorld/_MeadowsPack1/...
```

This is an easy way to temporarily disable specific data without deleting carefully created files.  

**Important Clarification**  

The underscore rule **only applies inside world folders**.  

World directories directly under `Data/` are **never excluded automatically**, even if they start with `_`.  

This means:  

```
Data/_MyWorld/
```

is still a valid world directory if configured accordingly.  

The fallback directory name (e.g. `default`) is therefore **not affected** by the underscore exclusion rule.  

---

## Client Data Handling

* Clients do **not** load YAML files
* Clients receive all data from the server
* Data is cached locally for performance
* The server is always authoritative

This guarantees consistent and deterministic behavior in multiplayer environments.
