# cobra-shared

Shared rules, scoring logic, validation, and protocol message schemas for **Cobra** — a real-time multiplayer Least Count card game.

## What is Least Count?

Least Count (also known as Cobra) is a popular card game where players aim to minimize the total point value of cards in their hand. Each round, players draw and discard cards strategically, and can "declare" when they believe they have the lowest hand value. A wrong declaration incurs a penalty.

## What's in this repo?

- **`schemas/protocol/`** — JSON message schemas defining the client ↔ server protocol (actions, state snapshots, events)
- **`rules/`** — Canonical game rules: scoring tables, validation logic, special cases
- **`tests/`** — Shared test fixtures and rule verification tests

## How it's used

| Consumer | Method |
|---|---|
| `cobra-server` | Git submodule at `shared/` — server is the authoritative rules enforcer |
| `cobra-client` | Not imported initially — client renders server state. Later: codegen C# types from schemas |

## Card Values (Least Count Scoring)

| Card | Points |
|---|---|
| A | 1 |
| 2–10 | Face value |
| J, Q, K | 10 |
| Joker | 0 |

## Protocol Version

See `VERSION` for the current schema version.
