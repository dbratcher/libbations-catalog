# libbations-catalog

Optional offline catalogues for the Libbations iOS app. The app reads
`https://raw.githubusercontent.com/dbratcher/libbations-catalog/main/manifest.json`
and lets people choose which catalogues to download. Each version's files live in their own folder (`v1/`, `v2/`…),
so a phone part-way through a download never gets a mix of versions.

| Catalogue | File | Source | License |
|---|---|---|---|
| X-Wines | `xwines-<version>.sqlite.deflate` | [X-Wines](https://github.com/rogerioxavier/X-Wines): 100,646 wines with average ratings from 21M reviews | CC0 1.0 |
| Spirits | `spirits-<version>.sqlite.deflate` | Spirits, liqueurs, vermouth and aperitifs from [Open Food Facts](https://world.openfoodfacts.org) | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| Beers with Barcodes | `beers-<version>.sqlite.deflate` | Beers with barcodes from [Open Food Facts](https://world.openfoodfacts.org) | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| Catalog.beer | `catalogbeer-<version>.sqlite.deflate` | Beers by brewery and style from [Catalog.beer](https://catalog.beer). Version 1 covers 935 of its 7,398 breweries | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

Files are read-only SQLite databases with full-text indexes, compressed with raw DEFLATE.
The builders and the format are documented in the app repository under `Tools/catalogs`.

## Online search

`search/catalogbeer/` is the Catalog.beer catalogue split into small JSON files, so the app can search it without
downloading it all. It's served by GitHub Pages at `https://dbratcher.github.io/libbations-catalog/search/catalogbeer/`.
`index.json` maps word prefixes to files in the version's folder. Same source and license as the Catalog.beer download.

## Attribution

- **X-Wines:** de Azambuja, R.X.; Morais, A.J.; Filipe, V. *X-Wines: A Wine Dataset for Recommender Systems and Machine Learning.* Big Data and Cognitive Computing 2023, 7(1), 20. https://doi.org/10.3390/bdcc7010020
- **Spirits and beers:** contain information from [Open Food Facts](https://world.openfoodfacts.org), made available under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/). Both catalogues are derivative databases and are shared under the same license. Product photos are linked, not copied. They remain on Open Food Facts under CC BY-SA.
- **Catalog.beer:** adapted from data from [Catalog.beer](https://catalog.beer), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). A subset of breweries, converted to the app's format.

## Publishing a new version

1. Build with `--version N` and `--base-url https://raw.githubusercontent.com/dbratcher/libbations-catalog/main/vN`.
2. Commit the `.sqlite.deflate` files to a new `vN/` folder, and replace `manifest.json` at the top level.

The manifest must list every catalogue. Rebuild unchanged ones into the new folder, or leave their entries pointing at the older folder.
After a new Catalog.beer version, also replace `search/catalogbeer/` with the output of `build_beer_search.py`, using the same version number.
The app offers **Update** when a catalogue's version or checksum changes.
Keep each file under GitHub's 100 MB limit. Once old versions are no longer listed in the manifest, their folders can be deleted.

The repository must be **public** so phones can download without signing in.
