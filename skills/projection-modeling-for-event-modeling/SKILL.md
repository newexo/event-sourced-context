---
name: projection-modeling-for-event-modeling
description: Use when elaborating event storming into read models - maps each field to explicit storming source, blocks implicit/speculative fields, enforces PII boundary upfront, prevents fields implying unstated business rules
---

# Projection Modeling for Event Modeling

**Core Principle:** A projection (read model) is built from explicit storming facts only. Every field must derive from: (a) a storming event that provides the data, (b) a storming policy that requires the field, or (c) an explicit, confirmed business requirement. Fields that are "implicit," "obvious," or "commonly needed" are **rejected immediately**. PII boundary is **enforced upfront without deferral**. Gaps are flagged and require expert resolution before proceeding.

## When to Use

After command modeling (all flagged commands clarified), when designing read models for each bounded context. For each context, model exactly which fields are needed and require explicit sourcing for each.

**Decision Flowchart:**

```
Should this field exist in the projection?
  ├─ "Which storming event EXPLICITLY provides this data?"
  │   ├─ Event #X provides it: INCLUDE with source
  │   ├─ Implicit in event (e.g., timestamp "implied" in event): FLAG (see below)
  │   └─ NO EVENT provides it: Continue to next check
  │
  ├─ "Which storming POLICY requires this field?"
  │   ├─ Policy #X requires it: INCLUDE with source
  │   ├─ Policy mentions it but doesn't specify requirement: FLAG
  │   └─ NO POLICY requires it: Continue
  │
  ├─ "Is this an explicit business requirement confirmed by expert?"
  │   ├─ Expert confirmed in intake/screen/command phases: INCLUDE
  │   └─ "Seems like it would be needed": REJECT immediately
  │
  └─ PII Boundary Check (MANDATORY):
      ├─ Stores customer contact (name, email, phone, address): REJECT (Policy #2)
      ├─ Stores customer ID linked to personal data: REJECT (Policy #2)
      ├─ Field seems to require PII lookup: FLAG for expert decision on alternative
      └─ Token/reference to customer for business-critical link: OK if expert approved
```

## Core Pattern: Explicit Sourcing, PII Enforcement, Implicit Field Rejection

### Step 1: Enforce "Explicit Source" Standard (Not "Implicit")

**CRITICAL DISTINCTION FROM GREEN TESTING LOOPHOLE:**
- "Mentioned in storming" ≠ "Explicitly provides data"
- "Implied by event" ≠ "Requires explicit storage"
- "Obviously needed" ≠ "Grounded in storming"

For each field, demand explicit source:

