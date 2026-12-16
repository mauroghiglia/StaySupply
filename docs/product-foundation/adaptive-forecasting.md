# Adaptive Forecasting

## Accepted decision — REQ-AF-001
Human-in-the-loop calibration: StaySupply may propose changes to consumption parameters, but must not activate them without customer approval. Users can approve, reject or modify proposals. Preserve decision history and previous forecast versions; never retroactively change the assumptions of a forecast used for an order.

## Feedback loop
Initial customer estimate → forecast → procurement plan → actual receipts and activity → period-end stock count → reconciliation → proposed adjustment → authorized decision → future forecast.

Minimize customer effort: offer periodic stock closure (weekly or monthly, configurable), prefill known receipts for confirmation, and allow partial counts with explicit missing-data status. Future PMS/inventory imports can reduce manual entry.

## Measurement
Net depletion = opening stock + confirmed receipts + inbound transfers - closing stock - outbound transfers - supplier returns, with signed corrections as appropriate. Separate known waste, damage and other non-service depletion before estimating service consumption. Record scope, units, timestamps and completeness. Stockroom depletion may differ from actual guest use when products move to housekeeping stores; define inventory boundary. Never infer receipts from purchase orders alone.

Normalize by the relevant actual activity driver (room preparations, bed preparations, occupied room-nights, etc.). Aggregate stock counts alone cannot identify room-type-specific or trigger-specific coefficients without sufficient observations or additional data. Do not manufacture precision. Missing/zero denominators, stockouts, unusual events and inconsistent counts should block or qualify suggestions.

## Candidate algorithm (not approved implementation)
A simple exponentially weighted update is a starting point: candidate = alpha × observed normalized rate + (1-alpha) × active rate. Alpha 0.20 is illustrative only. Validate against historical data, sample size, bias, forecast error and operational constraints. Bound changes, expose uncertainty, and retain the evidence and algorithm version. Rejected proposals are decision feedback, not automatically evidence of actual consumption.

## Proposal content
Product and rule scope; current and proposed coefficient; observation window; actual activity and depletion; data quality; reason; expected effect on future demand and budget; approval identity and timestamp. Modified proposals retain both original and accepted values. Use role-based approval and effective dates.

## Delivery
M1: data collection, reconciliation, forecast history and basic explainable suggestions. Subsequent refinement: robust statistical calibration, anomaly detection and confidence assessment. No AI dependency for the initial release.

## Future Demand Intelligence
Evaluate property history and forward bookings first, then public tourism statistics (e.g. Eurostat and national institutes), holidays, school breaks, local fairs/events and other seasonal indicators. Sources are candidates, not verified integrations. Check geography, lag, licensing, availability, reliability and provenance. External signals supplement rather than replace property-specific data. Any cross-tenant benchmarking requires privacy safeguards and appropriate authorization. Validate improvement against a baseline before adoption.
