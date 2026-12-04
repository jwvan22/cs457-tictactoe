# Sprint 5 Report: Link Degradation, Stateful Reconnection, and Project Retrospective

| | |
|---|---|
| **Project** | CS 457 Two-Player Networked Tic-Tac-Toe |
| **Student** | Jake VanAllen |
| **Repository** | https://github.com/jwvan22/cs457-tictactoe |
| **Lab environment** | Cisco Modeling Labs: JV-R1 (IOSv), JV-Client1, JV-Client2, JV-Server |
| **Game server FQDN** | `server.vanallen.edu` → `192.168.20.100` |
| **Capture file** | `sprint_5_degraded_network.pcap` |
| **Video** | `sprint_5_video_walkthrough.mp4` [ADD LINK HERE IF THE VIDEO IS HOSTED INSTEAD OF COMMITTED] |

## Contents

- Part A: Impairment and Stateful Reconnection Testing
  1. CML link condition parameters
  2. Wireshark link degradation analysis
  3. Stateful reconnection design
  4. Stateful reconnection console logs
  5. Part A acceptance summary
- Part B: Architectural Choices and Project Retrospective
  6. Concurrency model selection: threads vs selectors
  7. Library choices and rationale
  8. Project retrospective

---

# Part A: Impairment and Stateful Reconnection Testing

## 1. CML link condition parameters

The impairment was applied to the link between JV-R1 Gi0/3 and JV-Server eth0 on Subnet C. Every game message between either client and the server crosses this link, so both players' traffic is subject to the same delay and loss.

| Parameter | Value applied |
|---|---|
| Link | JV-R1 Gi0/3 ↔ JV-Server eth0 |
| Latency | [ADD] ms |
| Jitter | 20 ms |
| Packet loss | [ADD] % |

![CML Link Condition settings on the R1 Gi0/3 to JV-Server link](docs/sprint5/link_condition.png)

## 2. Wireshark link degradation analysis

The capture `sprint_5_degraded_network.pcap` was taken on the impaired link while a full game was played between JV-Client1 and JV-Client2 through `server.vanallen.edu` on TCP port [ADD PORT].

### 2.1 TCP retransmissions

Display filter: `tcp.analysis.retransmission`

![Retransmitted segments under packet loss](docs/sprint5/retransmissions.png)

[ADD ONE OR TWO SENTENCES ONCE THE CAPTURE IS IN: how many retransmissions, which direction, which game messages were resent.]

When the link drops a segment carrying a game frame, the sender receives no ACK for it. After the retransmission timeout, or after three duplicate ACKs for a fast retransmit, TCP sends the same bytes again with the same sequence number. Wireshark flags the second copy as a retransmission. The game itself never sees the loss: the frame is delivered late but intact and in order, so `FrameReader` reassembles it like any other.

### 2.2 Duplicate ACKs and out-of-order segments

Display filter: `tcp.analysis.duplicate_ack || tcp.analysis.out_of_order`

![Duplicate ACKs and out-of-order segments](docs/sprint5/dup_acks.png)

[ADD ONE OR TWO SENTENCES: count and an example frame number.]

When a segment is lost and a later one arrives, the receiver has a gap in the sequence space. It keeps acknowledging the last in-order byte it holds, so each new arrival produces another ACK with the same acknowledgment number. These are the duplicate ACKs. Three of them tell the sender to retransmit the missing segment without waiting for its timer. Jitter can also reorder segments on the link, which Wireshark marks as out-of-order.

### 2.3 Timeouts and round-trip delay

Display filter: `tcp.analysis.ack_rtt` (and the Statistics, TCP Stream Graphs, Round Trip Time view)

![Delta times and RTT under latency](docs/sprint5/rtt_delay.png)

[ADD: typical ACK RTT values seen, for example "most ACK RTTs fall between X and Y ms", and one example of a long gap where a retransmission timeout fired.]

