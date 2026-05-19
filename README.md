# Supply Chain Visibility Control Tower

AI-powered supply chain analytics for operational excellence, cost optimization, and end-to-end visibility.

## Overview

This Native App provides a comprehensive Supply Chain Visibility dashboard covering:

- **Order Performance** — Fill rates, perfect order rates, OTIF, cycle times, revenue at risk
- **Inventory Intelligence** — Accuracy, turnover, stockouts, excess inventory, carrying costs
- **Logistics & Delivery** — On-time delivery, tracking coverage, ETA accuracy, delay prediction
- **Supplier Scorecard** — Supplier OTD, reliability scores, defect rates, lead time variability
- **Risk & Exceptions** — Exception volumes, detection/resolution times, impact costs
- **Cost Analytics** — Logistics costs, freight, storage, penalties, cost per shipment
- **Data Quality & Coverage** — Data freshness, completeness, inventory visibility

## Installation

After installing, configure the app by binding your data tables to the required references. Each reference expects a table (or view) with the columns described in the reference configuration.

## Required Tables

| Reference | Key Columns |
|-----------|-------------|
| ORDER_PERFORMANCE_TABLE | ORDER_MONTH, ORDER_YEAR, CHANNEL, CUSTOMER_SEGMENT, TOTAL_ORDERS, FILL_RATE, PERFECT_ORDER_RATE, AVG_CYCLE_DAYS, TOTAL_ORDER_VALUE, OTIF_RATE, PROMISE_ACCURACY, LATE_ORDER_PCT, BACKORDER_RATE, REVENUE_AT_RISK |
| INVENTORY_HEALTH_TABLE | SNAPSHOT_MONTH, SNAPSHOT_YEAR, CATEGORY, INVENTORY_ACCURACY, INVENTORY_TURNOVER, DAYS_ON_HAND, TOTAL_INV_VALUE, TOTAL_CARRYING_COST, STOCKOUT_RATE, EXCESS_PCT, AGING_90D_PCT, INVENTORY_AT_RISK |
| SHIPMENT_PERFORMANCE_TABLE | SHIPMENT_MONTH, SHIPMENT_YEAR, CARRIER_TYPE, TOTAL_SHIPMENTS, OTD_PCT, TRANSIT_VARIABILITY, TRACKING_COVERAGE, ETA_ACCURACY_PCT, DELAY_PREDICTION_RATE |
| SUPPLIER_SCORECARD_TABLE | SUPPLIER_NAME, SUPPLIER_TIER, PERF_YEAR, TOTAL_DELIVERIES, SUPPLIER_OTD, LEAD_TIME_VARIABILITY, AVG_LEAD_TIME, DEFECT_RATE, AVG_QUALITY, SUPPLIER_FILL_RATE, RELIABILITY_SCORE |
| EXCEPTION_ANALYTICS_TABLE | EXCEPTION_MONTH, EXCEPTION_YEAR, EXCEPTION_TYPE, SEVERITY, TOTAL_EXCEPTIONS, AVG_DETECTION_TIME, AVG_RESOLUTION_TIME, RESOLUTION_RATE, HIGH_SEVERITY_PCT, TOTAL_IMPACT_COST |
| COST_ANALYTICS_TABLE | COST_MONTH, COST_YEAR, COST_TYPE, TOTAL_LOGISTICS_COST, TOTAL_FREIGHT_COST, TOTAL_STORAGE_COST, TOTAL_PENALTY_COST, TOTAL_EXPEDITE_COST, TOTAL_COST_OF_DELAY, COST_PER_SHIPMENT |
| VISIBILITY_FOUNDATION_TABLE | SNAPSHOT_MONTH, SNAPSHOT_YEAR, AVG_DATA_FRESHNESS_MIN, DATA_COMPLETENESS_PCT, INVENTORY_VISIBILITY_PCT, TOTAL_RECORDS |

## Permissions

The app requests SELECT access on bound tables. All analytics run in-place on your Snowflake warehouse. No data leaves your account.

## Version History

| Version | Date | Notes |
|---------|------|-------|
| 1.0.0 | 2026-05-15 | Initial marketplace release |
