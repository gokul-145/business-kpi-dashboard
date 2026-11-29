# Business KPI Dashboard: Customer Churn

Interactive dashboard that explains churn, retention, revenue risk and customer segments for a synthetic subscription business (15 customers).

**Live dashboard:** add your GitHub Pages link here after enabling Pages (Settings > Pages > Deploy from branch > main > /root).

## How to open
Open `index.html` in any browser. It is self-contained and works offline.

## KPIs
- **Churn rate:** churned customers / customers in the current filter
- **Retention rate:** 1 - churn rate
- **Revenue at risk:** monthly charges of churned customers (annualised = x 12)
- **Tenure:** average months since signup, churned vs retained

## Filters
Contract type, tenure band, payment method.

## Visuals (each has a written insight beside it)
Churn by contract, churn by tenure band, revenue lost by payment method, tickets vs tenure scatter, contract x plan segment table.

## Key finding
All 7 Month-to-Month customers churned vs 0 of 8 on longer contracts, mostly in the first 12 months with 3+ support tickets. Recommendation: contact that group first, then run a 90-day pilot.

## Caveats
Only 15 synthetic records, and contract, tenure and tickets overlap. Findings are descriptive, not proof of cause.

## Files
- `index.html`: dashboard
- `data/customer_churn_clean.csv`: cleaned data (from Task 2)
