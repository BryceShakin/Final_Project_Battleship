# Sprint 5: Link Degradation Testing, Stateful Reconnection and Final Submission
**Author:** Bryce Shakin
**Course:** CS-457
**Project:** Battleship
**Date:** December 5, 2026

---

# Part A: Impairment & Stateful Reconnection Testing

## A.1 Network Topology and Baseline Connectivity
The Battleship application uses a single Sisco IOSv router to connect three seperate subnets. The router provides routing, DHCP, and DNS services.

During Sprint 5, I replaced the Alpine Linux nodes with Ubuntu because the External Connector was not working. Ubuntu already had python 3.12.3 installed, allowing me to run the application without internet access.

| Node | IP Adress | Default Gateway |
|---|---|---|
| BS-Client1 | 192.168.10.3/24 | 192.168.10.1 |
| BS-Client2 | 192.168.11.3/24 | 192.168.11.1 |
| BS-Server | 192.168.20.100/24 | 192.168.20.1 |

### Client 1 baseline
![Client 1 Baseline](sprint_5_images/sprint_5_client1_baseline.png)

Client 1 received its IP address through DHCP, resolved the server's hostname through DNS, and communicated with the server with 0% packet loss and an average RTT of 2.924 ms.

### Client 2 Baseline

![Client 2 Baseline](sprint_5_images/sprint_5_client2_baseline.png)

Client 2 also successfully received its IP address through DHCP, resolved the server's hostname, and communicated with the server with 0% packet loss and an average RTT of 9.217 ms.

These tests confirmed that the network was functioning correctly before applying link impairments.
## A.2 CML Link Impairment Configuration
I changed the the link impairments from the router to the server to act as if there were connection problems to sumulate real world network issues. I chose the router to server link to slow down so both clients would experience the impairments

![CML Link Impairments](sprint_5_images/sprint_5_link_impairment.png)
| Parameters | Value | 
|---|---|
| Latency | 200 MS | 
| Jitter | 20 MS |
| Packet Loss | 10% |

The whole purpose on adding imparmanets were to observrve how TCP would handle delayed and dropped packets while maintaining a connection between the client and the server.

## A.3 Wireshark Link Degradation Analysis

### A.3.1 TCP Retransmissions

TCP retransmission is sending a packet again if there was no ACK to make sure that the data makes it to the distination reliably. Since I set the Packet loss to 10% we were able to replicate packets getting dropped so we can take the packet captures and put them into wireshark. There were a total of 14 retransmissions caught shown below. Having retransmission for battleship is crucial, you dont want to try to fire and nothing happen it would turn into this game is very "laggy" from a customer point of view. In video games or games in general TCP is a very important thing to have. The most obvious thing to show there are retransissions is [TCP Retransmission] but, you can also see the seq numbers are duplicating on a few like 129 and 130 with the payload being the same as well.

![TCP Retransmission List](sprint_5_images/sprint_5_retransmission_list.png)

![TCP Retransmission Details](sprint_5_images/sprint_5_tcp_retransmissions.png)

### A.3.2 TCP Duplicate ACKs


duplicate ACK's contain the same ack number, indicating that the reciever is still expecting that same byte. . The reason why this would happen would be because of our imparements. Causing one side to send back more ACKS since there was a packet missing. The evidence that I found was through wireshark with a total of 14 duplicates marked with [TCP DUP] which means duplicate. And this helps TCP recover info by sending this if there is three duplicates it will know to retransmit the missing data.

![TCP Duplicate ACK List](sprint_5_images/sprint_5_duplicate_ack_list.png)

![TCP Duplicate ACK Details](sprint_5_images/sprint_5_tcp_duplicate_ack.png)

### A.3.3 TCP Out-of-Order Segments

TCP segments can arrive out of order like if they were sent in 1, 2, 3, 4 and arrived in 1, 3, 2, 4 TCP would reasemble this back to the original order. Jitter could be what contributes to the packets being out of order as well with Packet loss and retransmission. I captured 9 out of order segments. The nice thing about TCP is that it can reorder it back to the original way using the SEQ numbers.

![TCP Out-of-Order List](sprint_5_images/sprint_5_out_of_order_list.png)

![TCP Out-of-Order Details](sprint_5_images/sprint_5_tcp_out_of_order.png)



### A.3.4 TCP Round-Trip Time (RTT)

RTT is the time it takes to send data to an end point and you get a response like an ACK. Latency and Packet loss can contribute heavily to this. Latency slows down the connection which contributes to RTT and if you dont get the ACK back since a packet was lost then that makes the RTT higher. The delay increased by about 200 MS which would prove the latency claim for slowing the network down. If the RTT is very high it will affect the players by there inputs being slower to react since everything you are doing is sending to the server.

![TCP RTT List](sprint_5_images/sprint_5_rtt_list.png)

![TCP RTT Details](sprint_5_images/sprint_5_tcp_rtt.png)

### A.3.5 TCP Retransmission Timeouts

TCP retransmission timeouts are when a retransmission/transmissions didnt get a response in time, then TCP would send a retransmision. TCP needed to retranmit due to the 10% packet loss. And with the timeout happening every retransmission exponentialy grew on the waiting time to retransmit which is shown in frame 234. The reason to wait is to not potentialy overload the reciever. But the downside to this is it could make the game slower but the good side is no packets get deleted just resent so the game doesnt lose progress.

