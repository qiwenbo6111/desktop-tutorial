# Three-River Source Region ecosystem-service analysis data

This repository contains supporting data for the manuscript on spatial associations among carbon storage (CS), habitat quality (HQ), and water conservation (WC) in the Three-River Source Region.

## Current revised analyses

Download [GitHub_update_20261214.zip](GitHub_update_20261214.zip) for the current analyses. Its internal `README.md` describes the files, and `SHA256_MANIFEST.json` records a checksum for each file. The archive includes:

- 27 adaptive-window local Spearman TOS GeoTIFFs on the common 3 km grid, plus 27 fixed 93 km comparison maps, 27 aligned 3 km service-input arrays, and window-support diagnostics;
- matched TOS responses and predictors, RF cross-validation, predictions, spatial permutation importance, PDP summaries, and spatial bootstrap results;
- the current 39,887-cell aggregation and grid-alignment experiment, including 15 native 1–3 km service-product rasters, 30 alternative local TOS rasters, per-configuration results, metadata, and a reproducible processing script;
- representative 1 km service-parameter and LULC-input sensitivity results, and the numerical manuscript tables;
- analysis scripts used to generate or check these revised outputs.

Archive SHA-256: `049bf8a961d4dc781832c02524b81be1dcdb46af7d9b5c9bac72412c9d5038e6`.

The nine nominal source spacings are 30 m, 100 m, 250 m, 500 m, 1 km, 1.5 km, 2 km, 2.5 km, and 3 km. All revised TOS maps use a common 3 km output grid. The current processing experiment, reproduced from the packaged data, has 39,887 common cells and a 1 km CS–WC positive-area share of 43.93%.

## Earlier submission files

[`Dataset.zip`](Dataset.zip), `Minimal dataset.rar`, and `data.rar` are retained from the initial submission. The previous [GitHub_update_20261211.zip](GitHub_update_20261211.zip) contained an earlier 40,031-cell processing experiment and **does not reproduce the current Table 3 or Figure 7**. Use `GitHub_update_20261214.zip` for the current manuscript. The older files document the analysis history and should not be mixed with the current outputs.

The original third-party input datasets are identified in Table 1 of the manuscript and should be obtained from their cited sources. The current archive supplies the 1–3 km source-product rasters needed to rerun processing sensitivity, processed results, and analysis code. It does not redistribute every native third-party raster or every InVEST intermediate file. Some scripts contain local Windows paths that must be adapted to a new environment.
