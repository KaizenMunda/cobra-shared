# Cobra — Game Rules (Least Count)

## Overview
- 2–6 players per table
- 1 deck for 2–4 players, 2 decks for 5–6 players (each deck includes 2 printed jokers)
- Each player is dealt **7 cards**
- One card is placed face-up to start the **discard pile**
- One card is flipped to determine the **wild joker** (all cards of that rank become jokers)

## Turn Flow
1. Player picks one card from either the **closed deck** or the **discard pile**
2. Player discards one card face-up onto the discard pile
3. Turn passes clockwise

## Declaring
- A player may **declare** (call "Cobra!") if their hand totals **≤ 10 points**
- Declaration must happen **before** discarding (declare + discard is one atomic action)
- If valid: declarer scores their hand total; other players score their hand totals
- If invalid (hand > 10): **wrong show penalty = +40 points** added to declarer's score

## Scoring
| Card | Points |
|---|---|
| Ace | 1 |
| 2–10 | Face value |
| Jack, Queen, King | 10 |
| Joker (printed or wild) | 0 |

## Special Rules
- **Joker discard**: You cannot discard a joker (printed or wild) — they must stay in your hand or be used in a declare
- **Empty deck**: If the closed deck runs out, shuffle the discard pile (except top card) to form a new closed deck
- **Timeout**: If a player's turn timer expires, auto-pick from closed deck + auto-discard the picked card
- **Disconnect**: Player gets 60s to reconnect; after that, bot takes over

## End of Round
- Round ends when someone declares
- All other players reveal hands and score their totals
- Running totals accumulate across rounds

## End of Game (Tournament Mode)
- Elimination at score thresholds (e.g., 100, 150, 200)
- Last player standing wins
