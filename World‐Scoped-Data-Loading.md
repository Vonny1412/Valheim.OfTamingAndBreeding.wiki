OTAB follows a **world-scoped data model** instead of loading all configuration
globally at game startup.

This is a deliberate design decision that enables flexible server play,
but also introduces specific constraints that are important to understand.

---

## World-Scoped Data Loading

Unlike many Valheim mods, OTAB does **not** load its YAML data at game startup.

Instead:

* OTAB loads data **when entering a world**
* Server worlds provide their own authoritative data
* Clients receive data from the server or from a world-specific cache
* Leaving a world unloads OTAB-managed data again

This allows a single Valheim installation to seamlessly switch between:

* Singleplayer worlds with custom local data
* Multiple servers with completely different rulesets
* Fun servers, hardcore servers, roleplay servers — without config swapping

No multiple BepInEx folders.  
No manual config switching.

Each world defines its own ecosystem.

---

## Why This Is Different (and Riskier)

Most mods load all data **once**, globally, when Valheim starts.

That approach is simpler and avoids many edge cases —  
but it also means that **all players must share the same configuration**.

OTAB deliberately accepts additional complexity to enable:

* Per-world creature behavior
* Per-server progression rules
* Server-controlled ecosystems
* Long-running worlds with stable, authoritative data

This design choice is powerful — but it comes with trade-offs.

---

## Late Registration & External Integrations

Because OTAB creates and modifies prefabs **after** the game has already started,
some things cannot exist at startup time.

Examples:

* Pseudo-eggs
* Ritual items
* Cloned or modified creature prefabs

This is why:

* Recipes must be **registered after world load**
* OTAB integrates with **Wacky’s Database** for post-registration
* Other mods can only interact with OTAB-prefabs **after they exist**

This is a technical limitation of Valheim’s loading pipeline — not a bug.

---

## Cross-Server Item Caveat

Because OTAB data is **world-specific**, items created in one world may not exist
or may behave differently in another.

Example:

* A player obtains a pseudo-egg on **Server A**
* The same item does not exist or is configured differently on **Server B**
* The item may behave unexpectedly or become invalid

This is an inherent limitation of per-world data models.

OTAB does **not** attempt to silently reconcile such cases.

Server boundaries are treated as **hard ecosystem boundaries**.

---

## Prefab Backup & Restoration

OTAB modifies vanilla prefabs at runtime.

To avoid permanent changes:

* Original prefab component states are **backed up**
* Modifications are applied only while a world is active
* On leaving a world, prefabs are **restored to their original state**

Restoration is unconditional and does not try to be clever.

This ensures:

* Clean transitions between worlds
* No accumulation of modified prefab state
* No permanent corruption of vanilla prefabs

At the time of writing, no known issues exist with this system.

If unexpected behavior occurs, a full game restart will always restore
a clean vanilla state.

---

## Design Intent

This system exists to prioritize:

* Server authority
* World-specific ecosystems
* Predictable long-term behavior
* Clear ownership of rules and data

It intentionally favors **clarity and separation** over convenience.

OTAB does not try to hide these mechanics.

Understanding them is part of using the framework responsibly.
