# i10n-downloadform — MeowLab Translation Server

Офіційний репозиторій-сервер локалізацій для **[MeowLab i10n](https://meowlab.fun)** та портативної програми **MeowLab i10n (Zig)**.

## Структура репозиторію

- `index.json` — головний індекс усіх доступних перекладів (читається сайтом `i10n` і програмою на Zig у реальному часі).
- `packs/<type>/<slug>/` — готові пакети перекладів (`.zip` ресурспаки, `.lang`/`.json` файли для шейдерів, датапаків, модів і модпаків).
- `.github/workflows/validate-catalog.yml` — автоматична перевірка `index.json` та наявності файлів на кожному Pull Request.

## Формат запису в `index.json`

```json
{
  "id": "fabulously-optimized-uk",
  "name": "Fabulously Optimized — Український переклад",
  "targetType": "modpack",
  "targetProject": "Fabulously Optimized",
  "gameVersion": "1.21.x",
  "language": "uk",
  "version": "1.0.0",
  "author": "MeowLab Community",
  "installTarget": "resourcepacks",
  "fileName": "MeowLab-FabulouslyOptimized-UK.zip",
  "downloadUrl": "https://raw.githubusercontent.com/BANSAFAn/i10n-downloadform/main/packs/modpack/fabulously-optimized-uk/MeowLab-FabulouslyOptimized-UK.zip",
  "sha256": "...",
  "sizeBytes": 1234,
  "description": {
    "uk": "Українська локалізація меню, модів та підказок збірки Fabulously Optimized.",
    "en": "Ukrainian localization for Fabulously Optimized modpack menus and mods."
  }
}
```

## Підтримувані типи (`targetType` / `installTarget`)

- `modpack` → `resourcepacks`
- `mod` → `resourcepacks` або `mods`
- `shader` → `shaderpacks` або `resourcepacks`
- `resourcepack` → `resourcepacks`
- `datapack` → `datapacks`
- `other` → `config` або `resourcepacks`

## Ліцензія

GPL-3.0 — частина відкритої екосистеми [MeowLab](https://meowlab.fun).
