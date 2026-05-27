---
name: command-modeling-for-event-modeling
description: Use when elaborating storming events into commands - maps each command to storming event(s), blocks commands without explicit trigger events, rejects commands with unclear parameters, prevents parameter and validation invention
---

# Command Modeling for Event Modeling

**Core Principle:** A command is an instruction to the system that triggers one or more storming events. Every command must map 1:1 or N:1 to explicit storming events. Command parameters and validation rules must derive from storming events, policies, or expert-confirmed requirements—not from implementation assumptions. Ambiguous commands block progression. Invented commands are rejected immediately.

## When to Use

After screen modeling (all flagged screen fields clarified by expert), when identifying commands that trigger storming events. For each action and system-initiated trigger, map it to a storming event. If no event matches, reject immediately—do not proceed.

**Decision Flowchart:**

```
Should this command exist?
  ├─ "Which storming event(s) does this command trigger?"
  │   ├─ Event #X (explicit in storming): PROCEED
  │   ├─ Multiple events from branching (happy path splits): PROCEED with all
  │   └─ "System would need this": REJECT immediately
  │
  └─ Command parameters clear?
      ├─ Storming describes each parameter: INCLUDE
      ├─ Storming implies parameter (e.g., Event #2 implies phone input): FLAG ownership
      └─ "Implementation would need this": REJECT immediately
```

## Core Pattern: Event-First, Parameter-Rigid Command Identification

### Step 1: Extract Triggers From Storming Events

Every event is caused by something. Extract ALL triggers from storming:

| Event | Cause/Trigger | Actor | Storming Reference | Command Name | Status |
|---|---|---|---|---|---|
| Event #2: Customer Provided Phone | Customer enters phone | Customer | Explicit | `SubmitPhoneNumber` | ✓ |
| Event #3: Customer Selects Pizza | Customer chooses menu | Customer | Explicit | `SelectPizza` | ✓ |
| Event #6: Crust Selected | Customer picks crust | Customer | Explicit | `SelectCrust` | ✓ |
| Event #10: Customer Reviews Order | Customer action | Customer | Explicit | `ReviewOrder` | ✓ |
| Event #17: Pizza Order Accepted | System validates & accepts | System | Implicit; which system? | `AcceptOrder` | ⚠ FLAG: Who triggers acceptance? |
| **Event ???: Retry Order** | **Invented; not in storming** | **Customer** | **None** | **REJECT** | ✗ |
| **"Handle Kitchen Unavailable"** | **No triggering event** | **System** | **Policy #7 vague** | **REJECT** | ✗ |

**Rule:** Every command must map to at least one explicit storming event. If no event exists, reject immediately. Do NOT invent events to justify command.

### Step 2: Enforce Parameter and Validation Ownership (Not Assumptions)

For each command, extract parameters FROM storming only:

**Parameter Sourcing (Strict):**
- **From Screen Input:** What does storming say screen collects?
- **From Prior Event Data:** What information is already available?
- **From Policy:** What does storming policy require?
- **NOT from:** "Implementation would need this," "seems necessary," "common practice"

