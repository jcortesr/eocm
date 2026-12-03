# agb_rf_10m v0.1.0

Above-ground biomass (AGB) on the 10 m Sentinel-2 grid from a random forest (Sentinel-1/2, terrain, soil moisture, land cover).

## Description

For the area given in `spatial_extent` and the year given in `year`, the service builds 10 m predictors from July to
October of the **previous** year (`year` 2026 uses July-October 2025, `year` 2021 uses July-October 2020):

- **Sentinel-2 L2A** monthly median of B02, B03, B04, B08 and NDVI (clouds and shadows masked with the SCL dilation mask)
- **Sentinel-1** global mosaics: VV, VH, VV/VH ratio and RVI, monthly median
- **Copernicus DEM 30 m**: elevation, slope, aspect, TPI, TRI and gradients (computed on a 30 m UTM grid, resampled to 10 m)
- **CLMS soil moisture 1 km** (ssm, monthly median), **ESA WorldCover 2021** and **CLMS CLC+ LULUCF 2023**

and applies a random forest regression (scikit-learn, exported to ONNX, run inside the job with onnxruntime) pixel by
pixel. The result is a data cube with one band, `agb`, on the Sentinel-2 10 m grid. The predictor list and order are in
`feature_names.json` of the model package.

**Parameters**
- `spatial_extent`: bounding box, EPSG:4326.
- `year`: integer, the map year. The data are from July-October of `year - 1`. Valid from **2022** (the input
  datasets start later than that for earlier years) up to the latest year whose July-October is complete. Years outside
  that range fail with an explanatory message. The model can be run for any such year, for example every 5 years
  (2021, 2026, ...).

**Output**: a raster data cube (band `agb`). The process does not end with `save_result`, so you choose the format.

## Dependencies

All input data come from openEO collections of the platform, nothing is uploaded by the user:

| collection | temporal coverage | follows `year` |
|---|---|---|
| CLMS_CLCPLUS_LULUCF_INSTANCE_EUROPE_100M_YEARLY_V1 | 2018-01-01 to 2023-12-31 | no (fixed layer) |
| CLMS_SSM_EUROPE_1KM_DAILY_V1 | 2014-10-04 to open | yes |
| COPERNICUS_30 | 2010-12-12 to 2015-01-16 | no (fixed layer) |
| ESA_WORLDCOVER_10M_2021_V2 | 2021-01-01 to 2021-12-31 | no (fixed layer) |
| SENTINEL1_GLOBAL_MOSAICS | 2020-01-01 to open | yes |
| SENTINEL2_L2A | 2015-06-27 to open | yes |

Two files are loaded by the job from public URLs, and are the only external dependencies besides the collections:
the trained model `https://github.com/jcortesr/eocm/releases/download/v0.1.0/agb_rf_model.zip` (ONNX, this repository's release) and the ONNX runtime archive
`https://s3.waw3-1.cloudferro.com/swift/v1/project_dependencies/onnx_deps_python311.zip` (provided by CDSE). They are passed to the job through the default job options of this process
(`udf-dependency-archives`). If the platform ignores default job options, pass the same `job_options` yourself, as in
the example below.

## Performance characteristics

Validation on 327 field points of 6 measured tiles. Leave-one-tile-out means the model predicts a tile it has never seen, which is the situation of the service:

```
                                n     rmse      mae    bias     r2  spearman
leave-one-tile-out          327.0  676.655  287.096 -13.823  0.395     0.765
random 5-fold (optimistic)  327.0  645.388  276.951  19.134  0.450     0.793
```

Per held-out tile:

```
       n  mean_obs  mean_pred     bias      rmse      mae  rmse_mean_baseline       r2  spearman
tile                                                                                            
5     45  1156.268    845.514 -310.754  1160.985  751.977            1408.051   -0.066     0.105
6     75  1157.476   1248.698   91.222  1088.180  764.606            1445.943    0.004     0.238
7     28     0.519      7.855    7.336    22.644    7.461             464.903 -674.018     0.078
9     84     1.416      3.034    1.618     6.500    2.344             570.836  -15.284    -0.075
19     7     5.644     47.820   42.176    52.391   42.176             429.172 -199.122     0.214
20    88     1.816     24.380   22.564    49.830   22.671             579.842 -876.562    -0.096
```

Cost and run time: TODO, fill in from a finished job (`job.describe()["costs"]` and `["usage"]`) for a known area,
for example "about N credits per 25 km2".

## Examples

```python
import openeo

conn = openeo.connect("https://openeofed.dataspace.copernicus.eu").authenticate_oidc()
cube = conn.datacube_from_process(
    "agb_rf_10m",
    namespace="https://raw.github.com/jcortesr/eocm/releases/tag/v0.1.0openeo_udp/agb_rf_10m.json",
    spatial_extent={"west": -2.60, "south": 41.80, "east": -2.55, "north": 41.84, "crs": "EPSG:4326"},
    year=2026,                                   # uses July-October 2025
)
job = cube.execute_batch(
    outputfile="agb.tif",
    job_options={
    "udf-dependency-archives": [
        "https://s3.waw3-1.cloudferro.com/swift/v1/project_dependencies/onnx_deps_python311.zip#onnx_deps",
        "https://github.com/jcortesr/eocm/releases/download/v0.1.0/agb_rf_model.zip#onnx_models"
    ],
    "driver-memory": "4g",
    "executor-memory": "2g",
    "python-memory": "3g"
},   # only needed if the platform ignores the defaults
)
```

Example output with STAC metadata: TODO (publish the result of one run, for example the benchmark area, and link its
STAC item here and in the catalogue record as the `example` link).

## Literature

TODO: references for the field data, the predictors and the method (random forest: Breiman, 2001).

## Known limitations

- Trained on the measured tiles of one region and one year (July-October 2025). Applying it to other regions,
  other forest types or other years is extrapolation: the validation above is per unseen tile, but not per year.
  Differences between two years also contain weather and phenology effects, not only biomass change.
- The land cover predictors do not change with `year`: ESA WorldCover 2021 and CLC+ LULUCF 2023 are always used.
- AGB differs by orders of magnitude between tiles (young versus old forest); the model reproduces the ranking of
  pixels within a tile better than the absolute level in a new tile. Check bias per tile in the table above.
- Climate (AgERA5) is not a predictor of this service: it is on another backend than the 10 m data, so a stand-alone
  service that only gets an extent cannot use it.
- Terrain (slope, aspect, TPI, TRI) needs neighbouring DEM cells. The service therefore loads the DEM on an extent
  enlarged by 0.002 degrees on every side (mode: `graph`), so the border of your
  requested area has valid terrain values.
- Pixels with any missing predictor (clouds in all observations of a month, no S1 mosaic) are NaN.
- Recommended size: one tile at a time (the validation was run per tile); very large extents are not tested.

## Known artifacts

TODO: add example images of artifacts (for example tile borders, cloud-related stripes), see the benchmark area output.
