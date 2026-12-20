# Design a Trip Planner Where Flight, Hotel, and Budget Agents Work Together

A useful trip planner coordinates specialized work without allowing agents to make conflicting bookings or spend money independently. Treat planning as a shared-state workflow with explicit constraints and a final approval gate.

## Agents and responsibilities

- **Trip coordinator:** Clarifies destination, dates, travelers, preferences, and constraints; creates the plan and resolves conflicts.
- **Flight researcher:** Searches flight options and returns structured fares, times, baggage rules, fare conditions, and freshness timestamps. It does not book.
- **Hotel researcher:** Searches stays and returns nightly rate, taxes/fees, location, cancellation terms, and availability timestamp. It does not book.
- **Budget analyst:** Maintains the trip budget, includes fees and transport assumptions, compares options, and flags uncertainty. It does not invent missing prices.

A flight or hotel “agent” can be a service plus an LLM explanation layer. Use a model only where it improves interpretation or planning; use booking APIs and deterministic code for inventory, totals, and transactions.

## Shared plan state

Store a typed plan with dates, traveler count, currency, hard constraints, preferences, candidate options, quoted totals, source/timestamp, and approval status. Each option should identify what is included and excluded. Agents should update their own fields rather than overwrite the whole plan.

## Collaboration workflow

1. The coordinator asks for missing essentials and confirms non-negotiable constraints.
2. Flight and hotel researchers search in parallel using the same dates, traveler count, and currency.
3. The budget analyst calculates comparable totals, including taxes, bags, transfers, and cancellation costs where known.
4. If the combined plan exceeds budget or violates a constraint, the coordinator asks for alternatives (different dates, airport, hotel tier) rather than silently relaxing requirements.
5. Present a small set of complete options with trade-offs and clearly mark estimates, unavailable details, and quote expiration times.
6. After explicit user approval, a booking controller rechecks live availability and price, then requests confirmation for each purchase before committing.
7. Return booking references and a concise itinerary; handle partial failure with clear recovery options.

## Guardrails and evaluation

- Keep research tools read-only; booking requires separate authorization and confirmation.
- Never treat an old search result as a guaranteed fare or room.
- Enforce date, accessibility, traveler, and budget constraints centrally.
- Make currency conversion and total calculations deterministic and auditable.
- Test conflicts, stale quotes, price changes, unavailable inventory, partial booking failures, and budget overrun.

Measure constraint satisfaction, total-price accuracy, freshness, booking success, recovery from partial failures, and how often the planner asks for clarification when required information is missing.
