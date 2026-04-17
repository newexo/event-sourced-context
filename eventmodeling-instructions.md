# Step 1: Lay out screens (UI states)

You start by mapping what a user sees, in order, as the system’s state changes. Treat each screen as a distinct application state reconstructed from past events. Name the screen by what it shows, not how it looks. This anchors everything else you will define later.

## What to produce

Create a stack of “screen cards.” One card per distinct state.

Screen card template

* Name
* Purpose in the journey
* Actor who sees it
* Inputs a user can provide here
* Data the screen must show
* Preconditions that must already be true
* Where this screen appears in the sequence
* Which command(s) the user can launch from here
* Which event(s) you expect to see after those commands
* Notes for roles or visibility rules

This ties each screen to user intent and later to projections and events. Every screen you keep will need a read model in Step 4; plan for that now.

## How to do it

1. Set scope and path
   Pick one end-to-end scenario and walk it left to right. One scenario per row if you model on a wall or canvas. Keep screens in user order, not system order.

2. Name the states, not the UI
   Use names like “Enter Dice Roll Command,” “Roll Result View — Public,” “Roll Result View — Private,” “Invalid Expression Feedback,” “Session History.” Avoid layout words. You describe what the user can see or do at that point.

3. Capture inputs on each screen
   List the specific user actions available on that screen. You will turn each action into a command in Step 2, so keep the names concrete and imperative in your notes.

4. Capture the data each screen must show
   Write the fields the screen needs. You will back these with projections in Step 4, so only list information that you can derive from events.

5. Mark actors and visibility
   Write who sees the screen: player, DM, audience, admin. Note privacy rules, such as “private to DM and roller until reveal.” This will guide translation boundaries and access rules later.

6. Place the screens on a timeline
   Lay cards left to right in the order users experience them. Insert error or alternate outcome screens where they actually happen. This visual sequence becomes the top lane of your event model.

7. Check completeness
   For each screen, ask:

* Can a user act here? If yes, you must define a command in Step 2.
* Does this screen show state? If yes, you must define a projection in Step 4.
* Does a different role see a different state? If yes, make a separate screen card.
  This mirrors the quality checks used in the dice transcript and prevents gaps.

## Worked example: dice rolling (text UI like Slack/Discord)

Screen cards you should create now

1. Enter Dice Roll Command
   Purpose: user types a roll expression.
   Actor: player or DM.
   Inputs: text like “/roll 2d6+1”, optional tag.
   Data shown: syntax help hint.
   Preconditions: user belongs to session.
   Launches: SubmitDiceRoll.

2. Roll Result View — Public
   Purpose: show the evaluated result to everyone permitted.
   Actor: all session participants.
   Data shown: expression, individual dice, modifiers, total, roller, timestamp, tag.
   Preconditions: system accepted a valid public roll.

3. Roll Result View — Private
   Purpose: show a private result to the roller and DM.
   Actor: roller, DM.
   Data shown: same fields as public, marked private.
   Preconditions: system accepted a private roll.

4. Invalid Expression Feedback
   Purpose: explain why input failed.
   Actor: issuing user.
   Data shown: error message and the original input.
   Preconditions: parse or validation failed.

5. Session History
   Purpose: list recent public rolls.
   Actor: all session participants.
   Data shown: list of public roll entries.
   Preconditions: at least one public roll exists.

6. DM Tools Panel
   Purpose: tools for faked or hidden rolls and reveal actions.
   Actor: DM only.
   Data shown: controls and audit notes.
   Preconditions: DM role verified at translation boundary.

These names match the guidance to keep screens focused on the state the user sees, not visuals, and map directly to later commands and projections.

## Pitfalls to avoid

* Mixing screens with commands. A button like “Roll” is not a screen. Keep the screen card about the state; list actions separately for Step 2.
* Hiding role-specific screens inside one card. Separate cards when data or permissions differ by role.
* Listing data that you cannot derive from events. If you cannot trace it to events, do not put it on the screen; you will not be able to build the projection later.

## Definition of done for Step 1

