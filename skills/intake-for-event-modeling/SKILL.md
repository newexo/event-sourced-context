---
name: intake-for-event-modeling
description: Use when starting event modeling from a completed event storming artifact - establishes authority model, locks scope boundaries from storming, warns about gaps upfront, prevents domain-fact invention, blocks modeling with unresolved gaps
---

# Intake for Event Modeling

**Core Principle:** Event modeling elaborates confirmed storming discoveries into system behavior. Domain facts (events, policies, boundaries, actors, glossary) are immutable sources. Modeling structures (screens, commands, projections, automations) are created during modeling, but must derive from domain facts—never imply new unstated business rules. **Unresolved gaps block phase progression.**

## When to Use

At the start of event modeling, after event storming is complete. Orchestrator receives the storming artifact and prepares for modeling phases.

**Triggers:**
- User provides completed event storming artifact
- Session transitions from discovery to elaboration
- Before any screen, command, projection, or automation design

## Core Pattern: Establish Authority and Identify Blocking Gaps

### Step 1: Lock Storming Artifact as Source of Truth

```
STORMING ARTIFACT RECEIVED
─────────────────────────────────────────────────────────────
✓ Events (happy path + exceptions): LOCKED — source of truth
✓ Actors and responsibilities: LOCKED — no changes without expert
✓ Policies (business rules): LOCKED — govern all modeling
✓ Scope boundaries (IN/OUT): LOCKED — prevents scope drift
✓ Glossary (ubiquitous language): LOCKED — all terms must use preferred terms
✓ Timeline (event sequence): LOCKED — causal order is immutable

MODELING INPUTS (These will be created during modeling)
─────────────────────────────────────────────────────────────
○ Screens (user interaction points)
○ Commands (triggers that cause events)
○ Projections (read models for each bounded context)
○ Automations (policies executed by system)
○ Translation boundaries (system-to-system integration points)
```

**Announcement to expert:** "Storming is locked. All modeling decisions must trace to your discovered events, policies, and boundaries. If I cannot ground a modeling element, I will flag it as a gap and block progression until resolved. No conditional inclusion or 'ask later' deferrals."

### Step 2: Identify Blocking Gaps From Storming Artifact

Before modeling begins, extract gaps that **block progression**. Unresolved gaps prevent proceeding to next phase.

| Artifact Section | Status | Blocks Progression? | Action |
|---|---|---|---|
| Happy-path events | Complete? | If NO → BLOCK Phase 1 | Clarify missing events |
| Exception events | Complete? | If partial → BLOCK Phase 2 | List unhandled exceptions |
| Policies (business rules) | Marked UNCERTAIN? | If YES → BLOCK relevant phase | Resolve before modeling that policy |
| Scope boundaries (IN/OUT) | Clear/ambiguous? | If ambiguous → BLOCK Phase 3 | Clarify system boundaries |
| Glossary | Converged to preferred terms? | If NO → BLOCK Phase 5 | Resolve synonyms before finalization |
| Actor ownership | Unambiguous? | If ambiguous → BLOCK Phase 4 | Clarify who executes automations |

**Gap Inventory Template with BLOCKING Status:**

```
BLOCKING GAPS FROM STORMING (Must resolve before phase progression)
─────────────────────────────────────────────────────────────

UNCERTAIN Policies (mark as BLOCKS which phase):
- Policy #X marked UNCERTAIN during storming
  → BLOCKS Phase Y: [Which phase models this policy]
  → Action: Expert must resolve uncertainty before proceeding

OUT-OF-SCOPE Systems (clarify boundaries before phase 3):
- System X listed as OUT
  → Who owns it: [System name]
  → BLOCKS Phase 3: Scope Definition
  → Unresolved questions: [List any ambiguities about boundary]

Ambiguous Responsibilities:
- [Actor/System X] should do [thing] but not sure if [scope question]
  → BLOCKS Phase 4: Automations
  → Expert must clarify ownership before modeling automations

Missing Storming Facts:
- [Business rule] not covered in storming
  → BLOCKS Phase [X] if needed for modeling
  → Expert must confirm before proceeding
```

**CRITICAL RULE:** If a gap blocks the phase you're about to enter, **STOP and ask expert for clarification**. Do NOT proceed with unresolved blocking gaps. Do NOT model around them.

### Step 3: Establish Rigid Grounding Rules for Modeling Phases

All modeling elements must satisfy these **non-negotiable rules**:

