# War-Card-Game

An asyncio-based client/server implementation of a custom binary network protocol for playing the card game **War**, supporting multiple simultaneous games on a single thread.

## Overview

This implements both sides of the "WAR protocol": a server that deals cards and adjudicates rounds, and clients that connect, play, and report their result — all communicating over TCP with a small fixed-format binary message protocol (see below). The server (`war.py`) handles any number of concurrent games on one event loop rather than one thread per game.

## The protocol

Every message starts with a one-byte command, followed by a one-byte or 26-byte payload:

| Command | Value | Payload |
|---|---|---|
| `WANTGAME` | 0 | 1 byte (always `0`) |
| `GAMESTART` | 1 | 26 bytes — the player's dealt hand |
| `PLAYCARD` | 2 | 1 byte — the card being played |
| `PLAYRESULT` | 3 | 1 byte — `WIN` (0) / `DRAW` (1) / `LOSE` (2) |

- Two clients connect and each send `WANTGAME`.
- The server shuffles a 52-card deck (cards represented as integers `0`–`51`) and deals 26 to each player via `GAMESTART`.
- For 26 rounds, each client sends one unplayed card via `PLAYCARD`; the server compares the two cards by rank (ignoring suit) and replies to each with `PLAYRESULT`.
- After all 26 rounds, both sides disconnect.
- A client sending anything malformed, out of order, or reusing a card causes the server to kill both connections for that game — without taking down the server itself.

## How the server handles concurrency

`serve_game()` runs entirely on one `asyncio` event loop:
- Incoming connections are queued; whenever two are waiting, they're paired off and a new `run_game()` task is spawned for that pair.
- Many games run concurrently as independent asyncio tasks, so the server doesn't block on one slow or broken client while serving others.
- Card validation, duplicate-card checks, and protocol-order enforcement all happen inside `run_game()`, with bad behavior from either player ending that game cleanly via `kill_game`-style socket teardown.

## Files

- `war.py` — the server implementation (`serve_game`, `compare_cards`, `deal_cards`) plus the reference client (`client`, `clients` mode for load-testing many simultaneous clients)
- `laggy.py` — a deliberately slow, but protocol-correct, client that waits 1 second before sending each card — used to verify the server can serve fast and slow games at the same time
- `WAR.lua` — a Wireshark Lua dissector that decodes WAR protocol messages (command, cards, result) for easier packet inspection
- `example_play.pcap` — a packet capture of one complete, correctly played game, usable as a reference once the Lua dissector is installed
- `gitignore.txt` — ignore rules for the project

## Running it

Start the server:
```bash
python war.py server 127.0.0.1 4444
```

Run a single client against it:
```bash
python war.py client 127.0.0.1 4444
```

Stress-test with many simultaneous clients:
```bash
python war.py clients 127.0.0.1 4444 1000
```

Run a slow client alongside normal ones to confirm the server isn't blocked by lag:
```bash
python laggy.py client 127.0.0.1 4444
```

To inspect `example_play.pcap` with protocol-aware decoding, copy `WAR.lua` into Wireshark's Personal Lua Plugins folder (Help → About Wireshark → Folders) and open the capture.

## Context

This was built as coursework in CS 450 on network programming — implementing a stateful binary protocol from scratch over TCP, handling malformed/adversarial clients gracefully, and serving many concurrent sessions on a single thread using `asyncio`.
