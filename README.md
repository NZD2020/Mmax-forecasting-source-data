# Numerical source data for COMMSENV-26-3842

## Scope
Processed datasets and plotted numerical results for Figures 2-8 of 20261126_Mm_manuscript_v3 - no mark-ups.docx. Figure 1 is excluded at the author's request. No original manuscript, figure, script or source dataset was modified. Numerical values were exported from saved calculations or original fitting/plotting functions; no graphic was digitized.

## Contents
- FIGURE_PANEL_INDEX.csv maps every panel to numerical source files and selection rules.
- processed/ contains analysis catalogues, aligned-volume histories, full forecast grids, and largest-event comparisons.
- figures/Figure_02 through Figure_08 contain histogram bins, fitted line coordinates, reference parameters, selected plotting grids, coefficient observations and completeness scans.
- metadata/ contains calibration coefficients, original run settings, checksums and software information.
- DATA_DICTIONARY.csv defines columns and units; FILE_MANIFEST.csv lists data-table dimensions and descriptions.
- SHA256SUMS.txt supports integrity verification.
- VALIDATION_REPORT.md records the numerical checks and their limits.
- SOURCE_REFERENCES.md identifies the original public data providers.
- CLOCK_CONVENTIONS.md is necessary for interpreting model-specific timestamps.

## File conventions
CSV files are UTF-8, with header rows. Files ending .csv.gz are ordinary CSV compressed with gzip; pandas reads them directly. Empty numeric cells mean undefined/missing values, not zero. Source numeric precision is retained. Historical labels Model 1C-D and Model 1 denote the anchor-calibrated moment-volume model. Only the eight-stage PNR calibration is included. PNR stage is reconstructed as 1=early calibration, 2=later using the stored cutoff; plot_selection_stage retains the source density-renderer marker, which is 1 for all density observations.

## Reconstructing panels
Figures 2a-d, 5a-b, and 7: use the exported 40-bin histograms and 500-point descriptive normal densities in natural-log coefficient space. Reference parameters give natural-log reference-line positions. Individual observations are in the indexed processed catalogues. Descriptive normal fits do not determine forecast coefficients.

Figures 2e-h and 5c-d: use magnitude-histogram counts, observed cumulative counts, fitted Gutenberg-Richter line coordinates and fitted completeness/b-value parameters. These were exported numerically from the original plot artists.

Figures 3a-b and 4a-b: Model 1 bounds, subset overlays, observations and cumulative volume are in the indexed processed files. Use display_time. Interior colour strips are rendering coordinates: lower + k*(upper-lower)/40 for k=0..40, with no shading where ordered_envelope is false. Full support grids include times outside visible plot axes.

Figures 3c-d and 4c-d: figure folders contain exactly the sampled LS/NLL endpoints and injection coordinates selected by the current renderer. Interior display curves are LS+f*(NLL-LS), with 200 fractions in metadata/interpolation_fractions_200.csv. These are interpolation curves, not 200 independent simulations. Full panels also include subset overlays.

Figures 4e-f and 5g: comparison CSVs contain observed peaks and forecast bounds evaluated at those events. Exact Model 2 workbook results are used; former digitized estimates are excluded. Model clocks differ as documented in CLOCK_CONVENTIONS.md.

Figure 5e-f: exact sampled PNR endpoints, cumulative injection and all 48 original interior display curves are supplied. The PNR source renderer uses 48 display curves, whereas FORGE Model 2 uses 200. That difference is preserved and documented rather than changed during deposit assembly. Columns interpolated_000 to interpolated_047 hold the original interpolants; early-stage bounds are separate. Interior values are missing where Model 1 curves cross. Full numerical support grids are also included.

Figure 6: coefficient scatter tables supply analysis/display times, magnitude, cumulative injection and required coefficient for each observation.

Figure 8: candidate-Mc scans contain R-squared, total NLL, b-values and selected Mc markers. These were reconstructed with the original fitting functions using exactly the saved Model 2 event membership. The selected Mc/b values were checked against saved run values.

## Publication and reuse
Cite the original data providers in SOURCE_REFERENCES.md and the DOI assigned when this package is deposited. No public repository or DOI was created during assembly. A data licence has not been assigned on the authors' or original providers' behalf; select the appropriate repository licence in accordance with source-data terms. This package contains numerical data and documentation, not the separate complete analysis-code deposit requested by the journal.

## Limits
Inherited clock corrections, calibration definitions, and post-record volume holds are preserved. They have not been independently resolved. This is a numerical provenance and consistency check, not an independent validation of source timing metadata or physical forecast validity. The complete support grids extend beyond some displayed axes. Final manuscript figure exports should use the same run versions indexed here.
