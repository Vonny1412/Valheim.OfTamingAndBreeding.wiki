This page documents the `Recipes` YAML integration used by **Of Taming and Breeding (OTAB)**.  

OTAB itself **does not implement recipe logic**.  
All recipe YAML files are forwarded to **WackysDatabase** and handled there.  

If WackysDatabase is not installed, OTAB will ignore recipe files.  

---

## YAML Structure

OTAB does **not define its own recipe model**.  

Recipe files must follow the structure defined by **WackysDatabase (`RecipeData`)**.  

Example:  

```yml
name: Recipe_OTAB_UnquietBones
clonePrefabName: OTAB_UnquietBones
craftingStation: $piece_workbench
minStationLevel: 1
maxStationLevelCap: 
repairStation: 
amount: 1
disabled: false
disabledUpgrade: false
requireOnlyOneIngredient: false
upgrade_reqs: []
reqs:
- BoneFragments:25:25
- TrophySkeleton:1:0
```

The exact structure and supported fields are defined by WackysDatabase.  

---

## File Location

Recipe files must be placed inside:  

```
Data/<WorldName>/Recipes/
```

Example:

```
Data/MyWorld/Recipes/MyRecipe.yml
```

All `.yml` files inside this directory are loaded and forwarded.  

---

## OTAB Behavior

OTAB performs the following steps:

1. Reads `.yml` files from the `Recipes` folder
2. Loads the YAML content
3. Forwards the parsed data to WackysDatabase via reflection
4. Does not modify or validate the data

Important:

* OTAB does not interpret recipe fields
* OTAB does not perform validation
* OTAB does not apply recipe logic
* All recipe behavior is controlled entirely by WackysDatabase

---

## Requirement

Recipes require **WackysDatabase** to be installed on the server.

Official repository:

[https://github.com/Wacky-Mole/WackysDatabase](https://github.com/Wacky-Mole/WackysDatabase)

Refer to the documentation there, especially:

* RecipeData
* Recipe Components
* Requirements
* Crafting stations
* Upgrade recipes

---

## Networking & Synchronization

Recipes are server-side data.

* Clients receive crafting results through normal Valheim networking.
* Recipe YAML files are not synchronized as OTAB data.
* WackysDatabase handles recipe registration.

If a recipe does not work:

1. Verify that WackysDatabase is installed
2. Verify the YAML matches WackysDatabase format
3. Test the recipe without OTAB involvement

---

## Minimal Example

```yml
Name: BoarEggRecipe
Item: BoarEgg
CraftingStation: piece_workbench

Requirements:
  - Item: Wood
    Amount: 5
```
