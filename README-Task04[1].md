# SWYNEX Internship — Task 4: Present Quantified Recommendations

## Contents
- `Decision-Memo-Task04.pdf` — decision requested, findings, ranked actions, scenario impacts, risks and next steps.
- `Task04-Management-Recommendations.pptx` — 7-slide presentation.
- `retail-sales-raw.csv` — original supplied fictional input.
- `retail-sales-clean.csv` — deduplicated, validated working dataset.
- `validation-results.csv` — three validation cases with expected/observed outcomes and evidence.
- `analyze_recommendations.py` — reproducible preparation and scenario calculation script.

## Tools and workflow
Python 3 with pandas is used. The original file has 525 rows and 8 fields. Exact duplicate rows are removed; category whitespace is trimmed; dates are parsed; rows with invalid dates or missing unit price/cost are excluded from KPI analysis. Returned rows remain in the dataset but net sales and gross profit are set to zero. The resulting analysis dataset contains 483 records.

## Observed baseline
Net sales: 699,180.00; gross profit: 244,662.88; gross margin: 34.99%; return rate: 8.07%. Amounts are dataset units because the source does not specify currency.

## Ranked recommendations and assumptions
1. Office: a 2 percentage-point margin recovery on current Office sales; illustrative impact 3,448.40.
2. Accessories: 2% reduction in current category procurement cost; illustrative impact 2,045.57.
3. South: prevent two comparable returns, valued using average gross profit per non-returned South transaction; illustrative impact 937.44.
Combined scenario estimate: 6,431.41. These are assumptions, not actual results or guaranteed outcomes. They assume independent initiatives and exclude implementation costs and possible demand/mix effects.

## Validation
See `validation-results.csv`. Cases cover normal input, empty input guard, and invalid-date/missing-price constraint violation. The script includes an explicit empty-input guard.

## Reproduction
Install pandas, then run:
`python analyze_recommendations.py retail-sales-raw.csv`
The script writes `retail-sales-clean.csv` and prints the baseline and scenario estimates.

## Limitations
Fictional data; limited date range; currency unspecified; no promotion, supplier, return-reason, customer, or implementation-cost information. Pilot and measure before scaling.
