---
name: screen-state-modeling-for-event-modeling
description: Use when elaborating storming events into screens - requires explicit event/decision source for every screen, rejects speculative fields, blocks screens with unresolved ownership, prevents field "drift" from "mentioned" to "included"
---

# Screen State Modeling for Event Modeling

**Core Principle:** A screen is a moment in the workflow where a decision or action occurs. Every screen must trace to a storming event or explicit actor decision. Every field must derive from: (a) storming input for that screen, (b) storming event providing data, or (c) explicit policy requirement. Fields "mentioned" in storming but with unclear ownership are **flagged and require expert sign-off before inclusion**. Fields implying unstated business rules are **rejected immediately**. No speculative fields, no deferral to "ask expert later."

## When to Use

After intake, when elaborating storming events into screen wireframes. For each screen, first identify its source in storming, then extract fields ONLY from grounded sources. Flag or reject any field without clear ownership.

**Core Decision:**

```
Should this screen exist?
  ├─ "Which storming event or decision point is this screen?"
  │   ├─ Event #X from storming: PROCEED
  │   ├─ Actor decision explicitly in storming: PROCEED
  │   └─ "This seems like good UX": REJECT immediately
  │
  └─ Every field on screen must answer: "Who provides this data, and where?"
      ├─ Event #X provides it: INCLUDE
      ├─ Storming policy requires it: INCLUDE
      ├─ "It's mentioned in storming": FLAG for expert ownership clarification
      └─ "A system would need this": REJECT immediately
```

## Core Pattern: Source-First, Ownership-Enforced Field Identification

### Step 1: Identify Source Events and Decision Points

For each screen, demand explicit source:

| Screen Name | Source Event or Decision | Storming Reference | Status |
|---|---|---|---|
| Phone Number Entry | Event #2 — Customer Provides Phone | Explicit event | ✓ GROUNDED |
| Menu Display | Event #3 — Customer Selects Pizza (begins) | Explicit event | ✓ GROUNDED |
| Pizza Configuration | Events #6–10 — Selections (crust, sauce, toppings, size) | Explicit events | ✓ GROUNDED |
| Order Review | Event #11 — Estimated Cooking Time Provided | Explicit event | ✓ GROUNDED |
| Pickup/Delivery Choice | Event #12 — Pickup or Delivery Selected | Explicit event | ✓ GROUNDED |
| Order Confirmation | Event #17 — Pizza Order Accepted | Explicit event | ✓ GROUNDED |
| **Delivery Confirmation** | **NOT IN STORMING** | None | ✗ REJECTED |
| **Address Entry** | **Implicit in Event #13** | Requires clarification | ⚠ FLAG if not clear who owns/when |

**Rule:** Every screen MUST map to storming source. If source is implicit or ambiguous, FLAG and require expert ownership clarification. Do NOT create screen pending clarification.

### Step 2: Enforce Field Ownership (Not Just "Presence")

**Critical distinction:** "Field mentioned in storming" ≠ "field has clear ownership and purpose."

For each field, demand explicit answer: **"Who provides this data, when, and why?"**