* You have a left-to-right row of named screen cards that cover the scenario’s happy path and error paths.
* Each card lists actor, inputs, and the data the user must see.
* Each card names at least one action to become a command in Step 2.
* You can explain the user journey by reading the screens in order, like a comic strip.

If you want, I can turn the example cards above into a one-page worksheet you can print and use during your session.

Here’s how to approach **Step 2: Define User Commands**, elaborated so that even a novice product manager can apply it effectively. This explanation draws on the event modeling instructions, the dice-rolling domain glossary, and general guidance on event-sourced commands.

---

### Step 2: Define User Commands

**Purpose**
Commands represent the *user’s intent to change system state*. They are not the changes themselves (that’s what events capture). Commands are always phrased as present-tense actions initiated by an actor (e.g., `SubmitDiceRoll`, `RevealRoll`, `CancelOrder`).

---

#### 1. Connect commands to screens

* Start with each screen or UI state identified in Step 1.
* Ask: *What can the user do here that tells the system to make a change?*
* Only include *user-initiated actions*. System-initiated commands come later (in automation).

---

#### 2. Name commands clearly

* Use **present tense** and **actor-driven** verbs.

  * `SubmitDiceRoll` (not “Dice Rolled”)
  * `RevealRoll` (not “Roll Revealed”)
* Use the **ubiquitous language** from the storming glossary so everyone shares the same terms.

---

#### 3. Define preconditions

* Each command has conditions that must be true before the system accepts it.
* Example for `SubmitDiceRoll`:

  * The dice expression must be valid (not malformed).
  * The actor must be authorized (player or DM).
* If preconditions fail, the system records an error event (e.g., *Dice Roll Rejected – Malformed Expression*).

---

#### 4. Attach the actor

* Record **who issues the command**.
* Example:

  * `SubmitDiceRoll` → initiated by Player or DM
  * `RevealRoll` → initiated by Roller or DM

---

#### 5. Record data required

* Each command must specify its **inputs**.
* Example `SubmitDiceRoll`:

  * `roller_id`
  * `dice_expression`
  * `recipients` (who should see the result)
  * `visibility` setting
  * Optional `tag`

---

### Worked Example: Dice Rolling Application

**Screen: Enter Dice Roll Command**

* Command: `SubmitDiceRoll`
* Preconditions: Expression must be valid, roller authorized
* Actor: Player or DM
* Data: roller\_id, dice\_expression, recipients, visibility, tag

**Screen: Roll Result View — Public**

* Command: `RevealRoll`
* Preconditions: Actor must be roller or DM
* Actor: Roller or DM
* Data: roll\_tag, new\_recipients

**Screen: DM Fakes a Roll**

* Command: `ClaimDiceResult`
* Preconditions: Actor must be DM, claimed result must fall within range
* Actor: DM
* Data: dice\_expression, claimed\_result, recipients, visibility

---

### Checklist for the Product Manager

For each screen:

1. Write down the **command name** in action-oriented language.
2. State **who can issue** it.
3. List the **data it requires**.
4. Specify the **preconditions**.

If you can answer all four for every screen, Step 2 is complete.

---

Would you like me to take the **“Player Rolls Dice Publicly”** slice we discussed earlier and write out the **full set of commands** for that slice, so you can see how this looks when applied end-to-end?

Alright — let’s go carefully through **Step 3: Define Domain Events**, in a way that a novice product manager could follow and apply. This builds directly on the commands from Step 2.

---

## Step 3: Define Domain Events

**Purpose**
Events are the *facts the system records* when a command has been accepted and processed. They are the authoritative history of what happened.

* Events are **immutable**: once written, they can never be changed or deleted.
* Events are **business-relevant facts**: they describe outcomes, not technical details.
* Events are always named in **past tense** to reflect something that already happened.

---

### 1. Connect events to commands

* Start with each command from Step 2.
* Ask: *If this command succeeds, what fact has now become true that we need to remember forever?*
* Write that fact as an event.

---

### 2. Name events clearly

* Always past tense, in the **ubiquitous language** (the shared glossary from event storming).

  * Good: `DiceRolledAndResultBroadcast`
  * Bad: `RollResultMessage` (too technical)
* One command may produce multiple events if there are different possible outcomes (success vs. failure).

