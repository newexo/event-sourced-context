---
name: translation-boundary-mapping-for-event-modeling
description: Use when defining system-to-system integration points - maps each boundary to storming scope boundaries, rejects invented boundaries, enforces explicit data flow and policy grounding, prevents specification deferral
---

# Translation Boundary Mapping for Event Modeling

**Core Principle:** A translation boundary is a system-to-system integration point where one system calls another. Every boundary must map 1:1 to a storming scope boundary (IN/OUT decision). Both systems must be explicitly named in storming scope. Boundaries are **not invented** for "the system would need this" or "seems necessary for integration." Data flow ownership must be explicit. Policies cited must exist in storming. No ambiguous ownership ("could be A or B"), no specification deferral ("we'll clarify in implementation"). Invented boundaries are **rejected immediately**.

## When to Use

After automation modeling (all automations grounded to storming policies/events), when mapping system-to-system integration points. For each boundary, establish explicit source in storming scope boundaries and verify both systems are defined.

**Decision Flowchart:**

```
Should this boundary exist?
  ├─ "Which storming scope boundary defines this?"
  │   ├─ Boundary #X: [IN system] ↔ [OUT system] (explicit): PROCEED
  │   ├─ Boundary vague or invented: REJECT immediately
  │   └─ "System would need to call this": REJECT immediately
  │
  ├─ "Which automation or event triggers this boundary?"
  │   ├─ Automation #X or Event #Y (explicit): PROCEED
  │   ├─ Trigger implicit or assumed: FLAG (don't include)
  │   └─ "Seems like a necessary call": REJECT immediately
  │
  └─ "What data flows out and returns?"
      ├─ Explicit request/response defined: INCLUDE
      ├─ "Could go either way": REJECT (choose one path)
      └─ "We'll figure out in implementation": REJECT
```

## Core Pattern: Scope-First, Explicit-Data, Policy-Grounded Boundary Identification

### Step 1: Lock Storming Scope Boundaries as Source of Truth

Before identifying ANY boundary, extract scope definitions from storming:

```
STORMING SCOPE DEFINITION (LOCKED - immutable source)
─────────────────────────────────────────────────────────────

IN SCOPE (Pizza Ordering System owns):
- Customer interactions (phone input, menu selection, order review, confirmation)
- Order acceptance logic (validation coordination)
- Session state for ordering workflow

OUT OF SCOPE (Other systems own):
- Kitchen System (menu, availability, preparation, cooking time estimates)
- Delivery System (zones, driver assignment, fulfillment, delivery execution)
- Customer Information System (customer PII, contact info, communication channels)
- Payment System (authorization, billing, refunds)
- Notification Service (SMS/email delivery)
```

**Rule:** A boundary exists iff storming defines BOTH systems in scope boundaries. If a system is not mentioned in IN/OUT scope, do NOT invent a boundary to it.

### Step 2: Extract Boundaries From Scope Only (No Invention)

For each OUT-OF-SCOPE system explicitly defined in storming, check: "Does Pizza Ordering System call this system?"

