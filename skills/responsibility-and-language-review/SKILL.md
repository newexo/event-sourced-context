---
name: responsibility-and-language-review
description: Use when consolidating actors, ownership, and glossary - captures who does what, reviews and converges on ubiquitous language, validates event stream completeness, finalizes scope classification
---

# Responsibility and Language Review

**Core Principle:** Consolidate all discovery into coherent model. Walk the complete event stream and answer: "Who is involved? Who owns each event? What is our shared vocabulary?" Synonyms identified during discovery now converge to preferred terms.

## When to Use

After exception discovery. You have a complete event stream. Now: establish actors, build ownership matrix, review and lock glossary (synonyms → preferred terms), finalize scope classification.

## Core Pattern: Consolidate and Validate

### Step 1: Actors—Primary vs. External

| Actor Type | Role | Example |
|---|---|---|
| **Primary (Ours)** | We facilitate; we own the events | Our System, Customer |
| **External** | We integrate; they own their domain | Kitchen System, Delivery System, CIS |

Ask: For each event, who caused it? Who responded? Who owns the decision?

### Step 2: Ownership Matrix

Create a map:

| Event | Customer | Our System | Kitchen | Delivery | CIS |
|---|---|---|---|---|---|
| Customer Selected Pizza | ✓ (choose) | ✓ (record) | — | — | — |
| Delivery Availability Determined | — | ✓ (query) | — | ✓ (own) | — |
| Order Submitted | ✓ (submit) | ✓ (accept) | — | — | — |
| Order Confirmation Sent | ✓ (receive) | ✓ (trigger) | — | — | ✓ (send) |

**Core rule:** If an event happens in an external system, it's OUT of our event stream. If we trigger or react to it, we own it from our perspective.

### Step 3: Synonym Review and Glossary Convergence

During discovery, synonyms are clues. Now clarify and converge to preferred terms.

**Pattern:**
- Expert said: "order," "purchase," "transaction" — are these the same?
- Clarify: "Do these mean the same business fact, or different concepts?"
- Converge: "We'll use ORDER as the preferred term. PURCHASE and TRANSACTION are not used in the model."

| Concept | Synonyms Found | Clarification | Preferred Term | Status |
|---|---|---|---|---|
| **Order** | order, purchase, transaction | All mean same thing: customer's request | ORDER | LOCKED |
| **Pizza** | pizza, menu item, dish | "Pizza" = product; "menu item" = system concept | PIZZA | LOCKED |
| **Delivery** | delivery, delivery method, shipment | "Delivery" = method; "shipment" = logistics concept | DELIVERY | LOCKED |
| **Confirmation** | confirmation, acknowledgment, acceptance | All mean same: system accepted order | CONFIRMATION | LOCKED |

**Application:** For each synonym pair, ask: "Same concept or different?" If same, converge to preferred term. If different, both are kept with distinct definitions.

### Step 4: Validate Completeness

Checklist:
- ✅ Happy path is complete (start → end, no gaps)
- ✅ Exception paths cover likely failures
- ✅ All events have clear actors
- ✅ All external systems documented
- ✅ Glossary converged (synonyms clarified; preferred terms locked)
- ✅ Boundaries clear (IN scope, OUT scope, ownership)
- ✅ No validation patterns recorded as events
- ✅ No architectural language in event names
- ✅ No UI descriptions in events

### Step 5: Finalize Scope Classification

Review every event's classification. Expert confirms or adjusts:

| Event | Current Classification | Expert Review | Final Classification |
|---|---|---|---|
| Customer Selected Pizza | MVP ✓ | "Yes, required" | MVP ✓ |
| Order Tracking | FUTURE ↓ | "Actually, maybe Phase 1.5" | FUTURE ↓ (note: Phase 1.5 candidate) |
| Allergies | OUT-OF-SCOPE ✗ | "Still too complex" | OUT-OF-SCOPE ✗ |

Ask: "Any reclassifications? Anything marked UNCERTAIN that's now clear?"

### Step 6: Gate New Scope

When expert mentions new feature: "Is that MVP, future, uncertain, or out of scope?" Do NOT silently add scope; record expert's classification.

## Guardrails (Call Utilities)

- **term-consistency-check**: Synonyms found? Ask "same or different?"; record clarification
- **event-shape-check**: Validate all events are past tense, business facts
- **event-modeling-leakage-check**: Reject design questions, architecture language, screens

## Sample Interaction

**You:** "Who are the main actors?"

**Expert:** "Customer, our system, Kitchen and Delivery systems."

**You:** "Ownership: Customer Selected Pizza—who owns that?"

**Expert:** "Customer. We just record it."

**You:** "Recorded: Customer owns the action; Our System owns recording. Now glossary. During discovery, you used 'order' and also 'purchase.' Are these the same thing or different?"

**Expert:** "Same thing. 'Order' is what we call it officially."

**You:** "LOCKED: We use ORDER. 'Purchase' is not used in the model. Anything else? You said 'confirmation' and 'acknowledgment'—same or different?"

**Expert:** "Same. Confirmation is better."

**You:** "LOCKED: CONFIRMATION. Now, let's review classifications. Customer Selected Pizza is MVP?"

**Expert:** "Yes."

**You:** "Order Tracking still FUTURE?"

**Expert:** "Yes, Phase 2."

**You:** "Event stream complete and classified?"

**Expert:** "Yes."

**You:** "Ready for artifact generation."

---

## Consolidation Checkpoint

- Ownership matrix (who participates, who owns each event)
- Glossary (synonyms clarified; preferred terms locked)
- External systems documented (what we query, what they own)
- Event stream validated (complete, clear, no design language)
- Scope classification finalized (MVP / FUTURE / UNCERTAIN / OUT-OF-SCOPE)

## Non-Negotiable Rule

```
RESPONSIBILITY REVIEW CONSOLIDATES DISCOVERY.
IT DOES NOT DESIGN, ARCHITECT, OR INVENT.

✓ Who is involved?
✓ Who owns each event?
✓ Are synonyms the same concept? (Clarify, then converge)
✓ Is the stream complete?
✓ Is scope classification final?

✗ How should we build this?
✗ What technology to use?
✗ What system architecture is right?
✗ New scope without classification
```
