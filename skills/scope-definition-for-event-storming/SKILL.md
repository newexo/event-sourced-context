---
name: scope-definition-for-event-storming
description: Use when establishing initial event storming boundaries - negotiates starting IN/OUT understanding, rejects e-commerce assumptions, acknowledges scope will grow, sets expectations for MVP prioritization
---

# Scope Definition for Event Storming

**Core Principle:** Scope definition establishes *initial understanding* of domain boundaries. Early boundaries are fuzzy and will sharpen as you discover events. Expert answers should be binary (IN/OUT, YES/NO). Scope growth is normal; moderator's job is to prioritize ruthlessly for MVP vs. future work.

## When to Use

After product orientation (or when sufficient context exists). Establish where the domain *initially* starts, where it ends, what systems you know are involved, and set expectations that scope will grow with understanding.

**Context Check (Before Starting):**
If you cannot answer these without inventing assumptions, return to product-orientation:
- Who uses this product?
- What domain process will the session examine?
- What outcome marks success?
- What surrounding activities might exist?

If any are unclear, ask expert for an orientation brief before formal scoping.

## Core Pattern: Three-Step Scope Negotiation

### Step 1: Story Boundary (Opening and Closing)

Ask expert to define temporal and causal boundaries—initial understanding only.

| Question | Why | Example |
|---|---|---|
| "What marks the *beginning*?" | Opens domain | "Customer opens website" |
| "What marks the *end*?" | Closes domain | "Customer receives confirmation SMS" |
| "Steps *before* the beginning?" | Tests upstream | "Payment after, not before — out of scope" |
| "Steps *after* the ending?" | Tests downstream | "Kitchen operations start after — out of scope" |

**Application:** Do NOT accept vague answers. Push: "That's the goal. Where exactly does the *process* start?" Record the expert's initial understanding; acknowledge this will clarify as you discover events.

### Step 2: Adjacent Systems—Binary IN/OUT

Ask expert to explicitly accept or reject each system—understanding may evolve:

| System | Test Question | Recording |
|---|---|---|
| Payment | "Does this system process payments, or does another?" | OUT (for now) / IN / FUTURE? |
| Inventory | "Does this system manage stock, or does another?" | OUT (Kitchen owns) |
| Fulfillment | "Does this system schedule production?" | OUT (Kitchen owns) |
| Delivery | "Does this system route deliveries?" | OUT (Delivery System owns) |
| Customer Data | "Does this system store personal data?" | OUT (CIS owns) |

**Application:** Binary only. No "probably" or "maybe." Record answers; expect scope to grow as details emerge. When expert is unsure, note: "UNCERTAIN—may clarify during discovery."

### Step 3: Integration Points (Queries, Triggers, Data Flows)

For each known external system, ask:

| Question | Pizza Example |
|---|---|
| "Do you need to *request* anything from [System]?" | Web app checks Kitchen capacity |
| "Do you need to *send* anything to [System]?" | Web app sends order to Kitchen |
| "Does [System] need to tell you anything?" | Kitchen returns capacity status |

Record dependencies and integration patterns explicitly. These may expand.

## Initial Scope Artifact

```
INITIAL UNDERSTANDING (Phase 1 Snapshot)
─────────────────────────────────────────────────────────────
Process flow: Customer → website → menu selection → delivery check → confirmation
Known systems: Kitchen, Delivery, CIS
Expected growth: Yes; more details will emerge during discovery

KNOWN OUT OF SCOPE (Phase 1)
─────────────────────────────────────────────────────────────
Payment processing (happens on delivery)
Kitchen operations (owned by Kitchen System)
Delivery execution (owned by Delivery System)
PII storage (owned by CIS)

KNOWN DEPENDENCIES
─────────────────────────────────────────────────────────────
Kitchen System: We query capacity; they own production
Delivery System: We query availability; they own routing
CIS: We trigger SMS; they own delivery
```

## Guardrails (Call Utilities)

- **assumption-check**: Flag vague answers; demand binary yes/no.
- **term-consistency-check**: Synonyms appearing (order/purchase/transaction)? Lock ONE term.

## Sample Interaction

**You:** "Where does the process start?"

**Expert:** "When the customer opens the website."

**You:** "Where does it end?"

**Expert:** "When they get the confirmation message."

**You:** "Anything before the website?"

**Expert:** "No."

**You:** "Anything after confirmation?"

**Expert:** "The kitchen starts preparing. And later, delivery happens."

**You:** "Kitchen prep and delivery are downstream. For this session, we're stopping at confirmation. Later, if scope expands, we'll decide: MVP or future work. Does *this system* handle payments?"

**Expert:** "No, that's on delivery."

**You:** "OUT: Payment. Recorded. Inventory?"

**Expert:** "Kitchen tracks it."

**You:** "OUT: Inventory—Kitchen owns. Customer data?"

**Expert:** "CIS stores it."

**You:** "OUT: Data storage—CIS owns. As we discover events, we'll ask: MVP or future? This keeps v1 focused while capturing the big picture."

**Expert:** "Got it."

---

## Scope Checkpoint

- ✅ Starting and ending events named explicitly
- ✅ Adjacent systems tested (IN/OUT; no vague answers)
- ✅ Known OUT systems recorded with reasons
- ✅ Integration points documented
- ✅ Expectations set: "Scope will grow; we'll prioritize MVP"
- ✅ Expert confirms initial understanding

**Declaration:** "Scope is now *understood*. As we discover more, we'll mark each event as MVP or future work. That keeps v1 focused."

## Handoff to Event Discovery

Scope definition produces:
- ✓ Starting and ending events (named in business language)
- ✓ Adjacent systems classified IN / OUT / UNCERTAIN
- ✓ Integration points (what we query, send, receive)
- ✓ Expectations set: scope will grow during discovery

Scope definition does NOT produce:
- ✗ MVP behavioral decisions ("hidden rolls should be invisible")
- ✗ Phase 2 assignments for behaviors not yet expressed as events
- ✗ Command names, payload shapes, audit metadata
- ✗ Visibility rules, audience policies, or read-access decisions

**If the expert volunteers detailed behavioral answers during scope** (e.g., "hidden DM-only rolls should be invisible to players; reveals come later; audit record exists"), do NOT extract design rules from them. Acknowledge the statement, note that those details belong in event discovery, and proceed to close scope by confirming boundaries.

Then hand off to event-discovery-for-event-storming, where the behavioral statement gets re-examined as candidate events.

## Non-Negotiable Rule

```
SCOPE DEFINITION ESTABLISHES INITIAL UNDERSTANDING.

✓ Ask binary questions (IN or OUT, yes or no)
✓ Record initial understanding
✓ Document known dependencies
✓ Set expectations: scope will grow; we'll prioritize
✓ Acknowledge fuzzy boundaries will sharpen

✗ Accept vague answers ("maybe," "probably")
✗ Assume e-commerce conventions; demand expert confirmation
✗ Freeze scope (it will grow; manage via prioritization)
✗ Recommend MVP behavior (only ask about IN/OUT boundary)
✗ Discuss screens, commands, handlers, payloads, schemas, audit fields
✗ Carry design-flavored expert statements forward as implementation decisions
   (rephrase them as candidate events; that's event discovery's job)
```
