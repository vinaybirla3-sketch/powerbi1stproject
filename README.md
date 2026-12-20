# Fulfillment Operations

A Power BI report for monitoring fulfillment performance across orders, inventory, inbound shipments, labor productivity, and returns.

## Report pages

- **Operations Overview** — top-level shipped revenue, shipped orders, on-hand inventory, and receiving rate, with trends and comparisons by date, fulfillment center, and product category.
- **Order Fulfillment** — shipped revenue and units, average pick and pack time, cancellations, and shipment trends by center, category, and date.
- **Inventory & Inbound** — on-hand and reserved stock, inventory trends, expected versus received units, receiving rates by supplier, and delayed shipments.
- **Labor & Returns** — labor productivity, overtime, processed units, returned units by reason, and refunds by fulfillment center.

Relevant pages include date, month, and fulfillment-center slicers.

## Open the report

1. Clone or download this repository.
2. Open **Fulfillment Operations.pbix** in Power BI Desktop.

The PBIX includes imported data, so you can explore the report without first loading the CSV files.

## Refresh from the CSV files

The source files are in **SourceData**. Power Query reads them using the **SourceFolder** parameter.

1. In Power BI Desktop, select **Transform data** > **Manage Parameters**.
2. Set **SourceFolder** to the full local path of this repository's **SourceData** folder.
3. Select **Close & Apply**, then refresh the report.

Keep the CSV filenames and column headers intact so they match the model queries.

## Data included

### Fact tables

| File | Contents |
| --- | --- |
| **Fact_OrderLines.csv** | Order lines, quantities, revenue, discounts, pick and pack times, shipping method, carrier, and order status. |
| **Fact_InventoryDaily.csv** | Daily inventory snapshots, reserved and unfulfillable units, days of supply, and storage location. |
| **Fact_InboundShipments.csv** | Purchase orders, expected and received units, supplier, shipment status, and receiving hours. |
| **Fact_LaborProductivity.csv** | Hours worked, units processed, overtime, and safety incidents. |
| **Fact_Returns.csv** | Return quantities, refund amounts, reasons, dispositions, and processing time. |

### Dimension tables

- **Dim_Date.csv** — calendar and fiscal-date attributes.
- **Dim_Employee.csv** — employee, department, role, and shift details.
- **Dim_FulfillmentCenter.csv** — center names, locations, regions, and facility attributes.
- **Dim_Product.csv** — product, category, size, price, and handling attributes.
- **Dim_Supplier.csv** — supplier names, countries, categories, delivery scores, and lead times.

## Metric notes

- **Shipped revenue** and **shipped orders** include shipped order lines only; shipped orders count distinct order IDs.
- **Receiving rate** is units received divided by units expected.
- **Units per labor hour** is processed units divided by labor hours.
- Inventory cards use the latest available inventory snapshot in the current filter context, rather than adding inventory across multiple dates.
- Returns are analyzed by return date and are not directly joined to order lines in the model.

## Repository structure

- **Fulfillment Operations.pbix** — ready-to-open Power BI report.
- **Fulfillment Operations.Report/** — report definition and visual files.
- **Fulfillment Operations.SemanticModel/** — semantic-model definition, measures, relationships, and Power Query sources.
- **SourceData/** — CSV inputs used by the model.
