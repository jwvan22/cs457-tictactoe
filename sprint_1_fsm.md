# Game State Machine (FSM) Specification

**Project:** cs457-tictactoe
**Author:** Jake VanAllen
**Sprint:** 1 (Protocol and FSM Design), revised in Sprint 2 for series play and in Sprint 5 for stateful reconnection (T24 to T28)
**Companion documents:** [`sprint_1_protocol.md`](sprint_1_protocol.md), [`sprint_2_concurrency.md`](sprint_2_concurrency.md)

This document defines the server-side state machine that governs the Tic-Tac-Toe game engine. The server is the only component that holds game state. Clients send requests and render what the server tells them. Every message type, field, and error code referenced here is defined in `sprint_1_protocol.md`.

---

## 1. State Diagram

```mermaid
stateDiagram-v2
    [*] --> INIT

    INIT --> WAITING_FOR_PLAYERS : listening socket bound on TCP 5555
    INIT --> [*] : bind fails, log error and exit

    WAITING_FOR_PLAYERS --> WAITING_FOR_PLAYERS : 1st valid CONNECT, seat Player_1 as X, send LOBBY_WAIT
    WAITING_FOR_PLAYERS --> WAITING_FOR_PLAYERS : invalid CONNECT or bad frame, send ERROR
    WAITING_FOR_PLAYERS --> WAITING_FOR_PLAYERS : lobby player disconnects, free seat
    WAITING_FOR_PLAYERS --> GAME_START : 2nd valid CONNECT, seat Player_2 as O

    GAME_START --> PLAYER_TURN : send GAME_START to each client, broadcast empty STATE_UPDATE, active is the player holding X
    GAME_START --> GAME_OVER : CLIENT_DISCONNECTED, FORFEIT to remaining player

    PLAYER_TURN --> EVALUATE_MOVE : MOVE received from either seated player
    PLAYER_TURN --> PLAYER_TURN : malformed frame or unknown type, send ERROR, turn unchanged
    PLAYER_TURN --> PLAYER_TURN : 3rd client CONNECT, send fatal ERROR GAME_FULL to that client only
    PLAYER_TURN --> GAME_OVER : DISCONNECT or turn timeout, FORFEIT to opponent
    PLAYER_TURN --> PLAYER_TURN : EOF, RST, or keepalive failure, hold seat 60 s, pause timers, PLAYER_STATUS to opponent (T25)
    PLAYER_TURN --> PLAYER_TURN : CONNECT with held alias, STATE_RESUME to returner, restart turn timer (T24)
    PLAYER_TURN --> PLAYER_TURN : MOVE while opponent is away, ERROR OPPONENT_AWAY (T26)
    PLAYER_TURN --> GAME_OVER : grace period expires, FORFEIT to opponent (T27)
    PLAYER_TURN --> CLEANUP : both players dropped (T28)

    EVALUATE_MOVE --> PLAYER_TURN : rejected as OUT_OF_TURN, PLAYER_MISMATCH, INVALID_COORDINATES, or CELL_OCCUPIED, send ERROR to sender, turn unchanged
    EVALUATE_MOVE --> PLAYER_TURN : accepted with no win and no draw, switch active player, broadcast STATE_UPDATE
    EVALUATE_MOVE --> GAME_OVER : accepted and completes a line, result WIN
    EVALUATE_MOVE --> GAME_OVER : accepted and fills board with no line, result DRAW

    GAME_OVER --> GAME_OVER : WIN or DRAW, update scores, broadcast final STATE_UPDATE and GAME_OVER with series_continues true, start 3 s intermission
    GAME_OVER --> GAME_OVER : MOVE or 3rd client CONNECT during intermission, send ERROR
    GAME_OVER --> GAME_START : intermission ends with both players seated, clear board, swap marks, round + 1
    GAME_OVER --> CLEANUP : FORFEIT, or a player sends DISCONNECT during intermission, send GAME_OVER with series_continues false
    GAME_OVER --> GAME_OVER : drop without DISCONNECT during intermission holds the seat (T25), same-alias CONNECT resumes it (T24)

    CLEANUP --> WAITING_FOR_PLAYERS : close client sockets, clear board, free both seats, reset scores, ready for a new series
```

