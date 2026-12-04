# Application Protocol Blueprint

**Project:** cs457-tictactoe
**Author:** Jake VanAllen
**Sprint:** 1 (Protocol and FSM Design), revised in Sprint 2 for series play and non-blocking I/O, and in Sprint 5 for stateful reconnection
**Target Server Domain:** `server.vanallen.edu`

This document defines the application-layer protocol spoken between the Tic-Tac-Toe server and its two clients. It is the single source of truth for message structure, framing, validation, and connection termination. Any code that reads or writes protocol messages, whether written by hand or generated with AI assistance, must conform to this document exactly.

---

## 1. Transport and Framing

### 1.1 Transport

| Property | Value |
|---|---|
| Transport protocol | TCP |
| Address family | IPv4 (`AF_INET`) |
| Server listening port | `5555` (configurable at launch) |
| Server role | Authoritative. The server owns the board, validates every move, and decides all outcomes. |
| Client role | Thin. Clients send requests and render whatever state the server sends. Clients never apply moves locally. |

### 1.2 Serialization

Every message is a single JSON object encoded as UTF-8. Messages are serialized in compact form with no whitespace between tokens, equivalent to Python's `json.dumps(msg, separators=(",", ":"))`.

### 1.3 Framing Rule: Newline-Delimited JSON

TCP delivers a continuous byte stream with no message boundaries. Two messages sent back to back may arrive in one `recv()` call (coalescing), and one message may be split across several `recv()` calls (fragmentation). This protocol marks message boundaries as follows:

> **Each message is exactly one JSON object followed by exactly one newline byte, `\n` (0x0A). The newline is the only frame terminator.**

**Why this is collision-free.** A standards-compliant JSON encoder never emits a raw 0x0A byte inside a value. A newline inside a string is escaped as the two characters `\` and `n` (bytes 0x5C 0x6E). Compact serialization also removes any newlines between tokens. As a result, a raw 0x0A byte can only appear on the wire as a frame terminator, so no escaping scheme is required.

**Sender rules**

1. Build the message as a dictionary that matches the schemas in Section 3.
2. Serialize it with compact JSON and encode it as UTF-8.
3. Append a single `\n` byte.
4. Transmit the full frame with `sendall()`, never `send()`, so a partial write cannot leave half a frame on the wire.

**Receiver rules**

1. Keep one persistent byte buffer per connection.
2. Append every chunk returned by `recv()` to that buffer.
3. While the buffer contains a `\n`, split off everything before the first `\n` as one complete frame, remove it and the newline from the buffer, and decode it.
4. Keep any bytes after the last `\n` in the buffer. They are the beginning of the next frame.
5. If the buffer grows beyond **4096 bytes** without containing a `\n`, treat the stream as corrupt: send `ERROR` with code `MESSAGE_TOO_LARGE` and `fatal: true`, then close the connection.
6. If `recv()` returns `b""`, the peer has closed the connection. See Section 5.

**Reference receive loop (Python)**

```python
MAX_FRAME_BYTES = 4096

def read_frames(sock, buffer: bytearray):
    """Yield complete decoded messages. Returns when the peer closes."""
    while True:
        chunk = sock.recv(1024)
        if not chunk:                      # EOF: peer closed (TCP FIN)
            return
        buffer.extend(chunk)
        while b"\n" in buffer:
            frame, _, rest = bytes(buffer).partition(b"\n")
            buffer[:] = rest
            yield json.loads(frame.decode("utf-8"))
        if len(buffer) > MAX_FRAME_BYTES:
            raise FrameTooLargeError()
