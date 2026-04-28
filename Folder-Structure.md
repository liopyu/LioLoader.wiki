LioLoader uses a dedicated `lioloader` folder inside your Minecraft instance directory.

All required folders and files are generated automatically on first launch.

---

## Generated Layout

```

instance/lioloader/
├─ data/
├─ resourcepacks/
├─ assets/
├─ datapack_load_order.json
└─ resourcepack_load_order.json

```

If any of these folders or files are missing, LioLoader will recreate them at startup.

---

## Datapacks Folder (Global)

```

instance/lioloader/data/

```

Anything placed here is treated as a **global datapack** and applied to all worlds.

Supported formats:

---

### Zip Packs

* Any `*.zip` file is treated as a datapack.
* The zip must contain:

  * `pack.mcmeta`
  * `data/`

---

### Normal Pack Folders

A folder is treated as a datapack if it contains:

* `pack.mcmeta`
* `data/`

Example:

```

instance/lioloader/data/MyDatapack/
├─ pack.mcmeta
└─ data/

```

---

### Nested Datapack Folders

Datapacks may be stored inside nested directories, as long as the actual pack root contains:

* `pack.mcmeta`
* `data/`

Example:

```

instance/lioloader/data/somefolder/MyDatapack/
├─ pack.mcmeta
└─ data/

```

This allows arbitrary organization without breaking pack detection.

---

## Standard Instance Datapacks Support

In addition to the `lioloader/data` folder, LioLoader also automatically loads datapacks found in:

```

instance/datapacks/

```

This is provided for compatibility with launchers such as **CurseForge**, which commonly place datapacks in this location.

* Datapacks in `instance/datapacks` follow the same validation rules as normal datapacks
* Both zip packs and folder packs are supported
* These packs are merged into the global datapack set at world load

---

## Resource Packs Folder (Global)

```

instance/lioloader/resourcepacks/

```

Anything placed here is treated as a **global resource pack**.

These are loaded automatically as default packs. They are basically non-removable resource packs that LioLoader applies for you.

For normal removable resource packs that can be toggled on and off, use Minecraft's normal resource pack folder instead:

```

instance/resourcepacks/

```

Supported formats:

---

### Zip Packs

* Any `*.zip` file is treated as a resource pack.
* The zip must contain:

  * `pack.mcmeta`
  * `assets/`

---

### Normal Pack Folders

A folder is treated as a resource pack if it contains:

* `pack.mcmeta`
* `assets/`

Example:

```

instance/lioloader/resourcepacks/MyGlobalRP/
├─ pack.mcmeta
└─ assets/

```

---

## Assets Folder

```

instance/lioloader/assets/

```

Anything placed here is treated as **clientside assets**, but still loaded through LioLoader's registry aware asset handling.

This folder does not need a `pack.mcmeta` file and is not treated like a normal resource pack folder.

Use this when you want to place assets directly inside LioLoader instead of wrapping them inside a full resource pack.

Example:

```

instance/lioloader/assets/mymod/
├─ textures/
├─ models/
├─ lang/
└─ sounds/

```

Example item asset layout:

```

instance/lioloader/assets/mymod/textures/item/example.png
instance/lioloader/assets/mymod/models/item/example.json
instance/lioloader/assets/mymod/lang/en_us.json

```

---

## Load Order Files

These files are generated automatically if missing:

```

instance/lioloader/datapack_load_order.json
instance/lioloader/resourcepack_load_order.json

````

Each file contains an `order` array:

```json
{
  "order": [
    "highest_priority_example",
    "second_priority_example",
    "lowest_priority_example"
  ]
}
````

---

## How Ordering Works

* Packs listed earlier are treated as higher priority
* Packs not listed still load normally using Minecraft defaults
* Lower-priority packs can override content from higher-priority packs that were loaded first

---

## Pack ID Notes

* Zip packs may be referenced with or without `.zip`:

  * `my_pack.zip` or `my_pack`
* Folder packs use the folder name:

  * `my_pack_folder`

```
