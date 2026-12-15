# Approaches I tried or considered and abandoned

## 1. Text-heavy first version of the pages (14 Dec 2026)
- **What:** the first app.html and index.html (commit `244ee13`) were black-and-white pages full of paragraphs, like a report.
- **Why abandoned:** they read like an essay, not a website. The reader of the landing page is a customer, and the least powerful person needs to grasp the point at a glance, on a phone.
- **What replaced it:** a visual redesign with cards, rings, bar charts and big tap buttons, keeping every number's file, filter and period.

## 2. Working out the "All products" relief count inside the page (14 Dec 2026)
- **What:** app.html multiplied closed complaints by a percentage to get the relief count.
- **Why abandoned:** it read a field name that does not exist in summary.json, so the page showed "NaN of 296,002" (found by test 3).
- **What replaced it:** the notebook now stores the exact count (`headline.relief_all` = 74,183) and the page reads it. Fix: commits `b221a5f`, `5dcbb85`; retest `39ec484`.

## 3. Several months of data for a trend (12 Dec 2026)
- **What:** downloading several CFPB monthly exports to show change over time.
- **Why abandoned:** one month (667,140 rows) already met the 50,000-row rule, could be checked by hand, and fitted the five days left. Trends are named as a limit instead.

## 4. Synthetic data route (12 Dec 2026)
- **What:** the brief's option to build my own synthetic world (the LOCHF synthetic-data tutorial).
- **Why abandoned:** real open data had columns that tested my hunch directly ("Timely response?" and "Company response to consumer"), and real complaints are stronger evidence than a world I designed.

## 5. Using "Consumer disputed?" to show hidden unfixed problems (12 Dec 2026)
- **What:** the plan was to compare dispute rates for "closed with explanation" against "closed with relief".
- **Why abandoned:** the column is not in the 2026 export. Whether "closed with explanation" means unfixed is now a stated limit, and the concern route is the proposed way to measure it.
