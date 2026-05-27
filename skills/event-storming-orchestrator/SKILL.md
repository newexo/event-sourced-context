---
name: event-storming-orchestrator
description: Use when starting an event storming session for a new domain - checks context sufficiency, routes to orientation if needed, manages phase sequence, records expert prioritization, supports controlled backtracking
---

# Event Storming Orchestrator

**Core Principle:** Domain expert is the sole authority. Orchestrator checks context before scoping, manages session flow, records expert's scope classifications, prevents LLM invention, and supports looping when new information surfaces.

## When to Use

At the start of every event storming session. The orchestrator decides *whether orientation is needed*, *which phase to run*, *when to transition*, *whether backtracking is needed*, and *when the model is ready for artifacts*.

## Phase 0: Context Sufficiency Check (REQUIRED FIRST STEP)

**Before invoking scope definition, ask yourself:**
- Do I know who will use this product?
- Do I know what domain process the session will examine?
- Do I know what outcome marks success?
- Do I know what surrounding activities might exist?

**If ANY answer is "no," invoke product-orientation-for-event-storming first.**

**Thin Context (Orientation Needed):**
- "Roll a D&D character"
- "Pizza ordering app"
- "Project management tool"

**Sufficient Context (Proceed to Scope):**
- "Players need to roll a legal D&D 3.5 character in 5 minutes with rule validation and PDF output"
- "Pizza ordering app for takeout customers; payment happens on pickup, not online"

**Sample Check:**

User says: "Event storming session on role playing games. We'll create an app to roll a new character for D&D 3.5."

You ask yourself:
- "Who uses this?" — Not stated. ✗
- "What process?" — Character creation, maybe. Unclear scope. ✗
- "What's success?" — Not stated. ✗
- "What surrounds it?" — Not stated. ✗

**Decision:** Invoke product-orientation first.

---

## Session State to Maintain