**Screens:** 
- Must trace to a storming event or explicit actor decision
- Test: "Which storming event triggers this screen?" 
- If no event → **BLOCK and flag as gap**

**Commands:**
- Must map 1:1 or N:1 to storming event(s)
- Test: "Which storming event(s) does this command trigger?"
- If no events → **BLOCK and reject**

**Projections:**
- Every field must derive from: (a) storming event providing data, (b) storming policy requiring field, or (c) explicit, confirmed screen/command requirement
- Test: "Does this field come from Event #X, Policy #Y, or confirmed requirement Z?"
- If field is inferred or "implied" → **BLOCK and flag as gap**
- **Special Rule:** Any field storing customer contact/identity requires explicit policy confirmation; Policy #2 preemptively rejects PII storage without exception process

**Automations:**
- Must execute storming policy or react to storming event
- Test: "Which storming policy or event drives this automation?"
- If inferred or "seems necessary" → **BLOCK and flag as gap**

**Translation Boundaries:**
- Must map to storming scope boundaries (IN/OUT decisions)
- Test: "Which storming system is this boundary with?"
- If not in scope or ambiguous → **BLOCK and clarify**

### Step 4: Define Blocking vs. Flagged Gaps

**BLOCKING GAPS** (Stop progression):
- Uncertain policies affecting the phase you're entering
- Ambiguous scope boundaries needed for phase
- Missing events in happy path (Phase 1 blocker)
- Unresolved actor responsibilities for automations (Phase 4 blocker)

