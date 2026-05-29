# Data

## `raw/` — source files (for Python)

| File | In Git? | Description |
|------|---------|-------------|
| `Airline_review.csv` | **No** | Full passenger review export (~23k rows, semicolon-separated). Place here locally to re-run the notebook. |
| `shapes.csv` | **Yes** | Airplane polygon point coordinates (small, project-specific). |

**To re-run the notebook:** obtain `Airline_review.csv` from your course or data provider, save it as `data/raw/Airline_review.csv`, then run `notebooks/prepare_tableau_data.ipynb`.

**To use Tableau only:** the three processed files below are enough — no raw download required.

## `processed/` — Tableau inputs (included in the repo)

| File | Used for |
|------|----------|
| `airline_reviews_focus_airlines.csv` | Seat type, traveller type, detail charts |
| `airline_summary.csv` | Top 10, KPIs, `is_focus_airline` filter |
| `tableau_airplane_sections_focus_airlines.csv` | Airplane polygon visualization |

Re-run the notebook only when you intentionally want to rebuild these CSVs.
