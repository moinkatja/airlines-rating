# Airlines Over the World

End-to-end data analytics project: clean airline review data in **Python**, then explore passenger experience in **Tableau Public** with a custom airplane dashboard.

**Live dashboard:** [Tableau Public — Airlines Over the World](https://public.tableau.com/app/profile/katja.blau/viz/Airlinesovertheworld/Dashboard)

![Dashboard preview](images/dashboard-preview.png)

## Overview

This project answers: *How do passengers rate airlines across service categories, and where do scores differ by airline, seat class, and traveller type?*

The pipeline turns messy review exports and polygon coordinates into three analysis-ready tables. The main design challenge was **grain mismatch**: joining one row per review directly to one row per polygon point would create over 1.3 million duplicate rows. Ratings are aggregated first, then joined to the airplane shape.

## Highlights

- Custom **airplane polygon** visualization with dynamic category scores
- **44 focus airlines** for a clear, portfolio-friendly scope
- Interactive filters: airline, traveller type, focus-airline scope
- KPI cards, Top 10 airlines, seat-type comparison, traveller mix, destinations, category gap chart
- Reproducible data prep in a documented Jupyter notebook

## Tech stack

`Python` · `pandas` · `Jupyter` · `Tableau Public`

## Repository structure

```
airlines-rating/
├── data/
│   ├── raw/                 # shapes.csv in repo; reviews CSV local only
│   └── processed/           # 3 Tableau-ready outputs
├── notebooks/
│   └── prepare_tableau_data.ipynb
├── images/dashboard-preview.png # README screenshot
├── docs/                        # extra docs
├── requirements.txt
└── README.md
```

## Data outputs (Tableau)


| File                                           | Role in dashboard                       |
| ---------------------------------------------- | --------------------------------------- |
| `airline_reviews_focus_airlines.csv`           | Seat type, traveller type, routes       |
| `airline_summary.csv`                          | Top 10, KPIs, `is_focus_airline` filter |
| `tableau_airplane_sections_focus_airlines.csv` | Airplane polygon map                    |


**Weighted average in Tableau** (when combining polygon rows):

```text
SUM([metric_score_sum]) / SUM([metric_response_count])
```

## Run locally

```bash
git clone https://github.com/moinkatja/airlines-rating.git
cd airlines-rating

python3 -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Open `notebooks/prepare_tableau_data.ipynb` and run all cells to regenerate files in `data/processed/`.

**Note:** `data/raw/Airline_review.csv` is not in this repo (size/licensing). Add it locally to re-run the pipeline; see `data/README.md`.

If you only want to explore the dashboard, use the included processed CSVs — no need to re-run the notebook or download raw data.

## Methods

1. Load and clean review data (dates, ratings, categorical labels)
2. Keep missing ratings as null (not zero)
3. Build airline-level summary metrics
4. Aggregate scores by filter dimensions before joining to polygon points
5. Export three CSV files for Tableau relationships

## Skills demonstrated

- Data cleaning and validation with pandas  
- Handling missing data and mixed data types  
- Resolving many-to-many join / grain issues  
- Feature engineering for BI tools  
- Interactive dashboard design in Tableau

## Data notes

- Raw review export is **not** committed; processed Tableau files and `shapes.csv` are included.
- Source reviews are semicolon-separated; many categories are sparsely rated (e.g. Wi‑Fi).
- Focus airlines are a curated subset for storytelling, not a claim about global market share.
- See `data/README.md` for file-level documentation.

## Author

**Katja Blau** — Data Analytics  
[Tableau Public profile](https://public.tableau.com/app/profile/katja.blau)

## License

This project is for portfolio and educational use. See [LICENSE](LICENSE).