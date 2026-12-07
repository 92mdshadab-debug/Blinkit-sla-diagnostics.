# Blinkit Delivery SLA Diagnostic

End-to-end diagnostic evaluating Sub-10-Minute Delivery Compliance (`delivery_minutes <= 10` on delivered orders) across Mumbai and Bengaluru dark-store clusters from `2026-10-05` to `2026-11-01`.

## Repository Contents

* `docs/requirements.md` — Stakeholder grid, discovery playback, Ask → Need → Build mapping, 12-field KPI definition, and decision log.
* `generate_data.py` & `blinkit_sla.db` — Deterministic SQLite database (`seed = 1010`; 13 stores, 17 hour bands, 6,000 orders).
* `verify.sql`, `01_foundations.sql`, `02_aggregation_joins.sql`, `03_segments.sql`, `04_trend.sql` — Verification, foundational, aggregation, window-function segmentation, and trend queries.
* `cluster_band_cells.csv`, `daily_compliance.csv`, `category_compliance.csv`, `kpi_summary.csv`, `focus_delivery_minutes.csv` — Unedited SQL exports used across Parts C and D.
* `blinkit_sla_analysis.xlsx` — Spreadsheet statistical analysis (`Focus Minutes`, `Cells`, `Cell Stats`, conditional-formatted Heat Table, and `XLOOKUP` reconciliation).
* `docs/dashboard_spec.md` — Complete 5-worksheet Tableau Public dashboard specification, interactivity rules, and 5-point data story.
* `docs/one_page_report.md` — Executive decision report (under 350 words).
* `ai_log.md` — Structured AI drafting prompt, draft-fix log, and manual validation note.
