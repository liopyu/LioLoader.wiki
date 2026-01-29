LioLoader adds **global datapacks** and **global resource packs** to your Minecraft instance by automatically scanning special folders inside your game directory.

This allows you to keep packs **outside of individual worlds** and apply them consistently across all worlds and local servers without copying files into every save.

---

## Requirements

- Architectury API  
- Server-side only for datapacks  
- Client-side required if you use the global **resource pack** loader  

---

## Installation

1. Install Architectury API.
2. Install LioLoader for your mod loader (Fabric or NeoForge).
3. Start the game or server once.

On first launch, LioLoader will automatically create all required folders and configuration files.

You do **not** need to manually create anything.

---

## What LioLoader Does

- Scans global datapack and resource pack folders at startup.
- Registers all valid packs into Minecraft’s pack repositories.
- Applies packs to all worlds automatically.
- Supports zip packs, normal pack folders, and nested datapack folders.
- Supports explicit pack priority ordering.

---

## Quick Example

### Global Datapack

```

instance/lioloader/data/MyGlobalPack/
├─ pack.mcmeta
└─ data/<namespace>/...

```

LioLoader optionally also supports the generic /datapacks folder for launcher compatibility. This will load in both .zip files as well as unzipped packs with a pack.mcmeta file inside automatically on world load.
```
instance/datapacks
```

---

### Global Resource Pack

```

instance/lioloader/resourcepacks/MyGlobalRP/
├─ pack.mcmeta
└─ assets/<namespace>/...

```

---

## Reloading Changes

### Datapack content changes (supported via `/reload`)

If you edit files *inside an already-existing datapack* (functions, loot tables, tags, recipes, etc.), you can apply those changes with:

- `/reload`

### Adding/removing packs or changing load order (rejoin required)

If you:
- add a new datapack/resource pack to the LioLoader folders, or
- remove a pack, or
- change `datapack_load_order.json` / `resourcepack_load_order.json`

Then you must force Minecraft to rebuild the pack list. Do this by:

- **Exiting the world to the main menu**, then **rejoining the world**  
  (or restarting the server, if you are running a dedicated server)

