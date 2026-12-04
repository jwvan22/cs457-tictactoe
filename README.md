# CS 457 Final Project: Networked Tic-Tac-Toe

Two-player Tic-Tac-Toe played over TCP, written in Python 3 with the standard library only. One authoritative server holds all game state and runs a series of rounds between two command-line clients. The project is deployed in Cisco Modeling Labs on a one-router, three-subnet topology with DHCP and an authoritative DNS name, `server.vanallen.edu`.

- **Author:** Jake VanAllen
- **Repository:** https://github.com/jwvan22/cs457-tictactoe
- **Game:** 3x3 Tic-Tac-Toe, two players, played as a series of rounds with server-side scores
- **Protocol:** newline-delimited JSON over TCP (see `sprint_1_protocol.md`)
- **Server concurrency:** single-threaded `selectors` event loop (see `sprint_2_concurrency.md`)
- **Resilience:** a player who drops mid-game can rejoin within 60 seconds without losing the board, scores, or turn (Sprint 5)

## Requirements

- Python 3.10 or later. No third-party packages.
- Linux or macOS for the server. The client also runs on Windows, but the CML deployment uses Alpine Linux nodes.
- For the lab deployment: the CML topology in `sprint_4_topology.yaml`.

## Running

Start the server. It listens on all interfaces (0.0.0.0).

```
python3 server.py -p 5555
python3 server.py -p 5555 -v     # also log every frame sent and received
```

Start two clients, each in its own terminal. `-i` takes a DNS hostname or an IP address.

```
python3 client.py -i localhost -p 5555 -n Alice
python3 client.py -i localhost -p 5555 -n Bob
```

In the CML lab, the clients use the router's DNS name:

```
python3 client.py -i server.vanallen.edu -p 5555 -n Alice
```

During play, type a row and column such as `1 2`.

| Key | Effect |
|---|---|
| `row col` | Submit a move, for example `0 2` |
| `q` | Forfeit on purpose. Sends `DISCONNECT`, and the opponent wins the series |
| Ctrl+C | Drop abruptly. The server holds your seat for 60 seconds |

### Command-line flags

| Flag | Program | Meaning |
|---|---|---|
| `-h` | both | Show help and exit |
| `-p PORT` | both | Required. TCP port, 1024 to 65535 |
| `-i HOST` | client | Required. Server hostname, resolved with `socket.gethostbyname()` |
| `-n NAME` | client | Display name, 1 to 16 letters, digits, or underscores. Asked for at startup if omitted. Also used to reclaim a held seat |
| `-v` | server | Log every frame sent and received |

If the hostname does not resolve, the client prints an error that points to the router DNS configuration and exits with status 1, without a traceback.

## Disconnect and reconnect

If a client's connection ends without a `DISCONNECT` message (Ctrl+C, a closed terminal, a reset, or a keepalive failure), the server does not end the game. It marks that player `TEMPORARILY_DISCONNECTED`, keeps the board, scores, round, and active turn in memory, pauses the turn timer, and tells the opponent with a `PLAYER_STATUS` message. The opponent cannot move while the game is paused.

To rejoin, run the client again with the same name:

```
python3 client.py -i server.vanallen.edu -p 5555 -n Alice
```

The server attaches the new socket to the held seat, sends the returning player a `STATE_RESUME` with the full game state, and sends the opponent `PLAYER_STATUS` `RECONNECTED` and a fresh `STATE_UPDATE`. Play continues from the same move. If the player does not return within 60 seconds, they forfeit. The details are in `sprint_1_protocol.md` section 5.7 and transitions T24 to T28 in `sprint_1_fsm.md`.

## Testing

```
python3 -m unittest -v           # framing, messages, board, FSM, and reconnect tests
python3 -m flake8 .              # PEP 8 check
python3 tools/run_demo.py        # scripted two-client game on localhost, writes demo_run.log
```

## Project documents

| Sprint | Document | Contents |
|---|---|---|
| 0 | `sprint_0_sow.md` | Statement of Work and project scope |
| 1 | `sprint_1_protocol.md` | Application protocol blueprint: framing, message types, errors, termination, reconnection |
| 1 | `sprint_1_fsm.md` | Server state machine, transition table T1 to T28 |
| 1 | `docs/ai_prompts.md` | AI prompting and constraint strategy |
| 2 | `sprint_2_concurrency.md` | Server concurrency architecture and game synchronization |
| 3 | `docs/sprint3_execution_log.txt` | Execution log of the first working build |
| 4 | `sprint_4_topology.yaml` | Exported CML topology (JV-R1, JV-Client1, JV-Client2, JV-Server) |
| 4 | `sprint_4_network_report.md` / `.pdf` | Network verification report: addressing, DHCP, DNS, connectivity |
| 4 | `sprint_4_dns_lookup.pcap` | DNS resolution capture |
| 5 | `sprint_5_report.md` | Link impairment testing, reconnection testing, architecture and retrospective |
| 5 | `sprint_5_degraded_network.pcap` | Capture of gameplay under CML latency, jitter, and packet loss |
| 5 | `sprint_5_video_walkthrough.mp4` | 10-minute narrated walkthrough (network explanation and gameplay demo) |

## Repository layout

| Path | Purpose |
|---|---|
| `server.py` | Authoritative server. Single-threaded `selectors` event loop and the only code that touches server sockets |
| `client.py` | Player client. Watches the socket and the keyboard with `selectors` |
| `protocol/framing.py` | Newline-delimited JSON framing and the per-connection `FrameReader` |
| `protocol/messages.py` | Message types, error codes, validation, and message builders |
| `game/board.py` | Board rules, no network code |
| `game/fsm.py` | `GameFSM`, the server state machine (T1 to T28), no network code |
| `tests/` | `unittest` suites |
| `tools/run_demo.py` | Scripted localhost demo used for the Sprint 3 execution log |
| `docs/` | AI prompt strategy, Sprint 3 log, and report images |
