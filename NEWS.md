# hierNest 1.0.4

This version corrects errors in the solver of the overlapping group lasso (`hierNest()` and `cv.hierNest()` with `method = "overlapping"`). Fits from version 1.0.2 and earlier can differ from the correct solution, so results obtained with those versions should be recomputed.

## Bug fixes

- `asparse1` and `asparse2` given as single numbers were not passed to the solver correctly, so identical calls could return different fits.
- The solver read `asparse1` and `asparse2` one position too far along the lambda path.
- The screening and KKT checks were wrong for blocks whose coefficients are all zero, so some blocks entered the model late or not at all.
- Two penalty weights were exchanged in the logistic solver for sparse design matrices.
- `predict()` did not work on objects returned by `hierNest()`.
- The `predict()`, `coef()` and `plot()` methods of the underlying fits were not registered in the namespace.

## Checks after the fixes

- Repeated identical calls return identical fits.
- A single number and a vector for `asparse1` / `asparse2` return identical fits.
- Dense and sparse design matrices agree to about 1e-15.
- The KKT violations found for all-zero blocks before the fix no longer occur.

## Note on tuning

The fix to the proximal step changes the scale on which `asparse1` and `asparse2` act. Values tuned with version 1.0.2 or earlier should be tuned again.

# hierNest 1.0.2

- Version on CRAN (April 2026).
