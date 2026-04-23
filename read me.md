# Procurement Lifecycle Dashboard

## Project Overview
A Power BI dashboard that tracks end-to-end procurement lifecycle – from Purchase Requisition to Payment Reconciliation – for 500+ suppliers.

## Key Metrics Tracked

| Metric | Value | Target |
| :--- | :--- | :--- |
| PR/PO Volume | 10,000+ | - |
| GRN Completion Rate | 94% | >95% |
| Average Payment Cycle | 12 days | <10 days |
| Approval Delay Reduction | 40% | - |

## Dashboard Features

| Feature | Description |
| :--- | :--- |
| **KPI Cards** | Real-time view of PR/PO volume, GRN completion, payment cycles |
| **Trend Analysis** | PR/PO volume trends over time with 3-month forecast |
| **Supplier Performance** | Approval delays and payment cycles by supplier |
| **UTR Reconciliation** | Match rate tracking (Matched/Pending/Exception) |
| **Category Analysis** | Procurement value by category |
| **Interactive Filters** | Date range, category, supplier slicers |

## Data Sources

| Source | Data |
| :--- | :--- |
| SAP MM | PR, PO, GRN data |
| SQL Database | Payment cycles, UTR reconciliation |
| Excel | Supplier master data |

## Tech Stack

| Tool | Purpose |
| :--- | :--- |
| Power BI | Dashboard development |
| DAX | Calculated columns and measures |
| SQL | Data extraction |
| Excel | Data preparation |

## Business Impact

- ✅ **40% reduction** in approval delays
- ✅ **Real-time visibility** for leadership across 500+ suppliers
- ✅ **Data-driven procurement decisions**

## Files in This Repository

| File | Description |
| :--- | :--- |
| `procurement_dashboard.pbix` | Power BI dashboard file |
| `procurement_queries.sql` | SQL extraction queries |
| `Procurement_Data.xlsx` | Sample dataset |
| `dashboard_screenshot.png` | Dashboard preview |

## How to Use

1. Download `procurement_dashboard.pbix`
2. Open with Power BI Desktop (free)
3. Refresh data to connect to your SAP MM source
4. Use slicers to filter by date, category, or supplier

## Sample SQL Query

```sql
-- PR/PO Volume by Month
SELECT 
    DATE_TRUNC('month', PR_Date) as Month,
    COUNT(DISTINCT PR_Number) as PR_Volume,
    COUNT(DISTINCT PO_Number) as PO_Volume
FROM Procurement_Transactions
GROUP BY DATE_TRUNC('month', PR_Date)
ORDER BY Month DESC;