---

## 2. Server Game Context

The FSM operates on a single game context. These values are created in `INIT`, set during play, and reset in `CLEANUP`.

| Variable | Type | Initial value | Meaning |
|---|---|---|---|
| `state` | enum | `INIT` | Current FSM state. |
| `seats` | map of player ID to connection | empty | `Player_1` and `Player_2` once seated. Sprint 5: a held seat maps to no connection. |
| `away` | map of player ID to time | empty | Sprint 5. Grace deadline for each `TEMPORARILY_DISCONNECTED` player. |
| `aliases` | map of player ID to string | empty | Display names from `CONNECT`. |
| `board` | 3x3 array | all `"-"` | Authoritative board. |
| `active_player` | string or null | null | ID of the player allowed to move. |
| `move_number` | integer | 0 | Count of accepted moves. |
| `pending_move` | object or null | null | The `MOVE` currently being evaluated. Only set in `EVALUATE_MOVE`. |
| `round` | integer | 1 | Number of the current or most recent round in the series. |
| `scores` | object | `{"Player_1":0,"Player_2":0,"draws":0}` | Rounds won by each player, plus drawn rounds. |
| `marks` | map of player ID to mark | `Player_1`: `X`, `Player_2`: `O` | Mark held by each player this round. Swapped at each new round. |
| `result` | string or null | null | `WIN`, `DRAW`, or `FORFEIT` for the round just decided. |
| `next_round_at` | time or null | null | Deadline for the intermission between rounds. |
| `turn_deadline` | time or null | null | Deadline for the active player's move, 120 seconds after the turn begins. |

---

## 3. State Definitions

| State | Purpose | Messages the server accepts here | Exit condition |
|---|---|---|---|
| `INIT` | Create the listening socket, bind to port 5555, start listening, and initialize the game context. | None. No clients are connected yet. | Socket bound successfully, or bind failure ends the process. |
| `WAITING_FOR_PLAYERS` | Lobby. Accept connections and seat players in connection order. | `CONNECT`, `DISCONNECT` | A second valid `CONNECT` fills both seats. |
| `GAME_START` | Transitional. Announce the round, assign roles and marks, and send the empty board. | None. The server only sends in this state. | All start messages sent, or a seated client disconnects. |
| `PLAYER_TURN` | Wait for the active player's move. | `MOVE`, `DISCONNECT` | A `MOVE` arrives, or a seated client disconnects. |
| `EVALUATE_MOVE` | Transitional. Validate the pending move, apply it, and check for a win or draw. | None. The server is processing one move. | Move rejected, move accepted with play continuing, or game decided. |
| `GAME_OVER` | Report the round result and scores. After a `WIN` or `DRAW`, hold here for the 3 second intermission before the next round. | `DISCONNECT`. A `MOVE` receives `NOT_IN_GAME`, and a new `CONNECT` receives `GAME_FULL`. | Intermission ends (next round), or the series ends because a player left. |
| `CLEANUP` | Close client sockets, reset the game context, and keep the listening socket open. | None. | Reset complete. |

`GAME_START`, `EVALUATE_MOVE`, and `CLEANUP` are transitional states. The server passes through each of them while handling a single event and never waits for network input while in them.

---

## 4. Transition Table

Each row is one arrow in the diagram. The guard is the condition that must be true for the transition to fire. The action is what the server does as it moves to the next state.

