# Kalorien — offline product database

The barcode database the Kalorien app downloads, published as a release so the
app has one URL it can poll forever:

    https://github.com/daanville/kalorien-products/releases/download/products-latest/manifest.json

Nothing is developed here. The releases are built once a month by
`tool/build_product_snapshot.py` in the Kalorien app repository, from the Open
Food Facts export, and uploaded to the `products-latest` tag by that
repository's `product_snapshot` workflow. The assets keep their names, so the
URL above never changes while the data behind it is rebuilt.

## Files in each release

| File | What it is |
| --- | --- |
| `manifest.json` | build date, product count, size, SHA-256, and the URL of the archive |
| `products-de.tsv.gz` | the database — one gzipped, tab-separated row per product, sorted by barcode |

## Licence

The data is derived from **Open Food Facts** and is licensed under the
**Open Database License (ODbL) 1.0**.

© Open Food Facts contributors — https://world.openfoodfacts.org/data

ODbL is share-alike on the database: the attribution rides in the `.tsv` file's
own header so it cannot be separated from the rows, and the tool that produced
it is published alongside the app that reads it.
