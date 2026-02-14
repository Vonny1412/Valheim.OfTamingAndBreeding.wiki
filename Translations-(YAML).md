This page documents the `Translations` YAML format used by **Of Taming and Breeding (OTAB)**.  

Translation files define localization key/value pairs and are registered via Jotunn’s `CustomLocalization`.  

One YAML file corresponds to **one language definition**.  

Example:  

```
Data/MyWorld/Translations/en.yml
```

---

## YAML Structure

```yml
Language:
Translations:
  <key>: "<value>"
```

---

## Language

```yml
Language: English
```

Defines the language identifier used by Valheim / Jotunn.  

Common examples:

* English
* German
* French
* Russian

The value must match a language recognized by Valheim’s localization system.  

---

## Translations

```yml
Translations:
  item_my_custom_egg: "Strange Egg"
  item_my_custom_egg_description: "It feels warm..."
```

Defines key/value pairs registered through `CustomLocalization.AddTranslation`.  

### Rules

* Keys are **case-sensitive**
* Values are plain strings
* Keys must be unique per language
* If duplicate keys exist, the last loaded value wins (Jotunn behavior)

---

## File Location

Translation files must be placed inside:  

```
Data/<WorldName>/Translations/
```

Subfolders are allowed and are used for internal namespacing.

Examples:

```
Data/MyWorld/Translations/en.yml
Data/MyWorld/Translations/de.yml
Data/MyWorld/Translations/Creatures/boar.yml
```

---

## Synchronization Behavior

World-specific translations are synchronized from the server to clients.

* Translations are transferred as part of OTAB’s world data
* On clients, they are stored inside the encrypted cache
* Clients can see translated strings in-game
* Clients cannot access or extract the original YAML files

World translations do not need to be installed manually on clients.

---

## Plugin vs World Translations

OTAB distinguishes between two types:

### Plugin Translations

* Located in the mod folder (`.../OfTamingAndBreeding/Translations`)
* Not synchronized
* Must exist locally on each client
* Used for base UI strings

### World Translations

* Located in `Data/<WorldName>/Translations`
* Synchronized from server
* Stored encrypted in cache
* Used for creature, egg, offspring, and recipe content

---

## Usage in YAML Data

Localization keys can be referenced anywhere a string supports it:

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
