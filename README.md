# Streaming Sales with Lakeflow Declarative Pipelines

![Databricks, Lakeflow, PySpark, Delta Live Tables, AUTO CDC](assets/stack.svg)

East and West publish sales separately. Meanwhile, customers move between regions and products change price. **Lakeflow Declarative Pipelines** (formerly Delta Live Tables) brings together the regional feeds while keeping the details needed to report each sale in its original context.

## Highlights

| Feature | What it does |
| --- | --- |
| 🌊 **Regional streams** | Independent append flows bring `sales_east` and `sales_west` into a shared streaming table and retain the source region. |
| 🧪 **Data quality** | Expectations flag missing sale IDs and invalid quantities. Pipeline metrics show which rules affected incoming records. |
| 🔄 **Change tracking** | AUTO CDC sequences customer and product updates by `last_updated` so arrival order does not determine the latest value. |
| 📊 **Sales reporting** | A materialized view groups recorded sales amounts and units by period, sales region, and product category. |

## From regional events to sales reporting

![East and West sales merge into a streaming table. Customer and product changes feed dimensions that enrich the sales view.](assets/architecture.svg)

## What happens when a customer moves?

The sale retains the region that supplied it. A Type 2 customer dimension records when each customer region was valid, so a historical join can use the version active at `sale_timestamp`. A spelling correction only needs a Type 1 update when the old spelling has no reporting value.

## References

[▶ Databricks Declarative Pipelines · Delta Live Tables](https://youtu.be/CCc6w8lkAek) · Ansh Lamba &nbsp;·&nbsp; [Sales and dimension SQL](https://github.com/anshlambagit/AnshLambaYoutube/blob/main/DeltaLiveTables/SQL_DDL)  
[Append flows · 2:00:42](https://youtu.be/CCc6w8lkAek?t=7242) &nbsp;·&nbsp; [Expectations · 2:13:50](https://youtu.be/CCc6w8lkAek?t=8030) &nbsp;·&nbsp; [AUTO CDC · 2:27:02](https://youtu.be/CCc6w8lkAek?t=8822)
