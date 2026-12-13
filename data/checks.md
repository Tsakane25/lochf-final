# Checks of the numbers that matter

## Check A – Independent hand check in Excel (independent of the Python notebook)

Done by hand on 13 December 2026, using Excel's Filter on the raw file
`CCDB_Export_21_August_2026.csv` (unzipped from `data/CCDB_Export_21_August_2026.zip`).
Nothing in Excel used the notebook's code or output.

| What was counted | Excel filter | Notebook (analysis.ipynb) | Excel (by hand) | Match | Screenshot |
|---|---|---|---|---|---|
| All rows in the file | none (Count in status bar = rows + 1 header) | 667,140 | 667,141 − 1 = 667,140 | Yes | check_excel_rowcount_667141.png |
| Money transfer segment | Product = "Money transfer, virtual currency, or money service" | 3,093 | 3,093 | Yes | check_excel_segment_3093.png |
| Closed with explanation | + Company response = "Closed with explanation" | 1,979 | 1,979 | Yes | check_excel_explanation_1979.png |
| Closed with monetary relief | + Company response = "Closed with monetary relief" | 179 | 179 | Yes | check_excel_monetary_179.png |
| Closed with non-monetary relief | + Company response = "Closed with non-monetary relief" | 206 | 206 | Yes | check_excel_nonmonetary_206.png |
| In progress | + Company response = "In progress" | 710 | 710 | Yes | check_excel_inprogress_710.png |
| Untimely response | + Company response = "Untimely response" | 19 | 19 | Yes | check_excel_untimely_19.png |

The five outcome counts add up to 1,979 + 179 + 206 + 710 + 19 = 3,093, the segment total.
The Excel filter list for "Company response to consumer" showed exactly these five values, so no category was missed.

**What this confirms:** the segment relief rate in the notebook, (179 + 206) / (1,979 + 179 + 206) = 385 / 2,364 = **16.3%**, rests on counts that a second, independent method reproduces exactly.

## Check B – Recomputation inside the notebook (different method, same tool)
See section 4 of `analysis.ipynb`: the timely rate recomputed by counting (99.8%) and the relief-of-closed rate recomputed from value counts (25.1%) both match.
