# Fulfillment Operations

Open `Fulfillment Operations.pbix` in Power BI Desktop for the single-file report. It contains four interactive pages and an imported semantic model. The PBIX has been refreshed and saved. The `Fulfillment Operations.pbip` project and its `SourceData` folder are also included for editing the model definition.

## Data and refresh

The PBIX includes its imported data. The CSVs are also in SourceData. The SourceFolder Power Query parameter in the PBIP project initially points to:

    C:\Users\HP\.gemini\antigravity\scratch\maa-bhagwati-beej-bhandar\PowerBI_Operations_Ready\SourceData

If you move or extract the PBIP project elsewhere and need to refresh it, change SourceFolder in Power BI Desktop under Transform data > Manage parameters, then refresh. Keep the two project folders and the PBIP file together.

The date table was extended through the last return date. YearMonth and YearMonthSort were added. Fiscal years for the added dates assume a February start, consistent with the supplied January/February transition. The other CSVs are unchanged.

## Model

Date, fulfillment center and product filter the relevant fact tables. Employee filters labor and order lines through the picker key. Cancelled order lines have blank picker keys. Supplier filters inbound shipments. Relationships use single-direction filtering from dimensions to facts. The employee center and product supplier identifiers remain descriptive fields to avoid ambiguous filter paths. Returns and order lines are not directly related.

## Measures

Shipped revenue includes shipped lines only. Shipped orders counts distinct order IDs on shipped lines. Receiving rate divides received units by expected units. Inventory cards use the latest available snapshot in the current filter context, so inventory is not summed across days. Returns are grouped by return date. Labor productivity divides processed units by hours worked.

## Save as PBIX

The refreshed PBIX is already saved as `Fulfillment Operations.pbix`.
