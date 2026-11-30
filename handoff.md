# Game Ending Logic Research and Findings

This document summarizes how game termination, victory conditions, and end-of-game mechanics are implemented in the Scrabble repository (`game/room.py`, `app.py`, and `tests/test_game.py`).

## Summary of Game Ending Conditions

A game in `Room` (`game/room.py`) can conclude in several ways:

1. **Bag Empties & A Player Empties Their Rack (Normal Finish / Last Turn)**
   - **Wild Mode / Strict Rules / Standard Play**: 
     - When the bag becomes empty and a player plays their last tile (or when the bag runs out during a play, triggering `_start_last_turn`), the game enters a **final round** (`final_round`).
     - Every other active player gets exactly one final turn (passing or playing is allowed). Once everyone has had their turn, `_finish()` is called.
   - **Challenge Mode (Classic / Challenge Rules)**:
     - When a player empties their rack (plays every tile), if challenge rules are active (`self.rules == "challenge"`), the game enters an `awaiting_final` state.
     - The opponent is given an opportunity to challenge the final play or pass to accept it. If they challenge and fail (or pass), the game ends immediately via `_finish(out_seat=mover.seat)`. If they challenge successfully, the play is taken back and the game continues.

2. **Consecutive Scoreless Turns Limit**
   - Tracked by `self.scoreless_turns` and compared against `self.scoreless_limit` (which is `SCORELESS_TURN_LIMIT // 2 * max(len(self.active_players()), 2)`, default 6 scoreless turns/3 full rounds).
   - Incremented on passes, swaps, and failed challenges. When the limit is reached, `_finish(out_seat=None)` is called, ending the game immediately in a tie or scoring based on remaining rack values.

3. **Resignation**
   - Triggered via `Room.resign(player)`.
   - The resigning player's tiles are returned to the bag, and they drop out of the turn order (`player.resigned = True`).
   - If only 1 or 0 active players remain (`len(self.active_players()) <= 1`), `_finish(out_seat=None, by_resignation=True)` is called immediately, declaring the last player standing the winner without unplayed tile deductions.

4. **Turn Timer Expiration (Classic Mode)**
   - In Classic mode, when a player's turn deadline is reached (`expire_turn()`), the server automatically passes for them.
   - If repeated timeouts reach the scoreless limit, or if a timeout occurs while `awaiting_final` is active, it can trigger game completion.

## Scoring Adjustments at Game Over (`_finish`)
- When `_finish()` runs:
  - Status is set to `"finished"`, awaiting states and timers are cleared.
  - Unplayed tile penalties/bonuses are applied:
    - If a player went out (`out_seat` is set): all opponents lose the sum of their unplayed tile values, and the outgoing player receives the sum of all those deducted points.
    - If no one went out (`out_seat is None`, e.g., scoreless limit or resignation): every player loses the value of their own unplayed tiles (except under resignation where no tile adjustments occur).
  - Winners are determined based on highest score, and ties are handled explicitly (`winner = "tie"` or specific seat index).
