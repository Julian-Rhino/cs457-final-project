# Sprint 5 Final Report

## Part A - Network Impairment and Stateful Reconnection

### 1. Network Impairment Settings
To test the game under degraded network conditions, I applied link impairment to the connection between JW-R1 Gi0/3 and the JW-Server eth0 interface in CML. The link was configured with 100 ms of latency, 20 ms of jitter, and 5% packet loss.

These settings were kept active while Alice and Bob connected to the server, played the game, and tested the disconnect and reconnect functionality. A Wireshark packet capture was also recorded during this test so the effects of the degraded link could be analyzed.

![CML Link Impairment Settings](sprint_5_link_condition.png)

### 2. TCP Retransmissions
Wireshark showed multiple TCP retransmissions while the game was running over the impaired link. This is expected because the 5% packet loss caused some TCP segments to be lost and sent again.

The capture showed retransmitted connection packets as well as retransmitted game data. For example, packet 45 was a retransmitted TCP SYN from Client2 to the server, and packet 124 was a retransmitted PSH, ACK packet carrying application data from the server.

![TCP Retransmission Evidence](sprint_5_tcp_retransmission.png)

### 3. Duplicate ACKs
Wireshark also showed a TCP duplicate ACK during the degraded network test. Duplicate ACKs can occur when packets are lost or arrive out of order, causing the receiver to acknowledge the same sequence number again.

Packet 50 showed a duplicate ACK from Client2 to the server during the test.

![Duplicate ACK Evidence](sprint_5_duplicate_ack.png)

### 4. Network Delay / Timeout Evidence
Wireshark showed increased delay while the game was running across the impaired network link. The TCP analysis for packet 124 showed an iRTT of about 146 ms. Wireshark also calculated a retransmission timeout of about 455 ms for that segment.

These values show the effect of the added latency, jitter, and packet loss on the TCP connection between the clients and the server.

![Network Delay and Timeout Evidence](sprint_5_delay.png)

### 5. Disconnect and Reconnection Test
The reconnect feature was tested during a live two-player game between Alice and Bob. Alice made a move, Bob made a move, and then Alice was disconnected by closing the client with Ctrl+C.

The server detected that Alice had disconnected and marked her as temporarily disconnected instead of immediately ending the game. The current board, scores, and active turn were preserved for a 60-second reconnect grace period. Bob's client was notified that Alice had disconnected and that the game was waiting for her to reconnect.

Alice then restarted the client and connected again using the same player name. The server recognized Alice as the returning player and restored the existing game session. A STATE_RESUME message was sent so the current board, scores, and turn could be restored without restarting the game.

After reconnecting, Alice and Bob continued playing from the same game state. Alice was able to make another move and eventually win the game. This confirmed that a temporary disconnect did not cause the active game state to be lost.

![Alice Reconnection Evidence](sprint_5_reconnect_alice.png)

![Bob Reconnection Evidence](sprint_5_reconnect_bob.png)

![Server Reconnection Evidence](sprint_5_reconnect_server.png)

## Part B - Architecture and Retrospective

### 1. Concurrency Design
The server uses Python's selectors module to handle multiple client connections. I chose selectors instead of creating a separate thread for every client because the game only needs to manage a small number of sockets, and keeping the network activity in one event loop makes the shared game state easier to control.

Using selectors also reduces the need for locks or other synchronization between threads. The server can accept connections, receive messages, update the game state, and send responses from the same main loop.

A threaded design could also work, and it may be easier to understand when each client has its own thread. However, threads would require more care when multiple clients try to access or modify shared game data at the same time. Selectors were a better fit for this project because the server only needed to support two active players and keep one authoritative game state.

### 2. Python Libraries Used
The project uses only Python standard library modules.

The server uses argparse for command-line arguments, json for encoding and decoding messages, selectors for handling multiple sockets, socket for TCP networking, and time for reconnect timing and timeout behavior.

The client uses argparse for command-line arguments, json for message encoding and decoding, socket for connecting to the server, sys for program control, and time for timing-related behavior.

Using standard library modules kept the project simple and avoided requiring extra packages to be installed.

### 3. What Went Well
The client and server were able to communicate successfully across the CML network using TCP port 8080 and the hostname server.walters.edu. Both players were able to join the same game, take turns, receive updated board state, and finish a complete game.

The reconnect feature also worked successfully. When Alice disconnected, the server preserved the game state instead of immediately removing her from the game. Alice was able to reconnect within the 60-second grace period and continue from the same board, score, and turn.

The degraded network test also worked as expected. Wireshark captured retransmissions, a duplicate ACK, increased delay, and retransmission timeout behavior while the game continued to operate.

### 4. What Could Be Improved
One improvement would be to make the reconnect system more secure by using a session token or another form of player identification instead of relying only on the player name. This would make it harder for another client to reconnect using someone else's name.

The server code could also be divided into smaller modules or classes to make the networking, game logic, and reconnect logic easier to maintain. More automated tests could also be added for disconnects, invalid messages, timeout behavior, and degraded network conditions.

For a larger version of the project, the server would also need to support more clients and possibly multiple game sessions instead of only one two-player game.