# Timestamp and calibration conventions

Times retain the source model clocks. A timezone is not assigned where it has not been independently established. Do not merge model clocks by timestamp alone.

- FORGE 2022 Model 1: analysis timestamps follow the catalogue clock. Injection timestamps were shifted forward six hours under the inherited model convention. The display_time column is dateTime minus six hours, matching the injection-workbook clock in Figures 3a, 4a and 6a-b. Stage-1 cutoff: 2022-04-17 16:13:50.024 on analysis clock. The six-hour alignment is inherited and not independently verified against original timing metadata.
- FORGE 2022 Model 2: catalogue timestamps were shifted by -7 hours +40.517 minutes, then rounded to the nearest second. Stage-1 cutoff: 2022-04-17 11:05:14 on that clock. Model 1 and Model 2 identify the same peak earthquake but retain different numerical timestamps.
- FORGE 2024: input workbook timestamps retained with zero added offset. Model 2 rounds event times to the nearest second; Model 1 retains subsecond precision. Subset cutoff: 2024-04-04 13:37:53. Small differences between assigned injection volumes reflect the original rounding/interpolation choices.
- PNR-1z: zero added clock offset. Subset includes events strictly before 2018-10-26 07:19:27: first eight distinct sleeves including intervening events and repeat pumping. Timestamp fields can preserve floating-point conversion artefacts at nanosecond precision; this does not imply equivalent timing accuracy.

Full-catalogue fitting is retrospective. Predictions are conditional on recorded injection history. Volumes are gross injected volumes. Post-record volumes may be held constant under the source workflow. Model 1 reference curves can cross below the documented crossing volume; they have not been swapped or clipped. Alignment diagnostics and eligibility fields are retained where present in source tables.