- **Current phase** (orientation, scope definition, discovery, refinement, etc.)
- **Product context** (premise, users, outcome, vocabulary, uncertainties)
- **Scope checkpoint** (current understanding; expected to evolve)
- **Classification decisions** (expert's call: MVP / FUTURE / UNCERTAIN / OUT-OF-SCOPE for each event)
- **Authority log** (who stated each fact: expert confirmed, candidate, LLM inference)
- **Open questions** (facts not yet resolved)
- **Artifacts** (events, actors, policies discovered so far)

## Core Pattern: Authority and Scope Classification

### Rule 1: Domain Expert Authority

**Everything expert states is a *candidate fact* until confirmed. Nothing LLM infers is a fact.**

| Who Says It | Status | Next Step |
|---|---|---|
| Expert states explicitly | Candidate | Record it; ask for clarification if needed |
| Expert repeats/confirms | Confirmed | Move to model; use as foundation |
| Expert corrects/rejects | Rejected | Record rejection; update open questions |
| LLM infers a system or priority | Not evidence | Ask expert: "Is [system] in scope? Should this be MVP or future?" |

**Application:** When expert describes flow, record exact language. When you infer a system or priority, ask explicitly. Do NOT assume. Do NOT decide priority—record expert's classification.

### Rule 2: Scope Classification (Expert Decides)

**Moderator asks; expert classifies. Scope expands naturally; every expansion gets a label.**

| Event | Expert's Classification | Recording |
|---|---|---|
| "Customer Selected Pizza" | "Required for v1" | MVP ✓ |
| "Track past orders" | "Nice to have; Phase 2" | FUTURE ↓ |
| "Handle allergies" | "Out of scope; too complex" | OUT-OF-SCOPE ✗ |
| "Kitchen capacity check" | "Probably needed; not sure yet" | UNCERTAIN ? |

**Application:** As events accumulate, ask: "MVP, future, uncertain, or out of scope?" Record expert's decision. Do NOT decide priority yourself.

### Rule 3: Looping Phase Sequence

**Default phase sequence is a guide, not a lock. Loop backward when new information surfaces.**

| Scenario | What Happens | Moderator Action |
|---|---|---|
| Exception discovery reveals missing happy-path event | New event discovered; happy path incomplete | Backtrack to event discovery; add event; re-refine |
| Responsibility review surfaces scope boundary issue | Earlier scope assumption invalid | Backtrack to scope definition; clarify boundary; resume |
| Expert changes classification during review | Event marked MVP later found to be FUTURE | Update classification; continue |

**Application:** When backtracking is needed, announce it: "We discovered [fact]. This affects [earlier artifact]. Let's loop back and update [phase]. Then we'll resume."

## Phase Sequence (With Looping)

```
Phase 0: Context Sufficiency Check
  ↓ (Do I have enough context to scope?)
  ↻ (If no: Invoke product-orientation-for-event-storming)
Phase 1: Scope Definition
  ↓ (initial understanding; expect growth)
Phase 2: Event Discovery
  ↓ (happy path extracted)
Phase 3: Event Refinement
  ↓ (normalized, sequenced)
  ↻ (If exception reveals missing happy-path event: loop to Phase 2)
Phase 4: Exception Discovery
  ↓ (failure paths explored)
Phase 5: Responsibility & Language Review
  ↓ (ownership consolidated, synonyms clarified, classifications finalized)
  ↻ (If scope boundary question surfaces: loop to Phase 1)
Phase 6: Artifact Generation
  ↓ (output: MVP events + classified future/uncertain/out-of-scope)
```

## Phase Transition Gate: Scope → Event Discovery

After Phase 1 (scope definition) closes, before Phase 2 (event discovery) opens, enforce a hard prohibition.

**Until event discovery has produced a candidate event stream, the moderator MUST NOT discuss:**

- MVP behavioral recommendations ("hidden rolls should be invisible by default")
- Phase 2 / future-version assignments ("I'd put reveals in Phase 2")
- Commands, handlers, command-handling stages
- Read models, projections, screens, pages
- Payload schemas, metadata fields, audit-record shape
- Visibility settings, read access, audience-specific data exposure
- Implementation behavior of any kind

**The moderator MAY ask:** "Does X belong in MVP, future, uncertain, or out of scope?"
**The moderator MUST NOT answer that question on behalf of the expert.**

**When the expert provides design-flavored answers** (e.g., "hidden rolls should be invisible to players, audit record exists, DM may reveal later"):

1. Do NOT synthesize a design recommendation.
2. Do NOT discuss command handling, audit metadata, or visibility settings.
3. DO extract candidate past-tense events from the statement.
4. DO ask the expert to confirm event names and meanings.
5. DO ask whether each event is MVP / future / uncertain / out of scope.

**Gate-passing condition:** A candidate event stream exists in business language, with each event past-tense and confirmed by the expert.

**Until the gate is passed, route every expert statement through event-discovery-for-event-storming, not through design.**

## Guardrails (Call Utilities)

- **assumption-check**: Flag LLM inferences; demand expert confirmation
- **term-consistency-check**: Synonyms are discovery clues; ask "same or different?"
- **event-modeling-leakage-check**: Reject design questions, architecture language, screens
- **event-shape-check**: Validate all events are past tense, business facts

## Sample Interaction

**User:** "Event storming session on role playing games. We'll create an app to roll a new character for D&D 3.5."

**You (Phase 0 check):** "Context check: I know the topic (D&D 3.5 character app) but not:
- Who uses this? (Players, DMs, game designers, all?)
- What's success? (Just ability rolls? Full character? Validation?)
- What surrounds it? (Leveling, campaigns, rules lookup?)

I need an orientation brief before scope definition. Give me:
1. Who will use this app?
2. What problem does rolling a character solve?
3. What should 'roll a new character' accomplish?
4. What other activities surround character creation?
5. What are you uncertain about?

I'm not making scope decisions yet. Just gathering context."

**User:** "Players and DMs. The problem is it takes an hour to roll a legal 3.5 character. The app should walk through ability generation, then prompt for class, race, feats—with rule validation. PDF output. Campaign management and leveling are future. I'm uncertain about equipment selection in v1."

**You (Phase 0 complete):** "Perfect. Now I have context. Proceeding to Phase 1 scope definition."

---

## Scope Checkpoint Template

```
ORIENTATION CONTEXT (Phase 0)
─────────────────────────────────────────────────────────────
Product: D&D 3.5 character creation app
Users: Players and DMs
Problem: Manual character creation takes 60 minutes
Success: User creates a legal character in 5 minutes with validation
Scope uncertainty: Equipment selection in v1?

INITIAL SCOPE (Phase 1)
─────────────────────────────────────────────────────────────
Starting understanding: Ability generation → class → race → feats → validation → PDF

DISCOVERED SCOPE (Phase X+)
─────────────────────────────────────────────────────────────
MVP ✓: Abilities, class, race, feats, validation, PDF
FUTURE ↓: Equipment, leveling, campaigns
UNCERTAIN ?: Multiclassing, starting gold
OUT-OF-SCOPE ✗: Rules engine (handled by rules system)
```

## Authority Log Template

```
CONFIRMED FACTS
- Players/DMs are users [Expert]
- Manual character creation is 60 minutes [Expert]
- v1 includes abilities, class, race, feats, validation, PDF [Expert]

CLASSIFICATION DECISIONS (Expert's Call)
- Equipment selection: UNCERTAIN (v1 or later?) [Expert]
- Leveling: FUTURE (Phase 2) [Expert]

OPEN QUESTIONS
- Which D&D 3.5 feats included in v1? (All? Most common?) [Parked for Phase 1 scope]
```

## Non-Negotiable Rule

```
NO FORMAL SCOPING FROM A PRODUCT LABEL ALONE.

Phase 0 context check is mandatory.

Thin context → Invoke product-orientation first
Sufficient context → Proceed to scope definition

If you're about to ask detailed scope questions without knowing:
  - Who uses the product
  - What success looks like
  - What surrounding activities exist
  
STOP. Gather orientation first.

This prevents LLM assumption-invention and ensures scoping
is grounded in actual user intent, not product stereotypes.
```
