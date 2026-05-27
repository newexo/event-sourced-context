---
name: event-discovery-for-event-storming
description: Use when extracting happy-path domain events from expert narrative - captures past-tense business facts, filters for business value, parks implementation details for later phases
---

# Event Discovery for Event Storming

**Core Principle:** Extract what *happened* in the business, not how the system implements it. The expert tells a story; extract domain events (past tense, business facts), ask "does this event matter to the business?", and park screens/technical details/implementation.

## First Action: Extract Candidate Events Before Anything Else

When the expert provides any statement after scope is set—**before asking any clarifying, policy, or design question**—do this:

1. **Identify the past-tense business facts the statement implies.** Each becomes a candidate event.
2. **For each candidate event, record:**
   - Event name (past tense; expert's business language)
   - Actor (who caused it, if known)
   - Trigger (what made it happen, if known)
   - Recipient or affected party (if known)
   - Confidence (HIGH / MEDIUM / UNCERTAIN)
   - Open questions
3. **Present the candidates back to the expert** and ask whether the names match the domain language.
4. **Then—and only then—ask scope or priority questions:** "Is each of these MVP, future, uncertain, or out of scope?"

**Example.** Expert says: "Hidden DM-only rolls should be invisible to players. The DM gets the result. The audit record exists. The DM may reveal the roll later. Invalid expressions are rejected."

**Wrong moderator move:** "My recommendation for MVP is that hidden rolls be completely invisible. I'd put reveals in Phase 2. Invalid expressions should be rejected at the command-handling stage."

**Right moderator move:** "I hear these candidate events:
- `Hidden Roll Requested`
- `Hidden Roll Resolved`
- `Hidden Roll Result Shared With DM`
- `Roll Hidden From Players`
- `Hidden Roll Revealed`
- `Dice Expression Rejected`
- `Roll Recorded For Audit` (if the audit fact matters at the domain level)

Do these names match the business language? For each: is it MVP, future, uncertain, or out of scope? And: when you say `Roll Hidden From Players`, does that mean no announcement at all, or does it mean players know a roll occurred but cannot see the result?"

## When to Use

After scope is frozen. Expert walks the happy path from start to end. You reframe each step as a past-tense business event and ask: "Did anyone care when this happened? Did it trigger something?"

## Core Pattern: Story to Events

1. **Elicit the story**: "Walk me through the happy path. Tell it like a story—what happens next?"
2. **Reframe as events**: Rephrase each step as past tense: "So → Customer Selected Pizza happened. Is that right?"
3. **Test business value**: "Did anyone in your business care? What triggered because of this?"
4. **Scope-check each event**: "Is that OUR event, or does [System] own it?"

| Expert Says | Reframe As Event | Keep or Park? |
|---|---|---|
| "Customer picks a pizza" | Customer Selected Pizza | ✓ Keep (business fact) |
| "We check if we can deliver" | Delivery Availability Checked | ✓ Keep (determination happened) |
| "We show them a confirmation page" | Order Confirmation Shown | ✗ Park (UI design, not event) |
| "System stores the order" | Order Stored | ✗ Park (technical detail) |

## Guardrails (Call Utilities)

- **event-shape-check**: Ensure past tense, business fact, not implementation
- **event-modeling-leakage-check**: Reject screens, pages, storage, logging, technical operations
- **scope-drift-check**: Confirm event is IN frozen scope; flag if boundary question
- **assumption-check**: Mark LLM inferences; ask expert to confirm

## Leakage Vocabulary (Pause Triggers)

If you find yourself about to use—or the expert uses, and you pick it up rather than rephrasing back to events—any of these phrases during discovery, **pause and re-route to event extraction**:

| Phrase | Why It's a Leak | Recovery Move |
|---|---|---|
| "command handling," "command handler" | Event modeling vocabulary | Rephrase: what *happened*? What business fact is this? |
| "metadata," "payload," "schema," "field" | Implementation shape, not domain event | Ask: did this fact matter in the business? What's the event name? |
| "MVP recommendation," "I'd put X in Phase 2" | Moderator usurping expert authority | Stop. Ask the expert to classify. |
| "stage," "step in the pipeline" | Process diagram, not event timeline | Rephrase: what business fact marks this stage? |
| "read access," "visibility setting," "audience" | Read-model design, not event | Ask: did the business care that this audience saw it? What event records the disclosure? |
| "audit record fields," "what we store" | Storage shape, not business fact | Ask: is the audit moment itself a domain event? |

Some of these terms become valid later (during event modeling or implementation). During event storming they signal the conversation has drifted out of business-fact discovery.

## Sample Interaction

**Expert:** "Customer opens the website, picks a pizza, enters their phone number, and we send an SMS confirmation."

**You:** "Clear flow. So → Customer Opened Website, → Customer Selected Pizza, → Customer Provided Phone Number, → Order Confirmation Sent. Is that complete? Anything between these steps?"

**Expert:** "That's it."

**You:** "For each one: did anyone in the business care? Did Customer Selected Pizza matter?"

**Expert:** "Yes. It triggers an order."

**You:** "Perfect. That's a business event. Phone number—does it matter?"

**Expert:** "Yes. We need it to confirm the order."

**You:** "Kept. Confirmation sent—business event?"

**Expert:** "Yes. Customer gets the SMS."

**You:** "Then we've got the happy path. Any events we missed? Between pizza selection and phone entry?"

**Expert:** "We check if delivery is available to their address."

**You:** "→ Delivery Availability Determined. Does that event matter?"

**Expert:** "Yes. If we can't deliver, customer gets alternatives."

**You:** "Business event, kept. Scope: us or external system?"

**Expert:** "Delivery System owns the check. We call them."

**You:** "Recorded: Delivery System event; we query it. Happy path complete?"

**Expert:** "Yes."

---

## Candidate Events Checkpoint

Record (expert's exact language):
- Event name (past tense, business term)
- Confidence (HIGH/MEDIUM/UNCERTAIN)
- What matters (why the business cares)
- Scope (OUR event or external)
- Ordered list of events (not sequenced yet; just "this came after that in the story")

## Non-Negotiable Rule

```
ONLY THE EXPERT'S STATED EVENTS ARE RECORDED.

Do NOT invent:
- Events the expert didn't mention
- Validation steps or technical operations
- Error cases (those are exception discovery)
- Consequences the expert didn't state

If you think an event is missing, ask: "Is there anything between A and B?"
Wait for the expert's answer. Never invent.
```