| # | From | Event | Guard | Action | To |
|---|---|---|---|---|---|
| T1 | `INIT` | Startup | `bind()` and `listen()` succeed | Initialize game context | `WAITING_FOR_PLAYERS` |
| T2 | `INIT` | Startup | `bind()` fails | Log error, exit with nonzero status | End |
| T3 | `WAITING_FOR_PLAYERS` | `CONNECT` | Valid alias, no seats filled | Seat sender as `Player_1` with mark `X`. Send `LOBBY_WAIT`. | `WAITING_FOR_PLAYERS` |
| T4 | `WAITING_FOR_PLAYERS` | `CONNECT` | Invalid alias, or sender already seated | Send `ERROR` (`INVALID_ALIAS` or `ALREADY_CONNECTED`). | `WAITING_FOR_PLAYERS` |
| T5 | `WAITING_FOR_PLAYERS` | Bad frame | Fails envelope validation, or `MOVE` sent before game | Send `ERROR` (`MALFORMED_MESSAGE`, `UNKNOWN_MSG_TYPE`, or `NOT_IN_GAME`). | `WAITING_FOR_PLAYERS` |
| T6 | `WAITING_FOR_PLAYERS` | `CLIENT_DISCONNECTED` | Seated lobby player leaves | Close socket, free the seat. No `GAME_OVER`. | `WAITING_FOR_PLAYERS` |
| T7 | `WAITING_FOR_PLAYERS` | `CONNECT` | Valid alias, `Player_1` seated | Seat sender as `Player_2` with mark `O`. | `GAME_START` |
| T8 | `GAME_START` | Entry | Both clients reachable | Send each client its own `GAME_START` with `round` and `scores`. Broadcast `STATE_UPDATE` with empty board. Set `active_player` to the player holding `X` and start `turn_deadline`. | `PLAYER_TURN` |
| T9 | `GAME_START` | `CLIENT_DISCONNECTED` | A send fails or a client drops during setup | Record `FORFEIT`, winner is the remaining player. | `GAME_OVER` |
| T10 | `PLAYER_TURN` | `MOVE` | Sender is a seated player | Store as `pending_move`. | `EVALUATE_MOVE` |
| T11 | `PLAYER_TURN` | Bad frame | Fails envelope validation or wrong type | Send `ERROR` to sender only. Board and turn unchanged. | `PLAYER_TURN` |
| T12 | `PLAYER_TURN` | `CONNECT` | Sender is a new, unseated connection | Send `ERROR` `GAME_FULL` with `fatal: true`, close that socket only. | `PLAYER_TURN` |
| T13 | `PLAYER_TURN` | `CLIENT_DISCONNECTED` | A seated player sends `DISCONNECT`, sends an oversized frame, or lets `turn_deadline` pass. (Sprint 5: EOF, RST, and keepalive failure now go to T25.) | Record `FORFEIT`, winner is the opponent. Add 1 to the opponent's score. | `GAME_OVER` |
| T14 | `EVALUATE_MOVE` | Validation | Any check in the move validation order fails | Send `ERROR` to sender with the matching code. Clear `pending_move`. Board and `active_player` unchanged. | `PLAYER_TURN` |
| T15 | `EVALUATE_MOVE` | Validation | Move valid, no winning line, board not full | Apply mark, increment `move_number`, switch `active_player`, restart `turn_deadline`, broadcast `STATE_UPDATE`. | `PLAYER_TURN` |
| T16 | `EVALUATE_MOVE` | Validation | Move valid and completes one of the 8 lines | Apply mark, record `WIN` and the winning line. Add 1 to the winner's score. | `GAME_OVER` |
| T17 | `EVALUATE_MOVE` | Validation | Move valid, no winning line, all 9 cells filled | Apply mark, record `DRAW`. Add 1 to `draws`. | `GAME_OVER` |
| T18 | `GAME_OVER` | Entry | Result is `WIN` or `DRAW` | Broadcast final `STATE_UPDATE` with `active_player: null`, then `GAME_OVER` with `scores` and `series_continues: true`. Clear `turn_deadline`, set `next_round_at` to 3 seconds from now. | `GAME_OVER` |
| T19 | `CLEANUP` | Entry | None | Close both client sockets, reset context to initial values including `scores` and `round`, keep listening socket open. | `WAITING_FOR_PLAYERS` |
| T20 | `GAME_OVER` | Entry | Result is `FORFEIT` | Send `GAME_OVER` with final `scores` and `series_continues: false` to the remaining player, marked to close after sending. | `CLEANUP` |
| T21 | `GAME_OVER` | Timer | `next_round_at` reached and both players seated | Clear board, reset `move_number`, swap `marks`, increment `round`. | `GAME_START` |
| T22 | `GAME_OVER` | `CLIENT_DISCONNECTED` | A player sends `DISCONNECT` during the intermission | Send `GAME_OVER` with `result: "FORFEIT"`, unchanged `scores`, and `series_continues: false` to the remaining player. No point is awarded, since the last round was already scored. | `CLEANUP` |
| T23 | `GAME_OVER` | `MOVE`, `CONNECT`, or bad frame | During the intermission | `MOVE` receives `ERROR` `NOT_IN_GAME`. A new connection's `CONNECT` receives fatal `ERROR` `GAME_FULL`. Bad frames receive `MALFORMED_MESSAGE` or `UNKNOWN_MSG_TYPE`. Scores and timer unchanged. | `GAME_OVER` |
| T24 | `PLAYER_TURN` or `GAME_OVER` | `CONNECT` | Alias matches a seat in its grace period | Attach the new connection to that seat. Send `STATE_RESUME` to it, and `PLAYER_STATUS` `RECONNECTED` plus `STATE_UPDATE` to the opponent. Restart `turn_deadline` (full 120 s) or `next_round_at` (3 s). | Same state |
| T25 | `PLAYER_TURN` or `GAME_OVER` | `CLIENT_DISCONNECTED` | EOF, RST, or keepalive failure with no `DISCONNECT`, and the opponent is still connected | Mark the player `TEMPORARILY_DISCONNECTED` (seat set to no connection, `away` deadline 60 s out). Keep board, scores, round, marks, and active turn. Pause `turn_deadline` and `next_round_at`. Send `PLAYER_STATUS` `TEMPORARILY_DISCONNECTED` to the opponent. | Same state |
| T26 | `PLAYER_TURN` | `MOVE` | A player is in the grace period | Send `ERROR` `OPPONENT_AWAY`. Board unchanged. | `PLAYER_TURN` |
| T27 | `PLAYER_TURN` or `GAME_OVER` | Timer | Grace deadline reached | Record `FORFEIT` for the absent player. Add 1 to the opponent's score if a round was in progress. Send final `GAME_OVER` to the opponent. | `GAME_OVER`, then `CLEANUP` |
| T28 | `PLAYER_TURN` or `GAME_OVER` | `CLIENT_DISCONNECTED` | The opponent is already in the grace period | Nobody is left to resume. End the series without messages. | `CLEANUP` |

