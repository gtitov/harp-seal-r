# Harp seal range projections from Bio-ORACLE v3.0 — data supplement

Reproducibility repository accompanying the paper: HABITAT SUITABILITY MODELING OF THE HARP SEAL (PAGOPHILUS GROENLANDICUS) UNDER CMIP6 CLIMATE SCENARIOS.

The repository contains the full analysis pipeline and the resulting maps for a climate-based
range projection of the harp seal (*Pagophilus groenlandicus*) under CMIP6 Shared Socioeconomic
Pathways (SSP1-1.9, SSP1-2.6, SSP2-4.5, SSP3-7.0, SSP4-6.0, SSP5-8.5) for the decades 2030–2090.

## Approach

- **Predictors** — Bio-ORACLE v3.0 global marine environmental rasters (present-day baseline,
  2010, and future SSP projections). Five interpretable variables are retained after ecological
  filtering, correlation and VIF analysis:
  - minimum sea ice concentration (surface),
  - minimum sea temperature (surface),
  - maximum sea temperature (depthmin),
  - mean chlorophyll (surface),
  - maximum phytoplankton (depthmin).
- **Response** — IUCN harp seal range polygon rasterized over the study area (range + 5° buffer),
  restricted to the ocean mask.
- **Model** — CatBoost (Logloss, evaluated by AUC) with a spatial block hold-out: 15 blocks
  (5 × 3 grid), 3 central blocks used as test.
- **Post-processing** — multiplication by an exponential distance-decay kernel
  (`exp(-1e-6 · d)`, `d` = distance to the known range / previous decade's predicted range),
  thresholding at 0.7 and modal focal smoothing (window 9).
- **Scenario chaining** — each decade's distance decay is measured from the previous decade's
  predicted range (baseline for 2030; ssp585-2040 falls back to the baseline, since the ssp585-2030
  slice is anomalous).

## Repository contents

| Path               | Contents                                                       |
| ------------------ | -------------------------------------------------------------- |
| `bio-oracle-5.qmd` | Main analysis, a single Quarto/R notebook to run top to bottom |
| `figures/`         | Resulting maps (see below)                                     |
| `land.geojson`     | Natural Earth 110 m land mask                                  |
| `bio-oracle.Rproj` | RStudio project                                                |

## Figures

| File                                     | Contents                                                                                               |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `figures/fig2.png`                       | Study area, 5° buffer and spatial blocks (cyan = hold-out blocks)                                      |
| `figures/fig3.png`                       | Baseline (2010) predicted occurrence probability                                                       |
| `figures/fig4.png`                       | Distance-decay kernel                                                                                  |
| `figures/fig5.png`                       | Probability after distance decay                                                                       |
| `figures/fig6.png`                       | Thresholded (0.7) and smoothed baseline predicted range                                                |
| `figures/fig7.png`                       | Baseline prediction vs. IUCN range: TP / FP / FN / TN                                                  |
| `figures/feature_importance.png`         | CatBoost feature importance                                                                            |
| `figures/partial_dependence_profile.png` | Partial dependence profiles of the 5 predictors                                                        |
| `figures/roc.png`                        | ROC curve of the baseline prediction                                                                   |
| `figures/smooth_baseline2010.png`        | Baseline predicted range                                                                               |
| `figures/smooth_<ssp>_<year>.png`        | Predicted range per SSP decade vs. baseline (lost / expanded / preserved pixels, with net area change) |

## Requirements

- R (≥ 4.3)
- R packages: `terra`, `biooracler`, `catboost`, `dplyr`, `tidyr`, `tibble`, `stringr`,
  `sf`, `ggplot2`, `ggcorrplot`, `tmap`, `usdm`, `DALEX`
- Quarto (optional, to render the notebook as HTML)

## Data

Large inputs are not committed; see the README section of each source:

- `data/iucn/Pagophilus_groenlandicus.shp` — IUCN range polygon for *Pagophilus groenlandicus*
  (IUCN Red List range maps). Place the file at this path before running the notebook.
- Bio-ORACLE v3.0 layers — public database, downloaded on the fly by
  `biooracler::download_layers()` and cached in `data/bio-oracle-2/`.
- `land.geojson` — Natural Earth 110 m physical coastlines (committed to this repository).

## Reproduction

1. Place the IUCN range shapefile at `data/iucn/Pagophilus_groenlandicus.shp`.
2. Open `bio-oracle.Rproj` (or the notebook directly) and run `bio-oracle-5.qmd` top to bottom.
   The full Bio-ORACLE baseline stack is downloaded once in the "Data exploration" section
   (the download chunk is marked `eval = FALSE` and must be run manually).
3. Outputs:
   - `results/tif/` and `results/png/` — raw / decayed / thresholded / smoothed rasters for every
     scenario and decade (git-ignored, regenerable),
   - `figures/` — the curated maps listed above.

Intermediate checkpoints (`layers.Rda`, `selected_layers.Rda`, `constraints_geo.Rda`,
`ocean_mask.Rda`, `block_grid.Rda`, `cat_model.Rda`) are written and re-read between sections,
so any later section can be re-run without re-executing the earlier ones.

## Citation

**HABITAT SUITABILITY MODELING OF THE HARP SEAL (PAGOPHILUS GROENLANDICUS) UNDER CMIP6 CLIMATE SCENARIOS**

## License

Code and figures: CC-BY-4.0 (see `LICENSE`). Bio-ORACLE and IUCN data are subject to their own
terms of use and citations.
