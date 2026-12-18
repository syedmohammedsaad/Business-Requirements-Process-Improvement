# Business Requirements Document

**Project:** Order Intake Process Improvement  
**Version:** 1.0 — simulated portfolio case study  
**Status:** Draft for stakeholder validation

## Problem
Orders arrive through inconsistent channels and formats. Missing information creates clarification loops; manual re-entry and unclear ownership reduce traceability.

## Objectives
- Standardise order data capture.
- Detect incomplete submissions before processing.
- Assign ownership and define order statuses.
- Track status changes and exceptions.

## Scope
**In scope:** standard intake template, mandatory-field validation, unique order reference, processing queue, status tracking, exception reasons and operational reporting.

**Out of scope:** ERP replacement, warehouse redesign, pricing strategy, credit-policy changes and payment collection.

## Stakeholders
Sales/customer service, order management, warehouse, finance, IT/application owner and process sponsor.

## Requirements
| ID | Requirement | Priority |
|---|---|---|
| BR-01 | Capture customer, item, quantity and delivery details in a standard format | Must |
| BR-02 | Validate mandatory fields before submission | Must |
| BR-03 | Assign a unique order reference | Must |
| BR-04 | Display status, owner and last-updated timestamp | Must |
| BR-05 | Route exceptions with reason and accountable owner | Must |
| BR-06 | Provide volume and ageing report | Should |
| BR-07 | Retain auditable status history | Should |

## Business rules to confirm
An order cannot enter processing without agreed mandatory data. Every accepted order has a unique reference. A hold must include reason and owner. Status changes must be timestamped.

## Assumptions and risks
Assumes a maintained customer and item master. Risks include poor adoption, duplicate records, unclear status definitions and integration constraints. Validate through workshops, data profiling and IT assessment.

## Approval
Process sponsor, order-management owner, operations representative and IT owner approve scope and requirements before solution design.
