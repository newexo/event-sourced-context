# event-sourced-context

Reference materials and reusable Claude Code skills for event storming, event modeling, and event-sourced architectures.

## Contents

### Reference markdowns (at the repo root)

- `eventstorming-instructions.md` — workflow notes for running an event storming session.
- `eventmodeling-instructions.md` — workflow notes for the event modeling phases that follow storming.
- `eventsourcing-docs.md` — notes on the Python `eventsourcing` library.
- `understanding_eventsourcing.md` — background reading on event sourcing as a pattern.

### Skills (`skills/`)

Thirteen Claude Code skills, organized into two phases. Each is a directory containing a `SKILL.md`.

**Event storming (7 skills)**

| Skill | Purpose |
|---|---|
| `product-orientation-for-event-storming` | Gather context when only a one-sentence premise is given |
| `event-storming-orchestrator` | Manage the phase sequence of a session |
| `scope-definition-for-event-storming` | Establish initial IN/OUT scope boundaries |
| `event-discovery-for-event-storming` | Extract past-tense happy-path events |
| `event-refinement-for-event-storming` | Normalize naming, sequence events causally |
| `exception-discovery-for-event-storming` | Explore failure paths and alternate outcomes |
| `responsibility-and-language-review` | Consolidate actors, ownership, ubiquitous language |

**Event modeling (6 skills)**

| Skill | Purpose |
|---|---|
| `intake-for-event-modeling` | Start modeling from a completed storming artifact |
| `screen-state-modeling-for-event-modeling` | Elaborate events into screens |
| `command-modeling-for-event-modeling` | Map commands to triggering events |
| `projection-modeling-for-event-modeling` | Design read models grounded in events |
| `automation-and-side-effects-for-event-modeling` | Map automations to policies and events |
| `translation-boundary-mapping-for-event-modeling` | Define system-to-system integration points |

## Using the skills on another machine

The skills directory is a flat list of skill directories. To activate them in Claude Code:

    cp -r skills/* ~/.claude/skills/

or symlink individual ones:

    ln -s "$(pwd)/skills/event-storming-orchestrator" ~/.claude/skills/

After activation, Claude Code discovers them at session start.