---

## 5. Move Evaluation Logic

`EVALUATE_MOVE` applies the checks below in order and stops at the first failure. These are checks 2 through 5 from section 3.5 of the protocol blueprint. Check 1 there (`NOT_IN_GAME`) is already guaranteed by the FSM, because a `MOVE` only reaches `EVALUATE_MOVE` from `PLAYER_TURN`.

| Order | Check | Failure code |
|---|---|---|
| 1 | `player_id` in the message matches the seat bound to this connection | `PLAYER_MISMATCH` |
| 2 | `player_id` equals `active_player` | `OUT_OF_TURN` |
| 3 | `row` and `col` are integers from 0 to 2, and not booleans | `INVALID_COORDINATES` |
| 4 | `board[row][col]` is `"-"` | `CELL_OCCUPIED` |

If every check passes, the server applies the mark and then evaluates the outcome:

1. **Win check first.** Test the 8 lines (3 rows, 3 columns, 2 diagonals). If all three cells in a line hold the mover's mark, the result is `WIN`.
2. **Draw check second.** If no line is complete and `move_number` is 9, the result is `DRAW`.
3. **Otherwise** play continues and the turn passes to the other player.

Because the win check runs before the draw check, a ninth move that also completes a line is scored as a `WIN`.

---

## 6. Edge Cases and Failure Paths

