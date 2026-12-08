# Read values, units and missing cells

An observation identifies the result. To read committed grid samples, supply storage offsets and a traversal order. Work inside the connection that owns the observation. This example assumes a computed rectangular grid of at least four cells.

```python
sample = observation.fetch_data([0, 3, 1], curve="D2_XY")
for offset, value in zip([0, 3, 1], sample.values, strict=True):
    print(offset, value, sample.units)
```

The client preserves requested order and reports a missing sample as `None`. Zero can be a valid measurement. Storage offsets follow the specified curve. For the staging grid, `D2_XY` starts in the southwest and traverses each column northward. GeoTIFF row zero is at the north edge. For a full raster use an advertised exporter. An indexed read makes one request per offset.

## Export two bands

Use observations on exactly the same grid and numeric type. The writer streams each native single-band GeoTIFF and combines them on the client in the order you supply. Each label becomes the band description. Units come from the corresponding observation and native file. Missing cells in each band are encoded as NaN.

```python
from klab_client import RasterExportBand, export_raster_stack

export_raster_stack("survey.tif", [
    RasterExportBand("first survey", first_observation),
    RasterExportBand("second survey", second_observation),
], max_bytes=64 * 1024**2)
```

On the qualified four-service build, both 4 × 5 staging bands matched their source at every position. Each had 18 valid cells in metres. The notebook reads this file, checks its labels and counts, and uses the validity mask in calculations. [Explore the exported bands](../../notebooks/index.md)

## Select a date from one observation

On four-service distribution `develop/202612051343`, a direct numeric STAC model can supply multiple daily slices of one observation. Give the study region a bounded daily time grid before observing the quality. For an elevation observation covering January 1 and 2, 2020, select each day with its UTC start and end in epoch milliseconds.

```python
from klab_client import RasterExportBand, ScanSlice, export_raster_stack

starts = [1577836800000, 1577923200000]
slices = [ScanSlice("TEMPORAL_TRANSITION", f"{s}-{s + 86400000}", s, s + 86400000)
          for s in starts]

for selection in [slices[0], slices[1], slices[0]]:
    point = elevation.fetch_data([0], curve="D2_XY", slice=selection)
    print(point.values[0], point.units)

export_raster_stack("daily-elevation.tif", [
    RasterExportBand("2020-01-01", elevation, slices[0]),
    RasterExportBand("2020-01-02", elevation, slices[1]),
])
```

On the staging grid, offset zero is the southwest cell. The three reads return **16, 1000.125 and 16 m**. Each exported band has 18 valid cells, with different missing positions on the two dates. The combined file matches the notebook's daily example byte for byte. [Explore the two dates](../../notebooks/index.md)

If your observation was computed on the earlier `develop/202612051251` build, it may contain only a whole-period mosaic. Recompute it on the fixed distribution to select its daily states. When using the earlier build, create a separately bounded observation for each day. The live qualification covers an embedded numeric STAC adapter, a direct model and a daily grid. [Source comparisons and supported configuration](https://github.com/integratedmodelling/klab-services/blob/44d389fe2e57a38c80e5efe80d6b9fc46c0c1f65/python-client/docs/stage-two.md#selecting-two-dates-on-one-stac-observation)

## Keep category labels and missing values

Distinguish a numeric raster with a source codebook from an exported keyed observation. For the numeric case, retain the resource URN and get its authored codebook from Resources. In the staging example, the numeric GeoTIFF preserves valid zeroes and represents missing cells as NaN. The labels come from the separate source codebook. With the `analysis` extra installed, apply a `RasterCategories` dictionary with `categorize_raster` and use the resulting `valid` mask alongside `category` and `value`.

The native keyed GeoTIFF qualified on `develop/202612051422` includes its own key-to-label dictionary in `TIFFTAG_IMAGEDESCRIPTION`. Decode each file with that dictionary and its mask. Key numbers can vary between exports. Use the Runtime observation's point reads when you need qualified concept URNs. The offline keyed example recovered both display classes and two missing cells without a service connection.

[Codebook and keyed GeoTIFF examples](https://github.com/integratedmodelling/klab-services/blob/c7537876ad7a8fedb8f56c8aa9106f7a0ec12de4/python-client/docs/api.md#read-source-authored-category-labels) · [Categorical and keyed qualification](https://github.com/integratedmodelling/klab-services/blob/c7537876ad7a8fedb8f56c8aa9106f7a0ec12de4/python-client/docs/stage-two.md#native-worldview-backed-keyed-raster)
