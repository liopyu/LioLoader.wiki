LioLoader adds **global datapacks**, **global resource packs**, and **registry aware assets** to your Minecraft instance by automatically scanning special folders inside your game directory.

This allows you to keep packs **outside of individual worlds** and apply them consistently across all worlds and local servers without copying files into every save.

On first launch, LioLoader will automatically create all required folders and configuration files.

---

## Requirements

- Server-side only for datapacks  
- Client-side required if you use the global **resource pack** loader  
- Client-side required if you use the **assets** folder  

---

## What LioLoader Does

- Scans global datapack, resource pack, and assets folders at startup.
- Registers all valid packs into Minecraft’s pack repositories.
- Applies datapacks and resource packs to all worlds automatically.
- Supports zip packs, normal pack folders, and nested datapack folders.
- Supports explicit pack priority ordering.
- Supports registry aware clientside assets through the `lioloader/assets` folder.

---

## Quick Example

### Global Datapack

```

instance/lioloader/data/MyGlobalPack/
├─ pack.mcmeta
└─ data/<namespace>/...

```

LioLoader optionally also supports the generic `/datapacks` folder for launcher compatibility. This will load in both `.zip` files as well as unzipped packs with a `pack.mcmeta` file inside automatically on world load.

```

instance/datapacks/

```

---

### Global Resource Pack

```

instance/lioloader/resourcepacks/MyGlobalRP/
├─ pack.mcmeta
└─ assets/<namespace>/...

```

Resource packs placed in this folder are loaded automatically as default packs. These are basically non-removable resource packs that LioLoader applies for you.

For normal removable resource packs that can be toggled on and off, use Minecraft's normal resource pack folder instead:

```

instance/resourcepacks/

```

---

### Registry Aware Assets

```

instance/lioloader/assets/<namespace>/...

```

The `assets` folder is for registry aware assets that should be treated as clientside assets, while still being handled directly by LioLoader.

Example:

```

instance/lioloader/assets/mymod/textures/item/example.png
instance/lioloader/assets/mymod/models/item/example.json
instance/lioloader/assets/mymod/lang/en_us.json

```

Use this folder when you want LioLoader to handle clientside assets directly instead of putting them inside a normal resource pack folder.

---

## Reloading Changes

### Datapack content changes (supported via `/reload`)

If you edit files *inside an already-existing datapack* (functions, loot tables, tags, recipes, etc.), you can apply those changes with:

- `/reload`

### Resource pack and asset content changes

If you edit files inside an already-existing resource pack or inside the `lioloader/assets` folder, Minecraft may not always pick them up from `/reload` alone.

For asset changes, the safest option is to:

- exit the world to the main menu and rejoin, or
- restart the game if the asset is still cached

### Adding/removing packs or changing load order (rejoin required)

If you:

- add a new datapack/resource pack to the LioLoader folders, or
- remove a pack, or
- change `datapack_load_order.json` / `resourcepack_load_order.json`

Then you must force Minecraft to rebuild the pack list. Do this by:

- **Exiting the world to the main menu**, then **rejoining the world**  
  (or restarting the server, if you are running a dedicated server)

