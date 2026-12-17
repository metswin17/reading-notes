# Read 13 — Message Queues

## Socket.IO Chat Example

1. The chat application allows connected users to exchange messages in real time.
2. Backend proof of life includes connection and disconnection messages and logs showing received chat events.
3. io.emit() broadcasts an event to all connected clients in the default namespace.
4. socket.broadcast.emit() sends an event to everyone else, excluding the emitting socket.

## Rooms

1. A room is a group of sockets that can receive targeted messages. Rooms are useful for private conversations or group chats.
2. A socket joins a room using socket.join() and leaves using socket.leave().

## Namespaces

1. A namespace separates communication channels within a Socket.IO application.
2. Each namespace can have its own event handlers, rooms, and middleware.
3. An application could use separate namespaces for customer support and administrative communication.

## Why This Matters

Rooms and namespaces help organize real-time communication and deliver messages to the appropriate users.

## Reference

https://socket.io/docs/v4/emit-cheatsheet/