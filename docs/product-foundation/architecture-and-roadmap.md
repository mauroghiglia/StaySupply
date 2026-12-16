# Architecture principles and roadmap

## Logical boundaries
Consumption Engine → Inventory Engine → Procurement Planner → Budget Forecasting. Adaptive Forecasting feeds approved future consumption rules. Keep domain calculations separate from UI, persistence and integrations. Forecast outputs should be explainable, versioned and reproducible.

## Tenancy and extensibility
Design for organization-level isolation, roles and permissions, multiple facilities, and organizations with multiple commercial roles. Shared database with tenant scoping is a candidate, not an approved physical architecture. Enforce isolation across API, storage, exports, jobs and tests. Separate global product identity from private product records, supplier offers, negotiated prices and operational data. Support local products without a global identifier. Shared catalog publication is explicit and future-facing. Common entities should not depend on hotel-specific room fields; sector modules provide activity drivers and consumption rules.

## Roadmap
1. Procurement Planning & Budget Forecasting: hospitality configuration, private catalogs, demand, inventory constraints, purchasing, budgets, scenarios and feedback foundations with basic approved suggestions.
2. Expand adaptive calibration and distributor/agent capabilities; prioritize based on pilot feedback. Shared catalog publication and controlled import can follow independently.
3. Demand Intelligence: validated external seasonality signals and optional integrations.
4. Connected B2B network: authorized catalog sharing, quotations, orders and commercial publication plans.
5. Additional verticals after validating the common domain model.

Later phase ordering is provisional; only the first milestone and A-before-B direction are agreed.

## Open decisions
- Storage capacity units and shared-space constraints.
- Consumption trigger semantics, time granularity, seasonal forecasting inputs.
- Inventory count workflow and data quality thresholds.
- Optimization objectives, infeasible plan handling, budget accounting conventions.
- Tenant security implementation, stack, schema, API and deployment.
- Subscription tiers/pricing, product publication rights and catalog governance.
- Legacy code reuse only after technical, security and rights review.

## Next step
Define the inventory/storage model and consumption-rule specification, then design the data model and synthetic acceptance fixtures. No application code changes are implied by this baseline.
