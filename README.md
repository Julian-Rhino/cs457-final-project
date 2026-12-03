# CS 457 Final Project - Networked CLI Game

This repository contains my CS 457 final project, a two-player networked command-line game built in Python.

The project uses a client-server architecture over TCP. Two clients connect to one authoritative server, which manages the game board, player turns, scores, validation, and reconnect behavior.

## Project Features

- Two-player TCP client-server game
- JSON-based application protocol
- Server-authoritative game state
- Turn validation
- Score tracking
- Multiple client connections handled with Python selectors
- DNS hostname support using `server.walters.edu`
- Multi-subnet CML network topology
- Stateful player disconnect and reconnect support
- 60-second reconnect grace period
- Game state preservation during temporary disconnects
- Network impairment testing with latency, jitter, and packet loss
- Wireshark analysis of TCP retransmissions, duplicate ACKs, and delay

## Main Files

- `server.py` - authoritative game server
- `client.py` - command-line game client
- `sprint_4_topology.yaml` - CML network topology
- `sprint_4_dns_lookup.pcap` - Sprint 4 DNS packet capture
- `sprint_4_network_report.pdf` - Sprint 4 network report
- `sprint_5_degraded_network.pcap` - Sprint 5 degraded-network packet capture
- `sprint_5_report.md` - Sprint 5 final report and testing evidence

## Running the Server

On the server:

```bash
python3 server.py -p 8080
```

## Running the Clients

On each client:

```bash
python3 client.py -i server.walters.edu -p 8080
```

Each player enters a player name when prompted.

## Network Configuration

The CML topology contains two client subnets and one server subnet connected through router `JW-R1`.

- Client1: `192.168.10.2`
- Client2: `192.168.11.2`
- Server: `192.168.20.100`
- Server hostname: `server.walters.edu`
- Game TCP port: `8080`

The router provides routing between the subnets and DNS resolution for the server hostname.

## Stateful Reconnection

If a player unexpectedly disconnects during a game, the server preserves the current board, score, and active turn for 60 seconds.

If the same player reconnects during that grace period, the server restores the existing game session and sends the current game state so play can continue without restarting.

## Sprint 5 Network Impairment Test

The server link was tested with:

- 100 ms latency
- 20 ms jitter
- 5% packet loss

Wireshark was used to verify TCP behavior under these conditions, including retransmissions, duplicate ACKs, increased delay, and retransmission timeout behavior.

See `sprint_5_report.md` for the complete Sprint 5 testing results and screenshots.
