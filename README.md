# StaryLyte | Demand Forecasting & Inventory Optimization

## Project Overview
StaryLyte is a **fictional scented-candle business** used to demonstrate an end-to-end demand-planning workflow in Microsoft Excel. This portfolio case study connects historical sales analysis, forecasting, inventory reconciliation, replenishment rules, scenario analysis, and executive reporting.

**Project type:** Simulated business case study  
**Tools:** Microsoft Excel, GitHub  
**Historical period:** January–December 2025  
**Forecast horizon:** January–March 2026  
**Planning grain:** Product × Warehouse × Month

## Business Problem
The simulated business faces two competing planning challenges:
- Frequent stockout exposure for popular fragrances such as vanilla and lavender.
- Excess or slow-moving inventory for other fragrances, including rose and sandalwood.

The goal is to establish a repeatable, transparent planning process rather than rely solely on reactive replenishment decisions. These challenges are **scenario assumptions**, not findings from real company operations.

## Project Objectives
1. Organize and validate product, warehouse, and monthly sales data.
2. Compare baseline demand-forecasting methods using a consistent historical evaluation window.
3. Produce a three-month demand outlook without using future actual sales.
4. Reconcile monthly inventory movements and carry forward opening balances.
5. Estimate inventory coverage, safety stock, and reorder points.
6. Present key planning metrics in an executive dashboard.

## Data and Workbook Structure
The V2 model uses **synthetic data** for five product–warehouse combinations across twelve months (60 monthly records). Key worksheets include:

| Worksheet | Purpose |
| --- | --- |
| `Product_Master`, `Warehouse_Master`, `Product_Warehouse` | Reference data and valid stocking combinations |
| `Planning_Calendar`, `Monthly_Planning_Base` | Monthly planning dates, sales quantities, returns, and revenue |
| `Monthly_Inventory_Planning` | Receipts, issues, returns, damages, closing balances, and checks |
| `Forecast_Model_V2`, `Forecast_Comparison` | Historical moving-average forecasts and error comparison |
| `Future_Forecast` | January–March 2026 recursive forecasts |
| `Planning_Parameters`, `Inventory_Optimization` | Assumptions, stock coverage, reorder rules, and demand-growth scenario |
| `Dashboard_Data`, `Executive_Dashboard_V2` | KPI and chart source data and executive reporting |

The workbook may also retain **V1 prototype/sample worksheets**. V1 and V2 use different data scopes; their metrics must not be combined or compared as if they were the same consolidated business dataset.

## Forecasting Approach
Two simple baseline models are evaluated:

- **3-month moving average (MA):** equal weight on the previous three months.
- **Weighted moving average (WMA):** 20% oldest month, 30% middle month, and 50% most recent month.

Historical forecast evaluation uses **April–December 2025** for the same product–warehouse observations.

**Metrics:**
- `WAPE = Sum(Absolute Forecast Errors) / Sum(Actual Net Sales)`
- `Forecast Accuracy = 1 - WAPE` (the workbook's chosen reporting definition)
- `Forecast Bias = Sum(Actual - Forecast) / Sum(Actual)`

In the workbook's illustrative evaluation, WMA has approximately **7.27% WAPE** versus **8.50%** for the simple moving average. These are *in-sample historical backtesting results for synthetic data*, not proven future accuracy.

The selected WMA baseline generates January–March 2026 forecasts recursively: January uses October–December 2025 actuals; February and March use earlier forecast values where future actuals are unavailable.

## Inventory and Replenishment Logic
The monthly inventory model follows:

`Closing Stock = Opening Stock + Production Receipts + Sellable Returns - Sales Issues - Damaged Units`

For each continuing product–warehouse combination:

`Current Month Opening Stock = Previous Month Closing Stock`

The simplified replenishment model uses:

- `Daily Demand = Monthly Forecast / Days in Forecast Month`
- `Safety Stock = ROUNDUP(Daily Demand × Safety Stock Coverage Days, 0)`
- `Reorder Point = ROUNDUP(Daily Demand × Lead Time Days + Safety Stock, 0)`
- `Inventory Coverage Days = Available Stock / Daily Demand`

**Illustrative planning assumptions:** 7-day finished-goods replenishment lead time, 5-day safety-stock coverage, and a configurable demand-growth percentage. These are not observed supplier performance or statistically optimized service-level targets. The reorder flag is a simplified stock-based rule, not a full inventory-position calculation incorporating open orders and allocations.

## Executive Dashboard (V2)
The V2 dashboard presents:
- Total net revenue for the simulated 2025 dataset.
- Historical forecast WAPE and forecast accuracy.
- January 2026 inventory coverage and number of combinations flagged for replenishment.
- Monthly revenue trend, forecasting-method comparison, inventory coverage by product–warehouse, and replenishment status.

**Reporting periods differ by metric:** revenue covers Jan–Dec 2025; forecast evaluation covers Apr–Dec 2025; inventory planning KPIs refer to Jan 2026.

## Data Quality and Model Limitations
- All business data is synthetic and created for learning and portfolio demonstration.
- Sales are used as a proxy for demand; lost sales and censored demand from stockouts are not independently modeled.
- Simple MA/WMA forecasts do not explicitly model causal drivers or rigorously quantify forecast uncertainty.
- Replenishment lead times and safety-stock days are assumptions, not validated operational measurements.
- Inventory balances are calculated from simulated movements, not independently verified physical counts.
- Some workbook formulas depend on consistent product–warehouse row ordering; robust key-based lookups would be an improvement.
- V1 prototype metrics are sample-based and should not be interpreted as consolidated V2 performance.

## How to Explore
1. Download `StaryLyte_Demand_Planning_V2.xlsx` from this repository.
2. Open it in a compatible version of Excel.
3. Review `Monthly_Planning_Base` and `Monthly_Inventory_Planning` to understand the synthetic data and stock flows.
4. Review `Forecast_Comparison` and `Future_Forecast` to follow the forecast selection and horizon.
5. Adjust `Planning_Parameters` to explore a demand-growth scenario.
6. Open `Executive_Dashboard_V2` for the management summary.

## Skills Demonstrated
Excel formulas and linked worksheets · Data validation · Time-series forecasting basics · Forecast error measurement · Inventory flow reconciliation · Replenishment planning · What-if analysis · KPI design · Dashboard reporting · GitHub documentation

## Next Extension
Use the same V2 business case in **Power BI** to build a relational data model, DAX measures, and interactive product/warehouse reporting.

---
**Disclaimer:** StaryLyte is a fictional brand and this repository is an educational portfolio case study. No figures represent real customer, company, or supplier performance.
