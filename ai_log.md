# AI-Assisted Drafting & Validation Log

## 1. Structured Prompt Used for Report Drafting

* **Task:** Draft an executive one-page decision report (`docs/one_page_report.md`) summarizing Blinkit's 4-week Sub-10-Minute Delivery SLA diagnostic and recommending targeted operational actions.
* **Context:** Blinkit's Regional Operations Director currently reviews city-wide weekly averages and has been adding riders everywhere. We analyzed 5,616 delivered orders (384 cancelled excluded) across Mumbai and Bengaluru from `2026-10-05` to `2026-11-01` using the verified metrics below:
  * Overall compliance (`<= 10` min): **79.01%** (vs. **80.00%** target; strict `< 10` min is **57.75%**)
  * Week 1 (`2026-10-05` to `2026-10-11`): **80.97%** | Week 4 (`2026-10-26` to `2026-11-01`): **76.14%** | Lowest day: **72.86%** (`2026-10-31`)
  * Top 3 worst cells (out of 24): **Whitefield - Lunch** (**42.63%**, n=251, mean 11.12, median 11, SD 1.82), **Andheri - Evening** (**48.49%**, n=332, mean 11.95, median 11, SD 3.71), **Koramangala - Evening** (**59.54%**)
  * Best cell: **Thane - Morning** (**93.40%**, n=197, mean 7.98, median 8, SD 1.78)
  * Categories: **Fruits & Vegetables** (**62.40%**, 1,274 orders) vs. **Dairy & Bread** (**84.74%**), **Personal Care** (**84.57%**), **Snacks & Beverages** (**83.56%**), **Household** (**81.63%**)
* **Constraints:**
  1. Strict maximum length of **350 words** (aim for 290–330 words).
  2. Use **only** the verified numbers provided; do not compute or invent new statistics.
  3. Wherever the dataset does not prove why a delay occurred, explicitly write `"cause unknown"`—never speculate about traffic, weather, or rider shortages.
  4. Name the exact benchmark for every comparison (e.g., vs. `80.00%` target or `84.74%` Dairy & Bread).
  5. State explicitly that daily figures are noisy (~200 delivered orders/day).
  6. Avoid hype adjectives (e.g., "catastrophic", "skyrocketing", "drastic").
  7. Start every recommendation with a concrete action verb (`Move`, `Cap`, `Review`) tied to a specific cell, cluster, or category.
* **Format:** Markdown document containing these exact 9 sections: Headline (one sentence with numbers), Audience & Timeline, Data Source & Period, Decision Required, What We Found (max 5 bullets), Evidence (plain-text repo file paths, no URLs), Recommendations (3 numbered verb-led bullets), Next Steps (owner role + due date), and Limitations.

---

## 2. First-Draft Flaws & Prompt Fixes

| Flaw in AI's First Draft | Concrete Example from Draft 1 | Prompt Change That Fixed It |
| :--- | :--- | :--- |
| **1. Invented Causal Explanation** | Draft 1 claimed that *Andheri - Evening* and *Whitefield - Lunch* dropped due to *"heavy rush-hour traffic congestion and restaurant-style lunch surges."* | Added **Constraint 3**: *"Wherever the dataset does not prove why a delay occurred, explicitly write 'cause unknown'—never speculate about traffic, weather, or rider shortages."* |
| **2. Mean Used Without Median on Skewed Data & Hype Language** | Draft 1 described *Andheri - Evening* as having a *"catastrophic average delivery time of 11.95 minutes"* without mentioning its median of 11 minutes (skewed right, SD 3.71) or a benchmark. | Added **Constraints 4 & 6** requiring median reporting alongside skewed means, explicit benchmark naming, and banning hype adjectives. |
| **3. Exceeded 350-Word Cap & Added Hyperlinks** | Draft 1 ran 412 words and formatted CSV filenames as clickable Markdown links (`[kpi_summary.csv](kpi_summary.csv)`). | Tightened **Constraint 1** to target 290–330 words and specified **plain-text repo file paths with no URLs** under Format. |

---

## 3. Validation Note

* **Title:** Blinkit Sub-10-Minute Delivery SLA Diagnostic — Executive Decision Report (`docs/one_page_report.md`)
* **Sources:** Deterministic SQLite database (`blinkit_sla.db`, seed `1010`), verified SQL scripts (`01_foundations.sql`–`04_trend.sql`), unedited CSV exports (`kpi_summary.csv`, `daily_compliance.csv`, `cluster_band_cells.csv`, `category_compliance.csv`, `focus_delivery_minutes.csv`), and reconciled Excel workbook (`blinkit_sla_analysis.xlsx`).
* **AI Usage:** Used an AI chat assistant solely to draft and tighten prose for `docs/one_page_report.md` from a pre-verified table of SQL and spreadsheet statistics; all calculations were performed independently in SQLite and Excel.
* **Manual Checks Actually Performed:**
  1. Verified SQLite row counts (`13` stores, `17` hour bands, `6,000` orders: `5,616` Delivered, `384` Cancelled) in `verify.sql`.
  2. Cross-checked every percentage in `docs/one_page_report.md` and `docs/dashboard_spec.md` against `kpi_summary.csv` (`79.01`, `80.97`, `76.14`), `cluster_band_cells.csv` (`42.63`, `48.49`, `59.54`), `daily_compliance.csv` (`76.5`, `72.86`, `73.91`), and `category_compliance.csv` (`62.4`, `81.63`, `83.56`, `84.57`, `84.74`).
  3. Verified spreadsheet reconciliation via `XLOOKUP` (`Matches Part B? = Yes` across all three focus cells) and confirmed Heat Table `COUNTIF` totals (`3` cells `< 60`, `8` cells `< 80`).
  4. Ran a word-count check on `docs/one_page_report.md` confirming it is strictly under the 350-word limit and contains zero external URLs.
* **Changes Made:** Replaced speculative traffic/weather claims with `"cause unknown"`, added median delivery times (`11 min` for Whitefield Lunch and Andheri Evening; `8 min` for Thane Morning), added the ~200 orders/day sample-noise caveat, converted file links to plain text, and trimmed total length to ~285 words.
* **Analysis Limits:** Data covers a simulated 28-day window (`2026-10-05` to `2026-11-01`) with ~200 delivered orders per day (creating single-day sampling noise) and lacks store-level prep timestamps, rider shift logs, weather data, and traffic telemetry.
