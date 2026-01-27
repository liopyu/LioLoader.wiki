LioLoader uses a `lioloader` folder inside your Minecraft instance directory.

All required folders and files are generated automatically on first launch.

---

## Generated Layout

```

instance/lioloader/
├─ data/
├─ resourcepacks/
├─ datapack_load_order.json
└─ resourcepack_load_order.json

```

If any of these folders or files are missing, LioLoader will recreate them at startup.

---

## Datapacks Folder

```

instance/lioloader/data/

```

Anything placed here is treated as a global datapack.

Supported formats:

---

### Zip Packs

- Any `*.zip` file is treated as a pack.
- The zip must contain:
  - `pack.mcmeta`
  - `data/`

---

### Normal Pack Folders

A folder is treated as a pack if it contains:

- `pack.mcmeta`
- `data/`

Example:

```

instance/lioloader/data/MyDatapack/
├─ pack.mcmeta
└─ data/

```

---

### Nested Datapack Folders

Datapacks may be stored inside nested directories as long as the actual pack root contains:

- `pack.mcmeta`
- `data/`

Example:

```

instance/lioloader/data/somefolder/
├─ pack.mcmeta
└─ data/

```

This allows you to organize datapacks however you want without breaking detection.

---

## Resource Packs Folder

```

instance/lioloader/resourcepacks/

```

Anything placed here is treated as a global resource pack.

Supported formats:

---

### Zip Packs

- Any `*.zip` file is treated as a pack.
- The zip must contain:
  - `pack.mcmeta`
  - `assets/`

---

### Normal Pack Folders

A folder is treated as a pack if it contains:

- `pack.mcmeta`
- `assets/`

Example:

```

instance/lioloader/resourcepacks/MyGlobalRP/
├─ pack.mcmeta
└─ assets/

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

* Packs listed first are treated as higher priority.
* Packs not listed still load normally using Minecraft defaults.
* Packs with lower priority overwrite packs with higher priority that are read first.

---

## Pack ID Notes

* For zip packs, reference the name with or without `.zip`:

  * `my_pack.zip` or `my_pack`

* For folder packs, use the folder name:

  * `my_pack_folder`

````

