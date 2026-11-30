# Segmentation and Recommendation Model (Customer Churn)

Rule-based customer segments and a transparent churn-risk score for a synthetic subscription dataset (15 customers).

## Files
- `segmentation_analysis.ipynb`: analysis notebook (features, segments, score, edge-case validation)
- `recommendation_memo.md`: one-page recommendation memo
- `data/customer_churn_raw.csv`: source data
- `outputs/segment_table.csv`: segment table
- `outputs/risk_tier_summary.csv`: score tiers vs churn
- `outputs/customers_scored.csv`: every customer with segment, score, tier
- `outputs/priority_contact_list.csv`: contact order

## Method in short
1. Features: contract type, tenure, support tickets, plan (not the outcome, ID, or personal traits).
2. Segments: Monthly (first 6 months), Monthly (7+ months), One-year, Two-year.
3. Score 0-10 with fixed point rules; High 7+, Medium 4-6, Low 0-3.
4. Edge cases tested: brand-new customer with many tickets, long-tenure monthly customer, maximum and minimum scores, and missing, negative or unknown inputs (rejected).

## Key result
All 6 High-tier customers churned vs 0 of 8 Low-tier. Caveat: tiny, synthetic, in-sample, correlation only.