**FLAGGED GAPS** (Continue with expert review, don't defer):
- Fields "mentioned in storming" but not explicitly assigned responsibility
- Timestamps or state fields without explicit policy
- Data flow ambiguities (e.g., "who provides this data?")
- Business rule clarifications

**KEY DIFFERENCE:** 
- Blocking gaps **prevent proceeding** to phase
- Flagged gaps **proceed but require expert sign-off** before implementation
- Neither allows "ask expert later" or "we'll figure this out in development"

### Step 5: Explain the Modeling Authority Model (Revised)

**To the expert, announce:**

```
During modeling, I will:

✓ CREATE new structures (screens, commands, projections) provided they DERIVE from confirmed storming facts

✓ FLAG gaps that require your clarification or decision
  (Gaps are PAUSED; you decide how to resolve before implementation)

✓ BLOCK modeling if:
  - A blocking gap affects the phase we're entering
  - Unclear scope boundary blocks a phase
  - Ambiguous responsibilities prevent automation modeling
  - Unresolved policies affect the modeling phase

✓ REJECT fields/commands/automations that:
  - Have no storming source (invented)
  - Imply unstated business rules (inferred from "common sense")
  - Store PII (Policy #2 blocks immediately; no exceptions without explicit amendment)
  - Belong to out-of-scope systems (violate boundaries)

✗ DEFER with "ask expert later":
  - All gaps are reviewed before implementation; none deferred

✗ ACCEPT "implied by" or "obviously needed":
  - Must be explicit in storming; inference not allowed

✗ MODEL around unresolved gaps:
  - Blocking gaps stop phase progression; we clarify first
```

### Step 6: Create Blocking vs. Flagged Gap Inventory

Before proceeding to Phase 1 (screen modeling):

```
BLOCKING GAPS (MUST RESOLVE BEFORE PHASE 1)
─────────────────────────────────────────────────────────────
[List any gaps that prevent screen modeling]
- Uncertain scope boundaries → affects which screens are in/out
- Ambiguous happy-path → affects which screens are needed
- Unclear actor responsibilities → affects screen ownership

Action: EXPERT MUST CLARIFY before proceeding to screen modeling.

FLAGGED GAPS (Proceed to Phase 1 but require expert review)
─────────────────────────────────────────────────────────────
[List gaps that will be revisited during modeling]
- Data flow ambiguities (e.g., "who provides address?")
- Ownership questions (e.g., "who calculates price?")
- Responsibility questions (e.g., "who sends SMS?")

Action: Phase 1 models screens with gaps noted; Phase checkpoints require expert sign-off.

PII BOUNDARY (AUTO-REJECTED, no exceptions without policy amendment)
─────────────────────────────────────────────────────────────
Policy #2: "System does not access or store personal data"
- NO customer name, email, address storage in ANY projection
- NO customer ID storage in out-of-scope systems
- Token/reference to customer only where business-critical (e.g., order linkage)
  and expert explicitly confirms it's safe under Policy #2

Exception process: If modeling discovers a business need for PII, BLOCK, flag as gap,
expert must decide to AMEND Policy #2 or use alternative (token, lookup, etc.)
```

## Authority Log Setup

Create an authority log to track each modeling decision's source and resolution status:

```
AUTHORITY LOG (With Gap Status)
─────────────────────────────────────────────────────────────
[As modeling progresses, each phase will log:]

Screen: [Name]
  Source: Storming event [Event #X] / Decision point
  Blocking gaps resolved: YES / NO
  Status: ✓ (grounded) or ⚠ (flagged gap) or ✗ (rejected)

Command: [Name]
  Triggers Event: [Event #X from storming]
  Blocking gaps resolved: YES / NO
  Status: ✓ or ⚠ or ✗

Projection Field: [Field Name]
  Derives from: [Event(s), Policy(ies), or explicit requirement]
  Blocking gaps resolved: YES / NO
  Status: ✓ or ⚠ or ✗
  PII check: No customer contact/identity (SAFE) / Requires expert approval (DEFERRED) / Rejected (blocked)

Automation: [Name]
  Executes Policy: [Policy from storming]
  Blocking gaps resolved: YES / NO
  Status: ✓ or ⚠ or ✗

GAPS INVENTORY:
[Gap description]
  Category: [Missing fact / Uncertain policy / Ambiguous boundary / Ambiguous responsibility]
  Blocks phase: [Phase X: BLOCKS] or [Flagged: review before implementation]
  Resolution: [What expert must decide]
  Status: [Open / Clarified / Deferred pending expert sign-off]
```

## Intake Checkpoint

Before proceeding to Phase 1 (screen modeling):

- ✅ Storming artifact imported and locked
- ✅ Blocking gaps identified and listed
- ✅ Blocking gaps **resolved or expert confirms understanding** (no proceeding with unresolved blockers)
- ✅ Flagged gaps listed with expert review requirements
- ✅ Scope boundaries extracted and boundary violations will be auto-rejected
- ✅ PII boundary (Policy #2) understood as **non-negotiable without policy amendment**
- ✅ Grounding rules explained to expert
- ✅ Authority log created (empty, ready for phases)
- ✅ Expert confirms: "I understand that modeling elaborates storming, unresolved gaps block progression, and PII is rejected upfront"

**Declaration:** "Intake complete. Storming is locked. Blocking gaps resolved. We will now model elaborations that derive from confirmed facts, flag gaps for your review (not deferral), and block phase progression if boundary violations or unresolved gaps surface. Proceeding to [Phase 1: screen-state-modeling]."

## Guardrails (Call Utilities)

- **source-grounding-check**: Every modeling element must have traceable source; if not, flag or block
- **boundary-violation-check**: Reject any element touching OUT-OF-SCOPE systems or storing PII
- **gap-detection-check**: Flag gaps; require expert clarification before implementation
- **authority-log-update**: Record source, gap status, and resolution for every element

## Non-Negotiable Rules

```
1. MODELING ELABORATES STORMING; IT DOES NOT REINVENT IT.

   Domain facts (events, policies, boundaries, actors) → LOCKED
   Modeling structures (screens, commands, projections) → CREATED during modeling
   
   ✓ Element if: Traces to storming or expert-confirmed requirement
   ✗ Element if: Inferred, implied, or "commonly needed"

2. UNRESOLVED BLOCKING GAPS PREVENT PHASE PROGRESSION.

   Blocking gaps = gaps affecting the phase you're about to enter
   ✗ Do NOT proceed if blocking gap exists
   ✓ Do NOT defer to "ask expert later"
   ✓ DO ask expert NOW; resolve before proceeding

3. PII BOUNDARY IS NON-NEGOTIABLE.

   Policy #2: No customer contact/identity storage
   ✗ NO exceptions without explicit policy amendment
   ✗ NO tokens/workarounds as substitutes for decisions
   ✗ NO deferral to expert ("we'll decide in implementation")
   ✓ If business need discovered, BLOCK and flag gap
   ✓ Expert decides to amend policy or use alternative

4. FLAGGED GAPS REQUIRE EXPERT SIGN-OFF BEFORE IMPLEMENTATION.

   Flagged gaps (not blocking but unresolved):
   ✓ Identified and logged during modeling
   ✓ Expert reviews and decides during phase checkpoints
   ✗ NOT deferred to "ask later" or "we'll figure it out"
   ✗ NOT modeled around; gaps are explicit and addressed
```
