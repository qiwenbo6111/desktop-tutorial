# Three-River Source Region ecosystem-service analysis data

This repository contains supporting data for the manuscript on spatial associations among carbon storage (CS), habitat quality (HQ), and water conservation (WC) in the Three-River Source Region.

## Current revised analyses

Download [GitHub_update_20261211.zip](GitHub_update_20261211.zip) for the revised analyses. Its internal `README.md` describes the files, and `SHA256_MANIFEST.json` records a checksum for each file. The archive includes:

- 27 adaptive-window local Spearman TOS GeoTIFFs on the common 3 km grid, plus 27 fixed 93 km comparison maps, 27 aligned 3 km service-input arrays, and window-support diagnostics;
- matched TOS responses and predictors, RF cross-validation, predictions, spatial permutation importance, PDP summaries, and spatial bootstrap results;
- aggregation and grid-alignment sensitivity results, representative 1 km service-parameter and LULC-input sensitivity results, and the numerical manuscript tables;
- analysis scripts used to generate or check these revised outputs.

Archive SHA-256: `f5c114aab508dd26662186f1fd7c65c37cfef2459661a8ee5ec0e54d43583f45`.

The nine nominal source spacings are 30 m, 100 m, 250 m, 500 m, 1 km, 1.5 km, 2 km, 2.5 km, and 3 km. The revised TOS maps all use a common 3 km output grid. The archive's `tos/inputs_3km/`, `tos/settings.json`, and `code/run_tos_moving_common_grid.py` support recalculation of the local Spearman maps.

## Earlier submission files

[`Dataset.zip`](Dataset.zip), `Minimal dataset.rar`, and `data.rar` are retained from the initial submission. Some results in those archives predate the revised TOS and RF analyses. **Use `GitHub_update_20261211.zip` for revised results and manuscript tables.** The earlier archives are retained to document the original submission; they must not be mixed with the revised analysis outputs.

The original third-party input datasets are identified in Table 1 of the manuscript and should be obtained from their cited sources. The revised archive supplies processed results and analysis code; it does not redistribute every native third-party raster or every InVEST intermediate file. The scripts contain local Windows paths that must be adapted to a new environment.
