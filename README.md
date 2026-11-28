# tata-power-ev-charging-dashboard-excel
Excel dashboard analyzing EV charging infrastructure across Bengaluru districts using PivotTables, Power Pivot and DAX
An end-to-end Excel analysis of Tata Power's Bengaluru EV charging network and proposed expansion projects, covering business performance, station utilization, customer behaviour and financial viability. Built as a WSCube Tech milestone case study.

## Objective
Analyze the charging network and proposed expansion projects to find operational improvement opportunities and support data-driven infrastructure and investment decisions.

## Dataset
- 5 integrated datasets covering the Bengaluru EV charging ecosystem:
- Scale: 114K charging sessions, 65 stations, 8,000 customers

## Tools Used
- Excel PivotTables and PivotCharts
- Power Query (data cleaning and shaping)
- Power Pivot data model with DAX measures
- Interactive dashboard with slicers

## Headline Numbers
- 114K charging sessions | 2.86M kWh consumed | ₹49.69M revenue
- 65 stations | avg 1,753.8 sessions and 43,996.5 kWh per station
- Proposed portfolio: ₹3,238.53 Lakh annual EBITDA | 4.61-year payback (no subsidy) | 41.43% 5-year ROI

## Key Insights
1. **Demand is growing fast.** Charging demand rose steadily from August to October, reaching nearly 1M kWh in October.
2. **Morning is the peak.** 45% of all sessions happen in the morning vs only 10% at night, so station availability matters most early in the day.
3. **Utilization is balanced, not a problem area.** Sessions per plug range narrowly from 287.3 to 297.0 (network benchmark 292.3). No significant underutilization, so the strategy is selective expansion, not fixing weak stations.
4. **Big future capacity gap.** Jayanagar needs 109 projected plugs against 30 existing (gap of 79). Rajajinagar (103 vs 30) and Indiranagar (97 vs 30) follow.
5. **Mid-Range customers drive value.** They contribute the highest usage (1.03M kWh) and revenue (₹17.85M) despite Low-Mid having the largest base (3,990 customers). Low-Mid is the biggest growth opportunity due to lowest usage per customer.
6. **ROI leaders:** Bommanahalli (144.73%), Marathahalli (82.40%), Banashankari (80.18%). Top project BLR-PRJ055 delivers 213% ROI.
7. **Payback depends on charger type.** AC Level-2 (7.4 kW) recovers fastest (~2.2 years); DC Ultra-Fast (150 kW) is slowest (~10 years). Higher CAPEX does not mean higher ROI.

## Recommendation
Prioritize expansion where demand is strongest, returns are attractive and infrastructure gaps are highest: Jayanagar, Rajajinagar and Indiranagar for demand; Bommanahalli, Banashankari and Marathahalli for ROI.

## Dashboard Preview
![Dashboard Overview](screenshots/dashboard-overview.png)
![Dashboard Filters](screenshots/dashboard-filters.png)

## Files
- `EV_Charging_Dashboard.xlsx` : interactive dashboard and data model (download and open in Excel)
- `docs/` : project presentation (PDF)

## Author
Prince Rohilla | [LinkedIn](https://linkedin.com/in/Prince .)
