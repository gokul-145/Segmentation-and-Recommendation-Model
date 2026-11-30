# Recommendation Memo: Who to Contact First

**To:** Subscription retention team  **Topic:** Churn-risk prioritisation (synthetic data, 15 customers)

## Recommendation
Contact the **High-risk tier first**: Month-to-Month customers with 3 or more support tickets, mostly on the Basic plan and in their first year. Offer a support follow-up plus a discounted move to a one-year contract. Work down the list in score order, and within equal scores start with the higher monthly charge.

## Audience, decision, metric
- **Audience:** 6 High-tier customers (CUST-1003, 1007, 1014, 1010, 1001, 1005), plus CUST-1012 in the Medium tier.
- **Decision:** who gets a retention call or offer first.
- **Supporting metric:** all 6 High-tier customers churned, against 0 of 8 Low-tier customers. High-tier churn accounts for 329.94 of the 409.93 monthly revenue lost.

## Segments
| Segment | Customers | Churned | Avg tickets |
|---|---|---|---|
| A. Monthly, first 6 months | 4 | 4 | 5.0 |
| B. Monthly, 7+ months | 3 | 3 | 3.3 |
| C. One-year contract | 4 | 0 | 1.5 |
| D. Two-year contract | 4 | 0 | 0.5 |

## How the score works (0 to 10)
Month-to-Month +4; tickets 5+ +3, 3-4 +2, 2 +1; tenure up to 6 months +2, 7-12 months +1; Basic plan +1. High = 7+, Medium = 4-6, Low = 0-3. Every rule is visible and gives the same result each time.

## Uncertainty
- Only 15 synthetic rows, and the rules were written after viewing them, so the clean split between tiers is **in-sample** and does not show how the score would perform on new customers.
- Contract, tenure and tickets move together, so we cannot say which one matters most.
- This is correlation, not cause. High ticket counts may reflect dissatisfaction rather than create it.
- CUST-1012 (score 6, Medium) churned, a reminder that the score is a rough guide, not a guarantee.

## Next measurement
Score a fresh customer list, randomly contact half of the High tier, and compare 90-day churn between contacted and not-contacted customers. If contacted customers churn less, the offer works; if not, rethink the rules.
