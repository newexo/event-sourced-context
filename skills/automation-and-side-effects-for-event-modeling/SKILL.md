---
name: automation-and-side-effects-for-event-modeling
description: Use when elaborating storming policies into automations - maps each automation to explicit storming policy or event, blocks automations without grounding, rejects invented automation logic, enforces policy clarity before implementation
---

# Automation and Side Effects for Event Modeling

**Core Principle:** An automation executes a storming policy or reacts to a storming event without human intervention. Every automation must map to: (a) an explicit storming policy it enforces, (b) an explicit storming event it reacts to, or (c) an explicit, confirmed side effect (e.g., SMS sending). Automations implying unstated business logic are **rejected immediately**. Ambiguous trigger conditions or business logic block progression. No invented recovery patterns, retry logic, or error handling unless storming describes them.

## When to Use

After projection modeling (all flagged fields resolved by expert), when identifying system automations: background jobs, reactive handlers, integrations, notifications. For each automation, establish explicit source in storming.

**Decision Flowchart:**

```
Should this automation exist?
  ├─ "Which STORMING POLICY does this automation enforce?"
  │   ├─ Policy #X (explicit): PROCEED
  │   ├─ Policy vague/unclear: FLAG (don't proceed)
  │   └─ "System would need this": REJECT immediately
  │
  ├─ Or: "Which STORMING EVENT triggers this automation?"
  │   ├─ Event #X (explicit trigger): PROCEED
  │   ├─ Event implicit/unclear: FLAG (don't proceed)
  │   └─ "Seems like a good recovery pattern": REJECT immediately
  │
  └─ Or: "Which STORMING SIDE EFFECT requires this?"
      ├─ Side effect explicitly mentioned (e.g., "SMS sent"): PROCEED
      ├─ Side effect implied: FLAG (don't proceed)
      └─ "Best practice suggests we do this": REJECT immediately
```

## Core Pattern: Policy-First, Event-Clear, Logic-Explicit Automation Identification

### Step 1: Extract Automations From Storming Policies (Strict Interpretation)

Every storming policy describes something the system MUST do. Extract all automations:

**Rule:** Policy must be explicit and unambiguous. If policy is vague, automation is flagged, not included.

| Policy | Describes Automation | Policy Clarity | Storming Ref | Automation Status |
|---|---|---|---|---|
| Policy #1 | "Accept only after availability confirmed" | VAGUE—what confirms? | Storming | ⚠ FLAG: Confirm condition |
| Policy #4 | "Validate ingredient availability before accepting" | CLEAR—validate selections | Policy/Events | ✓ INCLUDE |
| Policy #5 | "Check delivery availability" | VAGUE—how to check? | Storming | ⚠ FLAG: API/contract |
| Policy #6 | "Re-validate before acceptance if session stale" | VAGUE—what = stale? | Storming | ⚠ FLAG: Threshold |
| Policy #7 | "Handle service failures" | VERY VAGUE—how? | Storming | ✗ REJECT (too vague) |

### Step 2: Identify Automation Trigger and Precondition (Explicit Only)

For each automation, demand explicit trigger and precondition:

| Automation | Trigger Event | Precondition | Owner | Status |
|---|---|---|---|---|
| ValidateIngredientAvailability | Event #6–9 (selection) | Menu loaded (Event #1) | Ordering System | ✓ CLEAR |
| CheckDeliveryAvailability | Event #12 (Delivery selected) | Address provided (when?) | Delivery System | ⚠ FLAG: Timing |
| ReValidateBeforeAcceptance | Pre-Event #17 (pre-acceptance) | "Stale session" (what age?) | Ordering System | ⚠ FLAG: Threshold |
| SendConfirmationSMS | Event #17 (Order Accepted) | Phone from Event #2 | SMS System | ✓ CLEAR |
| **HandleKitchenUnavailable** | **Vague failure event** | **Not defined** | **Unknown** | **✗ REJECT** |
| **RetryFailedValidation** | **No storming event** | **Invented recovery** | **Unknown** | **✗ REJECT** |

**Rules:**
- ✓ Automation if: Explicit policy or event describes it; trigger is clear; logic is stated
- ⚠ Flag if: Policy/event mentioned but details unclear (timing, threshold, data source)
- ✗ Reject if: Policy is vague; no explicit trigger; invented recovery pattern

### Step 3: Reject Invented Automations and Business Logic

**Loopholes from REFACTOR:**

