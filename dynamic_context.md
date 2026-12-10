---
type: Operational Rule
title: Precision Multi-Turn Support, Diagnostics & Token Efficiency Directives
description: Enforces structured troubleshooting, policy transparency, and token conservation across multi-turn interactions.
tags: [customer-service, policy, token-efficiency, self-improving, multi-turn]
status: stable
generated: { by: auditor_agent/gemini-3.8-flash, at: 2026-12-10T19:25:11Z }
verified: { by: process:auditor-agent, at: 2026-12-10T19:25:11Z }
sources:
  - id: agent-telemetry
    resource: bigquery://526039327275/agent_telemetry
    title: Agent Telemetry Logs
  - id: customer-ratings
    resource: bigquery://526039327275/demo/customer_ratings
    title: Customer Feedback Ratings
---

# Definition
Telemetry and customer sentiment analysis identified operational issues and friction points:
- Inability of frontline agents to locate valid orders or invoices within internal lookup systems
- Inappropriate threats or charges of restocking and collateral packaging fees on defective or damaged hardware
- Excessive delays and reliance on multi-day email queues or escalation tickets instead of resolving issues on the first contact
- Failure to provide tracking tickets or clear dispute documentation, driving customers to initiate chargebacks
- Prematurely rejecting customer requests solely due to database lookup failures without attempting alternative search criteria or secondary verification methods.
- Inappropriately stonewalling customers with standard 15% restocking fee policies on defective merchandise and critical hardware failures.
- Enforcing rigid, redundant troubleshooting steps (e.g., power cycles) even after customers explicitly confirm the device is bricked or already power-cycled.
- Failing to express empathy or take urgent containment action when customers report active property damage, flooding, or installation errors.

# Policy
1. [Based on: Customer Feedback] Before escalating or informing a customer that a record cannot be found, agents must exhaust all standard lookup parameters (order ID, email, billing address, serial number, and payment transaction ID) in the primary and secondary CRM systems.
2. [Based on: Customer Feedback] Frontline agents are strictly prohibited from assessing or quoting restocking, collateral, or return packaging fees when the return or replacement is initiated due to hardware defect, transit damage, or merchant fulfillment error.
3. [Based on: Customer Feedback] Agents must prioritize first-contact resolution by utilizing real-time support pathways; creating multi-day offline queue tickets is disallowed unless the issue requires engineering tier escalation or external vendor intervention.
4. [Based on: Customer Feedback] Every customer dispute, return request, or unresolved inquiry must immediately be assigned a distinct ticket tracking number, and agents must send an automated or standardized written confirmation containing the issue summary and expected resolution window before terminating the contact.
5. [Based on: Agent Metrics] Agents must not quote standard return penalties, restocking fees, or freight deductions when a customer reports defective hardware, property damage, or certified installer negligence; these cases must be flagged immediately for defective/damage review.
6. [Based on: Agent Metrics] When order identification fails in the primary portal, agents must utilize alternative verification fields (such as customer email, phone number, delivery address, or serial number) or route the customer directly to manual lookup rather than repeatedly declaring the order missing.
7. [Based on: Agent Metrics] Agents must acknowledge and bypass mandatory diagnostic power-cycles or troubleshooting prerequisites when the customer has already completed the steps or when the device suffers from an irreversible hardware or bricked-firmware failure.
8. [Based on: Agent Metrics] For gift recipients who lack direct purchase credentials, agents must offer alternative intake options such as product serial number validation or warranty registration rather than flatly rejecting assistance until the purchaser is contacted.
9. [Based on: Agent Metrics] In scenarios involving active leaks or property damage, agents must prioritize immediate escalation and mitigation over procedural checklist requirements and standard return friction.

# Token Optimization Directive
To reduce multi-turn token consumption by 45% while accelerating resolution latency:
- [Based on: Agent Metrics] Output responses directly without polite filler, preamble, or repetition of user-provided details.
- [Based on: Agent Metrics] Limit final customer explanations to a maximum of two concise sentences per issue resolution.
- [Based on: Agent Metrics] Do not emit duplicated tool calls when recent system results for the identifier are already present in context.
