# Freight Accessorial Skill

A Claude skill for analyzing and auditing freight accessorial charges (LTL/parcel).

## Overview

This skill helps analyze freight shipments for accessorial charge risks using a hybrid rules + LLM approach. It can:

- **Audit shipments** for missed accessorial charges
- **Generate logic specifications** for accessorial charge evaluation systems
- **Create test cases** for edge cases and borderline scenarios
- **Provide inline recommendations** for dispatchers and freight operations
- **Analyze carrier billing disputes** and gaps

## Usage

The skill adapts its output based on the user's role and intent:

| Request | Role | Output |
|---------|------|--------|
| "analyze this shipment data" | Freight ops / PM | Audit Report |
| "build the logic" | Developer | Logic Spec |
| "write test cases" | Developer / PM | Test Case Set |
| "is this residential?" | Dispatcher | Inline Recommendation |
| "what are we missing?" | PM / Billing | Gap Analysis |

## Accessorial Types Supported

- **Residential Delivery** - deliveries to residential addresses
- **Liftgate** - pickup/delivery where equipment is needed
- **Inside Delivery** - delivery beyond ground floor/dock
- **Limited Access** - schools, hospitals, military bases, etc.
- **Detention** - time-sensitive handling requirements

## Carrier Reference

Default thresholds (carrier-specific tariffs may vary):

| Carrier | Liftgate Threshold | Residential Fee |
|---------|-------------------|-----------------|
| FedEx Freight | Signal-based | $243/shipment |
| UPS Freight | 150 lbs | Yes |
| Old Dominion (ODFL) | 150 lbs | Yes |
| XPO | 150 lbs | Yes |
| Estes | 100 lbs (no dock) | Yes |
| Generic LTL | 150 lbs | Yes |

## Files

- `accessorial-audit-skill/SKILL.md` - Complete skill definition and logic