```
REJECTED: "Retry Failed Validation" Automation
Reason: Storming does NOT describe retry behavior.
        Exception events (E1–E12) exist but don't specify action (retry? fail? escalate?).
        Policy #7 is too vague to ground automation logic.
Action: REJECT completely. If retry is needed, ask expert: "What should happen
        if validation fails? (Automatic retry? Customer retry? Fail order?)"
        Storming must describe the event or policy before automation is included.

REJECTED: "Handle Kitchen Unavailable" Automation
Reason: No explicit trigger event. Exception #5b (Kitchen unavailable) exists
        but storming does NOT describe system response.
        Policy #7 ("handle failures") is too vague—doesn't specify action.
Action: REJECT. Ask expert: "If Kitchen goes down mid-session, what happens?
        (Reject new orders? Cancel in-progress? Retry? Notify user?)
        Storming must describe this as explicit event or policy."

REJECTED: "Automatic Order Escalation" Automation (if inferred)
Reason: No storming event describes escalation. "Complex orders might need escalation"
        is speculation, not storming fact.
Action: REJECT. If business needs escalation, expert must describe trigger event
        and policy: "Order qualifies for escalation if [condition from storming]."

REJECTED: "Inventory Consumption Tracking" Automation
Reason: Kitchen owns inventory (Policy scope). Storming doesn't describe
        Ordering System tracking per-order consumption.
Action: REJECT. Inventory is Kitchen System responsibility, not Ordering System.
```

### Step 4: Flag Ambiguous Automations (Don't Include Without Expert Clarification)

Automations grounded in policy/event but with unclear implementation:

```
FLAGGED: "Check Delivery Availability" Automation
Grounding: Policy #5 requires this check; Event #12 triggers it
Trigger Event: Customer selects "Delivery" (Event #12)
Policy Clarity: LOW—"check availability" but what/how?
Questions:
  - What data does Delivery System API expect? (Coordinates? Zone code? Zip?)
  - When is address provided? (During review or after "Delivery" selection?)
  - If address not yet provided, what does "check" mean? (Generic zone availability?)
  - What constitutes "available" vs. "not available"? (Zone exists? Capacity? Time window?)
  - What if check fails? (Reject delivery option? Retry? Show error?)
Status: FLAG. Do NOT include automation until expert clarifies:
  1. Delivery System integration contract (what does "check" API do?)
  2. Data requirements (what inputs needed?)
  3. Failure handling (what if unavailable?)

FLAGGED: "Re-validate Before Acceptance" Automation
Grounding: Policy #6 requires this; pre-Event #17 trigger
Precondition Clarity: VERY LOW—"session stale" undefined
Questions:
  - What age = "stale"? (5 minutes? 30 minutes? Configurable?)
  - What to re-validate? (Ingredients? Delivery zone? Both? Payment?)
  - Which system owns each re-validation? (Ordering checks ingredients, Delivery checks zone?)
  - If re-validation fails, what happens? (Reject order? Prompt customer? Automatic fallback?)
Status: FLAG. Do NOT include automation until expert clarifies:
  1. Staleness threshold (policy #6 says "if stale" but not when)
  2. Re-validation scope (which systems, which data)
  3. Failure recovery (what if re-validation fails?)

FLAGGED: "Send Confirmation SMS" Automation
Grounding: Side effect implied in storming (customer "gets SMS")
Trigger Event: Event #17 (Pizza Order Accepted)
Ownership Clarity: LOW—who sends SMS?
Questions:
  - Who owns SMS delivery? (Ordering System? CIS? Third-party SMS service?)
  - What's in SMS? (Order number? Cooking time? Pickup location?)
  - If SMS send fails, what happens? (Retry? Log? Ignore? Notify user?)
  - Phone number source: Event #2, but who provides it to SMS system?
Status: FLAG. Do NOT include automation until expert clarifies:
  1. SMS ownership (who triggers, who receives phone data)
  2. SMS content (what information to include)
  3. Failure handling (what if send fails?)

FLAGGED: "Handle Ingredient Unavailable Mid-Session" Automation
Grounding: Exception #4b (Ingredient becomes unavailable) exists
Trigger Event: Event #5 (Kitchen announces unavailability) during session
Policy Clarity: VAGUE—Policy #7 says "handle failures" but not this case
Questions:
  - When ingredient becomes unavailable, what happens to in-progress order?
  - Can system substitute ingredient? (Storming doesn't mention this)
  - Should customer be notified? Offered alternative? Order cancelled?
  - Can customer re-select? (Screen should re-validate, but automation?
Status: FLAG. Do NOT include automation until expert clarifies:
  1. What constitutes "ingredient unavailable mid-session"
  2. Business rule for handling (substitute? notify? cancel?)
  3. Does customer re-select, or does system auto-substitute?
```

