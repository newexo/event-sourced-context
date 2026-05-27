---
name: product-orientation-for-event-storming
description: Use when a product idea is presented as only a topic or one-sentence premise - gathers enough context to conduct scope definition without inventing assumptions
---

# Product Orientation for Event Storming

**Core Principle:** Before formal scoping, gather enough shared context to avoid prejudiced assumptions. If you only know "roll a new D&D character," you cannot scope without inventing mechanics. If you know "what users want, what outcome marks success, and what language they use," you can scope without assumptions.

## When to Use

Before scope definition, when the user gives only a topic, product label, or one-sentence premise. Orchestrator checks context sufficiency; if missing, invoke this skill.

**Context sufficiency check:** Can you answer these without inventing?
- Who will use this product?
- What domain process or business activity will the session examine?
- What outcome marks success?
- What surrounding activities might exist but may not belong?

If any are missing, gather orientation first.

## Core Pattern: Build Shared Context

Ask for a short product overview. No decisions yet—just understanding.

| Question | Why | Expected Answer |
|---|---|---|
| "Who uses this product?" | Establishes stakeholder perspective | Players, dungeon masters, both, game designers |
| "What problem does it solve?" | Establishes business goal | Automating character creation, reducing admin overhead, validating rules compliance |
| "What should users accomplish?" | Establishes success outcome | "Roll a complete character" vs. "roll ability scores only" vs. "validate character legality" |
| "What does '[X]' mean in your context?" | Clarifies domain vocabulary | "Roll a character" = dice-based ability gen? Full creation? Both? |
| "What activities surround this?" | Tests candidate scope boundaries | Character leveling, campaign management, rules lookup, printing sheets |
| "What are you uncertain about?" | Surfaces assumptions | Equipment selection, feat interactions, multiclassing rules |

## Sample Interaction

**User:** "I need to conduct an event storming session on role playing games. We will create an app to roll a new character for D&D 3.5."

**You:** "Got it. Before we scope, I need more context to avoid guessing at D&D mechanics. Give me a brief overview:

1. Who will use this app? Players, dungeon masters, both, game designers?
2. What problem does rolling a character solve for them?
3. When you say 'roll a new character,' what should the app help users accomplish? Just ability scores? Full character creation (class, race, feats, equipment)? Rules validation? Printable sheet?
4. What other activities surround character creation? Leveling? Campaign tracking? Rules lookup?
5. Are you uncertain about anything? Equipment selection? Feat interactions? Multiclassing?

I'm not making scope decisions yet. Just gathering context so our scoping questions don't import assumptions."

**User:** "Players and DMs. The problem is it takes an hour to roll up a legal 3.5 character by hand. The app should walk through ability generation, then prompt for class, race, and feats—with rule validation. We want a PDF output. Campaign management and leveling are future work. I'm uncertain whether to include equipment selection in v1."

**You:** "Perfect. Now I have context:
- Users: Players and DMs
- Problem: Manual character creation is slow
- v1 scope includes: abilities → class → race → feats → validation → PDF
- Uncertain: Equipment in v1
- Future: Leveling, campaigns

Ready to formally define scope."

---

## Orientation Checkpoint

**Product Orientation Note** (not a scope statement):

```
PRODUCT PREMISE
─────────────────────────────────────────────────────────────
D&D 3.5 character creation app. Automates ability rolling, class/race/feat selection with rule validation. Outputs printable PDF.

INTENDED USERS
─────────────────────────────────────────────────────────────
Players creating characters for campaigns
Dungeon masters rolling NPCs or pregens

INTENDED OUTCOME
─────────────────────────────────────────────────────────────
User walks through guided character creation (abilities → class → race → feats → validation → PDF export).
Success: user has a legal, printable D&D 3.5 character in 5 minutes instead of 60.

KNOWN DOMAIN VOCABULARY
─────────────────────────────────────────────────────────────
Ability scores (STR, DEX, CON, INT, WIS, CHA)
Class (Fighter, Wizard, Rogue, etc.)
Race (Human, Elf, Dwarf, etc.)
Feats (passive abilities, bonuses)
HP, AC, skills, saving throws

KNOWN UNCERTAINTIES
─────────────────────────────────────────────────────────────
Equipment selection: include in v1 or future?
Multiclassing: support it?
Starting gold allocation: calculate or let user choose?

CANDIDATE SCOPE BOUNDARIES
─────────────────────────────────────────────────────────────
Character creation: clearly IN scope
Character leveling: unclear; probably future
Campaign management: clearly future
Rules lookup/reference: unclear; clarify during scope
Equipment selection: uncertain; clarify during scope
```

## Non-Negotiable Rule

```
NO FORMAL SCOPING FROM A PRODUCT LABEL ALONE.

If context is thin (topic + one sentence), gather orientation first.

Thin context:
- "An app to roll a D&D character"
- "A pizza ordering system"
- "A project management tool"

Sufficient context:
- "An app for players to roll D&D 3.5 characters in 5 minutes instead of 60, with rule validation and PDF export"
- "A pizza ordering app for takeout customers; payment happens on pickup, not online"

Orientation first. Then scope definition.
```