---

### 3. Define event content

* Decide what **data must be carried in the event** so projections and automations can use it.
* Only include business-relevant data. Avoid technical artifacts like database IDs unless necessary.

---

### 4. Capture error outcomes too

* If a command can fail in a meaningful way, model that as a separate event.
* Example: `SubmitDiceRoll` can fail with `DiceRollRejected_MalformedExpression`.
* This way, the system has a record of failures, not just successes.

---

### Worked Example: Dice Rolling Application

**Command: SubmitDiceRoll**

* Success event: `DiceRolledAndResultBroadcast`

  * Data: roller\_id, expression, individual\_rolls, total, recipients, tag, timestamp
* Failure event: `DiceRollRejected_MalformedExpression`

  * Data: roller\_id, invalid\_expression, error\_message, timestamp

**Command: RevealRoll**

* Success event: `DiceRollRevealedToAudience`

  * Data: roll\_id, revealing\_actor, recipients, timestamp
* Failure event: `RevealDenied_UnauthorizedActor`

  * Data: roll\_id, actor\_attempt, timestamp

**Command: ClaimDiceResult** (DM faking a roll)

* Success event: `DiceResultClaimedByDM`

  * Data: dm\_id, expression, claimed\_result, recipients, timestamp
* Failure event: `FakedRollRejected_ResultOutOfRange`

  * Data: dm\_id, expression, attempted\_result, timestamp

---

### 5. Checklist for the Product Manager

For each command:

1. Write the **event name** in past tense.
2. Record what **data fields** must be included.
3. Define any **failure events** that capture error paths.
4. Confirm the event is a **fact worth remembering forever** — not just a temporary message.

---

By the end of this step, you will have a **complete list of events** that form the backbone of the event log. Every future projection, automation, and test scenario will rely on these events.

---

Would you like me to now **list the complete set of events for all six screen flows** we mapped in Step 1 (public roll, private roll, invalid input, history view, DM tools, etc.), so you have a ready-made event catalog for the dice application?

## Step 4: Define Projections (Read Models)

**Purpose**
Projections are processes that listen to domain events and update **read models**. A read model is the structured data needed to populate a specific screen. Every piece of information on a screen must come from a projection that derives its state from past events.

---

### 1. Connect projections to screens

* Return to each screen identified in Step 1.
* Ask: *What information must this screen show?*
* Define a read model that provides that data.

---

### 2. Link projections to events

* For each field in the read model, identify which event(s) will update it.
* Projections never invent state; they only apply changes from events.

---

### 3. Keep projections simple

* No business rules in projections.
* Each projection is deterministic and idempotent: replaying the same events always produces the same read model.

---

### Worked Example: Dice Rolling Application

**Screen: Roll Result View — Public**

* Projection: `PublicRollsView`
* Data: roller\_id, dice\_expression, individual\_rolls, total, tag, timestamp
* Events used:

  * `DiceRolledAndResultBroadcast` → append entry

**Screen: Roll Result View — Private**

* Projection: `PrivateRollsView`
* Data: roller\_id, dice\_expression, individual\_rolls, total, visibility, tag, timestamp
* Events used:

  * `DiceRolledAndResultPrivatelyShared` → store entry visible only to roller and DM
  * `DiceRollRevealedToAudience` → update entry to expand visibility

**Screen: Invalid Expression Feedback**

* Projection: `RollErrorLogForIssuer`
* Data: roller\_id, invalid\_expression, error\_message, timestamp
* Events used:

  * `DiceRollRejected_MalformedExpression` → append error

**Screen: Session History**

* Projection: `RollHistoryByTag`
* Data: list of roll results filtered by tag or session
* Events used:

  * `DiceRolledAndResultBroadcast` → append to list
  * `DiceRollRevealedToAudience` → expand entries

**Screen: DM Tools Panel**

* Projection: `DMControlView`
* Data: pending private rolls, claims of fake results, audit log of reveals
* Events used:

  * `DiceResultClaimedByDM` → record claim
  * `FakedRollRejected_ResultOutOfRange` → record rejection
  * `DiceRollRevealedToAudience` → update reveal history

---