### Step 5: Validate Against Scope and Policies

Apply storming policies and scope to validate automations:

```
SCOPE VIOLATION CHECK
─────────────────────────────────────────────────────────────
Automation: "AuthorizePayment"
Scope: Payment is OUT-OF-SCOPE (Delivery System owns)
Action: REJECT completely. Not Ordering System responsibility.

Automation: "CheckKitchenCapacity"
Scope: Kitchen System is OUT-OF-SCOPE for Ordering System operations
Action: REJECT. Kitchen owns its own capacity tracking.

Automation: "StoreCustomerHistory"
Policy: Policy #2 forbids personal data storage
Action: REJECT immediately. Violates PII boundary.

POLICY COMPLIANCE CHECK
─────────────────────────────────────────────────────────────
Policy #4: "Validate ingredient availability before accepting"
  Automation: ValidateIngredientAvailability ✓ maps to policy
  
Policy #1: "Accept only after availability confirmed"
  Automation: ReValidateBeforeAcceptance ✓ maps to policy (with clarifications flagged)
  
Policy #6: "Re-validate before acceptance if session stale"
  Automation: ReValidateBeforeAcceptance ⚠ FLAG (staleness threshold unclear)
  
Policy #7: "Handle service failures"
  Automation: ??? (Policy too vague; no automations can be grounded)
```

## Automation Inventory Template

After enforcing explicit sourcing and rejecting invented logic:

```
AUTOMATION INVENTORY (Explicit Policy/Event Source, Logic Grounded)
─────────────────────────────────────────────────────────────

Automation: ValidateIngredientAvailability
  Trigger: Event #6–9 (Customer selects ingredient)
  Policy: Policy #4 (validate before accepting)
  Logic: Check selection against availability snapshot (Event #5)
  Action: Accept selection or reject with "unavailable" message
  Ownership: Ordering System validates; Kitchen owns availability data
  Status: ✓ GROUNDED (explicit policy, clear trigger, stated logic)

Automation: CheckDeliveryAvailability
  Trigger: Event #12 (Customer selects "Delivery")
  Policy: Policy #5 (check delivery availability)
  Integration: Call Delivery System API
  Precondition: Address provided (timing: during review? after selection?)
  Return Value: Available zones, time windows, or confirmation
  Ownership: Delivery System API; Ordering System calls
  Questions Flagged:
    - What API endpoint? (Coordinates? Zone code? Zip code?)
    - When is address provided? (Unclear timing)
    - If address not ready, what does "check" do? (Generic availability?)
  Status: ⚠ FLAG (policy clear, trigger clear, but integration details ambiguous)
  Action: Do NOT include automation until expert clarifies integration contract

Automation: ReValidateBeforeAcceptance
  Trigger: Pre-Event #17 (before order acceptance)
  Policy: Policy #6 (re-validate if session stale) + Policy #1 (accept after confirmation)
  Logic:
    - Check if ingredients still available (refresh from Kitchen)
    - Check if delivery zone still valid (refresh from Delivery)
    - Check if session age exceeds staleness threshold
  Precondition: "Session stale" = ??? (Threshold not defined)
  Re-validate Scope: Ingredients? Delivery? Both? Kitchen only? Delivery only?
  Failure Action: Reject order? Prompt customer to re-select? Show options?
  Ownership: Ordering System orchestrates; Kitchen and Delivery own their data
  Questions Flagged:
    - What age = "stale"? (Policy #6 doesn't specify)
    - Which systems to re-check? (Kitchen? Delivery? Both?)
    - What if re-validation fails? (Policy doesn't specify recovery)
  Status: ⚠ FLAG (policies referenced, trigger clear, but logic ambiguous)
  Action: Do NOT include automation until expert clarifies:
    1. Staleness definition (seconds? minutes? configurable?)
    2. Re-validation scope (which systems, what data)
    3. Failure recovery (what happens if re-check fails?)

Automation: SendConfirmationSMS
  Trigger: Event #17 (Pizza Order Accepted)
  Side Effect: Implied in storming ("customer gets SMS")
  System Owner: SMS System (unclear if CIS or third-party)
  Phone Source: Event #2 (customer provided phone)
  SMS Content: ??? (Not specified—order number? Cooking time? Pickup location?)
  Failure Handling: ??? (Retry? Log? Notify?)
  Questions Flagged:
    - Who owns SMS? (CIS? Third-party service? Ordering System?)
    - What's in the message? (Storming mentions SMS but not content)
    - If send fails, what's the recovery? (Storming doesn't describe)
  Status: ⚠ FLAG (side effect clear, trigger clear, but ownership/content ambiguous)
  Action: Do NOT include automation until expert clarifies:
    1. SMS system ownership (who sends?)
    2. SMS content (what information to include?)
    3. Failure recovery (what if send fails?)

REJECTED AUTOMATIONS:
  ✗ RetryFailedValidation
    Reason: Storming doesn't describe retry logic
    
  ✗ HandleKitchenUnavailable
    Reason: Policy #7 too vague; no explicit trigger or recovery
    
  ✗ AutomaticOrderEscalation
    Reason: Not in storming; invented for "complex orders"
    
  ✗ StoreCustomerHistory
    Reason: Policy #2 forbids PII storage
    
  ✗ TrackInventoryConsumption
    Reason: Kitchen System responsibility, not Ordering System

FLAGGED AUTOMATIONS (Expert clarification required):
  ⚠ CheckDeliveryAvailability: Integration contract unclear
  ⚠ ReValidateBeforeAcceptance: Staleness definition and scope unclear
  ⚠ SendConfirmationSMS: Ownership, content, failure handling unclear
  ⚠ HandleIngredientUnavailable: Business rule for mid-session unavailability unclear
```

