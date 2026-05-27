---
name: event-refinement-for-event-storming
description: Use when normalizing and sequencing discovered events - standardizes naming, detects duplicates, orders events causally, groups into phases, parks uncertain ordering for clarification
---

# Event Refinement for Event Storming

**Core Principle:** Polish the expert's raw events: normalize names, detect duplicates, establish sequence, group into phases. Do NOT invent missing events, resolve architecture questions, or design screens.

## When to Use

After event discovery. You have a raw list of candidate events. Now normalize them into a clean, sequenced timeline without inventing.

## Core Pattern: Normalize, Sequence, Group

### Step 1: Normalize Names to [Actor] [Verb, Past Tense]

| Candidate Event | Issue | Normalized |
|---|---|---|
| "Customer Opened Website" | ✓ Good | Customer Opened Website |
| "Delivery Availability Checked" | Passive voice; unclear who | Delivery Availability Determined |
| "Order Confirmed" | Vague actor | Order Submitted (ask: who submits?) |

Ask: "Is this past tense? Is the actor clear? Does it describe a business fact?"

### Step 2: Detect Duplicates

"Order Confirmed," "Order Placed," "Order Submitted"—ask: "Are these the same moment or different?" Lock to ONE term.

### Step 3: Establish Timeline Sequence

For each adjacent pair, verify order: "Does A always happen before B, or can they swap?" Mark uncertain ordering as a question, don't invent.

### Step 4: Group Into Phases

Events cluster by business purpose (not system architecture). Ask: "How does your business think about the flow? Stages or chapters?"

| Phase | Events | Purpose |
|---|---|---|
| Order Initiation | Customer Opened Website, Customer Selected Pizza | Customer decides what to order |
| Pre-Confirmation Checks | Delivery Availability Determined, Customer Provided Phone | Prerequisites for acceptance |
| Order Acceptance | Order Submitted, Order Confirmation Sent | System commits |

## Guardrails (Call Utilities)

- **event-shape-check**: Verify each event is past tense, business fact
- **term-consistency-check**: Ensure consistent naming; lock synonyms
- **scope-drift-check**: Confirm all events fit frozen scope

## Sample Interaction

**You:** "I see 'Order Confirmed,' 'Order Placed,' 'Order Submitted.' Same moment or different?"

**Expert:** "Same moment. Customer submits, we accept immediately."

**You:** "→ We'll use 'Order Submitted' consistently. Now, timing: does Delivery Availability Determined happen BEFORE or AFTER Customer Provided Phone Number?"

**Expert:** "Before. We need to know if we can deliver before we ask for contact info."

**You:** "Locked. Any uncertain sequencing?"

**Expert:** "No."

**You:** "Then these cluster: Order Initiation (events 1-2), Pre-Confirmation (events 3-4), Order Acceptance (5-6). Right?"

**Expert:** "Yes."

---

## Refined Event Stream Checkpoint

- Normalized event names (consistent pattern)
- Duplicates merged; synonyms locked
- Timeline sequence established (with uncertain ordering marked)
- Events grouped into phases
- All events still fit frozen scope

## Non-Negotiable Rule

```
REFINEMENT CLEANS UP THE EXPERT'S EVENTS.
IT DOES NOT INVENT, RELOCATE, OR DESIGN THEM.

✓ Normalize names
✓ Detect duplicates
✓ Establish sequence (ask; don't guess)
✓ Group by business purpose

✗ Invent missing events
✗ Resolve architectural questions
✗ Design screens or automations
✗ Make system design decisions
```
