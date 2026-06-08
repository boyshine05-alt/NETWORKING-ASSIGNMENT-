# NETWORKING-ASSIGNMENT-
Server-Client communication 

# Python TCP Client-Server Communication

A simple TCP socket program in Python where a server and client can communicate with each other.

## Project Structure

```
networking-assignment/
├── server/
│   └── server.py
├── client/
│   └── client.py
└── README.md
```

## Requirements

- Python 3.x
- No external libraries needed

## How to Run

1. Open two terminals in this directory.

2. Start the server first:
   ```bash
   python server/server.py
   ```

3. Then start the client in the second terminal:
   ```bash
   python client/client.py
   ```

4. Type messages in either terminal to communicate. Type `quit` to exit.

## Concepts Used

- **TCP Sockets** — reliable, connection-based communication
- `bind()` / `listen()` / `accept()` — server setup
- `connect()` — client connects to server
- `send()` / `recv()` — sending and receiving messages
- `encode()` / `decode()` — converting strings to bytes