```

### 1.4 Wire Stream Examples

**Normal stream.** Two frames sent back to back appear on the wire as one continuous byte sequence:

```
{"msg_type":"CONNECT","player_id":null,"payload":{"alias":"Alice"},"timestamp":1727000000}\n{"msg_type":"LOBBY_WAIT","player_id":"SERVER","payload":{"players_connected":1,"message":"Waiting for an opponent"},"timestamp":1727000000}\n
```

**Coalescing.** A single `recv()` returns both a `STATE_UPDATE` and a `GAME_OVER`. The receiver splits on the first `\n`, processes `STATE_UPDATE`, then finds a second `\n` and processes `GAME_OVER`, all from one chunk.

```
recv() #1 -> {"msg_type":"STATE_UPDATE", ... }\n{"msg_type":"GAME_OVER", ... }\n
```

**Fragmentation.** A single `MOVE` frame is split across two `recv()` calls. After the first call the buffer holds no `\n`, so nothing is decoded. After the second call the terminator arrives and the complete frame is extracted.

```
recv() #1 -> {"msg_type":"MOVE","player_id":"Pla
recv() #2 -> yer_1","payload":{"row":0,"col":2},"timestamp":1727000005}\n
```

---

## 2. Common Message Envelope

Every message, in both directions, uses the same four top-level fields. No other top-level fields are permitted.

| Field | Type | Required | Description |
|---|---|---|---|
| `msg_type` | string | Yes | One of the eight values in Section 3. Uppercase, exact match. |
| `player_id` | string or null | Yes | Sender identity. Clients use their server-assigned ID (`"Player_1"` or `"Player_2"`). Server messages use `"SERVER"`. `CONNECT` uses `null` because no ID has been assigned yet. |
| `payload` | object | Yes | Message-specific body defined in Section 3. Uses `{}` when a message carries no data. |
| `timestamp` | integer | Yes | Unix epoch time in whole seconds at the moment the sender created the message. Informational only; never used for ordering or validation. |

**Board representation.** Wherever the board appears, it is a 3x3 array of rows. Each cell holds `"X"`, `"O"`, or `"-"` for empty. Rows and columns are zero-indexed, so `board[0][2]` is the top-right cell.

```json
[["X","-","-"],["-","O","-"],["-","-","-"]]
```

---

## 3. Message Types

### 3.1 Summary

| `msg_type` | Direction | Purpose |
|---|---|---|
| `CONNECT` | Client to Server | Request to join the game with a display alias. |
| `LOBBY_WAIT` | Server to Client | Tell the first player the server is waiting for an opponent. |
| `GAME_START` | Server to each Client | Announce the match and assign each client its ID and mark. |
| `MOVE` | Client to Server | Active player submits a cell. |
| `STATE_UPDATE` | Server to both Clients | Broadcast the authoritative board and whose turn is next. |
| `ERROR` | Server to Client | Reject a message and explain why. |
| `DISCONNECT` | Client to Server | Announce an intentional quit. |
| `GAME_OVER` | Server to both Clients | Announce the final outcome. |
| `STATE_RESUME` | Server to returning Client | Sprint 5. Give a reconnecting player the full held game state. |
| `PLAYER_STATUS` | Server to Client | Sprint 5. Tell a player that the opponent dropped or came back. |

### 3.2 CONNECT (Client to Server)

Sent once, immediately after the TCP connection is established.

| Payload field | Type | Constraints |
|---|---|---|
| `alias` | string | 1 to 16 characters, letters, digits, and underscores only. |

```json
{"msg_type":"CONNECT","player_id":null,"payload":{"alias":"Alice"},"timestamp":1727000000}
```

### 3.3 LOBBY_WAIT (Server to Client)

Sent to the first client after its `CONNECT` is accepted, while no opponent is connected.

| Payload field | Type | Constraints |
|---|---|---|
| `players_connected` | integer | Always `1` when sent. |
| `message` | string | Human-readable status for display. |

```json
{"msg_type":"LOBBY_WAIT","player_id":"SERVER","payload":{"players_connected":1,"message":"Waiting for an opponent"},"timestamp":1727000000}
```

### 3.4 GAME_START (Server to each Client)

Sent to both clients at the start of every round: once the second `CONNECT` is accepted, and again after each 3 second intermission while both players remain connected. Each client receives its own copy with its own assignment. Player IDs follow connection order and stay fixed for the whole series: the first client to connect is `Player_1`, the second is `Player_2`. Marks alternate by round. `Player_1` plays `X` in odd rounds and `O` in even rounds. `X` always moves first, so the first move alternates between the players.

| Payload field | Type | Constraints |
|---|---|---|
| `your_id` | string | `"Player_1"` or `"Player_2"`. The client uses this as its `player_id` on every later message. |
| `your_mark` | string | `"X"` or `"O"`. |
| `opponent_alias` | string | The other player's alias. |
| `first_turn` | string | ID of the player holding `X` this round. |
| `round` | integer | Round number in the series, starting at 1. |
| `scores` | object | `{"Player_1": int, "Player_2": int, "draws": int}`, the series totals before this round. |

```json
{"msg_type":"GAME_START","player_id":"SERVER","payload":{"your_id":"Player_1","your_mark":"X","opponent_alias":"Bob","first_turn":"Player_1","round":1,"scores":{"Player_1":0,"Player_2":0,"draws":0}},"timestamp":1727000003}
```

A `STATE_UPDATE` containing the empty board immediately follows every `GAME_START`.

### 3.5 MOVE (Client to Server)

| Payload field | Type | Constraints |
|---|---|---|
| `row` | integer | 0, 1, or 2. |
| `col` | integer | 0, 1, or 2. |

```json
{"msg_type":"MOVE","player_id":"Player_1","payload":{"row":0,"col":2},"timestamp":1727000005}
```

The server applies validation in this order and stops at the first failure:

1. The game is in progress. Otherwise `ERROR` `NOT_IN_GAME`.
2. `player_id` matches the ID assigned to this connection. Otherwise `ERROR` `PLAYER_MISMATCH`.
3. It is this player's turn. Otherwise `ERROR` `OUT_OF_TURN`.
4. `row` and `col` are both integers from 0 to 2. Booleans are not accepted as integers. Otherwise `ERROR` `INVALID_COORDINATES`.
5. The target cell is `"-"`. Otherwise `ERROR` `CELL_OCCUPIED`.

A rejected move does not change the board and does not change whose turn it is.

### 3.6 STATE_UPDATE (Server to both Clients)

Sent after every accepted move, once after each `GAME_START` with an empty board, and once at the end of a round with the final board.

| Payload field | Type | Constraints |
|---|---|---|
| `board` | array | 3x3 board as defined in Section 2. |
| `active_player` | string or null | ID of the player who moves next. `null` when the game has ended. |
| `move_number` | integer | Count of accepted moves so far, 0 to 9. |
| `last_move` | object or null | `{"player_id": string, "row": int, "col": int}`, or `null` before the first move. |
| `round` | integer | Current round number. |
| `scores` | object | Current series totals, in the same format as `GAME_START`. |

```json
{"msg_type":"STATE_UPDATE","player_id":"SERVER","payload":{"board":[["-","-","X"],["-","-","-"],["-","-","-"]],"active_player":"Player_2","move_number":1,"last_move":{"player_id":"Player_1","row":0,"col":2},"round":1,"scores":{"Player_1":0,"Player_2":0,"draws":0}},"timestamp":1727000005}
```

Because every `STATE_UPDATE` carries the scoreboard, a client always displays scores that match the board it is showing.

### 3.7 ERROR (Server to Client)

Sent only to the client whose message was rejected.

| Payload field | Type | Constraints |
|---|---|---|
| `code` | string | One of the codes in the table below. |
| `detail` | string | Human-readable explanation for display. |
| `fatal` | boolean | If `true`, the server closes the connection immediately after sending. |

| Code | Fatal | Trigger |
|---|---|---|
| `MALFORMED_MESSAGE` | No | Frame is not valid UTF-8 JSON, is not an object, is missing an envelope field, has an extra top-level field, or has a field of the wrong type. |
| `UNKNOWN_MSG_TYPE` | No | `msg_type` is not one of the eight defined types, or is a server-only type sent by a client. |
| `NOT_IN_GAME` | No | `MOVE` received while the game is not in progress. |
| `PLAYER_MISMATCH` | No | `player_id` does not match the ID the server assigned to this connection. |
| `OUT_OF_TURN` | No | `MOVE` received from the player who is not active. |
| `INVALID_COORDINATES` | No | `row` or `col` is missing, not an integer, or outside 0 to 2. |
| `CELL_OCCUPIED` | No | Target cell already holds a mark. |
| `INVALID_ALIAS` | No | `CONNECT` alias fails the constraints in Section 3.2. |
| `ALREADY_CONNECTED` | No | A second `CONNECT` arrives on a connection that has already joined. |
| `GAME_FULL` | Yes | A third client attempts to join while two players are seated. |
| `MESSAGE_TOO_LARGE` | Yes | Receive buffer exceeds 4096 bytes without a frame terminator. |
| `OPPONENT_AWAY` | No | Sprint 5. `MOVE` received while the game is paused for a disconnected opponent. |

```json
{"msg_type":"ERROR","player_id":"SERVER","payload":{"code":"OUT_OF_TURN","detail":"It is Player_2's turn","fatal":false},"timestamp":1727000006}
```

### 3.8 DISCONNECT (Client to Server)

Sent by a client that is quitting intentionally, immediately before it closes its socket.

| Payload field | Type | Constraints |
|---|---|---|
| `reason` | string | Free text, 0 to 64 characters. May be empty. |

```json
{"msg_type":"DISCONNECT","player_id":"Player_2","payload":{"reason":"user quit"},"timestamp":1727000020}
```

### 3.9 GAME_OVER (Server to both Clients)

Sent to both players at the end of every round, and to the remaining player when the series ends because the other player left. When the series ends because the active player hit the 120 second turn limit, that player is still connected and also receives the same `GAME_OVER`. If `series_continues` is `true`, both connections stay open and the next round's `GAME_START` follows after a 3 second intermission. If it is `false`, the server closes the connection after sending.

| Payload field | Type | Constraints |
|---|---|---|
| `result` | string | `"WIN"`, `"DRAW"`, or `"FORFEIT"`. |
| `winner` | string or null | Winning player ID. `null` for a draw. For a forfeit, the remaining player. |
| `winning_line` | array or null | Three `[row, col]` pairs for a `WIN`, otherwise `null`. |
| `final_board` | array | Board at the moment the game ended. |
| `reason` | string | Human-readable summary, for example `"Player_2 disconnected"`. |
| `round` | integer | The round this result belongs to. |
| `scores` | object | Series totals including this round's result. |
| `series_continues` | boolean | `true` if another round will start, `false` if the series is over. |

```json
{"msg_type":"GAME_OVER","player_id":"SERVER","payload":{"result":"WIN","winner":"Player_1","winning_line":[[0,0],[1,1],[2,2]],"final_board":[["X","O","-"],["O","X","-"],["-","-","X"]],"reason":"Player_1 completed a diagonal","round":1,"scores":{"Player_1":1,"Player_2":0,"draws":0},"series_continues":true},"timestamp":1727000030}
```

The server checks for a win before checking for a draw, so a move that fills the last cell and completes a line is reported as a `WIN`.

### 3.10 STATE_RESUME (Server to returning Client)

Added in Sprint 5. Sent only to a player whose `CONNECT` reclaimed a held seat (Section 5.7). A new `client.py` process knows nothing about the game, so this message carries everything `GAME_START` and `STATE_UPDATE` would have told it.

| Payload field | Type | Constraints |
|---|---|---|
| `your_id` | string | `"Player_1"` or `"Player_2"`, the same seat as before the drop. |
| `your_mark` | string | `"X"` or `"O"` for the current round. |
| `opponent_alias` | string | The opponent's alias. |
| `board` | array | The held board. |
| `active_player` | string or null | Whose turn it is, or `null` during the intermission. |
| `move_number` | integer | Moves played so far this round. |
| `last_move` | object or null | Same shape as in `STATE_UPDATE`. |
| `round` | integer | Current round. |
| `scores` | object | Series totals so far. |
| `opponent_connected` | boolean | `false` if the opponent is also in a grace period. |

```json
{"msg_type":"STATE_RESUME","player_id":"SERVER","payload":{"your_id":"Player_1","your_mark":"X","opponent_alias":"Bob","board":[["X","-","-"],["-","O","-"],["-","-","-"]],"active_player":"Player_1","move_number":2,"last_move":{"player_id":"Player_2","row":1,"col":1},"round":1,"scores":{"Player_1":0,"Player_2":0,"draws":0},"opponent_connected":true},"timestamp":1727000040}
```

### 3.11 PLAYER_STATUS (Server to Client)

Added in Sprint 5. Sent to the connected player when the opponent drops without `DISCONNECT`, and again when the opponent reconnects. After `RECONNECTED`, the server also sends a `STATE_UPDATE` so both screens match.

| Payload field | Type | Constraints |
|---|---|---|
| `player_id` | string | The player whose status changed. |
| `alias` | string | That player's alias. |
| `status` | string | `"TEMPORARILY_DISCONNECTED"` or `"RECONNECTED"`. |
| `grace_seconds` | integer or null | Seconds the seat is held, for `TEMPORARILY_DISCONNECTED`. `null` otherwise. |

```json
{"msg_type":"PLAYER_STATUS","player_id":"SERVER","payload":{"player_id":"Player_1","alias":"Alice","status":"TEMPORARILY_DISCONNECTED","grace_seconds":60},"timestamp":1727000035}
```

---

## 4. Example Session on the Wire

A short series from connection to forfeit during round 1, shown as one frame per line. On the wire each line ends with `\n` and the frames run together as a single stream per connection.

```
C1 -> S  {"msg_type":"CONNECT","player_id":null,"payload":{"alias":"Alice"},"timestamp":1727000000}
S -> C1  {"msg_type":"LOBBY_WAIT","player_id":"SERVER","payload":{"players_connected":1,"message":"Waiting for an opponent"},"timestamp":1727000000}
C2 -> S  {"msg_type":"CONNECT","player_id":null,"payload":{"alias":"Bob"},"timestamp":1727000003}
S -> C1  {"msg_type":"GAME_START","player_id":"SERVER","payload":{"your_id":"Player_1","your_mark":"X","opponent_alias":"Bob","first_turn":"Player_1","round":1,"scores":{"Player_1":0,"Player_2":0,"draws":0}},"timestamp":1727000003}
S -> C2  {"msg_type":"GAME_START","player_id":"SERVER","payload":{"your_id":"Player_2","your_mark":"O","opponent_alias":"Alice","first_turn":"Player_1","round":1,"scores":{"Player_1":0,"Player_2":0,"draws":0}},"timestamp":1727000003}
S -> C*  {"msg_type":"STATE_UPDATE","player_id":"SERVER","payload":{"board":[["-","-","-"],["-","-","-"],["-","-","-"]],"active_player":"Player_1","move_number":0,"last_move":null,"round":1,"scores":{"Player_1":0,"Player_2":0,"draws":0}},"timestamp":1727000003}
C2 -> S  {"msg_type":"MOVE","player_id":"Player_2","payload":{"row":1,"col":1},"timestamp":1727000004}
S -> C2  {"msg_type":"ERROR","player_id":"SERVER","payload":{"code":"OUT_OF_TURN","detail":"It is Player_1's turn","fatal":false},"timestamp":1727000004}
C1 -> S  {"msg_type":"MOVE","player_id":"Player_1","payload":{"row":0,"col":2},"timestamp":1727000005}
S -> C*  {"msg_type":"STATE_UPDATE","player_id":"SERVER","payload":{"board":[["-","-","X"],["-","-","-"],["-","-","-"]],"active_player":"Player_2","move_number":1,"last_move":{"player_id":"Player_1","row":0,"col":2},"round":1,"scores":{"Player_1":0,"Player_2":0,"draws":0}},"timestamp":1727000005}
C2 -> S  {"msg_type":"DISCONNECT","player_id":"Player_2","payload":{"reason":"user quit"},"timestamp":1727000020}
S -> C1  {"msg_type":"GAME_OVER","player_id":"SERVER","payload":{"result":"FORFEIT","winner":"Player_1","winning_line":null,"final_board":[["-","-","X"],["-","-","-"],["-","-","-"]],"reason":"Player_2 disconnected","round":1,"scores":{"Player_1":1,"Player_2":0,"draws":0},"series_continues":false},"timestamp":1727000020}
```

`C*` means the server sends an identical frame to both clients.

---

## 5. Connection Termination and Socket Lifecycle

The server must detect every way a connection can end and route each one into the state machine defined in `sprint_1_fsm.md`. All three paths below produce the same internal event, `CLIENT_DISCONNECTED(player_id)`, so the FSM handles a disconnect the same way no matter how it was detected.

### 5.1 Graceful Application Disconnect

The client sends `DISCONNECT`, then calls `close()`, which starts the TCP FIN handshake. On receiving `DISCONNECT`, the server raises `CLIENT_DISCONNECTED` immediately rather than waiting for the FIN, so the opponent is notified as quickly as possible. The EOF that follows is then ignored for that connection.

### 5.2 Transport-Layer Close Without DISCONNECT (EOF)

If a client process exits or closes its socket without sending `DISCONNECT`, the operating system still completes a clean FIN close. The server sees this as `recv()` returning `b""`. This is the POSIX end-of-file signal, not an error, and no exception is raised.

The receive loop must check for it on every call:

```python
chunk = sock.recv(1024)
if not chunk:
    raise_event("CLIENT_DISCONNECTED", player_id)
    break
