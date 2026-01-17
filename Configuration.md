This page documents the **server-relevant settings** in
`Vonny1412.OfTamingAndBreeding.cfg`.

These settings control **data caching, synchronization behavior, and gameplay policies**.
Clients automatically receive all required values from the server and should **not** modify them.

---

# Cache Settings

```
[Cache]
(admin only) WriteCacheFile = false
(admin only) WriteCacheDebugFiles = false
(admin only) CacheFileName = MyServer
(hidden) CacheFileCryptKey = MySecretKey
(admin only) CacheFileHash =
```

The cache system is used to synchronize **world data** (creatures, eggs, offsprings) from the server to clients.

---

## WriteCacheFile

```
WriteCacheFile = false
```

Controls whether clients store a local cache file.

* `true`
  Clients save the received data to disk and reuse it on reconnect.
* `false`
  Clients always request the data from the server.
  No cache file is written; all data stays in memory.

This should be set to true on Server.  
Disabling the cache increases network traffic.  
Cache files will always be writtin on server side.

---

## WriteCacheDebugFiles

```
WriteCacheDebugFiles = false
```

Write debug files when creating cache file on server side.  
This should also be set to true on Server.  
Saving these debug files is a good way to cleanup the yaml data.

---

## CacheFileName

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

```
BepInEx/cache/Vonny1412.OfTamingAndBreeding/OTABTestServer.cache
```

**Recommendation:**
Use a unique name per server (e.g. server name or identifier).

---

### CacheFileName Placeholders

`CacheFileName` supports **dynamic placeholders** that are resolved on the server when a client connects.

Available placeholders:

* `{world}`
  Replaced with the current Valheim world name
* `{seed}`
  Replaced with the world seed name

The resolved value is then used as the **cache file name on the client**.

---

#### Examples

```
CacheFileName = local-{world}-{seed}
```

Resulting cache file (example):

```
BepInEx/cache/Vonny1412.OfTamingAndBreeding/local-NewWorld-E95BmcBNP5.cache
```

---

```
CacheFileName = Private_{world}
```

Resulting cache file (example):

```
BepInEx/cache/Vonny1412.OfTamingAndBreeding/Private_E95BmcBNP5.cache
```

---

## CacheFileCryptKey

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

## CacheFileHash

```
CacheFileHash =
```

This value is **automatically generated**.

* Displays the current cache hash
* Used for debugging and validation
* Should **not** be manually edited

---

# Policy Settings

```
[Policy]
(admin only) RequireFoodDroppedByPlayer = true
(admin only) ShowEggGrowProgress = true
(admin only) ShowTamingProgress = true
(admin only) ShowOffspringGrowProgress = true
(admin only) HoverProgressPrecision = 1
```

Policy settings define **server-side gameplay rules**.
Only the server administrator can change them.

---

## RequireFoodDroppedByPlayer

```
RequireFoodDroppedByPlayer = true
```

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

---

## ShowEggGrowProgress

```
ShowEggGrowProgress = true
```

Displays egg growth progress as a percentage in the hover text.

---

## ShowTamingProgress

```
ShowTamingProgress = true
```

Displays taming progress of wild creatures as a percentage in the hover text.

---

## ShowOffspringGrowProgress

```
ShowOffspringGrowProgress = true
```

Displays growth progress of offspring creatures as a percentage in the hover text.

---

## HoverProgressPrecision

```
HoverProgressPrecision = 1
```

Controls the precision of all progress displays.

Lower values result in smoother updates but more frequent changes.

Acceptable values:

```
1, 0.5, 0.25, 0.2, 0.1, 0.05,
0.025, 0.02, 0.01, 0.005,
0.0025, 0.002, 0.001
```

---

# Notes

* Clients automatically receive all policy and data values
* Editing the config on clients has no effect
* Server is always authoritative
