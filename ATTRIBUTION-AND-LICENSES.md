# AnatomyAtlas Attribution & Licenses

This document covers 3D anatomy asset sources, modifications, and third-party software/licenses used by AnatomyAtlas (`com.anatomyatlas.app`).

## 3D Anatomy Assets (CC BY-SA)

### BodyParts3D (DBCLS, Japan)
- Source: https://lifesciencedb.jp/bp3d/
- License: Creative Commons Attribution-ShareAlike 2.1 Japan (CC BY-SA 2.1 JP) — https://creativecommons.org/licenses/by-sa/2.1/jp/deed.en
- Attribution: BodyParts3D, © The Database Center for Life Science (DBCLS), Japan.
- Modifications by AnatomyAtlas: mesh selection/normalization, mesh simplification/optimization, Meshopt compression, XZ packaging (`.glb.xz`), mobile runtime packaging, and integration into the AnatomyAtlas app database/UI.
- ShareAlike notice: adapted 3D asset derivatives distributed as the AnatomyAtlas modified asset pack are provided under CC BY-SA 2.1 JP (or a compatible ShareAlike license where applicable).

### Z-Anatomy
- Source: https://www.z-anatomy.com/
- License: Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) — https://creativecommons.org/licenses/by-sa/4.0/
- Attribution: Z-Anatomy (Gauthier Kervyn, Marcin Zielinski, and Z-Anatomy contributors).
- Modifications by AnatomyAtlas: mesh selection/normalization, mesh simplification/optimization, Meshopt compression, XZ packaging (`.glb.xz`), mobile runtime packaging, naming/index integration, and in-app presentation.
- ShareAlike notice: adapted 3D asset derivatives distributed as the AnatomyAtlas modified asset pack are provided under CC BY-SA 4.0.

## Reference / Text / Data Sources
- OpenStax Anatomy and Physiology 2e — https://openstax.org/details/books/anatomy-and-physiology-2e — CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)
- Wikipedia — https://en.wikipedia.org/ — CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/)
- Wikidata — https://www.wikidata.org/ — CC0 1.0 (https://creativecommons.org/publicdomain/zero/1.0/)

## Software / Libraries
- Google Filament — Apache License 2.0 — https://www.apache.org/licenses/LICENSE-2.0
- SceneView (sceneview-android) — Apache License 2.0 — https://github.com/SceneView/sceneview-android
- meshoptimizer — MIT License — https://opensource.org/licenses/MIT
- XZ for Java (org.tukaani:xz) — Public Domain
- AndroidX / Jetpack Compose / Android SDK libraries — Apache License 2.0 — https://www.apache.org/licenses/LICENSE-2.0
- Google Play Services Ads / UMP / Play Billing — Google proprietary SDK terms (see Google policies)

## Modified Asset Pack (inspection)
The release asset pack (when published) includes modified `.glb.xz` model files and `anatomy_v1.db` plus this attribution.

### Extract `.glb.xz`
```bash
xz -d -k path/to/file.glb.xz
# produces path/to/file.glb
```

### Inspect `anatomy_v1.db`
```bash
sqlite3 anatomy_v1.db '.tables'
sqlite3 anatomy_v1.db '.schema'
```

## ShareAlike / distribution note
If you redistribute the modified BodyParts3D/Z-Anatomy-derived asset pack, you must preserve attribution and comply with the applicable CC BY-SA license terms (including ShareAlike for adapted material).
