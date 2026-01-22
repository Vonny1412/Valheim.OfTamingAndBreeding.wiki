
OTAB supports an optional `Recipes` data folder, but **does not implement recipe logic itself**.

All recipe YAML files are **forwarded to WackysDatabase** (via reflection) and handled there.

> If WackysDatabase is not installed, OTAB will ignore recipe files.

---

## Requirement

Recipes require **WackysDatabase** to be installed on the server:

* [https://github.com/Wacky-Mole/WackysDatabase](https://github.com/Wacky-Mole/WackysDatabase)

---

## File Location

Recipe files must be placed inside a `Recipes` directory:

`Data/<WorldName>/Recipes/`

Example:

`Data/MyWorld/Recipes/MyRecipe.yml`

All `.yml` files in this folder are loaded.

---

## YAML Format

The recipe YAML structure must match **WackysDatabase**’s `RecipeData` format.

Please refer to the WackysDatabase documentation:

* [https://github.com/Wacky-Mole/WackysDatabase](https://github.com/Wacky-Mole/WackysDatabase)

See the section:

* **“Recipe Components”**

OTAB does not validate or interpret recipe fields itself — it only passes the YAML data to WackysDatabase.

---

## Notes

* Recipes are server-side data (clients receive results through normal game networking).
* If a recipe does not work, verify it works with WackysDatabase first.
* OTAB updates may not affect recipes unless WackysDatabase changes its format.
