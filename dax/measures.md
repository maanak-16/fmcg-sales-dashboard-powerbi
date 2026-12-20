# DAX measures

All 15 measures in `FMCG_Maanak.pbix`, grouped by purpose. Measures are stored on `factPrimary`, `factSecondary` and `dimCalendar`.

## Sales

**PrimarySales**: net value billed from the company to distributors.
```dax
PrimarySales = SUM(factPrimary[Net_Primary_Value])
```

**SecondarySales**: value sold from distributors to retailers.
```dax
SecondarySales = SUM(factSecondary[Secondary_Value])
```

**Sell-through**: how much of what was shipped to the channel was sold on. Above 100% means channel stock is being drawn down.
```dax
Sell-through = DIVIDE([SecondarySales], [PrimarySales], 0)
```

## Target

**TargetPrimary**
```dax
TargetPrimary = SUM(factTarget[Primary_Target])
```

**Target Ach%**
```dax
Target Ach% = DIVIDE([PrimarySales], [TargetPrimary], 0)
```

## Time intelligence

**PrimarySalesLY**: same period last year. Because the calendar starts in January 2025, this is blank until January 2026.
```dax
PrimarySalesLY =
CALCULATE([PrimarySales], SAMEPERIODLASTYEAR(dimCalendar[Date]))
```

**Growth**: absolute change vs last year.
```dax
Growth = [PrimarySales] - [PrimarySalesLY]
```

**YoY % Growth**
```dax
YoY % Growth =
DIVIDE(([PrimarySales] - [PrimarySalesLY]), [PrimarySalesLY], 0)
```

## Product

```dax
# of SKUs         = DISTINCTCOUNT(dimProduct[SKU_Code])
No of brands      = DISTINCTCOUNT(dimProduct[Brand])
# of Categories   = DISTINCTCOUNT(dimProduct[Category])
#  of unit sold    = SUM(factPrimary[Units])
Avg Selling Price = DIVIDE([PrimarySales], [#  of unit sold], 0)
```

## Coverage

**# of outlets**
```dax
# of outlets = SUM(factCoverageProductivity[Total_Outlets])
```

**% Outlets Billed**: share of outlets that placed at least one bill.
```dax
% Outlets Billed =
DIVIDE(
    SUM(factCoverageProductivity[Outlets_Billed]),
    SUM(factCoverageProductivity[Total_Outlets]),
    0
)
```