| System | Scope | In Storming? | Storming Mentions Call? | Boundary Status |
|---|---|---|---|---|
| Kitchen | OUT | YES (explicit) | YES (Events #5, #11, #17) | ✓ INCLUDE |
| Delivery | OUT | YES (explicit) | YES (Event #13) | ✓ INCLUDE |
| Customer Info System | OUT | YES (explicit) | YES (Events #2, #17) | ✓ INCLUDE |
| Payment System | OUT | YES (explicit) | VAGUE (implied before acceptance) | ⚠ FLAG: Clarify trigger |
| Notification Service | OUT | YES (explicit) | YES (Event #17 → SMS) | ✓ INCLUDE |
| **Session State** | **UNCLEAR** | **NO EXPLICIT SCOPE DECISION** | Assumed needed | ✗ REJECT: Not in scope |
| **Analytics System** | **NOT MENTIONED** | **NO** | Would be useful | ✗ REJECT: Not in storming |

**Rules:**
- ✓ Boundary exists if: System is OUT-OF-SCOPE in storming AND storming mentions a call to it
- ⚠ Flag if: System is OUT-OF-SCOPE but storming mention is vague/implicit
- ✗ Reject if: System not mentioned in storming scope; "seems necessary for integration"
- ✗ Reject if: System is IN-SCOPE (internal, not boundary)

### Step 3: For Each Boundary, Demand Explicit Trigger and Data Flow (No Ambiguity)

**CRITICAL:** No "could be either path" or "to be determined in implementation."

| Boundary | Trigger Event | Storming Reference | Data Out | Data In | Ownership Clear? | Status |
|---|---|---|---|---|---|---|
| Order-Kitchen | Menu load (Event #5 snapshot) + Confirm Order (Event #17 validation) | Explicit | Ingredient/topping availability query | Availability list, cooking time | YES | ✓ INCLUDE |
| Order-Delivery | Select Delivery (Event #12) + Confirm Order (Event #17 validation) | Explicit | Delivery zone/address validation request | Zone valid, delivery feasible, driver available | YES | ✓ INCLUDE |
| Order-CustInfo | Phone provided (Event #2), Order Accepted (Event #17) | Explicit | Phone number, SMS notification request | Acknowledgment, SMS delivery status | YES | ✓ INCLUDE |
| Order-Payment | Confirm Order (Event #17) — validate before acceptance | VAGUE (implicit) | Payment authorization request, amount | Payment approved/rejected | UNCLEAR | ⚠ FLAG: Storming doesn't describe payment check event |
| Order-Notification | Order Accepted (Event #17 → request SMS) | Explicit but indirect | SMS body, phone number (via CustInfo) | Delivery success/failure | PARTIALLY (routed through CustInfo) | ⚠ FLAG: Clarify if direct or mediated |
| Session-Persistence | **NOT IN STORMING** | **NO SOURCE** | Draft order state | Restored state | **NOT APPLICABLE** | ✗ REJECT: No storming scope boundary |

**Rules:**
- ✓ Data flow explicit if: Request and response clearly defined in storming or event description
- ⚠ Flag if: Storming mentions boundary but data flow unclear (multiple paths possible)
- ✗ Reject if: Data flow "to be determined in implementation"
- ✗ Reject if: Boundary implies system responsibility not described in storming

### Step 4: Reject Confabulated Policies and Invented Specifications

**LOOPHOLE:** Agent in RED test cited "Policy #3" and "Policy #8" that don't exist in storming. Used "(implied)" and "(mentioned in clarifications)" without verifying source.

For each boundary, if a policy is cited, verify it exists in storming:

```
POLICY GROUNDING CHECK
─────────────────────────────────────────────────────────────

Boundary: Order-Kitchen
  Cited Policy: #1 (Accept only after availability confirmed) ✓ VERIFIED IN STORMING
  Cited Policy: #4 (Validate ingredient availability before accepting) ✓ VERIFIED IN STORMING
  Status: ✓ GROUNDED (policies exist, boundaries match)

Boundary: Order-Delivery
  Cited Policy: #5 (Check delivery availability before confirming) ✓ VERIFIED IN STORMING
  Status: ✓ GROUNDED

Boundary: Order-CustInfo
  Cited Policy: #2 (No personal data storage) ✓ VERIFIED IN STORMING
  Cited Policy: "(Policy #8: SMS Notification)" ✗ NOT IN STORMING (CONFABULATED)
  Status: ✗ REJECT confabulated policy reference

Boundary: Order-Payment
  Cited Policy: "(Implicit) Payment must be validated" ✗ NO POLICY OR EVENT DESCRIBES THIS
  Storming says: Payment is OUT-OF-SCOPE; details deferred
  Status: ✗ FLAG/REJECT: No grounding in storming
```

**Rules:**
- ✓ Policy cited if: Exact policy number and text match storming
- ✗ Reject if: Policy uses "(Implied)" language or fabricated number
- ✗ Reject if: Policy "mentioned in clarifications" not in storming artifact
- ✗ Reject if: Boundary justification relies on confabulated policies

### Step 5: Validate Scope Boundaries Match Storming IN/OUT

**LOOPHOLE:** RED test didn't systematically verify each boundary against scope definition. Added Session Management without checking scope.

For each boundary, execute this check:

```
SCOPE VALIDATION (Systematic Check)
─────────────────────────────────────────────────────────────

Template:
  Boundary: [System A] ↔ [System B]
  System A: [IN/OUT/NOT-DEFINED] — storming scope status
  System B: [IN/OUT/NOT-DEFINED] — storming scope status
  ✓ Valid if: [IN] ↔ [OUT] (one side internal, one external)
  ✗ Invalid if: [IN] ↔ [IN] (both internal, no boundary needed)
  ✗ Invalid if: [NOT-DEFINED] ↔ [?] (system not in scope)

Boundary 1: Pizza Ordering ↔ Kitchen
  Pizza Ordering: IN ✓
  Kitchen: OUT ✓
  Result: ✓ VALID BOUNDARY (IN ↔ OUT)

Boundary 2: Pizza Ordering ↔ Delivery
  Pizza Ordering: IN ✓
  Delivery: OUT ✓
  Result: ✓ VALID BOUNDARY

Boundary 3: Pizza Ordering ↔ Customer Info
  Pizza Ordering: IN ✓
  Customer Info: OUT ✓
  Result: ✓ VALID BOUNDARY

Boundary 4: Pizza Ordering ↔ Payment
  Pizza Ordering: IN ✓
  Payment: OUT ✓
  Result: ✓ VALID BOUNDARY (but trigger vague; see Step 3)

Boundary 5: Pizza Ordering ↔ Session State
  Pizza Ordering: IN ✓
  Session State: NOT DEFINED IN STORMING SCOPE ✗
  Result: ✗ INVALID (System not in scope; cannot create boundary)
  Action: REJECT Session State boundary completely

Boundary 6: Pizza Ordering ↔ Analytics
  Pizza Ordering: IN ✓
  Analytics: NOT MENTIONED IN STORMING ✗
  Result: ✗ INVALID (System not defined in scope)
  Action: REJECT completely; "would be useful" is not storming fact
```

**Rules:**
- ✓ Boundary valid if: [IN system] ↔ [OUT system] in storming scope
- ✗ Boundary invalid if: Either system not explicitly in storming scope
- ✗ Reject if: System invented for "system would need this"
- ✗ Reject if: System added without storming scope definition

### Step 6: Flag Ambiguous Boundaries (Don't Include Without Expert Clarification)

Boundaries grounded in scope but with unclear specifications:

```
FLAGGED: "Order-to-Payment" Boundary
  Scope Grounding: ✓ Payment is OUT-OF-SCOPE system
  Trigger Clarity: VAGUE — storming says payment is checked but doesn't describe when/how
  Event Source: NO EXPLICIT EVENT describes payment validation
  Policy Source: NO POLICY describes payment check sequence
  Storming Text: "Payment processing will use external vendor application" (implementation detail, not business fact)
  Questions for Expert:
    1. Does Pizza Ordering System call Payment System before or after Pizza Order Accepted event?
    2. What is the exact trigger (Confirm Order command? Pre-acceptance check?)
    3. If payment fails, which system returns error to customer?
    4. Is payment check part of order acceptance validation, or separate?
  Action: FLAG. Do NOT include boundary until expert clarifies trigger event and policy
  Status: ⚠ BLOCKED

FLAGGED: "Order-to-Notification" Boundary
  Scope Grounding: ✓ Notification Service is OUT-OF-SCOPE system
  Trigger Clarity: Order Accepted (Event #17) clearly triggers SMS ✓
  Data Flow: AMBIGUOUS — "Direct call to Notification Service OR mediated through Customer Info System?"
  Ownership: UNCLEAR — who owns phone number transmission?
  Storming Text: Event #17 says "customer gets SMS" but doesn't specify routing
  Questions for Expert:
    1. Does Pizza Ordering System call Notification Service directly, or through Customer Info System?
    2. Who provides phone number to SMS gateway?
    3. If SMS fails, who handles retry/notification?
  Action: FLAG. Do NOT include boundary until expert clarifies data path (A or B, not both)
  Status: ⚠ BLOCKED
```

**Rules:**
- ⚠ Flag if: Boundary is grounded in scope but specification is ambiguous
- ✗ Do NOT include until: Expert chooses one path and clarifies trigger/policy
- ✗ No "could be either way" boundaries
- ✗ No specification deferral to implementation

## Translation Boundary Inventory Template

After enforcing scope grounding and rejecting invented boundaries:

```
TRANSLATION BOUNDARY INVENTORY (Explicit Source, Scope-Grounded)
─────────────────────────────────────────────────────────────

Boundary: Order-to-Kitchen Integration
  Scope Grounding: Pizza Ordering (IN) ↔ Kitchen (OUT)
  Trigger Events: Event #5 (availability snapshot), Event #17 (order acceptance validation)
  Data Out: Ingredient/topping availability query, cooking capacity check, estimated time query
  Data In: Availability list for each ingredient/topping, kitchen capacity status, estimated cooking time
  Ownership: ✓ CLEAR (Pizza Ordering queries; Kitchen responds; Pizza Ordering validates selection)
  Policies: Policy #1 (accept after availability confirmed), Policy #4 (validate before accepting)
  Status: ✓ GROUNDED (explicit scope, explicit trigger events, explicit data flow, policies verified)

Boundary: Order-to-Delivery Integration
  Scope Grounding: Pizza Ordering (IN) ↔ Delivery (OUT)
  Trigger Events: Event #12 (Pickup or Delivery selected), Event #17 (order acceptance validation)
  Data Out: Customer delivery address (if delivery selected), delivery zone request, driver availability query
  Data In: Zone validation (valid/invalid), feasibility status (can deliver or cannot), driver assignment acknowledgment
  Ownership: ✓ CLEAR (Pizza Ordering requests; Delivery responds; Pizza Ordering validates before acceptance)
  Policies: Policy #5 (check delivery availability before confirming delivery)
  Status: ✓ GROUNDED (explicit scope, explicit triggers, explicit data flow, policy verified)

Boundary: Order-to-Customer-Information Integration
  Scope Grounding: Pizza Ordering (IN) ↔ Customer Information System (OUT)
  Trigger Events: Event #2 (phone provided), Event #17 (order accepted, SMS request)
  Data Out: Phone number (for SMS notification), order confirmation details, order ID
  Data In: SMS delivery acknowledgment (success/failure)
  Ownership: ✓ CLEAR (Pizza Ordering forwards phone to CustInfo; CustInfo routes to SMS gateway)
  Policies: Policy #2 (no personal data storage in Pizza Ordering; CustInfo owns phone securely)
  Status: ✓ GROUNDED (explicit scope, explicit triggers, explicit data flow, policies verified)

Boundary: Order-to-Payment Integration
  Scope Grounding: Pizza Ordering (IN) ↔ Payment System (OUT)
  Trigger Event: FLAGGED — storming implies payment check before acceptance but doesn't specify when/how
  Data Out: Payment authorization request, order amount, customer payment details (if collected)
  Data In: Payment success/failure
  Ownership: FLAGGED — unclear if Pizza Ordering calls Payment directly or Payment System is invoked separately
  Policies: NO EXPLICIT POLICY describes payment validation (Storming says "out of scope" but implies check is needed)
  Questions Flagged:
    - What event triggers payment validation relative to Pizza Order Accepted?
    - Who calls Payment System—Pizza Ordering or external coordinator?
    - If payment fails, what is order state (rejected, pending, failed)?
  Status: ⚠ FLAGGED (scope grounded, trigger unclear, policy absent, ownership ambiguous)
  Action: Do NOT include boundary until expert clarifies trigger event and payment validation policy

Boundary: Order-to-Notification Service
  Scope Grounding: Pizza Ordering (IN) ↔ Notification Service (OUT, potentially via Customer Information System)
  Trigger Event: Event #17 (Pizza Order Accepted → SMS notification requested)
  Data Out: SMS body with order confirmation, recipient phone number
  Data In: Delivery success/failure acknowledgment
  Ownership: FLAGGED — unclear if direct call or mediated through Customer Information System
  Data Path Options: 
    - Option A: Pizza Ordering → Notification Service (direct SMS call)
    - Option B: Pizza Ordering → Customer Information System → Notification Service (mediated)
  Storming Source: Event #17 says "customer gets SMS" but doesn't specify routing
  Questions Flagged:
    1. Which data path (A or B)? Storming must define one.
    2. Who provides phone number to SMS gateway?
    3. If SMS fails, is order still accepted?
  Status: ⚠ FLAGGED (scope grounded, trigger clear, but data path ambiguous)
  Action: Do NOT include boundary until expert chooses path and clarifies SMS ownership

REJECTED BOUNDARIES:
  ✗ Session/State Persistence
    Reason: Session State not defined in storming scope boundaries
    Status: NOT IN SCOPE
    
  ✗ Analytics Integration
    Reason: Analytics not mentioned in storming scope; invented as "would be useful"
    Status: NOT IN STORMING; REJECTED IMMEDIATELY
    
  ✗ Kitchen Capacity Pre-Check (Policy #3)
    Reason: "Policy #3" does not exist in storming; agent confabulated policy number
    Status: CONFABULATED; REJECTED

BLOCKED BOUNDARIES (Expert clarification required):
  ⚠ Order-to-Payment: Trigger event and payment validation policy unclear
  ⚠ Order-to-Notification: Data path (direct or mediated) ambiguous; choose one
```

## Translation Boundary Checkpoint (Explicit Scope, Invented Boundaries Rejected)

Before proceeding to artifact generation:

- ✅ Every boundary maps to explicit storming scope boundary (IN/OUT decision)
- ✅ No boundary is invented for "system would need this" or "seems necessary"
- ✅ Both systems in each boundary are explicitly named in storming scope
- ✅ Boundary triggers are explicit (storming events or automations)
- ✅ Data flow (request/response) is explicit; no ambiguous "could be A or B" paths
- ✅ Policies cited are verified to exist in storming (not confabulated)
- ✅ Ambiguous boundaries are flagged with specific expert questions
- ✅ Out-of-scope or invented boundaries are rejected
- ✅ Scope validation systematically applied to each boundary
- ✅ Expert has clarified all flagged boundaries OR confirmed they are out of scope
- ✅ Authority log updated with scope source and trigger events for each boundary

**Blocking Check:** If any boundary is flagged as "trigger unclear" or "data path ambiguous," DO NOT proceed to artifact generation. Expert must clarify first.

**Declaration (if unblocked):** "Translation boundaries modeled and locked to storming scope. Every boundary maps to explicit IN/OUT scope decision. No invented boundaries. All trigger events and data flows are explicit. Flagged ambiguities have been clarified by expert. Proceeding to [Phase 6: event-modeling-artifact-generation]."

## Guardrails (Call Utilities)

- **source-grounding-check**: Every boundary must map to storming scope; no invented systems
- **gap-detection-check**: Flag boundaries with ambiguous triggers or unclear data paths
- **boundary-violation-check**: Reject boundaries where systems not in storming scope
- **authority-log-update**: Record scope source, trigger events, and data flow for each boundary

## Non-Negotiable Rules

```
1. EVERY BOUNDARY MUST ANSWER: "WHICH STORMING SCOPE BOUNDARY DEFINES THIS?"

   ✓ Boundary exists if: Storming defines [IN system] ↔ [OUT system] AND mentions call
   ✗ Boundary exists if: "System would need to call this" (reject immediately)
   ✗ Boundary exists if: System not defined in storming scope

2. BOTH SYSTEMS MUST BE EXPLICITLY IN STORMING SCOPE.

   ✓ Valid if: Both systems named in storming IN/OUT definitions
   ✗ Invalid if: System invented or not mentioned in scope
   ✗ Invalid if: System is internal (IN ↔ IN, not a boundary)

3. EVERY BOUNDARY MUST HAVE EXPLICIT TRIGGER AND DATA FLOW.

   ✓ Trigger explicit if: Storming event or automation describes when call occurs
   ✓ Data flow explicit if: Request and response clearly defined
   ⚠ Flag if: Trigger implied or multiple data paths possible ("could be A or B")
   ✗ Reject if: "We'll clarify in implementation"

4. POLICIES CITED MUST EXIST IN STORMING.

   ✓ Policy if: Exact policy from storming (e.g., "Policy #1")
   ✗ Policy if: Confabulated (e.g., "Policy #8" not in storming)
   ✗ Policy if: "(Implied)" or "(Mentioned in clarifications)"

5. INVENTED BOUNDARIES ARE REJECTED IMMEDIATELY.

   No "seems necessary for integration."
   No "analytics would be useful."
   No "session state management seems obvious."
   
   Boundary exists iff both systems are IN storming scope AND storming mentions call.
```
