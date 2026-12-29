# Retail Promotion & Customer Segmentation Analytics

**Where should Regork test its next grocery promotion?** In-shelf displays led overall, but store-front displays stood out for households aged 55–64. For a retailer with limited promotional space, these results suggest two placements worth testing before a wider rollout.

[Analysis notebook](notebooks/retail-promotions.ipynb) · [Offline report](reports/retail-promotions.html) · [Five charts](charts/)

## Decision brief

| Comparison | Observed result | Business implication |
| --- | --- | --- |
| Overall placement | 1.56 units in-shelf vs. 1.53 at store front | The gap is only 0.03 units per record. Compare costs before expanding. |
| Store variation | Mid-aisle end caps led in two store-placement comparisons at 2.75 and 2.50 units | Validate local sample sizes before applying a chain-wide rule. |
| Age segment | Store front averaged 1.92 units for ages 55–64 | Prioritize this segment in a pilot. |
| Category volume | Yogurt and fluid milk accounted for 2,562 and 2,212 units respectively among ages 55–64 | Select staples for testing. Category totals span all placements. |

![Average units by household age and display location](charts/age-placement-heatmap.png)

## How the team analyzed the data

1. Integrated transactions and promotions on product, store and week in Python with pandas. Added demographics by household and product details by product ID.
2. Decoded display status. Of 327,736 joined records with known status, 169,470 (51.71%) were coded “Not on Display”. The other 158,266 had a display location. Counts refer to joined rows, not unique baskets or shoppers.
3. Compared means and medians, segmented households by age, and visualized store, placement and product patterns using Matplotlib and Seaborn. Age comparisons exclude missing ages. The category ranking by total units excludes coupon/miscellaneous items.

## Recommended pilot

Test in-shelf placement against current practice in comparable stores. Separately, test store-front promotions for staples such as yogurt and milk and track the 55–64 segment. Compare units, revenue and margin after placement costs. These are proposed tests. The analysis measured purchase quantities only.

**Limits and next steps.** Product mix, prices, promotion timing and small groups can affect averages. Validate join cardinality, report counts and uncertainty by segment, and randomize comparable stores before estimating causal effects.

## Reproduce locally

Use Python 3.12. Download and extract this repository, then open a terminal in its root. To read the report without Python, open [the HTML file](reports/retail-promotions.html) locally in a browser. All five charts are embedded.

```bash
python -m venv .venv
# macOS or Linux
source .venv/bin/activate
# Windows PowerShell users can instead use .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m notebook notebooks/retail-promotions.ipynb
```

Select the environment’s Python kernel and run all cells in order. The package loads the four tables via get_data. Allow memory for the full joins. Rerunning updates inline results only. The report and chart files are fixed snapshots.

**Validation:** Check for 327,736 classified records, an in-shelf mean of 1.56 and a store-front mean of 1.92 for ages 55–64. Tied rows can appear in a different order.

## Attribution

October 2026 · Collaborative analysis for Regork, a simulated grocery retailer. Karuna Bhattarai and teammates at the University of Cincinnati. Data source: 84.51° Complete Journey via completejourney-py. This portfolio edition preserves team findings and original graphics. No raw datasets are included. The simulated retailer did not implement a measured intervention in this analysis.