| Projection Field | Mentioned in Storming? | Explicitly Sourced? | Storage Justified? | Action |
|---|---|---|---|---|
| orderId | YES (Event #17) | YES (Event assigns ID) | Event #17 requires tracking | ✓ INCLUDE |
| orderItems[] | YES (Events #6–10) | YES (Each event provides selection) | Customer created order | ✓ INCLUDE |
| estimatedCookingTime | YES (Event #11) | YES (Kitchen provides) | Kitchen states estimate | ✓ INCLUDE |
| fulfillmentType | YES (Event #12) | YES (Customer selects) | Customer chooses pickup/delivery | ✓ INCLUDE |
| **createdAt / Timestamp** | IMPLICIT (in event sequence) | **NO EXPLICIT EVENT** | "System obviously tracks time" | ⚠ FLAG or ✗ REJECT |
| **status / orderState** | IMPLICIT (events describe flow) | **NO EXPLICIT POLICY** | "State machine is obvious" | ⚠ FLAG or ✗ REJECT |
| **price / totalCost** | MENTIONED (Event #10 narrative) | **NO OWNERSHIP STATED** | "Order has a cost" | ⚠ FLAG: who calculates? |
| **customerHistory / pastOrders** | NOT MENTIONED | **VIOLATES Policy #2** | Policy forbids PII storage | ✗ REJECT immediately |
| **ingredientQuantityUsed** | NOT MENTIONED | **NO SOURCE** | "Inventory tracking seems useful" | ✗ REJECT immediately |

**Rule:** If field is not EXPLICITLY sourced to an event that provides it (or policy that requires it), it is either FLAGGED or REJECTED. No "implicit in storming" acceptance.

### Step 2: Reject Implicit/Speculative Fields (Loopholes From GREEN)

**Implicit Timestamps (GREEN Testing Loophole):**

```
REJECTED: "createdAt" / "receivedAt" / "updatedAt" fields
Reason: Event #17 (Pizza Order Accepted) implies ordering happens at a time,
        but storming does NOT explicitly state that timestamps are recorded.
        
        Absence of timestamp policy means:
        - No SLA or timing requirement stated
        - No audit trail explicitly required
        - No queue management timing mentioned
        
Loophole closed: "Implicit in order creation" is NOT grounds for field inclusion
        
Action: REJECT. If expert needs timestamps for SLA/audit/queue, that becomes
        an explicit requirement (ask: "What is your timing requirement?")
        
Exception: If expert states timing requirement explicitly, THEN include
        (but state this requirement, don't assume it)
```

```
REJECTED: "status" / "currentState" / "workflowState" fields (unless explicitly required)
Reason: Storming events describe transitions (accepted, confirmed, etc.)
        but do NOT define a state machine with explicit state enum.
        
        Absence of state policy means:
        - No state labels defined in storming
        - No state transitions specified
        - No business meaning for states unclear
        
Loophole closed: "Event sequence implies states" is NOT grounds for synthesizing state machine
        
Action: REJECT state fields if no explicit policy defines them.
        If expert needs state tracking, ask: "Which states matter to your business?
        What are the transitions?" (Storming must cover this, not implementation assumes)
        
Exception: If expert confirms state machine in intake/screening, THEN include
        (but this must be explicit requirement, not inferred)
```

**Speculative Inventory/Tracking Fields:**

```
REJECTED: "ingredientQuantityUsed" / "ingredientTracking" fields
Reason: Storming mentions Kitchen "confirms availability" and "marks unavailable"
        but does NOT describe per-order ingredient consumption tracking.
        
        Assumption: "Production system tracks ingredient usage for inventory"
        Storming fact: Kitchen reports availability, not consumption per order
        
Loophole closed: "Seems useful for inventory integration" is NOT grounds for inclusion
        
Action: REJECT. If Kitchen needs per-order ingredient tracking, expert must
        state that as explicit requirement in storming (it's a policy, not an assumption).
```

### Step 3: Enforce PII Boundary UPFRONT (Not Deferred)

**Policy #2: No Personal Data Storage**

Any field storing customer contact or identity is **REJECTED IMMEDIATELY** without deferral:

```
REJECTED: "customerId" / "customerName" / "customerEmail" / "customerPhone" / "customerAddress"
Reason: Policy #2 EXPLICITLY forbids Pizza Ordering System from storing personal data
Policy #2 is non-negotiable; violation requires AMENDING policy, not deferring decision
Action: REJECT all customer PII fields upfront
        If expert asks for exception, response is: "Policy #2 forbids this.
        To include this field, we must amend Policy #2 first."

REJECTED: "customerHistory" / "pastOrders" / "loyaltyStatus"
Reason: Policy #2 forbids personal data access/storage
Action: REJECT. No exceptions, no workarounds, no tokens as substitutes.

FLAGGED: "phoneNumber" (customer contact for order confirmation)
Reason: Field stores customer contact information → Appears to violate Policy #2
BUT: Business case might exist (e.g., SMS confirmation requires number)
Action: DO NOT INCLUDE until expert clarifies:
        1. Is phone number truly needed? (Expert confirms requirement)
        2. WHO stores it? (If Pizza Ordering System, Policy #2 amendment required)
        3. If Kitchen needs phone (unlikely), WHO provides it? (Must come from CIS, not Pizza Ordering)
        
        If expert confirms business need:
        - Phone must be reference/token only, not stored by Pizza Ordering
        - OR Policy #2 is amended to allow exception

FLAGGED: "deliveryAddress" (for delivery orders)
Reason: Field stores customer location → Violates Policy #2 unless special circumstances
Scope question: Storming says Pizza Ordering "does not store personal data"
               but Delivery System needs address to deliver
Action: DO NOT INCLUDE until expert clarifies:
        1. Who collects address? (Customer in delivery zone check, but doesn't store)
        2. Who stores address? (Delivery System, CIS, or temporary in Pizza Ordering?)
        3. Does address flow to Kitchen? (If yes, via whom to avoid PII transfer?)
        
        If expert needs address in projection:
        - Must clarify data ownership model
        - Likely violates Policy #2 unless exception amended
```

### Step 4: Identify and Resolve Flagged Gaps

For each flagged field, explicitly resolve with expert before inclusion:

```
FLAGGED FIELDS (Require Expert Clarification Before Inclusion)
─────────────────────────────────────────────────────────────

Field: estimatedReadyTime / estimatedCookingTime
  Storming Source: Event #11 (Kitchen provides estimate)
  Storage Question: Does Kitchen projection STORE this, or CALCULATE on-demand?
  Storming Clarity: LOW (Event says "provided" but not persistence model)
  Questions for Expert:
    1. Should projection include this as persistent field, or lookup on-demand?
    2. If persistent, how often is it updated? (Once at order acceptance, or continuously?)
    3. If it becomes stale (Kitchen delayed), how is staleness handled?
  Action: Flag. Await expert response before including field.

Field: price / totalCost
  Storming Source: Mentioned in Event #10 narrative (review includes price)
  Calculation Ownership: UNCLEAR (No policy states who calculates)
  Storming Clarity: LOW (Price mentioned as displayed, not calculated)
  Questions for Expert:
    1. Who calculates order price? (Pizza Ordering System, Kitchen, external service?)
    2. Should projection store price or look it up from pricing service?
    3. If Pizza Ordering calculates, what's the pricing rule? (Not in storming)
  Action: Flag. Await expert response. If expert says "calculation is complex,
          we'll determine in design phase"—this is a gap. Don't include field until rule is explicit.

Field: fulfillmentLocation / deliveryAddress
  Storming Source: Event #13 (Delivery Availability Confirmed, implies address)
  PII Boundary: POLICY #2 violation risk (address = personal data)
  Storming Clarity: VERY LOW (Data flow not described; Policy #2 scope unclear)
  Questions for Expert:
    1. Who collects delivery address? (Pizza Ordering, Customer, Delivery System?)
    2. Who stores it? (If Pizza Ordering stores, violates Policy #2)
    3. How does Kitchen receive address without Pizza Ordering storing it?
    4. Does Policy #2 have exception for delivery address, or must data flow bypass Pizza Ordering?
  Action: Flag. Await expert response. Likely a major data architecture decision.
          Do NOT include field until expert clarifies ownership and Policy #2 compliance.

Field: orderStatus / currentState
  Storming Source: Implicit in event sequence; NO explicit state machine
  Business Requirement: UNCLEAR (Storming says scope excludes Kitchen states)
  Storming Clarity: LOW (Events describe flow, not state labels)
  Questions for Expert:
    1. What states matter to Pizza Ordering System? (Accepted, confirmed, ready, delivered?)
    2. What events trigger state transitions? (Are these in storming or additional?)
    3. Is this state tracking for Pizza Ordering System only, or shared across systems?
  Action: Flag. Await expert response. If expert needs states, storming must cover them.
          Do NOT synthesize state machine from event sequence.

Field: createdAt / timestamp fields
  Storming Source: Implicit in order creation; NO explicit policy
  Business Requirement: UNCLEAR (No SLA, timing, or audit requirement stated)
  Storming Clarity: VERY LOW (Events have sequence but no timing semantics)
  Questions for Expert:
    1. What timing information matters? (Creation, acceptance, ready, delivery?)
    2. Is this for SLA tracking, audit trail, or queue management?
    3. Should projection store timestamps, or use event log for audit?
  Action: Flag. Await expert response. If timing matters, that's a policy.
          Do NOT assume timestamps are stored.
```

## Projection Inventory Template

After enforcing explicit sourcing and PII boundary:

```
PROJECTION INVENTORY (Explicit Source Only, PII Enforced)
─────────────────────────────────────────────────────────────

Projection: ORDER (Pizza Ordering System)

INCLUDED FIELDS (Explicit Source, Grounded):
  ✓ orderId
    Event Source: Event #17 (Pizza Order Accepted) assigns ID
    Ownership: ✓ CLEAR (system requirement)
    
  ✓ orderItems[]
    Event Sources: Events #6–10 (Customer selections)
    Ownership: ✓ CLEAR (customer created)
    
  ✓ fulfillmentType
    Event Source: Event #12 (Pickup or Delivery Selected)
    Ownership: ✓ CLEAR (customer chose)
    
  ✓ estimatedCookingTime (read-only from Kitchen)
    Event Source: Event #11 (Kitchen provides)
    Ownership: ✓ CLEAR (Kitchen owns; Ordering displays)
    Note: Read-only reference; NOT calculated by Pizza Ordering

FLAGGED FIELDS (Await Expert Clarification):
  ⚠ price / totalCost
    Event mentioned but ownership unclear
    Expert must define: Who calculates? What's the rule?
    
  ⚠ createdAt / timestamps
    Implicit in order, but no explicit policy
    Expert must confirm: Is timing a business requirement? (SLA? audit? queue?)
    
  ⚠ fulfillmentLocation / deliveryAddress
    Implied by Event #13 but violates Policy #2 risk
    Expert must clarify: Data ownership model under Policy #2?
    
  ⚠ phoneNumber (if needed for confirmation)
    Event #2 provides number, but storage model unclear
    Expert must clarify: Transient or persistent? Who stores?

REJECTED FIELDS:
  ✗ customerId / customerName / customerEmail / customerHistory
    Reason: Policy #2 forbids PII storage
    
  ✗ ingredientQuantityUsed
    Reason: Storming doesn't describe per-order tracking
    
  ✗ status / orderState (unless expert confirms state machine)
    Reason: No explicit state policy in storming
    
  ✗ pastOrders / loyaltyStatus / preferredCrust
    Reason: Policy #2 forbids personal data access

Projection: ACTIVE_ORDERS (Kitchen System, OUT-OF-SCOPE)

Note: Kitchen System is OUT-OF-SCOPE for Pizza Ordering application.
      Kitchen owns its own projections.
      
This document does NOT design Kitchen System projections.
Instead: Kitchen System receives order data from Pizza Ordering via integration boundary.
Kitchen integration: [Defined in translation-boundaries phase]
```

## Projection Checkpoint (Strict Sourcing + PII Enforced)

Before proceeding to automation modeling:

- ✅ Every field is explicitly sourced to storming event or policy
- ✅ No field is "implicit," "obvious," or "commonly needed" without explicit source
- ✅ Implicit timestamps are rejected (unless explicit timing policy exists)
- ✅ Implicit state fields are rejected (unless explicit state machine policy exists)
- ✅ PII boundary is enforced upfront; all Policy #2 violations are rejected
- ✅ Flagged fields require expert clarification and sign-off before implementation
- ✅ Out-of-scope fields are rejected
- ✅ Authority log updated with explicit sources and PII checks

**Blocking Check:** If any field is flagged as "data ownership unclear" or "Policy #2 violation," DO NOT proceed to automation. Expert must resolve first.

**Declaration (if unblocked):** "Projections modeled and locked to storming. Every field is explicitly sourced. PII boundary enforced. Flagged ambiguities have been clarified by expert. Proceeding to [Phase 4: automation-and-side-effects]."

## Guardrails (Call Utilities)

- **source-grounding-check**: Every field must map to explicit event or policy; no implicit acceptance
- **gap-detection-check**: Flag fields with unclear storage model, calculation ownership, or timing requirements
- **boundary-violation-check**: Reject PII fields immediately; no deferral
- **authority-log-update**: Record explicit source for every field and PII compliance decision

## Non-Negotiable Rules

```
1. EVERY PROJECTION FIELD MUST ANSWER: "WHICH STORMING EVENT OR POLICY EXPLICITLY PROVIDES THIS?"

   ✓ Field included if: Event #X provides it or Policy #Y requires it (explicit)
   ⚠ Field flagged if: Mentioned/implied but unclear ownership (expert clarifies before inclusion)
   ✗ Field rejected if: No storming source; "seems useful"; "obviously needed"

2. "IMPLIED IN STORMING" ≠ "SHOULD BE STORED".

   ✗ Timestamps assumed "obviously stored" → REJECT (unless explicit policy)
   ✗ Status states inferred from events → REJECT (unless explicit state machine)
   ✗ Inventory tracking "seems useful" → REJECT (unless expert states requirement)

3. PII BOUNDARY IS ENFORCED UPFRONT, NO EXCEPTIONS WITHOUT POLICY AMENDMENT.

   Policy #2: No customer personal data storage.
   ✗ Reject all customer contact/identity fields immediately
   ⚠ Flag fields with PII risk (phone, address); expert decides exception or alternative
   ✓ Token/reference OK if expert approves and complies with Policy #2

4. FLAGGED FIELDS BLOCK IMPLEMENTATION.

   If field ownership is unclear (price calculation, address storage, timestamps):
   ✗ Do NOT include field and proceed to next phase
   ✓ FLAG with specific expert question
   ✓ Expert must clarify and sign off before implementation

5. SPECULATIVE FIELDS ARE REJECTED IMMEDIATELY.

   No "we'll add this for future scalability."
   No "this field might be useful later."
   Only explicit storming requirements.
```
