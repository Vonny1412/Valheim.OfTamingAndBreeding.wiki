
This page documents the **`Translations` YAML format** used by **Of Taming and Breeding (OTAB)**.

Translation files define **localization key/value pairs** and are registered via **Jotunn’s `CustomLocalization`** system.

---

## Important Notes

* **World-specific translations ARE synchronized from the server to clients.**
* These translations are transferred as part of OTAB’s server data.
* On clients, they are stored **inside the encrypted cache**.
* Clients can **see translated strings in-game**, but **cannot access the YAML files**.
* Translation files are **not readable or extractable** on the client.

> World translations do not need to be installed manually on clients.
> They are delivered automatically by the server, but remain encrypted.

---

### Plugin vs World Translations

OTAB distinguishes between two types of translations:

**Plugin Translations**
* Located in the mod folder (`.../OfTamingAndBreeding/Translations`)
* NOT synchronized
* Must exist locally on each client
* Used for base UI strings

**World Translations (this page)**
* Located in `Data/<WorldName>/Translations`
* Synchronized from server to clients
* Stored encrypted in the cache
* Used for creature, egg, offspring, and recipe content

---

## File Location

Translation files must be placed inside a `Translations` directory:

```
Data/<WorldName>/Translations/
```

Subfolders are allowed and are used for internal namespacing.

Example:

```
Data/MyWorld/Translations/en.yml
Data/MyWorld/Translations/de.yml
Data/MyWorld/Translations/Creatures/boar.yml
```

---

## File Structure

Each YAML file defines a **language** and a dictionary of **key/value pairs**.

```yml
Language: English

Translations:
  item_my_custom_egg: "Strange Egg"
  item_my_custom_egg_description: "It feels warm..."
```

---

## Fields

### `Language`

Language identifier used by Valheim / Jotunn.

Examples:

* `English`
* `German`
* `French`
* `Russian`

---

### `Translations`

Key/value pairs registered via `CustomLocalization.AddTranslation`.

```yml
Translations:
  my_key: "My translated text"
  my_other_key: "Another string"
```

Keys are case-sensitive.

---

## Multiple Files & Namespacing

OTAB supports **multiple translation files per language**.

* Files are loaded separately (multiple files per language are supported)
* OTAB uses the file path to create a unique internal identifier (namespacing)
* This prevents file collisions when organizing translations in subfolders

This allows clean organization:

```
Data/MyWorld/
├─ Creatures/
├─ Eggs/
├─ Offsprings/
├─ Recipes/
└─ Translations/
    ├─ en.yml
    └─ de.yml
```

> Note: If two files define the same translation key for the same language,
> the final behavior depends on Jotunn/CustomLocalization handling of duplicates.

---

## Usage in YAML Data

Translations can be referenced anywhere localization keys are supported:

```yml
Name: $item_my_custom_egg
Description: $item_my_custom_egg_description
```

---

## Minimal Example

```yml
Language: German

Translations:
  item_boar_egg: "Eber-Ei"
  item_boar_egg_description: "Ein seltsam warmes Ei."
```