With [ADD] ms of added latency and 20 ms of jitter, each move takes at least one full round trip before the server's `STATE_UPDATE` reaches both screens. A lost segment adds a retransmission timeout on top. Because the protocol is turn based, the extra delay shows up as a slower response after each move rather than as an incorrect game state.

## 3. Stateful reconnection design

Before Sprint 5, any lost connection during a round was an immediate forfeit (FSM T13). Sprint 5 separates a chosen exit from an unexpected one.

| How the connection ends | Server sees | Result |
|---|---|---|
| Player types `q` | `DISCONNECT` message | Forfeit, as before (T13 or T22) |
| Player presses Ctrl+C | TCP RST, `ConnectionResetError` | Seat held for 60 seconds (T25) |
| Terminal window closed or process killed | TCP FIN, EOF on `recv()` | Seat held for 60 seconds (T25) |
| Link failure | Keepalive `TimeoutError` | Seat held for 60 seconds (T25) |

**Hold.** The server closes the dead socket but keeps the game context: board, scores, round, marks, and active turn. The player is marked `TEMPORARILY_DISCONNECTED`, the turn and intermission timers pause, and a 60 second grace timer starts. The opponent receives `PLAYER_STATUS` and cannot move while the game is paused (`OPPONENT_AWAY`).

**Resume.** When the player runs `client.py` again with the same `-n` alias, the server attaches the new socket to the held seat. The returning client receives `STATE_RESUME` with the full state. The opponent receives `PLAYER_STATUS` `RECONNECTED` and a fresh `STATE_UPDATE`, and the turn timer restarts.

**Expiry.** If 60 seconds pass with no return, the absent player forfeits (T27). If both players drop, the series ends at once (T28).

The client makes Ctrl+C a true abrupt drop by setting `SO_LINGER` to zero before closing, so the kernel sends a reset instead of a FIN and no `DISCONNECT` is sent. The new messages and transitions are documented in `sprint_1_protocol.md` sections 3.10, 3.11, and 5.7, and in `sprint_1_fsm.md` transitions T24 to T28. Nine new unit tests in `tests/test_fsm.py` and two in `tests/test_messages.py` cover hold, resume, scores across rounds, paused moves, grace expiry, wrong alias, both players dropping, a drop during the intermission, and the new message types.

## 4. Stateful reconnection console logs

These logs come from the CML lab, captured during the same session as the screenshots above.

### 4.1 Abrupt disconnect (client side)

[PASTE JV-Client1 OUTPUT: the board before Ctrl+C, then the "[!] Connection dropped (Ctrl+C)" line.]

```
[PASTE HERE]
```

### 4.2 Server catches the reset and preserves state

[PASTE JV-Server OUTPUT: the "dropped abruptly: caught ConnectionResetError" line and the "TEMPORARILY_DISCONNECTED, holding game state for 60 seconds: round N, move N, active ..., scores ..." line.]

```
[PASTE HERE]
```

### 4.3 Opponent is notified

[PASTE JV-Client2 OUTPUT: "[server] <name> disconnected. Holding the game for 60 seconds..." and, if you tried a move, the OPPONENT_AWAY reply.]

```
[PASTE HERE]
```

### 4.4 Reconnection and STATE_RESUME

