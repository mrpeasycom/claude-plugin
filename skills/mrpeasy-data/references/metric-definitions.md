# Metric definitions

Business words like "revenue", "late" or "shortage" map to several different MRPeasy measures. Pick the one that fits the question, say which one you used, and do not quietly substitute a related measure. If the choice would change the answer a lot and the context does not settle it, ask one short question. When you use a proxy, label it as one.

## Sales and revenue

| The user means | MRPeasy measure | Tool |
|---|---|---|
| Orders received / order intake | Value of COs by creation date (exclude Quotation, Cancelled). `created` is when the CO was entered, not necessarily when it was confirmed | `listCustomerOrdersV2` (all pages, or filtered) |
| Sales / revenue of goods shipped | Shipped goods in a period, with cost and profit | `getCustomerOrdersStatisticsV2` (per CO), `getGoodsShippedStatisticsV2` (per product), `getCustomersStatisticsV2` (per customer) |
| Invoiced amount | Invoices issued in a period | `listInvoicesV2` (see below) |
| Accounting revenue | General ledger | `getGeneralLedgerV2`, `listGeneralLedgerTransactionsV2` |

**Invoices.** `listInvoicesV2` returns several document types: Quotation (10), Pro-forma (20), Prepayment invoice (25), Invoice (30), Credit-invoice (40), Order confirmation (50). For "how much did we invoice":

- count Invoices (30) and treat Credit-invoices (40) as reductions; check the sign of credit amounts so you do not subtract an amount that is already negative;
- leave out Quotations, Pro-formas and Order confirmations;
- say whether amounts are without tax (`total_price_base`) or with tax (`total_tax_price_base`);
- leave out invoices in status Dummy (10) or Cancelled (50);
- a final invoice can include prepayment already billed on a Prepayment invoice (25); its `prepayment_sum_base` shows the allocated amount. Do not count the same money twice;
- for "what is unpaid": status Unpaid (20) and Paid partially (30) find the documents, but the status can disagree with the amounts, so prefer the amount filter below. To find invoices that still have a balance, filter `unpaid_sum_base_min` > 0 (one call). The paid and unpaid amounts are filters only, not returned fields: narrowing an exact balance with `paid_sum_base_*` / `unpaid_sum_base_*` min/max filters is possible but takes many calls. Do it only for a few invoices, say how you found the figure, and never use the invoice total as the balance of a partly paid invoice.

## On-time performance

Three reports return a field called `on_time_rate`, and each measures something different:

| Tool | `on_time_rate` is the share of… |
|---|---|
| `getCustomersStatisticsV2` | customer orders shipped on time |
| `getGoodsShippedStatisticsV2` | quantity shipped on time |
| `getVendorPerformanceStatisticsV2` | received PO lines that arrived on time |

Say which one you report. Do not compare or combine them: 1 late order of 2 is 50% by orders but can be 90% by quantity. Dashboard on-time widgets have their own definitions: present them as returned.

## Late orders

See "Late has several meanings" in SKILL.md. In short: overdue (date passed, not shipped), supply delayed (`part_status`), shipped late (on-time rates above), late MOs (`due_date`, and `delay` once running or finished) and late POs (`expected_date`). An order can be ready for shipment and still overdue.

## Production output

- **Planned for a period:** `getProductionProductsStatisticsV2`, `getProductionOperationsStatisticsV2` select records by **planned finish date** in the period; `getProductionOrdersStatisticsV2` is the MO report for a period. These show the plan and how much of it was made, not everything produced in the period.
- **Actually produced in a period:** `getStockMovementItemsV2` with `type` 4 (products manufactured during the period). Parts consumed: `type` 11.
- For "how much did we produce in November", use the actual figure, and mention the plan only for comparison.
- **Efficiency:** dashboard OEE and TEEP widgets are account-level. There is no utilization report per workstation (see `question-routing.md`).

## Shortages

Four different things are called a shortage:

| Meaning | Where |
|---|---|
| Demand exceeds stock now | `available` < 0 in `listArticlesV2` |
| A specific CO or MO lacks supply | `part_status` Not booked / Not enough / Delayed on the order or its lines. Lines that are Not booked are invisible to `booked`, `available` and critical on-hand |
| Projected stock below reorder point ("low stock", MRPeasy's Critical on-hand) | `listInventoryCriticalV2`; only items with a reorder point set (0 counts, empty does not) |
| Dated requirements ("what to buy or make by when") | Not available through the connector; say so |

## Profit and cost

- Before a CO's lines are booked, the order shows `total_cost` 0 and `profit` equal to the price, and line `cost` / `profit` are null. That is not a margin: say that cost is not known yet.
- A manufactured item's cost is materials + manufacturing overhead + labour. A line booked from an unfinished MO carries that MO's planned cost, which can change when the MO is finished: treat its profit as provisional.
- If an MO's operations show `manufacturing_cost` and `labour_cost` of 0, the routing or workstations probably have no cost rates set. Profit is then overstated: flag it.
- Statistics reports show gross profit on shipped goods, based on the costs recorded in MRPeasy (materials, manufacturing and labour cost). This is not company-level net profit and does not cover all operating expenses.
- MO cost: `getManufacturingOrderV2` returns `total_cost` and `item_cost` (planned while the MO is unfinished; no separate planned-vs-actual cost fields). For planned vs actual effort, compare operation `planned_duration` and `real_duration`.

## Losses, write-offs and adjustments

- **Manual write-offs** (documents with reasons and lots): `listWriteoffsV2`.
- **Value written off in a period:** `getStockMovementItemsV2` with `type` 10.
- **Positive stock adjustments** add new lots: `getStockMovementTransactionsV2` with `type` 3.
- **Production scrap** is not necessarily a write-off: look at the stock movement transactions for the MO before you call it one.
- Add up value, not quantities across different units of measure.
- Stock movement values are net. Quantities of outflows such as write-offs are negative; check the sign of cost values in the data. Report losses as positive amounts of loss, and rank by size.

## Inventory value

See "Quantities and inventory value" in SKILL.md: `getInventorySumV2` for totals (now or on a date, including WIP), `listInventoryV2` by item, `getStockMovementV2` for change over a period.
