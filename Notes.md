This page documents limitations, edge cases, and behavior details of LioLoader.

---

## Automatic File Regeneration

If any of the following are missing:

- `instance/lioloader/data/`
- `instance/lioloader/resourcepacks/`
- `instance/lioloader/datapack_load_order.json`
- `instance/lioloader/resourcepack_load_order.json`

They will be recreated automatically at startup.

---

## Pack Validation

- Packs must contain `pack.mcmeta`.
- Packs must contain the correct content folder:
  - Datapacks: `data/`
  - Resource packs: `assets/`
- Invalid or malformed packs are ignored.
- Invalid zip files are skipped silently.

---

## World Safety

- LioLoader does not modify world save files.
- Removing a pack from the folder removes it from all worlds automatically.
- Packs are applied dynamically at world startup.

---

## Client vs Server Behavior

### Datapacks

- Server-side only.
- Clients do not need LioLoader installed.

---

### Resource packs

- Client-side required.
- Clients without LioLoader installed will not load global resource packs.

---

## CurseForge Instance Datapacks Support

For compatibility with the CurseForge app and standard modpack layouts, LioLoader also scans the default instance datapacks folder:

- `instance/datapacks/`

Datapacks placed here are automatically discovered and loaded alongside packs in `instance/lioloader/data`.

Both locations participate in the same pack selection and load-order system, allowing priorities to be defined consistently across folders.

---

## Version Compatibility

- LioLoader follows Minecraft’s pack format rules.
- Incompatible pack formats are ignored.
- Behavior may change between Minecraft versions.

