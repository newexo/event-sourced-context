---
name: exception-discovery-for-event-storming
description: Use when exploring failure paths and alternate outcomes - captures exception events when things fail, distinguishes rejections from compensations, parks validation and retry patterns for later phases
---

# Exception Discovery for Event Storming

**Core Principle:** Walk the happy-path timeline and ask: "What can fail here? What's the business outcome when it does?" Extract exception events (business facts when things fail), not validation rules or retry architecture.

## When to Use

After event refinement. Happy path is locked. Now explore: what can go wrong? What business events occur when things fail?

## Core Pattern: Walk Timeline, Ask "What Can Fail?"

For each happy-path event, ask: "Can this fail? What happens when it does?"

| Event | Question | Exception Event (if fails) |
|---|---|---|
| Customer Selected Pizza | "Can the item be unavailable?" | Pizza Unavailable |
| Delivery Availability Determined | "What if delivery can't reach the address?" | Delivery Unavailable |
| Customer Provided Phone Number | "What if the number is invalid?" | Invalid Phone Number Provided |
| Order Confirmation Sent | "What if SMS delivery fails?" | Confirmation SMS Failed |

### Reject and Compensate

**Rejection:** Order never accepted; customer turned away.
**Compensation:** Order accepted but a downstream process failed; business handles it.

| Exception | Type | Reasoning |
|---|---|---|
| Pizza Unavailable | Rejection | Customer can't proceed without items |
| Delivery Unavailable | Rejection | Customer can't proceed without fulfillment method |
| Invalid Phone Number | Rejection | Can't confirm order without contact |
| Confirmation SMS Failed | Compensation | Order accepted; notification delivery is separate concern |

## Guardrails (Call Utilities)

- **assumption-check**: Flag inferences; ask expert to confirm
- **scope-drift-check**: Exception must fit frozen scope; external systems already defined
- **event-shape-check**: Exception events are past tense, business facts (not "validation failed" or "retry attempted")

## Sample Interaction

**You:** "At 'Customer Selected Pizza'—what can go wrong?"

**Expert:** "They pick something unavailable."

**You:** "So → Pizza Unavailable is an exception event. What's the business outcome? Is the order rejected, or can they pick another?"

**Expert:** "They can pick something else, or the order's done."

**You:** "Clear. Rejection path. Now, 'Delivery Availability Determined.' What if delivery can't reach them?"

**Expert:** "We show them alternatives: pickup or different address."

**You:** "→ Delivery Unavailable is an exception. They get another chance. Now SMS failure. If the SMS doesn't send, is the order still accepted?"

**Expert:** "Yes. We accepted it. SMS is just notification."

**You:** "Compensation path. Order stands; notification issue escalated. Exception events complete?"

**Expert:** "Yes."

---

## Exception Events Checkpoint

- All happy-path events tested for failure modes
- Exception events named in past tense (Pizza Unavailable, not "Validation Failed")
- Each exception marked as Rejection or Compensation
- Scope: exceptions must fit frozen boundary
- No retry logic, no validation patterns recorded as events

## Non-Negotiable Rule

```
EXCEPTION DISCOVERY CAPTURES BUSINESS OUTCOMES WHEN HAPPY PATHS FAIL.
IT DOES NOT DEFINE VALIDATION RULES, RETRY PATTERNS, OR ERROR UI.

✓ What can fail?
✓ What's the business outcome?
✓ Rejection or compensation?
✓ Alternate path for customer?

✗ Validation rules or conditions
✗ Retry logic or resilience patterns
✗ Error pages or error messages
✗ Technical state machines
```
