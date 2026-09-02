# MonEquip Data Warehouse

An Oracle SQL project exploring equipment sales and hire performance. Built for FIT5137 at Monash University (Semester 2, 2025).

## What I built

- Cleaned duplicate records, missing keys, broken relationships and invalid transaction values.
- Loaded staging, dimension and fact tables for sales and hire analysis.
- Used SQL to explore revenue by season, branch, staff and equipment category.

## Warehouse design

![Sales and hire fact tables connected to time, customer, equipment, staff and other dimensions](assets/warehouse-schema.png)

*Original schema from the report, with shared dimensions and snowflaked relationships.*

## Example result

![Branch sales revenue: Clayton leads Parkville, Chadstone and Toorak](assets/branch-revenue.png)

*Branch comparison from the poster. Clayton contributed $2.77 million in sales revenue in the case-study data.*

## Read more

| File | Contents |
| --- | --- |
| [Report](35250550_A2_report.pdf) | Data cleaning, SQL implementation, schema decisions and findings. |
| [Poster](35250550_A2_poster.pdf) | One-page visual summary. |
| [Assignment brief](2025_S2_FIT5137%20Assignment%202%20MA%20specification.pdf) | Original requirements and business context. |

This repository contains project documentation, not a runnable pipeline. The source database and standalone SQL scripts are not included.
