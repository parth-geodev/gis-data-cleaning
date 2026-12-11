# GIS Road Segment Data Cleaning (pandas)

A step-by-step pandas notebook that cleans a messy road-segment attribute table, the kind of data you get when exporting a road layer's attribute table from QGIS or ArcGIS. It finds data-quality problems, fixes the ones that are safe to fix, and flags the rest for manual review.

> The data is **synthetic** (generated for practice, with problems added on purpose). No real or client data is used.

## What it does

| Step | Problem | Action |
| :--- | :--- | :--- |
| Text cleaning | Extra spaces, mixed capitals, spelling variants ("Both Ways" vs "Bothways") | Standardized |
| Duplicates | 12 exact duplicate rows | Removed |
| Duplicates | 5 `segment_id`s repeated with conflicting `length_m` (10 rows) | Flagged for review |
| Blanks | 12 missing `speed_limit` | Filled from the `road_type` default |
| Blanks | 19 missing `road_name` | Marked "Unknown" |
| Blanks | 11 missing `direction_of_travel` | Flagged (a guessed direction would be an error) |
| Speed check | 10 `speed_limit` values that differ from the `road_type` default | Corrected, original kept in `speed_limit_original` |
| z_level check | 5 rows where `z_level` contradicts `road_class` (e.g. a tunnel above ground) | Flagged |
| Dates | 15 dates in `dd/mm/yyyy` mixed with `yyyy-mm-dd` | Converted to one datetime format |
| Length check | 9 segments with zero, negative or over 5 km `length_m` | Flagged |

Result: 317 rows in, 305 rows out.

## Files

| File | Purpose |
| :--- | :--- |
| `clean_road_segments.ipynb` | The notebook (run it top to bottom) |
| `road_segments_sample.csv` | Messy input data |
| `cleaned.csv` | Cleaned output with review flags |
| `cleaning_summary.csv` | Table of every issue found and the action taken |

## How to run

1. Open the notebook in [Google Colab](https://colab.research.google.com) (File > Upload notebook).
2. Run the cells in order. When asked, upload `road_segments_sample.csv`.
3. The last step saves `cleaned.csv` and `cleaning_summary.csv`.

## Tools

Python, pandas, Google Colab

## Design choices

- **Flag, don't guess.** Values that can't be fixed with certainty (direction, conflicting IDs, z-level errors, bad lengths) are flagged instead of overwritten.
- **Rules come from the data.** Speed and z-level checks use the expected values for each `road_type` and `road_class`.