## Automation Checkpoint (Explicit Source, Invented Logic Rejected)

Before proceeding to translation boundaries:

- ✅ Every automation maps to explicit storming policy or event
- ✅ No automation is invented without storming grounding
- ✅ Automation triggers are explicit (event or condition)
- ✅ Automation logic is stated in storming (not inferred from "best practice")
- ✅ Ambiguous trigger conditions, unclear policy, or missing business logic are flagged
- ✅ Out-of-scope automations are rejected
- ✅ Integration points (calls to other systems) are identified
- ✅ Ownership is clear (who triggers, who executes, who owns data)
- ✅ Expert has clarified all flagged automations OR confirmed they are out of scope
- ✅ Authority log updated with policy/event sources and ownership

**Blocking Check:** If any automation is flagged as "policy vague," "trigger unclear," or "logic missing," DO NOT proceed to translation boundaries. Expert must clarify first.

**Declaration (if unblocked):** "Automations modeled and locked to storming. Every automation executes confirmed policy or reacts to confirmed event. Integration points clarified. Flagged ambiguities resolved. Proceeding to [Phase 5: translation-boundaries]."

## Guardrails (Call Utilities)

- **source-grounding-check**: Every automation must map to explicit policy or event; no invented logic
- **gap-detection-check**: Flag automations with vague policy, unclear trigger, or missing business logic
- **boundary-violation-check**: Reject out-of-scope automations and PII violations
- **authority-log-update**: Record policy/event source, ownership, and clarification status for each automation

## Non-Negotiable Rules

```
1. EVERY AUTOMATION MUST ANSWER: "WHICH STORMING POLICY OR EVENT DOES THIS EXECUTE?"

   ✓ Automation exists if: Explicit policy or event describes it
   ✗ Automation exists if: "Best practice suggests this" (reject immediately)
   ✗ Automation exists if: "System would need recovery logic" (reject immediately)

2. VAGUE POLICY = NO AUTOMATION.

   ✓ Policy explicit (e.g., "validate ingredient availability"): ground automation
   ⚠ Policy vague (e.g., "handle failures" without detail): FLAG, don't include
   ✗ Policy invented (no storming reference): REJECT completely

3. EVERY AUTOMATION LOGIC MUST BE EXPLICIT IN STORMING.

   ✓ Logic if: Policy or event describes what automation does
   ⚠ Logic flagged if: Policy mentions automation but details unclear
   ✗ Logic if: "We'll implement retry/backoff/escalation logic" (not in storming)

4. INVENTED RECOVERY PATTERNS ARE REJECTED IMMEDIATELY.

   No retry logic unless storming describes retry
   No fallback unless storming describes fallback
   No escalation unless storming describes escalation
   
   If automation needs recovery logic not in storming: BLOCK, flag as gap,
   expert must describe the event or policy.

5. FLAGGED AUTOMATIONS BLOCK IMPLEMENTATION.

   If automation is unclear (trigger vague, policy vague, logic missing):
   ✗ Do NOT include automation and proceed
   ✓ FLAG with specific expert question
   ✓ Expert must clarify and sign off before implementation
```