### 4. Checklist

For each screen:

1. Define the projection name.
2. List the fields shown on the screen.
3. Link each field to the events that update it.
4. Confirm no data appears that cannot be derived from events.

## Step 5: Define Automations (System-Initiated Commands)

**Purpose**
Automations describe how the system reacts to events on its own, without direct user action. They capture business rules, validations, and workflows that must always happen when certain events occur. Each automation is written as a causal chain: **Event → System Command → Event**.

---

### 1. Identify triggering events

Look at your event list from Step 3. For each event, ask:

* *Does the system need to do something automatically when this event occurs?*
* *Is there a business rule that must always be enforced here?*

---

### 2. Define the system command

When an automation is required, define the command the system issues. System commands are named in present tense just like user commands but are initiated internally.

---

### 3. Define the resulting event

Each system command produces an event that records what happened. Automations therefore extend the event timeline with additional facts.

---

### Worked Example: Dice Rolling Application

**Automation 1: Validation of dice expressions**

* Triggering Event: `SubmitDiceRoll` command is received.
* System Command: `ValidateDiceExpression`.
* Success Event: `DiceRollValidated`.
* Failure Event: `DiceRollRejected_MalformedExpression`.

**Automation 2: Evaluate dice rolls**

* Triggering Event: `DiceRollValidated`.
* System Command: `EvaluateDiceRoll`.
* Event: `DiceRolledAndResultCalculated` (stores individual rolls and total).

**Automation 3: Distribute results**

* Triggering Event: `DiceRolledAndResultCalculated`.
* System Command: `DistributeRollResult`.
* Event (public): `DiceRolledAndResultBroadcast`.
* Event (private): `DiceRolledAndResultPrivatelyShared`.

**Automation 4: Reveal to new recipients**

* Triggering Event: `DiceRollRevealedToAudience`.
* System Command: `PushRevealToRecipients`.
* Event: `RollResultDeliveredToNewRecipients`.

**Automation 5: Handle fake rolls by DM**

* Triggering Event: `ClaimDiceResult`.
* System Command: `ValidateClaimedResult`.
* Success Event: `DiceResultClaimedByDM`.
* Failure Event: `FakedRollRejected_ResultOutOfRange`.

---

### 4. Checklist

For each automation:

1. Write down the **triggering event**.
2. Define the **system command** the application issues automatically.
3. Define the **resulting event(s)**.
4. Place the chain explicitly on the timeline as Event → System Command → Event.

This ensures all business rules and background workflows are visible in the model, not hidden in code.

## Step 6: Define Translation Boundaries (External Inputs)

**Purpose**
Translation boundaries mark the points where external systems interact with your application. At these points, incoming data is validated and translated into internal commands or events. This prevents external systems from mutating state directly and keeps the event log consistent and trustworthy.

---

### 1. Identify external systems

List all systems and sources of input outside your control. Typical examples:

* Chat platforms (Slack, Discord, etc.)
* Identity providers (OAuth, SSO, session tokens)
* Clocks and schedulers (timestamps, timers)
* Third-party APIs (payment providers, external dice rollers)

---

### 2. Define the input format

For each external system, note what kind of input arrives. Is it a chat command (`/roll 2d6+1`), a token, or a scheduled trigger? Be precise about what data the external system provides.

---

### 3. Validate input

Define the checks that must happen before the input is accepted. Examples:

* Does the user exist in the current session?
* Is the identity provider’s token valid and unexpired?
* Is the chat command syntax correct?
* Is the timestamp from a trusted source?

---

### 4. Translate into internal commands/events

Map each valid external input to an internal command or event in your system. This ensures state changes only occur through the modeled command/event pipeline.

---

### Worked Example: Dice Rolling Application

**External System: Chat Platform (Slack/Discord)**

* Input: `/roll 2d6+1 public tag=attack`
* Validation: Check user is in the session, syntax is valid.
* Translation: `SubmitDiceRoll` command with roller\_id, dice\_expression, recipients, visibility, tag.

**External System: Identity Provider**

* Input: OAuth access token.
* Validation: Verify signature, expiration, and role (player, DM).
* Translation: `AuthenticateActor` event confirming session participation.

