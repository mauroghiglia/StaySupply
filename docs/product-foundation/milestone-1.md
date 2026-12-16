# Milestone 1 — Procurement Planning & Budget Forecasting

Status: agreed product objective; detailed requirements and acceptance criteria below are a proposed baseline.

## Scope
A hospitality customer can configure its organization and facility, forecast consumption, plan orders subject to storage constraints and estimate expenditure by period. The first release is usable without a shared catalog, distributor integration or external data.

| ID | Requirement |
|---|---|
| M1-01 | Configure room types, room counts, beds per type and operating calendar. |
| M1-02 | Enter historical and forecast activity by period: occupied room-nights, room arrivals/stays, guest arrivals and guest-nights where available. Distinguish capacity from actual occupancy. |
| M1-03 | Maintain private products, manufacturers, suppliers, purchase units, pack sizes, prices and product assignments by room type. |
| M1-04 | Define explicit consumption rules by room or installed bed, with quantity, replenishment trigger and customer adjustment. Guest-based rules are an extension. |
| M1-05 | Calculate demand by product and period with traceable inputs, assumptions and rule versions. |
| M1-06 | Record opening/closing stock, actual receipts and relevant adjustments; distinguish planned orders from receipts. |
| M1-07 | Propose order quantities and delivery dates accounting for stock, pack multiples, minimum orders, lead times, safety stock and storage limits. |
| M1-08 | Show expenditure by month, quarter and year, separating consumption valuation, planned purchase value and cash timing where payment terms are known. |
| M1-09 | Support scenario comparison and export of planned orders. |
| M1-10 | Preserve forecast versus actual history and support customer-approved calibration proposals; no silent changes. |

## Consumption model
REQ-CONS-001: calculation basis belongs to a product assignment, not necessarily the global product. A room-based soap allocation of one unit and a bed-based shower cap allocation of one unit yield respectively 10 and 20 units for ten double rooms at one preparation event. Installed beds are not actual guests. Separate initial provisioning, arrival/turnover, occupied-day replenishment and conditional replacement. Avoid double counting arrival and daily replenishment; define trigger semantics before implementation. Customer adjustment is explicit, dimensionless and separate from occupancy and safety stock. Do not reproduce ambiguous spreadsheet coefficients.

## Procurement and storage
Use time-phased stock balances: projected opening stock + receipts - demand = projected closing stock, adjusted for other movements. Convert purchase packs to base units; round order quantities to permitted multiples. Evaluate capacity at delivery time, including concurrent receipts and other products. If capacity, lead time or minimum order makes a plan infeasible, flag it rather than silently violating constraints. Split deliveries where feasible. Capacity measurement (volume, shelves, pallet positions or product-specific limits), scheduling granularity, optimization objective and handling of partial packs remain open design questions.

## Acceptance examples
- Ten double rooms at one preparation event require ten room-based soaps and twenty bed-based caps, even if fewer guests occupy them.
- With demand 100 units, opening stock 30, no other receipts and pack size 20, a single unconstrained order is 80 units (before safety stock).
- A proposed receipt that exceeds storage capacity must be split, rescheduled or flagged infeasible.
- A closing count and confirmed receipts permit reconciliation; missing counts are not treated as zero.
- A rejected calibration does not alter active rules; approved changes affect future forecasts only.
- An organization cannot read another organization's private inventory or prices.
- A forecast can be reproduced from its recorded inputs and rule version.

## Out of scope
Marketplace, payment processing, invoicing, full agent CRM, external intelligence integrations and autonomous ordering. Detailed database schema, technology stack, UI and algorithms are not yet approved.
