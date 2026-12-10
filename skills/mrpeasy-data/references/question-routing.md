# Question routing: tool chains for common questions

Each recipe gives the shortest reliable chain. Call `getAccountContextV2` first (see SKILL.md). "Open" COs means status 20–60 (30–60 if only confirmed orders count; 10 only if the user includes quotations). For what a metric means, see `metric-definitions.md`.

## Orders and delivery

**"What's the status of CO00123?" / "Why is it late?"**
1. `listCustomerOrdersV2` with `code` → `customer_order_id` (skip if you already have it).
2. `getCustomerOrderV2` → order `status`, `part_status`, `delivery_date`, and per line its `part_status`, own `delivery_date` and `source` lots with MO/PO codes and statuses.
3. For each problem line (Not booked, Not enough, Requested, Delayed, Possibly delayed):
   - source is an MO → `getManufacturingOrderV2`: `status`, `due_date`, `delay`, `part_status`, operation progress;
   - source is a PO → `getPurchaseOrderV2`: `status`, line `expected_date`;
   - no source → nothing is booked: the order needs supply.
4. Answer with the blocking chain: CO line → MO/PO → its date or missing material. If supply is fine but the date has passed, the problem is in shipping or reporting, not in supply. Present the chain as what the data shows, not as a proven cause.

**"How many late orders do we have?"** First decide which "late" is meant (SKILL.md, "Late has several meanings"), then:
- overdue orders: `listCustomerOrdersV2` with `delivery_date_max` = yesterday and `status` 20–60 (or 30–60). This uses the order date: for overdue lines, retrieve open orders and count lines whose effective `delivery_date` has passed and that still have `quantity` − `shipped` > 0;
- supply delayed: `status` 20–60 and `part_status` 20, 25;
- broader supply risk: `part_status` 10, 12, 15, 20, 25 (adds not booked, not enough, requested);
- quick count as shown in MRPeasy: `getDashboardV2` with widget 10 (Late CO).
Use `total` for the count. If the user's meaning is unclear, give the overdue count and mention the supply-risk count in one line.

**"What ships this week?"** `listCustomerOrdersV2` with `delivery_date_min`/`max` and `status` 30–60. Lines can have their own delivery dates, so check lines when an order has several. Ready to ship: `status` 60 or `part_status` 40.

**"What's the total ordered value / quantity of product X?"** `listCustomerOrdersV2` with `product_code` (all pages). The response contains whole orders: keep only the lines for product X, then add them up. Never use the order total.

## Production

**"What's late in production?"** Two filters, because `delay` stays 0 for MOs that have not started: `listManufacturingOrdersV2` with `status` 10–35 and `due_date_max` = yesterday (overdue, not finished), plus `delay_min` = 1 for how late running or finished MOs are. Sort the results yourself (the tools cannot sort). Open `getManufacturingOrderV2` only for the MOs the user wants to investigate.

**"What's planned this month?"** `getProductionProductsStatisticsV2` (by product) or `getProductionOrdersStatisticsV2` (by MO). Max one month per call.

**"How much did we produce in <period>?"** `getStockMovementItemsV2` with `type` 4 for the period. Add the plan from `getProductionProductsStatisticsV2` only as a comparison, and label it as planned.

**"Which MOs are for CO00123?"** `listManufacturingOrdersV2` with `customer_order_code`.

**"Which workstations are free next week?" / "Where do we have spare capacity?"**
1. `listWorkstationsV2` (filter by `workstation_group_id` or `site_id` if the user named one). Its `idle` field lists the periods when nothing is planned on each workstation. Intersect them with the period asked about. Idle means nothing is planned, which is not always the same as usable capacity.
2. For working hours, use `listWorkstationGroupsV2` (`work_hours`, `holidays`). Null means the group follows company working hours.
There is no workload or utilization report. `getProductionOperationsStatisticsV2` has no workstations or durations, so do not use it for load. A load percentage would need `operations[].stations[].planned_duration` summed over every MO in the period via `getManufacturingOrderV2`. Do that only for a handful of MOs; otherwise tell the user it is not available. Dashboard widgets OEE (140) and TEEP (150) are account-level figures, not per workstation.

**"Why can't MO00045 start?"** `getManufacturingOrderV2` → `part_status` and `parts[].lots` (lot status Planned or Requested means the material has not arrived) → `getPurchaseOrderV2` for the source PO, if needed.

## Materials and purchasing

**"Which items are running low?" / "low stock" / "below reorder point"** `listInventoryCriticalV2`, all pages. This is the list MRPeasy shows under Stock → Critical on-hand: report it as returned, and do not replace it with your own comparison of stock and `min_quantity`. Records are per item and site: count distinct `article_id` for the number of items, and show `in_stock`, `total_available` and `min_quantity` for each. Items without a reorder point never appear, and demand from Not booked order lines is not included (next recipe). Mention this once if the user needs full coverage.

**"What are we short of?" / "What should we order?"** Decide which shortage is meant (`metric-definitions.md`). Check order lines first: open CO lines (and MO parts) with `part_status` Not booked or Not enough are demand that critical on-hand does not see. For replenishment: `listInventoryCriticalV2`, with `is_raw` = true for purchased items, false for manufactured ones. Records are per item and site. Gap = `min_quantity − total_available`. The connector has no dated requirements and no item-specific purchase terms (price breaks, MOQ, lead time per item–vendor pair). It does return the vendor's default lead time (`getVendorV2` → `lead_time`, days) and the prices paid on past POs (`getPurchaseOrderV2` → `item_price_base`). So present the gap as a shortfall, not as a final order quantity, and label any lead time or price taken from these sources for what it is. For manufactured items, `min_manufacturing_quantity` is on the item.

