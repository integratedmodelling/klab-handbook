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

## Choose the date before observing

When data change over time, constrain the root observation geometry to the requested date interval **before** resolving the quality. Use an independently bounded observation per date on the qualified STAC deployment. For such an observation the optional third argument to `RasterExportBand` is its matching `ScanSlice`. Date labels on a file identify the selections you supplied.

| 1 and 2 January 2020, UTC | Result on distribution `develop/202612051251` |
|---|---|
| Separate daily observations | All 40 point samples and both exported bands matched the daily source values, metres and different masks. |
| Select day one, day two and day one again on a single two-day observation | All three selections returned the same full-period mosaic. Both daily masks were lost. |

For a time series used in science, verify the dated inputs and at least one changing value and missing position on each date. The notebook contains the verified daily file. [Qualification record and reproduction command](https://github.com/integratedmodelling/klab-services/blob/56c065330f2d68a1b7b866b64fd6854d65e4e189/python-client/docs/stage-two.md#ordered-bands-and-a-changing-source-on-the-qualified-build)
