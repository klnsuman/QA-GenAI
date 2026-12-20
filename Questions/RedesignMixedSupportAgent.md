# One Support Agent Handles Orders, Refunds, and Delivery—and Keeps Mixing Them Up. How Would You Redesign It?

The issue may be excessive scope, but creating three agents is not automatically safer. Redesign around clear capabilities, explicit routing, and tightly controlled actions.

## Start with the work and risk

List the intents, required data, allowed actions, and failure impact for each workflow:

- **Orders:** look up order status, items, and payment state.
- **Refunds:** check policy and eligibility; initiate a refund only when authorized.
- **Delivery:** provide carrier status, delivery estimates, and escalation for exceptions.

Separate read-only lookups from side-effecting actions. A bot that can inspect a refund should not necessarily be able to issue one.

## A safer architecture

1. **Intake and intent router:** Identify the request, relevant order/customer, and whether it contains multiple intents. Ask a clarifying question when routing confidence is low.
2. **Specialized workflow handlers:** Route order, refund, and delivery tasks to handlers with focused instructions, schemas, and tool access. These can be separate agents or ordinary deterministic services; use agents only where flexible reasoning adds value.
3. **Shared policy and identity layer:** Enforce authentication, authorization, privacy, and current policy centrally—not in each agent’s memory.
4. **Action gate:** Before a consequential action, validate eligibility and required fields, show the proposed action, and request confirmation when appropriate.
5. **Response composer:** Present results clearly, distinguish verified facts from estimates, and keep the user informed if a task was handed off.
6. **Human escalation:** Route ambiguous, disputed, high-value, or policy-exception cases to a person with a concise audit trail.

## Prevent cross-domain confusion

- Give each handler only the tools and data it needs (least privilege).
- Use typed request/response schemas, such as `OrderLookup`, `RefundEligibility`, and `DeliveryStatus`.
- Pass only necessary, verified state between handlers; do not rely on free-form messages as the source of truth.
- Keep policy lookup separate from order-system facts, and cite both where relevant.
- Do not let one handler silently perform another domain’s action. The router should split compound requests and track each result.

## Evaluate the redesign

Measure intent-routing accuracy, wrong-tool calls, policy compliance, task completion, unsupported claims, escalation quality, and side-effect errors. Test single-intent and compound requests, missing order IDs, ambiguous phrasing, ineligible refunds, delivery exceptions, and prompt-injection attempts in retrieved content.

The goal is not “more agents”; it is bounded responsibilities, trustworthy shared services, and observable handoffs.
