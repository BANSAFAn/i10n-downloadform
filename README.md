# i10n-downloadform

Translation distribution server for **[I10n Meow](https://github.com/BANSAFAn/i10n-meowlab-)** (part of the [MeowLab](https://meowlab.fun) ecosystem).

The **I10n Meow** native desktop app (written in Zig) connects to this repository to let players find and install ultra-lightweight **`.meowing`** translations for Minecraft content in one click:

- modpacks
- mods
- shaders
- resource packs
- datapacks
- configs, quests & guidebooks

> **Translation-only policy:** Packs hosted here use the compact `.meowing` (`MEOWING1`) binary format and contain **only translated text/localization files** — never full modpacks, `.jar` binaries, or copyrighted mod assets.

## Repository layout

```
index.json                       # catalog read by I10n Meow and the i10n web portal
packs/<type>/<id>/<id>.meowing   # .meowing translation bundles referenced from index.json
.github/workflows/               # automatic catalog & SHA-256 validation on every PR
```

## `.meowing` Binary Format (`MEOWING1`)

- Bytes `0..8`: ASCII magic `"MEOWING1"`
- Bytes `8..12`: `u32` little-endian uncompressed byte size
- Bytes `12..end`: Raw deflate stream (`zlib.deflateRawSync(..., { level: 9 })`) of:
  - `u32` LE `file_count`
  - `file_count` entries: `[u16 LE path_len][UTF-8 '/' relative path][u32 LE data_len][UTF-8 file bytes]`

Allowed root directories inside `.meowing`: `config/`, `kubejs/`, `patchouli_books/`, `resourcepacks/`, `shaderpacks/`, `datapacks/`, `fancymenu_data/`, `defaultconfigs/`.

## Adding a translation

1. Fork this repository.
2. Package your translated files into `packs/<type>/<id>/<id>.meowing`.
3. Add an entry to the `items` array in `index.json`.
4. Open a Pull Request — the validation workflow verifies the schema and SHA-256 checksum.

## `index.json` entry format

```json
{
  "id": "liminal-industries-uk",
  "name": "Liminal Industries — Український переклад",
  "targetType": "modpack",
  "targetProject": "Liminal Industries",
  "gameVersion": "1.20.1",
  "language": "uk",
  "version": "1.0.0",
  "author": "MeowLab",
  "installTarget": "instance",
  "format": "meowing",
  "fileName": "liminal-industries-uk.meowing",
  "localPath": "packs/modpack/liminal-industries-uk/liminal-industries-uk.meowing",
  "downloadUrl": "https://raw.githubusercontent.com/BANSAFAn/i10n-downloadform/main/packs/modpack/liminal-industries-uk/liminal-industries-uk.meowing",
  "sha256": "<sha256 of the .meowing file>",
  "sizeBytes": 49141,
  "description": {
    "en": "Short description in English",
    "uk": "Короткий опис українською"
  }
}
```

| Field | Allowed values |
|---|---|
| `targetType` | `modpack`, `mod`, `shader`, `resourcepack`, `datapack`, `other` |
| `installTarget` | `instance`, `resourcepacks`, `shaderpacks`, `datapacks`, `mods`, `config` |

Only files hosted in this repository (`raw.githubusercontent.com/BANSAFAn/i10n-downloadform/...`) can be installed by **I10n Meow**.

## License

GPL-3.0 — part of the open [MeowLab](https://meowlab.fun) ecosystem.