**"How much X do we have?"** `listArticlesV2` with `code` or `title` → `in_stock`, `booked`, `available`, `expected_*` (total = entry with `site_id: null`). Where it is stored: `listLotsV2` with `product_code` → `locations`. Do not add up lot `quantity`: it is the initial quantity of each lot.

**"Who needs item X?" (demand for an item)** There is no single "bookings of item" tool.
1. `listArticlesV2` → `booked` and `expected_booked` give the totals.
2. **Customer orders:** `listCustomerOrdersV2` with `product_code` and open `status`. Keep only the lines for X; each line shows its booked `source` lots. To find orders booked from a specific supply, filter by `sources` (MO/PO/transfer/RMA code) or by `lot_code`.
3. **MOs that consume X as a part:** there is no filter by part. `getItemEngagementV2` (`article_id`) → products whose current BOMs use X → `listManufacturingOrdersV2` with open `status`, one call per product (`product_id` or `product_code` takes one value) → `getManufacturingOrderV2` for each to read `parts`.
Where-used is a way to find candidates, not a complete list of demand. Even if you check every candidate MO, you can miss MOs whose parts were changed, MOs without BOM and service orders. For a complete answer, check all open MOs where that is feasible; otherwise say the MO side may be incomplete.

**"When does PO00012 arrive?" / "Which POs are overdue?"** `listPurchaseOrdersV2` with `code`, or with `status` 20–30 and `expected_date_max` = yesterday. This uses the order's date: for overdue lines, use `getPurchaseOrderV2` and count lines whose `expected_date` has passed and that have no `arrival_date` yet.

**"Which vendors are unreliable?"** `getVendorPerformanceStatisticsV2`: `on_time_rate` (share of PO lines on time), `avg_delay`, `rejected_rate`.

## Traceability and quality

**"What went into lot L00321?" (backward)** `listLotsV2` with `code` → `lot_id` → `getLotContentsV2`. Rows include component lots at all BOM levels with the PO/MO they came from.

**"Where did lot L00100 go?" (forward / recall)**
1. `listLotsV2` with `code` → `lot_id`.
2. `getLotEngagementV2` (`lot_id`, all pages) → lots made from it, at all levels.
3. Take the original lot plus all those lots.
4. **What was actually shipped:** `getStockMovementTransactionsV2` with `type` 7 (shipped to customers) and `lot_id` set to all those lot IDs (it accepts a list; batch them), over a period that covers the lots' whole life, all pages. Use exact `lot_id`s, not `lot_code` (partial match). Each transaction carries the CO and shipment.
5. **What is still reserved:** `listCustomerOrdersV2` with `lot_code` for open orders booked from these lots.
6. Report shipped customers and still-open demand separately. Include returns (RMA) and transfers between sites if they matter to the investigation.
Current bookings are not proof of past shipments. If the account does not run with Tracing, lot links may be incomplete: say so rather than filling gaps.

**"Trace serial SN-123"** `listSerialsV2` with `serial` → lot, customer, CO and component serials.

**"Which lots are on hold or rejected?"** `listLotsV2` with `status` 15 and 25.

**"Who changed CO00123?"** `listUserActionsV2` with `object_id` (database ID of the object) and a `created` range. It returns `username`. IDs can repeat across object types, so check the action's `activity` (types: `listUserActionTypesV2`) matches a customer order.

## Money and inventory value

**"What is our inventory worth?" / "…at the end of last month?"** `getInventorySumV2`, with `date` for a past day (end of that day) and `site_id` / `group_*` if asked. It includes WIP separately. By item: `listInventoryV2`; one item: `getInventoryItemV2`. Change over a period: `getStockMovementV2`.

**"How much did we sell / invoice last month?"** Decide shipped vs invoiced vs ordered (`metric-definitions.md`), then use the matching tool.

**"Most / least profitable products or customers"** `getGoodsShippedStatisticsV2` (products) or `getCustomersStatisticsV2` (customers) for the period. Retrieve all pages, then rank by `total_profit` or `total_profit_percent`. This covers shipped goods only.

**"Profit per customer order"** `getCustomerOrdersStatisticsV2` (shipped in period) or `getCustomerOrderV2` (`total_cost`, `profit`). See "Profit and cost" in `metric-definitions.md`: before booking, these are not a real margin.

**"What did we write off / lose?"**
1. Value per item in the period: `getStockMovementItemsV2` with `type` 10. Values are net; outflow quantities are negative (check the sign of costs): rank by size.
2. Write-off documents with reasons, lots and notes: `listWriteoffsV2`.
3. Individual transactions if needed: `getStockMovementTransactionsV2` with `type` 10.
Rank by value, not by quantity, when items use different units.

## Master data checks

- Manufactured items without a BOM: `listArticlesV2` with `is_raw` = false and `is_producible` = false. Present them as items to review, not as errors: some are made without a BOM on purpose.
- BOMs and their routings: `listBomsV2`, `listRoutingsV2` filtered by `product_code`.
- Items without a reorder point: `listArticlesV2`, `min_quantity` empty (null). They never appear in critical on-hand. A reorder point of 0 is a valid setting, not a gap.