| Screen | Field | Mentioned in Storming? | Explicitly Owned? | Ownership Status | Action |
|---|---|---|---|---|---|
| Phone Entry | Phone Number | YES (Event #2) | YES (Customer input) | Clear | ✓ INCLUDE |
| Menu | Menu Items | YES (Event #1) | YES (Kitchen provides) | Clear | ✓ INCLUDE |
| Menu | Crust Options | YES (Event #5) | YES (Kitchen availability) | Clear | ✓ INCLUDE |
| Review | Pizza Summary | YES (Events #6–10) | YES (Customer selections) | Clear | ✓ INCLUDE |
| Review | **Estimated Cooking Time** | YES (Event #11) | **Kitchen provides; reads display** | Clear | ✓ INCLUDE |
| Review | **Order Number** | NOT MENTIONED | **Who assigns it? System? Kitchen?** | Unclear | ⚠ FLAG and block inclusion |
| Review | **Price** | MENTIONED (narrative) | **Calculated how? By whom?** | Unclear | ⚠ FLAG and require clarification before inclusion |
| Review | **Pizza Preview Pane** | NOT MENTIONED | **Not in storming** | Absent | ✗ REJECT |
| Delivery | **Address Field** | IMPLIED (Event #13 validation) | **Who owns? Storming says Pizza Ordering doesn't store PII** | Ambiguous | ⚠ FLAG: requires policy clarification |

**Rules for Field Inclusion:**
- ✓ Include if: Event #X explicitly provides it or policy explicitly requires it
- ✓ Include if: Expert confirms business need AND confirms safe ownership
- ⚠ Flag if: Mentioned in storming but ownership/responsibility unclear
- ✗ Reject if: Invented without storming mention
- ✗ Reject if: Implies unstated business rule (e.g., "order number" implies ID generation policy)
- ✗ Reject if: Violates scope (e.g., address storage when PII is forbidden)

### Step 3: Reject Invented Screens and Fields

**From REFACTOR:** If field is only "mentioned" without explicit ownership, do NOT include. Flag for expert clarification.

**Invented Screens (RED test failures):**

```
REJECTED: "Delivery Confirmation Screen"
Reason: NOT in storming. Event #13 ("Delivery Availability Confirmed") is a validation event,
        not a customer-facing screen event.
        Storming does NOT describe moment where customer sees delivery details.
Action: REJECT completely. If customer should see confirmation, expert must state that event
        or requirement explicitly.

REJECTED: "Pizza Preview Pane" (on menu screen)
Reason: NOT mentioned in storming. Speculative UX feature.
Action: REJECT. (Expert can request this as explicit feature; storming must cover it.)
```

**Invented Fields (REFACTOR Loopholes):**

```
FLAGGED (not included until clarified): "Order Number" on confirmation
Reason: Mentioned in storming NARRATIVE as "customer gets confirmation"
        BUT: No explicit policy states who generates order numbers or when
        This field implies a business process (ID generation) not described in storming
Action: FLAG. Ask expert—"Does system generate order numbers? If yes, when (at acceptance
        or before), by whom (Pizza Ordering System or Kitchen), what format?"
        Do NOT include field until ownership is explicit.

FLAGGED (not included until clarified): "Price" on review screen
Reason: Mentioned in storming narrative ("review includes price")
        BUT: No policy describes price calculation or ownership
        Unclear if Pizza Ordering calculates, Kitchen provides, or external system sets
Action: FLAG. Ask expert—"Who calculates price? Does Pizza Ordering System own pricing logic,
        or does another system provide it?"
        Do NOT include field until calculation owner is explicit.

FLAGGED (not included until clarified): "Delivery Address" on review or delivery screen
Reason: Implied by Event #13 (Delivery Availability Confirmed)
        BUT: Policy #2 forbids Pizza Ordering System from storing PII
        Storming does NOT clarify who collects/stores address or how it flows to Kitchen
Action: FLAG + Policy Check. Ask expert—"Who collects delivery address? Pizza Ordering
        System (violates Policy #2), Customer Information System (must provide via lookup),
        or user input (where does it go)?"
        Do NOT include address field until data ownership complies with Policy #2.
```

### Step 4: Apply Rigid Scope and Policy Checks

Every field must pass scope and policy gates:

**Policy #2: No Personal Data Storage**
- ✗ REJECT: Customer name, email, full address, history, loyalty status
- ✗ REJECT: Any field storing customer contact directly
- ⚠ FLAG: Phone number (if needed for confirmation SMS, verify it's transient, not stored)
- ⚠ FLAG: Address (if needed for delivery, verify it's provided by other system, not stored by Pizza Ordering)

**Scope Boundaries:**
- ✗ REJECT: Any field belonging to OUT-OF-SCOPE systems (Payment, Kitchen prep, Delivery execution, PII storage)
- ✗ REJECT: Fields modifying Kitchen menu or overriding availability
- ⚠ FLAG: Fields with unclear data origin (e.g., does Kitchen provide cooking time, or does Pizza Ordering calculate?)

### Step 5: Build Field Inventory With Explicit Ownership

After screening all fields:

```
SCREEN INVENTORY (With Ownership Clarity)
─────────────────────────────────────────────────────────────

Screen: Phone Number Entry
  Source Event: Event #2 — Customer Provided Phone Number
  Input Fields:
    ✓ Phone (Type: string)
      Source: Customer enters; triggers Event #2
      Ownership: Customer input (transient)
      Use: Triggers order creation
  Validation: Format check (per Event #2 mention of validation)
  Policy Check: ✓ (Phone is transient, not stored by Pizza Ordering per Policy #2)

Screen: Menu & Configuration
  Source Event: Event #3 — Customer Selects Pizza (begins)
  Display Fields:
    ✓ Menu Items (Type: array)
      Source: Event #1 (Kitchen provides menu)
      Ownership: Kitchen System provides; Pizza Ordering displays read-only
      
    ✓ Crust Options (Type: array)
      Source: Event #5 (Kitchen provides availability snapshot)
      Ownership: Kitchen System; Pizza Ordering caches and validates against
      
    ✓ Sauce Options, Toppings, Size Options
      Source: Events #7, #8, #10 (Kitchen provides)
      Ownership: Kitchen System; Pizza Ordering displays/validates
      
  Input Fields:
    ✓ Crust Selection → triggers Event #6
    ✓ Sauce Selection → triggers Event #7
    ✓ Topping Selection → triggers Event #8
    ✓ Size Selection → triggers Event #10
    
  Policy Check: ✓ (No PII, valid scope)

Screen: Order Review
  Source Event: Event #11 — Estimated Cooking Time Provided
  Display Fields:
    ✓ Pizza Summary (Type: object)
      Source: Events #6–10 (customer selections)
      Ownership: Pizza Ordering System accumulates
      
    ✓ Estimated Cooking Time (Type: duration)
      Source: Event #11 (Kitchen provides)
      Ownership: Kitchen System; Pizza Ordering displays read-only
      
    ✓ Pickup vs. Delivery Choice (Type: enum)
      Source: Event #12 (customer selects)
      Ownership: Pizza Ordering System records
      
  Flagged Fields (ownership unclear—block inclusion):
    ⚠ "Order Number"
      Problem: Mentioned in narrative but no explicit generation policy
      Ownership: UNCLEAR (Pizza Ordering? Kitchen? System?)
      Blocking: YES—do not include until expert clarifies
      
    ⚠ "Price"
      Problem: Mentioned in narrative but no calculation policy
      Ownership: UNCLEAR (Pizza Ordering calculates? Kitchen provides? External?)
      Blocking: YES—do not include until expert clarifies
      
  Policy Check: ✓ (No PII; cooking time is read-only from Kitchen)

Screen: Delivery Address Entry
  Source Event: Event #13 — Delivery Availability Confirmed (implicit)
  Input Fields:
    ⚠ Address (Type: string)
      Source: Implied by Event #13 (validation requires address)
      Ownership: FLAGGED—Policy #2 forbids Pizza Ordering from storing PII
      Question: Who collects address? Who stores it? Who provides it to Kitchen?
      Blocking: YES—do not include until expert clarifies safe data flow under Policy #2
      
  Policy Check: ✗ BLOCKED by Policy #2 ambiguity

REJECTED SCREENS:
  ✗ Delivery Confirmation Screen (not in storming)
  ✗ Generic Error Screen (use storming exceptions instead)
  ✗ Pizza Preview Pane (speculative UX, not in storming)
```

## Screen Checkpoint (With Blocking Clarifications)

Before proceeding to command modeling:

- ✅ Every screen traces to storming event or decision point
- ✅ No screen is invented without storming source
- ✅ Every INCLUDED field has clear, explicit source (event or policy)
- ✅ Fields with unclear ownership are FLAGGED, not included
- ✅ Fields implying unstated business rules are REJECTED (not flagged)
- ✅ Policy #2 scope boundary checked; PII flagged or rejected
- ✅ Expert has clarified ownership for all flagged fields OR expert confirms flagged fields are out of scope
- ✅ Authority log updated with field sources and ownership status

**Blocking Check:** If any field is flagged as "ownership unclear," DO NOT proceed to command modeling. Expert must clarify first.

**Declaration (if unblocked):** "Screens modeled and locked to storming. All included fields are grounded to events or policies. Flagged ambiguities have been clarified by expert. Proceeding to [Phase 2: command-modeling]."

**Declaration (if blocked):** "Screens cannot be finalized. Fields flagged for ownership clarification: [list]. Expert must resolve before proceeding to command modeling."

## Guardrails (Call Utilities)

- **source-grounding-check**: Every screen must map to storming event; every field must have explicit source
- **gap-detection-check**: Fields "mentioned" but with unclear ownership are flagged, not included
- **boundary-violation-check**: Reject screens storing out-of-scope data or violating Policy #2
- **authority-log-update**: Record source and ownership status for each screen and field

## Non-Negotiable Rules

```
1. EVERY SCREEN MUST ANSWER: "WHICH STORMING EVENT DOES THIS SCREEN RESPOND TO?"

   ✓ Screen exists if: Storming event or explicit decision point triggers it
   ✗ Screen exists if: "This would be good UX" (reject immediately)

2. EVERY FIELD MUST ANSWER: "WHO PROVIDES THIS DATA AND WHY?"

   ✓ Field included if: Event #X provides it, policy requires it, expert confirms business need
   ✗ Field if: "Mentioned in storming" without clear ownership (FLAG instead; do not include)
   ✗ Field if: Implies unstated business rule (reject immediately)
   ✗ Field if: Violates scope or policy

3. "MENTIONED IN STORMING" ≠ "OWNERSHIP CLEAR"

   ✓ Storming explicitly describes data source or responsibility: INCLUDE
   ⚠ Storming mentions data but ownership unclear: FLAG for expert clarification (don't include)
   ✗ Storming doesn't mention field: REJECT

4. FLAGGED FIELDS BLOCK PHASE PROGRESSION.

   If field ownership is unclear, do NOT include field and proceed to next phase.
   Expert must clarify ownership before phase completion.
   
5. PII BOUNDARY ENFORCED UPFRONT.

   Policy #2: No customer contact/identity storage.
   ✗ Do NOT include address, name, email without explicit policy exception (rare)
   ⚠ If business need discovered, FLAG as gap; expert decides to amend policy or use alternative
```