**External System: Clock**

* Input: Current timestamp.
* Validation: System time source must be trusted.
* Translation: Timestamp field added automatically to all events.

**External System: Admin Interface (DM tooling)**

* Input: `/claim 1d20=15 private tag=stealth`
* Validation: Check actor is DM, claimed result is within range.
* Translation: `ClaimDiceResult` command with dice\_expression, claimed\_result, recipients, visibility, tag.

---

### 5. Checklist

For each external input:

1. Name the **external system**.
2. Define the **input format**.
3. Specify the **validation rules**.
4. State the **internal command or event** created.

This ensures that no external data bypasses your system’s event-driven design.

## Step 7: Compose the Timeline and Define Vertical Slices

**Purpose**
The timeline shows the entire system as a sequence of interactions moving left to right. Each vertical slice runs from user intent through system response and back to what the user sees. A slice is the smallest testable and implementable unit of system behavior.

---

### 1. Build the timeline

* Place **screens** at the top lane.
* Place **commands** directly beneath the screens that launch them.
* Place the resulting **events** below commands.
* Place **projections** under the events, showing how data changes.
* Place **automations** where events trigger system commands.
* Place **translation boundaries** at the edges, where inputs from external systems become internal commands.
* Move left to right, following how the user experiences the system.

---

### 2. Identify vertical slices

* A slice is a complete flow: **Screen → Command → Event(s) → Projection → New Screen**.
* Mark slices clearly, so each can be built, tested, and delivered independently.
* A slice must include success and error outcomes where relevant.

---

### Worked Example: Dice Rolling Application

**Slice 1: Player Rolls Dice Publicly**

* Screen: *Enter Dice Roll Command*
* Translation: Chat `/roll 2d6+1 public` → `SubmitDiceRoll`
* Command: `SubmitDiceRoll`
* Automations: Validate → Evaluate → Distribute
* Events:

  * `DiceRollValidated`
  * `DiceRolledAndResultCalculated`
  * `DiceRolledAndResultBroadcast`
* Projection: `PublicRollsView`
* Screen: *Roll Result View — Public*

**Slice 2: Player Rolls Dice Privately (DM sees too)**

* Screen: *Enter Dice Roll Command*
* Translation: `/roll 1d20 private` → `SubmitDiceRoll`
* Command: `SubmitDiceRoll`
* Automations: Validate → Evaluate → Distribute
* Events:

  * `DiceRollValidated`
  * `DiceRolledAndResultCalculated`
  * `DiceRolledAndResultPrivatelyShared`
* Projection: `PrivateRollsView`
* Screen: *Roll Result View — Private*

**Slice 3: Invalid Expression Rejected**

* Screen: *Enter Dice Roll Command*
* Translation: `/roll 2dd20` → `SubmitDiceRoll`
* Command: `SubmitDiceRoll`
* Automation: Validate fails
* Event: `DiceRollRejected_MalformedExpression`
* Projection: `RollErrorLogForIssuer`
* Screen: *Invalid Expression Feedback*

**Slice 4: Player Reveals Private Roll**

* Screen: *Private Roll Result View*
* Command: `RevealRoll`
* Event: `DiceRollRevealedToAudience`
* Projection: `PublicRollsView` updated with revealed result
* Screen: *Roll Result View — Public*

**Slice 5: DM Claims Fake Result**

* Screen: *DM Tools Panel*
* Command: `ClaimDiceResult`
* Automation: Validate claim
* Success Event: `DiceResultClaimedByDM`
* Failure Event: `FakedRollRejected_ResultOutOfRange`
* Projection: `DMControlView`
* Screen: *DM Tools Panel Updated*

**Slice 6: Session History View**

* Screen: *Session History*
* Projection: `RollHistoryByTag` (built from prior roll events)
* Screen: *Session History Updated*

---

### 3. Checklist

For each slice:

1. Name the slice.
2. Identify the **starting screen**.
3. Show the **translation boundary** that turns input into a command.
4. Place the **command** and all resulting **events**.
5. Show which **projections** update.
6. Identify the **ending screen** the user sees.
7. Confirm the slice is independently testable.
