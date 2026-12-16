# Third-party notices

Attribution comments and license texts accompany the third-party components.

| Source | Contribution | License text |
|---|---|---|
| `y0ast/DUE` | Residual features, soft spectral normalization, and random-feature Laplace/SNGP code | `licenses/MIT-DUE.txt` |
| `jhjacobsen/invertible-resnet` | Upstream soft spectral-normalization work | `licenses/MIT-invertible-resnet.txt` |
| Google Edward2 | Reference random Fourier features and precision updates | `licenses/Apache-2.0.txt` |

## Airfoil data

The airfoil geometries in `data/airfoil/` are derived from the
[UIUC Airfoil Coordinates Database](https://m-selig.ae.illinois.edu/ads/coord_database.html).
The GUIDe authors computed the drag coefficients using SU2. The benchmark
does not include UIUC wind-tunnel performance data.

The MIT License for the GUIDe code does not cover the underlying airfoil
coordinates. This repository grants no additional rights to those coordinates.

**Reference:** Selig, M. S. (1996). [UIUC Airfoil Data Site](https://m-selig.ae.illinois.edu/ads.html).
University of Illinois Urbana-Champaign.