![TCP Timeout List](sprint_5_images/sprint_5_timeout_list.png)

![TCP Timeout Details](sprint_5_images/sprint_5_tcp_timeout.png)


## A.4 Stateful Disconnect and Reconnect Testing

### A.4.1 Game State Before Disconnection

I had played several Turns before Disconecting to make sure it operates correctly. The board needs to be perserved, score, powerups, and turns. We want to make sure to capture the before disconecting to verify when you reconnect all of the game states were saved which is shown in the pictures below and following.

![Game State Before Disconnection](sprint_5_images/sprint_5_before_disconnect.png)

### A.4.2 Temporary Disconnection and State Preservation

To check the disconect and reconnect I purposly clicked ctrl C on client 1 then verified on the server side and client 2 that it will wait 60 seconds for them to reconnect as the server perserves the memory.

![Client 1 Disconnect](sprint_5_images/sprint_5_powerup_usage.png)

![Server Disconnection Handling](sprint_5_images/sprint_5_server_reconnection.png)

![Opponent Notification](sprint_5_images/sprint_5_opponent_notification.png)

### A.4.3 Successful Reconnection (STATE_RESUME)

Trying to reconnect you would need to enter the same name as the previous time and the server will see that the player id exsists and send a STATE_RESUME as long as its within 60 seconds. I verified that everything stayed the same by using the photos before and after the disconnect and matched them, as well as played a couple turns to make sure it will continue to operate as intended.

![Player 1 Reconnection](sprint_5_images/sprint_5_state_resume.png)

![Player 2 State Resumption](sprint_5_images/sprint_5_opponent_resume.png)

### A.4.4 Continued Gameplay

After reconnecting and verifying that everything was the same I played a couple of rounds making sure to test the turns score increase/no increase or use of power ups. Which all passed 


![Client 1 Continued Gameplay](sprint_5_images/sprint_5_gameplay_resumed_client1.png)

![Client 2 Continued Gameplay](sprint_5_images/sprint_5_gameplay_resumed_client2.png)

## A.5 Testing Results

TCP was fully capable of retaining all information from the degraded network conditions that I had set. As well during disconnect we were able to keep the game in memory on the server to save all of the crutial information to keep playing the game where it had left off and finally the application was still playable even when we applied a network delay even though it was slower it was still playable.


---

# Part B: Architectural Choices & Project Retrospective

## B.1 Architectural Model Selection

### B.1.1 Selectors vs. Threading

The difference between selectors and threading is that selectors use a single event loop to monitor multiple clients connections and handle whichever client is ready. Threading uses seperate threads to independently handle each client connection.  I chose selectors for Battleship because both players share the same game state. Having a single event loop allows the server to process one request at a time without having multiple threads trying to modify the board, scores, or turn order at the same time. it also allows the server to detect a disconnection from either player regardless of whose turn it is. One disadvantage of using selectors is that if an operation takes too long to complete it can delay the proccessing of other client requests. however since Battleship is a turn based game that does not requre heavy computation, selectors are reasonable choice.

### B.1.2 Architectural Trade-offs

By choosing selectors over threading we are using fewer resources, less switching between threads, shared game state easier to manage, each connection has its own data managed by one loop and efficiently monitor connections. But a downside is one client could take to long and blocks the event loop. Lastly even though this could make the performance better it will be minimal for this kind of game.

## B.2 Python Library Choices and Rationale

For my Battleship application, I used Python standard libraries to handle network communication, concurrency, message formatting, and error recovery. Using standard libraries also allowed the application to run without installing additional dependencies.

| Library | Purpose | Reason for Choosing |
|---|---|---|
| `socket` | Network communication | Allows the clients and server to establish TCP connections and send and receive game data reliably. |
| `selectors` | Server concurrency | Allows the server to monitor multiple client connections using a single event loop without blocking on an individual client. |
| `threading` | Client concurrency | Allows the client to receive messages from the server while the player is entering commands. |
| `json` | Message formatting | Provides a structured format for sending game commands, board updates, scores, and error messages between the clients and server. |
| `argparse` | Command-line arguments | Allows the user to specify the server hostname and port when launching the application. |
| `time` | Reconnection timing | Allows the server to manage the 60-second grace period before a disconnected player forfeits the game. |

These libraries work together to provide reliable network communication, manage multiple connections, and maintain the game state throughout gameplay and reconnection.

## B.3 Project Retrospective

### B.3.1 What Went Right

- I succesfully created a multiplayer battleship game. 
- Implemented custom JSON communication protocols.
- GettingDHCP, DNS, and routing working across three seperate subnets.
- Overcoming the External connector problem by switching to Ubuntu and transfering files internally. 
- Sucesfully preserving game progress during disconnection and reconnection. 
- Maintaining playable gameplay under degraded network conditions.

### B.3.2 What Could Be Improved

- Graphical user interace instead of just the terminal.
- Automatic reconection instead of player name. possibly create an id based off ip address.
- save the game to a file just in case everything crashes.
- player log ins


---

## Video Walkthrough

## Video Walkthrough

[Download the Sprint 5 Video Walkthrough](https://github.com/BryceShakin/Final_Project_Battleship/releases/download/v1.0/sprint_5_walkthrough.mp4)