| Scenario | State when it happens | Server behavior | Resulting state |
|---|---|---|---|
| Player 2 moves when it is Player 1's turn | `PLAYER_TURN` | `ERROR` `OUT_OF_TURN` to Player 2 only. Loop continues. | `PLAYER_TURN` |
| Move to an occupied cell | `PLAYER_TURN` | `ERROR` `CELL_OCCUPIED`. Same player keeps the turn. | `PLAYER_TURN` |
| Coordinates out of range or wrong type, such as `{"row":3,"col":"a"}` | `PLAYER_TURN` | `ERROR` `INVALID_COORDINATES`. Same player keeps the turn. | `PLAYER_TURN` |
| Client sends a non-JSON line or an unknown `msg_type` | Any waiting state | `ERROR` `MALFORMED_MESSAGE` or `UNKNOWN_MSG_TYPE`. The connection stays open. | Unchanged |
| Client sends 4096 bytes with no newline | Any waiting state | Fatal `ERROR` `MESSAGE_TOO_LARGE`, close that connection. Treated as a disconnect for that player. | Per disconnect rows below |
| Lone player leaves the lobby | `WAITING_FOR_PLAYERS` | Free the seat. No `GAME_OVER`. | `WAITING_FOR_PLAYERS` |
| Player sends `DISCONNECT` mid-game | `PLAYER_TURN` | `GAME_OVER` `FORFEIT` to opponent, then cleanup. | `GAME_OVER` then `CLEANUP` |
| Player's process exits without `DISCONNECT` (`recv()` returns `b""`) | `PLAYER_TURN` | Same as above. | `GAME_OVER` then `CLEANUP` |
| Player crashes or CML link is cut (`ConnectionResetError`, `BrokenPipeError`, or keepalive failure) | `PLAYER_TURN` | Same as above. | `GAME_OVER` then `CLEANUP` |
| Active player does not move within 120 seconds | `PLAYER_TURN` | Treated as a disconnect of that player. `FORFEIT` to the opponent. The timed-out player is still connected, so it receives the same `GAME_OVER` before its socket is closed. | `GAME_OVER` then `CLEANUP` |
| Both players drop at the same time | `PLAYER_TURN` | First detected drop triggers `FORFEIT`. Sending `GAME_OVER` to the other also fails, so the server logs it and proceeds. | `GAME_OVER` then `CLEANUP` |
| Third client connects during a game | `PLAYER_TURN` | Fatal `ERROR` `GAME_FULL` to the newcomer only. The running game is not affected. | `PLAYER_TURN` |
| Round ends with a win or draw | `EVALUATE_MOVE` | Scores updated. Final `STATE_UPDATE` and `GAME_OVER` to both. Connections stay open. | `GAME_OVER`, then `GAME_START` after 3 seconds |
| Player moves during the intermission | `GAME_OVER` | `ERROR` `NOT_IN_GAME`. Scores and timer unchanged. | `GAME_OVER` |
| Player leaves during the intermission | `GAME_OVER` | `GAME_OVER` `FORFEIT` with `series_continues: false` to the remaining player. No score change. | `CLEANUP` |

---

## 7. Disconnect Detection Feeding the FSM

Every disconnect path produces one internal event, `CLIENT_DISCONNECTED(player_id)`. The FSM reacts to that event the same way regardless of how it was detected.

| Detection path | How the server sees it |
|---|---|
| Graceful application quit | A `DISCONNECT` message arrives. |
| Clean TCP close (FIN) | `recv()` returns `b""` (EOF). |
| Abrupt reset (RST) | `ConnectionResetError` or `ConnectionAbortedError` is raised. |
| Write to a closed peer | `BrokenPipeError` is raised on `send()`. |
| Silent link failure | TCP keepalive probes go unanswered and `recv()` raises `TimeoutError`. |
| Active player unresponsive | `turn_deadline` passes, detected by the event loop timer. |

Each receive and send call is wrapped so that any of these paths raises `CLIENT_DISCONNECTED` instead of crashing the server loop.

---

## 8. Concurrency Note

The FSM assumes events are processed one at a time. Two `MOVE` messages arriving at nearly the same moment must not both be evaluated against the same board. Whatever concurrency model is chosen in Sprint 2, whether threads with a lock around the game context or a single `select()` loop, it must deliver events to the FSM serially. A disconnect that is detected while a move is being evaluated is queued and handled as soon as `EVALUATE_MOVE` finishes.

Sprint 2 satisfies this with a single-threaded `selectors` event loop, which delivers events to the FSM strictly one at a time. See `sprint_2_concurrency.md`.
