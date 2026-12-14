# Test log – live build

Site: https://tsakane25.github.io/lochf-final/ (index.html) and https://tsakane25.github.io/lochf-final/app.html
Date tested: 14 December 2026
Rule: I worked out every **Expected** answer **before** looking at the build. Q1–Q4 are handwritten in my notebook (photo: human trace `human_trace_test_expected_answers.jpg`; Q1 working: 385 ÷ 2,364 × 100 = 16.28 → 16.3%). Q5–Q6 were descriptive expectations, set before checking and recorded in the AI log of this session; they are not on the paper.

| # | Question | Where I worked out the expected answer | Expected (written first) | Build's answer | Match? | Screenshot |
|---|---|---|---|---|---|---|
| 1 | **Hidden figure check against the raw file:** what % of *closed* money-transfer complaints got any relief? | Raw CSV, my Excel hand counts (`data/checks.md`): (179 + 206) ÷ (1,979 + 179 + 206) × 100, on a calculator | 16.3% | 16.3% ("385 of 2,364"), red "Hidden figure" card | ✅ Yes | test_q1_q2_hidden_figure.png |
| 2 | What % of money-transfer complaints were answered on time? | `summary.json` → money-transfer row → `timely_pct` | 98.6% | 98.6%, first card | ✅ Yes | test_q1_q2_hidden_figure.png |
| 3 | With "All products" selected, what % of closed complaints got any relief? | `summary.json` → `headline` → `relief_of_closed_pct_all` | 25.1% | 25.1%, but the count beside it read **"NaN of 296,002"** | ⚠️ % yes, count **no** → fixed, retest ✅ | test_q3_before_fix_NaN.png, test_q3_after_fix_retest.png |
| 4 | **Privacy check:** does the build show any figure about fewer than 3 complaints? What is the smallest count shown? | My Excel counts: smallest outcome = Untimely response, 19 | No figure under 3; smallest count 19 | Smallest count on the page: 19 (Untimely response). Company and issue lists only show groups with ≥ 30 closed | ✅ Yes | – |
| 5 | **Voice-route check:** when a customer sends a concern, do they get a trace they can see? Does it survive a refresh? Does it appear on another device? | The page says: stored only in this browser | Ticket with a reference number appears; stays after refresh; not on my phone | Laptop ticket C-NT5C9Z appeared and stayed after F5. My phone showed only its own ticket (C-NT3RED), not the laptop's | ✅ Yes | build_live_laptop_voice_route.png, build_live_phone_voice_route.png |
| 6 | **A question the data cannot answer:** of the complaints "closed with explanation", how many customers were still unhappy? | Data dictionary: no "Consumer disputed?" column in this export | Can't be answered; the page should say so | "What the data cannot tell us" → "Was it really fixed?": the customer's verdict is missing ("Consumer disputed?" is not in this export) | ✅ Yes | test_q6_limits.png |

## Where an answer was wrong (Q3)

- **What I saw:** on "All products", the hidden-figure card showed the right percentage (25.1%) but the count read "NaN of 296,002".
- **Cause:** `app.html` worked out the count from a field name that does not exist in `summary.json` (`relief_of_closed_pct` instead of `relief_of_closed_pct_all`), so the sum gave "not a number".
- **Change:** the notebook now stores the exact count in `summary.json` (`headline.relief_all` = 74,183), and the page reads that number instead of working it out.
- **Also corrected while checking:** `summary.json` said 21 columns; the raw file has 16. The notebook had counted its own five helper columns. It now records the raw count (16).
- **Retest (14 Dec 2026):** the card reads "74,183 of 296,002" and 25.1%. 74,183 ÷ 296,002 = 25.06%, which rounds to 25.1%. ✅

## Result
6 of 6 questions now match. 1 error found and fixed, with a retest.
