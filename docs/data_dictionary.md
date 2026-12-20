# Data dictionary

Source workbook: `FMCG_Sales_Data_Suraj_Consumer.xlsx` (synthetic course dataset). CSV exports are in `/data`. The currency is not stated in the source; the Indian states, MRP and PTR columns suggest INR.

## Dimensions

| Table | Rows | Grain | Columns |
|---|---|---|---|
| `dimCalendar` | 546 | One row per day | Date, Year, Month_No, Month_Name (text), Month, Quarter, FY, MonthNameShort |
| `dimProduct` | 18 | One row per SKU | SKU_Code, Category, Brand, SKU, Pack, MRP, UnitsPerCase, PTR, PTS |
| `dimDistributor` | 28 | One row per distributor | Distributor_Code, Distributor_Name, Zone, State, City, RSM, ASM, SO |
| `dimChannel` | 4 | One row per channel | Channel (General Trade, Modern Trade, Wholesale, E-Commerce) |
| `dimSalesTeam` | 17 | One row per Sales Officer | RSM, ASM, SO |

## Facts

| Table | Rows | Grain | Key columns |
|---|---|---|---|
| `factPrimary` | 5,258 | One invoice line | Date, Invoice_No, Distributor_Code, SKU_Code, Cases, Units, PTS, Gross_Value, Scheme_Discount, **Net_Primary_Value** |
| `factSecondary` | 12,637 | Month x distributor x channel x SKU | Month, Date (mid-month), Distributor_Code, Channel, SKU_Code, Units_Sold, **Secondary_Value** |
| `factCoverageProductivity` | 360 | Month x Sales Officer | Month, SO, Total_Outlets, Outlets_Billed, Planned_Calls, Productive_Calls, Avg_Lines_Per_Bill |
| `factTarget` | 575 | Month x ASM x category | Month, ASM, Category, Primary_Target, Secondary_Target |

## Glossary

- **Primary sales:** company to distributor. **Secondary sales:** distributor to retailer.
- **PTS / PTR:** price to stockist / price to retailer. **MRP:** maximum retail price.
- **RSM / ASM / SO:** Regional Sales Manager / Area Sales Manager / Sales Officer.
- **FY:** financial year, April to March (FY2025-26 = Apr 2025 – Mar 2026).

## Relationships

| From (many) | To (one) | Active |
|---|---|---|
| factPrimary[Date] | dimCalendar[Date] | Yes |
| factSecondary[Date] | dimCalendar[Date] | Yes |
| factPrimary[SKU_Code], factSecondary[SKU_Code] | dimProduct[SKU_Code] | Yes |
| factPrimary[Distributor_Code], factSecondary[Distributor_Code] | dimDistributor[Distributor_Code] | Yes |
| factSecondary[Channel] | dimChannel[Channel] | Yes |
| factCoverageProductivity[SO], dimDistributor[SO] | dimSalesTeam[SO] | Yes |
| factPrimary[SO], factSecondary[SO] | dimSalesTeam[SO] | No |
| dimProduct[Category] <-> factTarget[Category] | many-to-many, both directions | Yes |
