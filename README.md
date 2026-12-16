# Healthcare Patient Flow & Diagnostics Insights

Interactive operational dashboard using fictional, aggregated visit counts. The sample contains no patient names, IDs, diagnoses tied to real people or sourced clinical records. It is not for clinical use.

## Open and run
- [Open the interactive dashboard](https://nikitagulia.github.io/project-dashboard.html?project=healthcare-patient-flow-diagnostics).
- Local preview: clone, run `python -m http.server 8000`, and visit `http://localhost:8000/dashboard/`; internet is required for the shared dashboard engine and Chart.js.
- Import `data/sample.csv` into Power BI and use `dax/measures.dax` for equivalent measures.

## Dashboard
Department and diagnosis filters recalculate visit count, average wait, average stay and 30-day return rate. Charts show visit volume by department and date. The sample is synthetic and aggregated by visit date/category.

## Data model & responsible use
See `docs/DATA_MODEL.md` for a recommended star schema. Use one-to-many dimensions for date, department and diagnosis group. Do not infer clinical outcomes, capacity targets or patient-level behavior from the constructed sample; suppress small groups in real reporting.

## Files
`data/sample.csv`, `dashboard/`, `dax/measures.dax`, `docs/DATA_MODEL.md`, `screenshots/`.

**Author:** Nikita Gulia · **License:** educational sample only.