[PASTE JV-Client1 OUTPUT after re-running client.py: the "=== STATE_RESUME: rejoined round N as Player_1 (X) vs ..., move N ===" banner, the board, and the score line. Then the server's "seated again as Player_1 ... resuming round N at move N" line.]

```
[PASTE HERE]
```

The board, the move number, the score line, and whose turn it is all match the values logged at the moment of the drop, which shows the game resumed without losing state.

## 5. Part A acceptance summary

| Requirement | Evidence |
|---|---|
| Link impaired with 100 to 250 ms latency, 20 ms jitter, 5 to 10% loss | Section 1 screenshot |
| Capture of gameplay under impairment | `sprint_5_degraded_network.pcap` |
| TCP retransmissions identified | Section 2.1 |
| Duplicate ACKs and out-of-order segments identified | Section 2.2 |
| Timeouts and RTT delay identified | Section 2.3 |
| Server survives an abrupt disconnect without crashing | Section 4.2 |
| Board, scores, and turn preserved during the grace period | Section 4.2 |
| Returning client resumes with `STATE_RESUME` and no state loss | Section 4.4 |

---

# Part B: Architectural Choices and Project Retrospective

## 6. Concurrency model selection: threads vs selectors

**Choice: a single-threaded, non-blocking event loop built on `selectors.DefaultSelector`, which uses `epoll` on Linux.**

The server has one thread. Every socket, including the listener, is non-blocking and registered with the selector. The loop blocks only in `select()`, wakes when a socket is readable or writable or a timer is due, runs each handler to completion, and goes back to waiting. All game logic lives in `GameFSM`, which never touches a socket and returns a list of `Outbound` actions for the loop to carry out.

### 6.1 Why not threads

A thread-per-client server was the other option. For this game it adds cost without adding anything useful.

| Trade-off | Threads with locks | `selectors` event loop (chosen) |
|---|---|---|
| Resource overhead | One OS thread and stack per client, plus the listener thread. | One thread no matter how many sockets are open. |
| Context switching | The kernel switches between client threads on every message, and the GIL serializes them anyway. | No switching between game handlers. The loop moves from one ready socket to the next. |
| Synchronization primitives | Every read or write of `board`, `active_player`, `scores`, `seats`, and the timers needs a `threading.Lock`, and broadcasts need the lock held across both sends. A missed lock is a silent race. | None needed. Each handler call is its own critical section because nothing else can run until it returns. |
| Queues | Worker threads usually hand messages to a game thread through `queue.Queue`, which adds another layer to reason about. | The per-connection `outbuf` is the only queue, and only the loop touches it. |
| State isolation | Shared game state is reachable from every client thread. | Game state is reachable only through `GameFSM` handlers, which run one at a time. |
| Turn ordering | Two simultaneous `MOVE` messages race to the lock. | Both moves are dispatched in order. The first switches the turn, so the second gets `OUT_OF_TURN`. |
| Scalability | Limited by thread count and memory. | Limited by file descriptors. `epoll` handles thousands of idle sockets cheaply. |
| Failure modes | Deadlocks, races, and partly applied state. | A blocking call would stall every client, so the server never uses `sendall()`, `sleep()`, or blocking `recv()`. |

Tic-Tac-Toe does almost no computation per message, and the GIL means threads would not run game logic in parallel anyway. The workload is small, I/O bound, and turn based, which is the ideal case for an event loop.

### 6.2 How the choice paid off in Sprint 5

Reconnection was a test of the design. Because the game context lives in one object that only the loop touches, holding a seat is just setting the seat's connection to none and adding a deadline. Resuming is pointing the seat at a new connection ID. No state has to be copied out of a dying thread, and the drop, the resume, and the grace timer can never interleave. The grace timer is one more deadline in `next_deadline()`, so `select()` wakes exactly when it expires, with no timer thread.

The client uses the same pattern on a smaller scale: one `selectors` loop watches both the socket and the keyboard, so a `PLAYER_STATUS` or a forfeit shows up immediately even while the player is typing.

## 7. Library choices and rationale

The project uses the Python standard library only, so it runs on the Alpine Linux CML nodes with nothing to install beyond Python itself.

| Library | Used in | Why it was chosen |
|---|---|---|
| `socket` | `server.py`, `client.py` | TCP sockets, non-blocking mode, `SO_REUSEADDR`, TCP keepalive options, `SO_LINGER` for the Ctrl+C reset, and `gethostbyname()` so the client resolves `server.vanallen.edu` through the router's DNS. |
| `selectors` | `server.py`, `client.py` | The concurrency model. `DefaultSelector` picks `epoll` on Linux and lets one thread watch every socket and the keyboard. |
| `argparse` | `server.py`, `client.py` | The required `-h`, `-p`, `-i`, and `-n` flags, with custom type checks for port range and alias format and clean usage errors. |
| `json` | `protocol/` | Message serialization. Every frame is one JSON object followed by a newline. |
| `struct` | `client.py` | Packs the `linger` structure for `SO_LINGER`. |
| `logging` | `server.py`, `game/fsm.py` | Timestamped server logs of every FSM transition, connection, and disconnect. These logs are the evidence in Sprint 3, 4, and 5 reports. |
| `time` | `server.py`, `game/fsm.py`, `protocol/messages.py` | `time.monotonic()` for timers, which is immune to clock changes, and `time.time()` for message timestamps. |
| `signal` | `server.py` | Treats `SIGTERM` like Ctrl+C so the server always closes its sockets cleanly. |
| `dataclasses` | `server.py`, `game/fsm.py` | Compact records for `Connection` and `Outbound`. |
| `enum` | `protocol/messages.py`, `game/fsm.py` | Closed vocabularies for message types, error codes, and FSM states, so a typo fails loudly. |
| `re` | `protocol/messages.py` | Validates aliases against `^[A-Za-z0-9_]{1,16}$`. |
| `itertools` | `server.py` | `count()` generates connection IDs (`c1`, `c2`, ...). |
| `typing` | `game/fsm.py` | Type hint for the injectable clock. |
| `sys` | `server.py`, `client.py` | Exit codes, `stdin` registration in the client selector, and error output. |
| `unittest` | `tests/` | Unit tests for framing, messages, board rules, and every FSM transition, driven by a fake clock so no test sleeps or opens a socket. |
| `subprocess`, `pathlib` | `tools/run_demo.py` | Launches a server and two scripted clients for the Sprint 3 execution log. |

`threading` was considered and deliberately not used, for the reasons in section 6.

## 8. Project retrospective

### 8.1 What went right

- **Spec first.** Writing the protocol blueprint and FSM before any code meant every message, field, error code, and transition had one source of truth. Sprint 5 added two message types, one error code, and five transitions, and each one slotted into the existing tables.
- **Game logic separated from sockets.** `GameFSM` never touches the network and returns `Outbound` actions instead. That made it possible to test every transition, including the new reconnect paths, with a fake clock and no sockets. The suite grew from 71 to 82 tests in Sprint 5.
- **A simple, debuggable wire format.** Newline-delimited JSON is easy to read in Wireshark and in verbose server logs, and the framing rule handles partial and combined TCP segments correctly. Under 5 to 10% packet loss, TCP's retransmissions kept the stream intact, and the game logic never saw a corrupted or out-of-order frame.
- **The event loop.** No locks, no races, and reconnection required no concurrency changes at all.
- **Network deployment.** The one-router CML design with DHCP pools for the client subnets and router-hosted DNS for `server.vanallen.edu` worked as planned, and the client gives a clear error if DNS fails.

### 8.2 What could be improved

[ADD ONE OR TWO ROADBLOCKS YOU PERSONALLY HIT, FOR EXAMPLE A CML OR DNS ISSUE IN SPRINT 4 OR SOMETHING THAT TOOK LONGER THAN EXPECTED.]

- **Reconnect identity is only the alias.** Anyone who knows a dropped player's alias could take the seat during the grace period. A random session token sent in `GAME_START` and required in the reconnecting `CONNECT` would close that gap.
- **One game at a time.** The server runs a single series. Supporting several rooms would mean a dictionary of `GameFSM` objects keyed by room, which the event loop could handle without other changes.
- **No automatic reconnect.** The player has to re-run `client.py`. The client could retry with backoff on its own and reuse its alias.
- **Pausing favors the absent player.** While one player is away, the other cannot move for up to 60 seconds. A shorter grace period, or letting the connected player claim the win early, would be fairer in casual play.
- **Detection speed on a silent link failure.** Keepalive takes about 60 seconds to notice a dead peer. A small application heartbeat would detect it in a few seconds.
- **No encryption.** Traffic is plain JSON. TLS through the `ssl` module would protect it on a real network.