```

Without this check, the loop would call `recv()` forever on a closed socket, receiving `b""` each time and consuming 100% CPU.

### 5.3 Abrupt Termination (RST, Crash, Link Failure)

If a client is killed (`kill -9`), loses power, or loses its network path (for example, a CML link is cut), no FIN is sent. The server detects this when a socket operation fails. The following exceptions are caught around every `recv()` and `send()` call and converted into `CLIENT_DISCONNECTED`:

| Exception | Meaning |
|---|---|
| `ConnectionResetError` | The peer sent a TCP RST. |
| `BrokenPipeError` | The server wrote to a socket whose peer has already closed. |
| `ConnectionAbortedError` | The local stack aborted the connection. |
| `TimeoutError` | TCP keepalive probes to the peer went unanswered. |

A silent link failure produces no packets at all. An application idle timeout cannot detect it reliably, because the waiting player legitimately sends nothing while the opponent thinks. Every client socket therefore enables **TCP keepalive** (first probe after 30 seconds idle, then every 10 seconds, giving up after 3 missed probes), so a dead peer is detected within about 60 seconds. Separately, the active player has a **120 second turn limit**. If no valid `MOVE` arrives in time, the server treats it as a disconnect of that player. Both cases are handled as an abrupt disconnect. See `sprint_2_concurrency.md` section 3.6.

### 5.4 Server Response to a Disconnect

Sprint 5 note: the table below now applies to a chosen exit (`DISCONNECT`), a turn timeout, an oversized frame, or a grace period that runs out. A drop without `DISCONNECT` during a round or the intermission (EOF, RST, or keepalive failure) first holds the seat, as described in Section 5.7.

| Game state when the disconnect occurs | Server action |
|---|---|
| Waiting for players, lone player leaves | Remove the player, close the socket, and return to waiting with zero players. No `GAME_OVER` is sent. |
| Round in progress | Award the round to the remaining player. Send `GAME_OVER` with `result: "FORFEIT"`, the remaining player as `winner`, final `scores`, and `series_continues: false`, then close both sockets. |
| Intermission between rounds | Send the same `GAME_OVER` `FORFEIT` with `series_continues: false`, but leave `scores` unchanged, since the last round was already scored. Then close both sockets. |
| Series already over | Close the socket. No further messages are sent. |

If sending `GAME_OVER` to the remaining player also fails, the server logs the failure, closes both sockets, and resets without retrying.

### 5.5 Client Response to Server Loss

If the client's `recv()` returns `b""` or raises one of the exceptions above before a `GAME_OVER` arrives, the client prints that the connection to the server was lost and exits cleanly. Reconnection is started by the user re-running `client.py` with the same alias (Section 5.7). The client does not retry automatically.

### 5.6 End of a Round and End of the Series

When a round ends with a win or draw, the server sends `GAME_OVER` with `series_continues: true` and keeps both connections open. After a 3 second intermission it clears the board, swaps marks, and sends a new `GAME_START`. Clients keep their sockets open and wait for it.

The series ends only when a player leaves. The remaining player receives `GAME_OVER` with `series_continues: false`, and the server closes both client sockets, resets the board, seats, round, and scores, and returns to waiting for players. The listening socket stays open throughout, so a new pair of clients can start a new series without restarting the server. A client closes its own socket when it receives `GAME_OVER` with `series_continues: false`. Either side may close first, and both orders are handled by the EOF rule.

### 5.7 Stateful Disconnect and Reconnect (Sprint 5)

**Hold.** When a seated player's socket ends without `DISCONNECT` while a round or intermission is in progress, the server does not crash or delete the game. It marks the player `TEMPORARILY_DISCONNECTED`, keeps the board, scores, round, marks, and active turn in memory, pauses the 120 second turn timer and the intermission timer, and starts a 60 second grace timer. The opponent receives `PLAYER_STATUS` `TEMPORARILY_DISCONNECTED`. While the game is paused, a `MOVE` from the opponent receives `ERROR` `OPPONENT_AWAY`.

**Resume.** If a `CONNECT` arrives whose alias matches the held seat, the server attaches the new socket to that seat. The returning player receives `STATE_RESUME`. The opponent receives `PLAYER_STATUS` `RECONNECTED` followed by `STATE_UPDATE`. The turn timer restarts at a full 120 seconds, or the intermission timer restarts at 3 seconds, and play continues. A `CONNECT` with any other alias still receives fatal `GAME_FULL`.

**Expiry.** If the grace timer runs out, the absent player forfeits. During a round the opponent gets the point, and during the intermission scores are unchanged. The opponent receives `GAME_OVER` `FORFEIT` with `series_continues: false`, and the server resets. If both players drop, the series ends at once, because no one is left to resume it.

**Client behavior.** Pressing Ctrl+C closes the socket with `SO_LINGER` set to zero, so the kernel sends a TCP RST instead of a FIN and no `DISCONNECT` is sent. The server sees `ConnectionResetError` and holds the seat. Typing `q` sends `DISCONNECT` and forfeits on purpose. Closing the terminal window ends the process, the kernel sends a FIN, and the server sees EOF, which also holds the seat.

---

## 6. Validation Summary

Incoming frames are checked in this order. The first failing check determines the `ERROR` code returned.

1. Frame decodes as UTF-8. Otherwise `MALFORMED_MESSAGE`.
2. Frame parses as JSON and the result is an object. Otherwise `MALFORMED_MESSAGE`.
3. Exactly the four envelope fields are present with the types in Section 2. Otherwise `MALFORMED_MESSAGE`.
4. `msg_type` is a type the client is allowed to send: `CONNECT`, `MOVE`, or `DISCONNECT`. Otherwise `UNKNOWN_MSG_TYPE`.
5. The payload matches that message's schema in Section 3. Otherwise the message-specific code (`INVALID_ALIAS` or `MALFORMED_MESSAGE`). For `MOVE`, this check only rejects extra payload fields. The `row` and `col` values are checked in step 6, after `PLAYER_MISMATCH` and `OUT_OF_TURN`, following the order in Section 3.5.
6. The message is legal in the current game state, as defined in `sprint_1_fsm.md`. Otherwise the state-specific code (`NOT_IN_GAME`, `OUT_OF_TURN`, `CELL_OCCUPIED`, and so on).