| Command | Parameter | Source | Ownership | Validation Rule | Grounded |
|---|---|---|---|---|---|
| SubmitPhoneNumber | phone: string | Screen input (Event #2) | Explicit | Format validation (Event #2 mentions) | ✓ |
| SelectCrust | crust_type: enum | Event #5 (Kitchen provides options) | Kitchen owns options; Ordering validates selection | Must be in available list (Policy #4) | ✓ |
| SelectTopping | topping: string | Event #8 (Kitchen provides options) | Kitchen owns options; Ordering validates | Must be in available list (Policy #4) | ✓ |
| ReviewOrder | order_id: ref | Implicit (order exists from prior selections) | UNCLEAR—where does order ID come from? | **Not specified** | ⚠ FLAG |
| **SelectDeliveryAddress** | **address: string** | **Event #13 mentions validation** | **WHO COLLECTS? Storming unclear** | **HOW TO VALIDATE? Storming unclear** | ⚠ FLAG: ownership + validation |
| **AcceptOrder** | **order_id: ref** | **Event #17 triggered by what?** | **WHO triggers—customer or system?** | **WHAT VALIDATES BEFORE ACCEPTANCE?** | ⚠ FLAG: Who triggers, what checks |
| **RetryOrder** | **order_ref** | **NO STORMING EVENT** | **Not in storming** | **Not specified** | ✗ REJECT |

**Rules for Parameters:**
- ✓ Parameter exists if: Storming describes this input or prior event provides data
- ✓ Validation if: Storming policy or event explicitly mentions constraint
- ⚠ Flag if: Parameter exists in storming but ownership/validation unclear
- ✗ Parameter if: Invented ("implementation would need this")
- ✗ Validation if: Assumed ("best practice is to check this")

### Step 3: Reject Invented Commands Immediately

Loopholes from GREEN testing:

```
REJECTED: "RetryOrder" Command
Reason: NO storming event describes retry.
        Storming exceptions (E1–E12) exist, but don't specify retry behavior.
        Policy #7 mentions "handle failures" but doesn't describe retry logic.
Action: REJECT completely. If retry is needed, expert must describe the event or
        clarify Policy #7 before proceeding.

REJECTED: "HandleKitchenUnavailable" Command/Automation
Reason: No explicit trigger event. Policy #7 is vague ("handle failures").
        Storming doesn't specify Kitchen failure response (automatic retry? fail order? notify customer?).
Action: REJECT. Ask expert—"What happens if Kitchen is unavailable?
        Which storming event or policy governs this?"

REJECTED: "CalculatePrice" Command
Reason: Storming mentions price in Event #10 (review) but no policy describes calculation.
        Implied parameter: pizza configuration → price; but no storming rule for this.
Action: REJECT. Ask expert—"Who calculates price? Which policy governs pricing?"
```

### Step 4: Flag Ambiguous Commands and Parameters

Commands grounded in events but with unclear parameters or validation:

```
FLAGGED: "SelectDeliveryAddress" Command
Event Grounding: Event #13 (Delivery Availability Confirmed) requires address
Parameter: address (string)
Questions:
  - When is address collected? During review or after "Delivery" selection?
  - How is address validated? Which system validates?
  - Does Pizza Ordering collect it, or does Customer Information System provide it?
  - Per Policy #2 (no PII), who stores it?
Action: FLAG. Do NOT include command until expert clarifies:
  1. Timing (when address input screen appears)
  2. Validation owner (who checks zone, format, etc.)
  3. Data flow (who collects, who stores, who provides to Kitchen)

FLAGGED: "AcceptOrder" / "ConfirmOrder" Command
Event Grounding: Event #17 (Pizza Order Accepted)
Parameters: order_id (reference)
Questions:
  - Who triggers this command—customer (confirm order) or system (validate and accept)?
  - What validation must pass before acceptance (all items available? address valid? both?)?
  - Policy #1 says "accept only after availability confirmed"—which event/condition does this check?
  - Policy #6 says "re-validate before acceptance if session stale"—how is staleness detected?
Action: FLAG. Do NOT include command until expert clarifies:
  1. Trigger (customer action or system check?)
  2. Preconditions (which validations must pass?)
  3. Validation refresh logic (does this re-check Kitchen, Delivery, or both?)

FLAGGED: "ReviewOrder" Command
Event Grounding: Event #10 (Customer Reviews Order) / Event #11 (Estimated Cooking Time Provided)
Parameters: Implied (accumulated order state)
Questions:
  - Does customer see order number on review screen?
  - Does customer see price on review screen? (Both mentioned in storming narrative, but no explicit policy)
  - Who/what triggers cooking time calculation? Kitchen System or Pizza Ordering System?
Action: FLAG. Correlate with screen-modeling clarifications:
  1. If screen flagged "order number" and "price" for ownership, command must flag same fields
  2. Ensure parameter list matches expert-clarified screen fields
```

### Step 5: Validate Against Scope and Policies

Apply storming policies to validate commands:

```
POLICY COMPLIANCE CHECK
─────────────────────────────────────────────────────────────

Policy #1: "System accepts orders only after availability is confirmed"
  ├─ Command: AcceptOrder must have preconditions checking availability confirmation
  ├─ Validation: Which events/policies confirm availability? (Kitchen check? Delivery check? Both?)
  └─ Action: FLAG if preconditions are unclear; must be explicit before implementation

Policy #4: "Validate ingredient availability before accepting"
  ├─ Commands: SelectCrust, SelectSauce, SelectTopping must validate against Event #5
  ├─ Data: Validation checks against availability snapshot from Kitchen (Event #5)
  └─ Status: ✓ CLEAR (validation owner is Ordering System, data source is Kitchen)

Policy #6: "Re-validate before acceptance if session is stale"
  ├─ Command: AcceptOrder or pre-acceptance command must implement re-validation logic
  ├─ Questions: What age = "stale"? What to re-validate (ingredients? delivery? both?)
  └─ Action: FLAG if staleness threshold and re-validation scope unclear

Scope Boundary: Out-of-scope Systems
  ├─ Command: AuthorizePayment → Delivery System owns; REJECT
  ├─ Command: TrackInventory → Kitchen owns; REJECT if Ordering owns inventory
  └─ Rule: Commands must NOT call or trigger out-of-scope system responsibilities
```

## Command Inventory Template

After elaborating commands with strict ownership rules:

```
COMMAND INVENTORY (Locked to Storming, Ownership Explicit)
─────────────────────────────────────────────────────────────

Command: SubmitPhoneNumber
  Triggers Event: #2 — Customer Provided Phone Number
  Parameters:
    ✓ phone (string): From screen input (Event #2 says customer enters)
  Validation:
    ✓ Format check: Event #2 mentions validation
  Authorization: Any customer
  Ownership: ✓ CLEAR
  Grounded: ✓

Command: SelectCrust
  Triggers Event: #6 — Crust Selected
  Parameters:
    ✓ crust_type (enum): From Event #5 (Kitchen provides options)
  Validation:
    ✓ Must be in available list: Policy #4 (validate against availability snapshot)
  Preconditions: SelectPizza already chosen (happy path dependency)
  Ownership: ✓ CLEAR (Ordering validates; Kitchen owns options)
  Grounded: ✓

Command: ReviewOrder
  Triggers Event: #11 — Customer Reviews Order (or implicit accumulation)
  Parameters:
    ✓ order_summary: Implicit (accumulated from Events #6–10)
  Preconditions: All configuration selections complete
  Ownership: ✓ CLEAR (Ordering accumulates state)
  Flagged Ambiguities:
    - Order number: Does customer see it? (Flagged in screen-modeling; must align)
    - Price: Included on screen? (Flagged in screen-modeling; must align)
  Grounded: ✓ (With flagged clarifications from screen modeling)

Command: SelectPickupOrDelivery
  Triggers Event: #12 — Pickup or Delivery Option Selected
  Parameters:
    ✓ fulfillment_type (enum: "pickup" | "delivery"): From Event #12
  Ownership: ✓ CLEAR (Customer input, Ordering records)
  Grounded: ✓

Command: ConfirmOrder (or AcceptOrder)
  Triggers Event: #17 — Pizza Order Accepted (via validation)
  Parameters:
    ⚠ order_id: Implicit from prior events; actual ID source unclear
  Preconditions:
    ⚠ "Availability confirmed" per Policy #1—but which events/conditions?
    ⚠ Policy #6 re-validation required if session stale—staleness threshold unclear
  Validation:
    ⚠ What checks must pass? (All items available? Address valid? Both?)
  Ownership Questions:
    - Who triggers acceptance—customer (confirm) or system (validate)?
    - What does "Pizza Order Accepted" mean operationally?
  Grounded: ⚠ FLAGGED (Trigger clarity, validation scope, ownership uncertain)
  Action: Do NOT include command until expert clarifies:
    1. Trigger semantics (customer confirmation vs. system acceptance)
    2. Preconditions (which validations must pass)
    3. Re-validation logic (which systems re-checked?)

Command: SelectDeliveryAddress
  Triggers Event: Implicit in #13 (Delivery Availability Confirmed)
  Parameters:
    ⚠ address (string): Timing and ownership unclear
  Validation:
    ⚠ How validated? By whom? (Delivery System? Ordering System?)
  Data Flow:
    ⚠ Who collects? Who stores? Per Policy #2, how is PII handled?
  Ownership Questions:
    - When is address input screen shown? During review or after "Delivery" selection?
    - Does Pizza Ordering collect and validate, or does Delivery System provide it?
    - Does Pizza Ordering send address to Kitchen? If so, violates Policy #2.
  Grounded: ⚠ FLAGGED (Timing, validation owner, data flow, policy compliance unclear)
  Action: Do NOT include command until expert clarifies data flow and Policy #2 compliance

REJECTED COMMANDS:
  ✗ RetryOrder: No storming event
  ✗ HandleKitchenUnavailable: Policy #7 vague; no explicit trigger or response
  ✗ CalculatePrice: No storming policy for pricing; implied parameter without ownership
  ✗ AuthorizePayment: Out-of-scope (Delivery System owns)

FLAGGED COMMANDS (Require Expert Clarification):
  ⚠ ConfirmOrder / AcceptOrder: Trigger, preconditions, re-validation logic unclear
  ⚠ SelectDeliveryAddress: Timing, validation owner, data flow unclear
```

## Command Checkpoint (With Blocking Clarifications)

Before proceeding to projection modeling:

- ✅ Every command maps to at least one explicit storming event
- ✅ No command is invented without storming event grounding
- ✅ Command parameters are sourced from storming events or policies
- ✅ Validation rules derive from storming policies
- ✅ Ambiguous commands are flagged with specific ownership questions
- ✅ Out-of-scope commands are rejected
- ✅ Expert has clarified ownership for all flagged commands OR confirmed they are out of scope
- ✅ Authority log updated with event sources and parameter ownership

**Blocking Check:** If any command is flagged as "trigger unclear" or "validation owner ambiguous," DO NOT proceed to projections. Expert must clarify first.

**Declaration (if unblocked):** "Commands modeled and locked to storming. Every command triggers confirmed events. Parameters and validation rules are grounded. Flagged ambiguities have been clarified. Proceeding to [Phase 3: projection-modeling]."

## Guardrails (Call Utilities)

- **source-grounding-check**: Every command must map to storming event; no invented commands
- **gap-detection-check**: Parameters and validation must be explicit; flag ambiguities, don't assume
- **boundary-violation-check**: Reject out-of-scope commands
- **authority-log-update**: Record event source and parameter ownership for each command

## Non-Negotiable Rules

```
1. EVERY COMMAND MUST ANSWER: "WHICH STORMING EVENT(S) DOES THIS TRIGGER?"

   ✓ Command exists if: Storming event(s) list this as a trigger
   ✗ Command exists if: "The workflow would need this" (reject immediately)

2. EVERY PARAMETER MUST ANSWER: "WHERE DOES THIS DATA COME FROM?"

   ✓ Parameter exists if: Storming input, prior event data, or policy requirement
   ⚠ Parameter flagged if: Mentioned in storming but source/ownership unclear
   ✗ Parameter if: "Implementation would need this" (reject immediately)

3. EVERY VALIDATION MUST HAVE EXPLICIT OWNER.

   ✓ Validation if: Storming policy states this check
   ⚠ Validation flagged if: Policy mentions check but rule unclear
   ✗ Validation if: "Best practice" or "common sense" (reject immediately)

4. AMBIGUOUS COMMANDS BLOCK PHASE PROGRESSION.

   If command trigger is unclear or validation owner is ambiguous:
   ✗ Do NOT include command and proceed to projections
   ✓ FLAG with specific questions
   ✓ Expert must clarify before proceeding

5. INVENTED COMMANDS ARE REJECTED IMMEDIATELY.

   No "ask expert later" for invented commands.
   No "we'll clarify in implementation."
   Reject upfront; expert can request feature by describing new event.
```
