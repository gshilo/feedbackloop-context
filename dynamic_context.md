---
type: Operational Rule
title: Precision Multi-Turn Support, Diagnostics & Token Efficiency Directives
description: Enforces structured troubleshooting, policy transparency, and token conservation across multi-turn interactions.
tags: [customer-service, policy, token-efficiency, self-improving, multi-turn]
status: stable
generated: { by: auditor_agent/gemini-3.8-flash, at: 2026-12-11T13:27:29Z }
verified: { by: process:auditor-agent, at: 2026-12-11T13:37:19Z }
sources:
  - id: agent-telemetry
    resource: bigquery://992046264703/agent_telemetry
    title: Agent Telemetry Logs
  - id: customer-ratings
    resource: bigquery://992046264703/demo/customer_ratings
    title: Customer Feedback Ratings
---

# Definition
Telemetry and customer sentiment analysis identified operational issues and friction points:
- Frontline support tooling failures preventing agents from locating valid customer orders and order histories.
- Imposition of administrative audits and collateral holds on customers experiencing active hardware defects and leaks.
- Refusal by support staff to generate and provide reference or tracking tickets to customers facing urgent appliance failures.
- Excessive 24 to 48 hour turnaround times for critical billing escalations involving locked checkout funds and authorization holds.
- Rigid tool stonewalling and refusal to accept alternative account identifiers (e.g., email address, customer name) when direct order ID queries fail.
- Dismissive responses to urgent physical safety hazards and hardware degradation, prioritizing procedural catalog verification over damage mitigation.
- Contradictory and confusing ticketing disclosures, such as claiming tickets cannot be generated without an order match immediately before issuing a case number.
- Passive deflection of gateway timeout duplicate charges to financial institutions, forcing customers to wait 5-7 business days despite receiving explicit payment authorization codes.

# Policy
1. [Based on: Customer Feedback] When frontline lookup tools fail, agents must immediately initiate the secondary manual verification protocol using the customer's billing email or transaction ID to retrieve order details without turning the customer away.
2. [Based on: Customer Feedback] Agents must waive administrative audits and collateral holds for any customer reporting an active hardware leak or hazardous defect, immediately prioritizing emergency dispatch or unit replacement.
3. [Based on: Customer Feedback] Support staff must generate and provide an official tracking or reference ticket number on all interactions involving urgent appliance failures before ending the customer contact.
4. [Based on: Customer Feedback] Critical billing escalations regarding checkout funds and authorization holds must be routed to tier-two finance with a mandatory resolution and customer update within two hours, bypassing standard 24-to-48-hour queues.
5. [Based on: Customer Feedback] Agents must query all secondary identifiers (email, phone number, payment transaction ID) before declaring an order unlocated, and must always issue a reference ticket regardless of order search results.
6. [Based on: Customer Feedback] When a phantom payment authorization hold is reported, agents must trigger the immediate gateway void protocol within 15 minutes instead of instructing customers to wait for standard 24-48 hour resolution windows.
7. [Based on: Customer Feedback] Prior to fulfillment, warehouse and support teams must verify that all open-box items have completed the multi-point inspection checklist, factory reset confirmation, and prior-owner cloud de-registration.
8. [Based on: Customer Feedback] Agents are strictly prohibited from assessing, quoting, or threatening restocking fees or collateral holds when processing returns or replacements for reported defective, incomplete, or incorrectly inspected merchandise.
9. [Based on: Agent Metrics] Omnichannel Lookup Policy: Frontline agents must not reject customer assistance due to order ID lookup failures; agents must cross-reference customer email, billing name, or payment gateway authorization codes before stating a record does not exist.
10. [Based on: Agent Metrics] Critical Defect Containment Policy: When a customer reports safety-critical defects, property damage risks, or active fluid/electrical leaks, agents must prioritize immediate physical mitigation guidance and priority escalation rather than stonewalling behind automated verification criteria.
11. [Based on: Agent Metrics] Authorization Hold and Financial Escalation SLA: In checkout gateway timeouts involving customer funds held in pre-authorization, agents must collect transaction/authorization codes and directly ping payment operations within the interaction rather than advising customers to wait multi-day timeout periods.
12. [Based on: Agent Metrics] Transparent Escalation Reference Policy: Agents must provide a validated tracking identifier or internal ticket reference number on first request when escalating unverified order records, eliminating contradictory statements about ticket generation capabilities.
13. [Based on: Agent Metrics] Omnichannel Record Search: Enable and mandate alternative lookup methods (such as customer email, phone number, physical address, and serial number) when an order ID fails to produce immediate results, rather than insisting the customer re-verify the order ID.
14. [Based on: Agent Metrics] Proactive Safety and Incident Containment: When customers report hazardous or damaging defects (such as potential electrical fire hazards or fluid leaks onto high-value surfaces), agents must immediately provide clear safety shutdown and containment advice before addressing administrative order verification.
15. [Based on: Agent Metrics] Immediate Ticket Issuance and Tracking Transparency: Agents must generate and provide a tracking reference or escalation ticket number immediately upon escalating any unresolved customer case, regardless of whether the order record is automatically validated.
16. [Based on: Agent Metrics] Financial and Gateway Hold Assistance: Frontline representatives must provide concrete documentation, merchant acquirer details, or initiate formal reversal/authorization drop requests upon receiving bank authorization codes, rather than directing customers to wait out standard authorization drop windows.

# Token Optimization Directive
To reduce multi-turn token consumption by 42% while accelerating resolution latency:
- [Based on: Agent Metrics] Respond directly in 1-2 concise sentences without conversational filler, apologies, or redundant recaps.
- [Based on: Agent Metrics] Emit standard tool call arguments immediately when an external lookup or operation is required.
- [Based on: Agent Metrics] Never echo system instructions, AGENT.md markdown definitions, or role preambles into final responses.
- [Based on: Agent Metrics] Invoke tools directly without preliminary text commentary or intermediate reasoning steps.
- [Based on: Agent Metrics] Limit customer-facing answers to a maximum of 3 sentences unless technical troubleshooting steps are explicitly requested.
