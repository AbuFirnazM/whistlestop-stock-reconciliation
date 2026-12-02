# Investigating a 7-Unit Stock Discrepancy

*Simulated business analysis case study based on my Whistlestop retail operations experience.*

## Business problem

Before placing the next umbrella order, the store manager needed a reliable stock figure. Lynx showed 24 Plain Black Umbrellas (SKU `8290BLKROL`), while a physical recount confirmed 17.

## My analysis

I built an Excel workbook to compare system quantities with shelf and stockroom counts. I used formulas to calculate variances, flag incomplete counts and identify items that needed investigation.

To explain the discrepancy, I reconciled the opening count, verified delivery, Lynx goods receipt and till sales through the recount cut-off.

| Check | Calculation | Result |
|---|---|---:|
| Expected physical stock | 17 opening + 5 received − 5 sold | 17 units |
| Rebuilt Lynx balance | 17 opening + 12 posted − 5 sold | 24 units |
| Stock variance | 17 physically counted − 24 in Lynx | −7 units |

## Finding

Lynx recorded 12 units received when only 5 arrived. The 7-unit receipt overstatement explained the full stock variance.

## Recommended action

Request an approved correction to the original receipt. Verify a net adjustment of −7 units and reconcile the updated Lynx balance against any stock movements since the count. For future deliveries, count the items, compare them with the delivery note and post the verified quantity.

[View the Excel workbook](./Whistlestop_Umbrella_Stock_Reconciliation.xlsx)
