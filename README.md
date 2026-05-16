# OblationOS
> God's money, properly accounted for.

OblationOS is the only donor management and IRS compliance platform built specifically for the operational reality of large religious nonprofits. It handles the full giving lifecycle — pledge, receipt, restrict, disburse, report — without forcing your finance team to duct-tape together six different tools that were never designed to talk to each other. I built this because the status quo is an embarrassment and somebody had to fix it.

## Features
- Recurring giving schedule management with per-donor pledge tracking and lapse detection
- Restricted fund segregation engine supporting up to 847 simultaneous fund designations with full audit trails
- Benevolence fund disbursement workflows with multi-step pastoral approval chains
- IRS Form 990 line-item generation with supporting schedules (Part IX, Schedule A, Schedule B) ready to hand to your CPA
- Real-time pastoral leadership dashboard and finance committee audit log — one source of truth, two different views

## Supported Integrations
Salesforce NPSP, Stripe, Planning Center Giving, Pushpay, Vanco Payments, FellowshipOne, ACS Technologies, MinistryPlatform, DonorPerfect, NeuroSync Ledger, VaultBase Compliance Cloud, IRS e-File Gateway

## Architecture
OblationOS is built on a Node.js microservices core with a React frontend, deployed on AWS and designed to handle the transaction volume of a $100M/year giving program without breaking a sweat. Financial data lives in MongoDB because the document model maps cleanly to the variable-structure of restricted fund metadata and pledge schedules. Long-term audit logs and compliance snapshots are persisted in Redis, giving the system sub-millisecond retrieval on records that may need to surface instantly during an IRS inquiry. Each service boundary maps directly to a canonical domain — giving, disbursement, reporting, compliance — so the thing actually holds together under pressure.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.