# i10n-downloadform

Translation distribution server for the **[MeowLab i10n](https://github.com/BANSAFAn/i10n-meowlab-)** ecosystem.

The **MeowLab i10n** desktop app (written in Zig) reads this repository to let players find and install community translations for Minecraft content in one click:

- modpacks
- mods
- shaders
- resource packs
- datapacks
- anything else (configs, scripts, etc.)

> The catalog is currently empty — translations are added by the community through Pull Requests.

## Repository layout

```
index.json                       # catalog read by the app and the i10n website
packs/<type>/<id>/<file>         # translation files referenced from index.json
.github/workflows/               # automatic catalog validation on every PR
```

## Adding a translation

1. Fork this repository.
2. Put your file into `packs/<type>/<id>/` (for example `packs/modpack/my-pack-uk/MyPack-UK.zip`).
3. Add an entry to the `items` array in `index.json`.
4. Open a Pull Request — the validation workflow checks the entry and the SHA-256 hash.

## `index.json` entry format

```json
{
  "id": "my-pack-uk",
  "name": "My Pack — Ukrainian translation",
  "targetType": "modpack",
  "targetProject": "My Pack",
  "gameVersion": "1.21.x",
  "language": "uk",
  "version": "1.0.0",
  "author": "your-github-name",
  "installTarget": "resourcepacks",
  "fileName": "MyPack-UK.zip",
  "localPath": "packs/modpack/my-pack-uk/MyPack-UK.zip",
  "downloadUrl": "https://raw.githubusercontent.com/BANSAFAn/i10n-downloadform/main/packs/modpack/my-pack-uk/MyPack-UK.zip",
  "sha256": "<sha256 of the file>",
  "sizeBytes": 12345,
  "description": {
    "en": "Short description in English",
    "uk": "Короткий опис українською"
  }
}
```

| Field | Allowed values |
|---|---|
| `targetType` | `modpack`, `mod`, `shader`, `resourcepack`, `datapack`, `other` |
| `installTarget` | `resourcepacks`, `shaderpacks`, `datapacks`, `mods`, `config` |

Only files hosted in this repository (`raw.githubusercontent.com/BANSAFAn/i10n-downloadform/...`) can be installed by the app.

## License

GPL-3.0 — part of the open [MeowLab](https://meowlab.fun) ecosystem.
