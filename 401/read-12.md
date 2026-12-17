# Read 12 — Socket.IO

## WebSockets

1. A WebSocket provides persistent, two-way communication between a client and server.
2. The traditional WebSocket handshake begins with an HTTP upgrade request. Once accepted, both sides can exchange messages over the established connection.
3. The server can send content without first receiving a request from the client.

## Socket.IO

1. io.on() registers an event listener on the server.
2. Proof of life could include connection messages in the terminal or successful messages exchanged between clients and the server.
3. socket.emit() sends a named event and optional data to the other side of the connection.

## Socket.IO vs. WebSockets

1. WebSocket is a communication protocol. Socket.IO is a library that adds features such as automatic reconnection, named events, and fallback transports.
2. I would use Socket.IO for chat applications, notifications, and applications requiring rooms or automatic reconnection.
3. I would use native WebSockets when lightweight communication and direct protocol compatibility are important.

## OSI Model

The OSI model separates network communication into seven layers. Each layer has a specific responsibility, making networking easier to understand and troubleshoot.

## TCP Handshake

A TCP handshake is like two people confirming they can hear each other before beginning a conversation. The three steps are SYN, SYN-ACK, and ACK.

## Why This Matters

Real-time communication allows applications to deliver information immediately without requiring users to refresh the page.