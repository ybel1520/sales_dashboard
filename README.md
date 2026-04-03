# Sales & Profitability Dashboard — Power BI

A two-page Power BI report built as a portfolio project, covering commercial performance and profitability analysis across products, sales reps, regions and payment methods.

---

## Dataset

**Source:** [Sales Dataset — Kaggle](https://www.kaggle.com/datasets/vinothkannaece/sales-dataset), by vinothkannaece.

This is a **synthetic dataset** generated for practice purposes only. It simulates sales transactions across products, regions and customers for the year 2023, and does not reflect real business operations.

| Column | Description |
|---|---|
| `Product_ID` | Unique product identifier — randomly generated |
| `Sale_Date` | Transaction date, randomly selected within 2023 |
| `Sales_Rep` | One of five reps: Alice, Bob, Charlie, David, Eve |
| `Region` | North, South, East or West |
| `Sales_Amount` | Total transaction amount (100–10,000), discounts included |
| `Quantity_Sold` | Units sold per transaction (1–50) |
| `Product_Category` | Electronics, Furniture, Clothing or Food |
| `Unit_Cost` | Cost per unit — **randomly generated** between 50 and 5,000 |
| `Unit_Price` | Selling price per unit — calculated to be higher than `Unit_Cost` |
| `Customer_Type` | New or Returning |
| `Discount` | Discount applied (0–30%), randomly assigned |
| `Payment_Method` | Credit Card, Cash or Bank Transfer |
| `Sales_Channel` | Online or Retail |
| `Region_and_Sales_Rep` | Combined column — dropped during preparation (redundant) |

---

## Data Model

The model follows a standard star schema:

```
sales_fact ──── dim_product
     │ ───────── dim_customer
     │ ───────── sales_rep_dim
     │ ───────── payment_dim
     │ ───────── region_dim
     └─────────── Dim_Date
```

All measures are centralized in a dedicated `mesures` table, keeping the fact table free of calculated columns where possible.

---

## Data Transformations (Power Query)

All transformations were performed in Power Query (M language) before loading data into the model.

### Problem: inconsistent unit price and unit cost per product

The source data contained multiple rows per product with different `Unit_Price` and `Unit_Cost` values for the same `Product_ID`. This made it impossible to reliably calculate revenue or margin at the product level — any aggregation would silently mix different price points.

**Root cause:** as stated in the dataset documentation, `Unit_Cost` is *randomly generated* per row between 50 and 5,000, and `Unit_Price` is simply calculated to be above `Unit_Cost`. No consistency is enforced across rows sharing the same `Product_ID`. In a real business context, unit prices and costs would be managed in a product catalog — not assigned randomly per transaction.

**Solution: extracting a clean product dimension**

A `dim_product` table was created from the source data in Power Query by:

1. Selecting the product-related columns (`Product_ID`, `Product_Category`, `Unit_Price`, `Unit_Cost`)
2. Grouping by `Product_ID` and keeping a single value per product for price and cost (first non-null occurrence)
3. Deduplicating to enforce one row per `Product_ID`

This produced a clean dimension where each product has exactly one `Unit_Price` and one `Unit_Cost`. The fact table was stripped of its own price/cost columns, and margin calculations now use `RELATED()` to pull consistent values from `dim_product`.

```m
// Building dim_product in Power Query
let
    Source = sales_fact,
    SelectCols = Table.SelectColumns(Source, {
        "Product_ID", "Product_Category", "Unit_Price", "Unit_Cost"
    }),
    Grouped = Table.Group(SelectCols, {"Product_ID"}, {
        {"Product_Category", each List.First([Product_Category]), type text},
        {"Unit_Price",       each List.First([Unit_Price]),       type number},
        {"Unit_Cost",        each List.First([Unit_Cost]),        type number}
    }),
    Deduplicated = Table.Distinct(Grouped, {"Product_ID"})
in
    Deduplicated
```

### Other transformations

- **Redundant column removed:** `Region_and_Sales_Rep` was dropped — the information is already available through the `Region` and `Sales_Rep` columns separately, and the combined column adds no analytical value.
- **Date table:** `Dim_Date` generated in Power Query with a full date hierarchy (Year, Quarter, Month, Day) to support time intelligence DAX functions.
- **Data types:** explicit types enforced on all columns (dates as `date`, amounts as `decimal number`, IDs as `text`) to prevent implicit conversion errors.
- **Null handling:** rows with null `Product_ID` or null `Sales_Amount` were removed from the fact table.

---

## DAX Measures

All measures are stored in a dedicated `mesures` table.

| Measure | Formula |
|---|---|
| `CA_net` | `SUM(sales_fact[Sales_Amount])` |
| `nombre de ventes` | `COUNTROWS(sales_fact)` |
| `quantité total vendue` | `SUM(sales_fact[Quantity_Sold])` |
| `marge net` | `SUMX(sales_fact, RELATED(dim_product[Unit_Price]) - RELATED(dim_product[Unit_Cost]))` |
| `Marge Nette %` | `DIVIDE([marge net], [CA_net])` |
| `Ticket moyen` | `DIVIDE([CA_net], [nombre de ventes])` |
| `Marge nette MoM %` | `DIVIDE([marge net] - CALCULATE([marge net], DATEADD(Dim_Date[Date], -1, MONTH)), CALCULATE([marge net], DATEADD(Dim_Date[Date], -1, MONTH)))` |
| `% CA vendeur` | `DIVIDE([CA_net], CALCULATE([CA_net], ALL(sales_rep_dim)))` |
| `Classement Produit` | `RANKX(ALL(dim_product[Product_ID]), [CA_net])` |

---

## Tools

- Power BI Desktop
- Power Query (M) — data preparation and modeling
- DAX — measures and calculated logic

---

## Status

Completed. Open to feedback.
