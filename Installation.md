# Installation

This page explains how to install **Of Taming and Breeding** on a **server** and on **clients**.

The installation itself is intentionally simple.
The main difference between server and client is **where data is stored and loaded**.

---

## Requirements

* BepInEx (Valheim)
* All required dependencies listed on the mod page
* Same mod version on server and clients

---

## Basic Installation (Server & Client)

Both **server and client** install the mod the same way:

1. Copy the folder
   `Vonny1412.OfTamingAndBreeding`
   into the BepInEx `plugins` directory.

Example:

```
BepInEx/
└── plugins/
    └── Vonny1412.OfTamingAndBreeding/
```

That is all that is required for the mod itself.

---

## Translations (Required on both)

Both **server and clients** must have the following folder:

```
Vonny1412.OfTamingAndBreeding/
└── Translations/
```

This folder contains all language files used for hover text and messages.
Clients do **not** receive translations over the network.

---

## Server Data Folder (Server only)

Only the **server** needs the `Data` folder:

```
Vonny1412.OfTamingAndBreeding/
└── Data/
```

This folder contains all **creature, egg, and offspring definitions** for the world.

Clients do **not** need this folder.
All data is synchronized from the server and cached automatically.

---

## World-Specific Data Structure

Inside the `Data` folder, data is organized **per world**.

### World Folder

Create a folder with the **world name**:

```
Data/
└── MyWorld/
```

The world name usually matches the `.db` file name found in:

```
AppData\LocalLow\IronGate\Valheim\worlds_local\
```

### Default World Fallback

Alternatively, you can use:

```
Data/
└── __default/
```

If **no folder matching the current world name exists**,
`__default` is used automatically.

---

## Data Categories

Inside each world folder, the following directories are used:

* `Creatures`
* `Eggs`
* `Offsprings`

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

## Using Subfolders (Packs)

You can freely organize your data using **packs** or **themes**.

Example:

```
Data/MyWorld/MeadowsPack/Creatures/Boar.yml
Data/MyWorld/GreydwarfPack/Creatures/Greydwarf.yml
```

This **works**, because the `.yml` files are located **directly inside** a `Creatures`, `Eggs`, or `Offsprings` folder.

### Important Rule

Only `.yml` files **directly inside** one of the three category folders are loaded.

❌ **Invalid**

```
Data/MyWorld/Meadows/Creatures/Extra/Boar.yml
```

✅ **Valid**

```
Data/MyWorld/Pack1/Pack2/Creatures/Boar.yml
```

The folder depth **above** `Creatures`, `Eggs`, or `Offsprings` does not matter.

---

## Client Data Handling

* Clients do **not** load YAML files
* Clients receive all data from the server
* Data is cached locally for performance
* Server is always authoritative

This guarantees consistent behavior in multiplayer environments.
