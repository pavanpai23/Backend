# 17 - WebSockets Chat

A real-time browser chat example built with Node.js, Express, and Socket.IO.
This project serves a small static web page and broadcasts messages between
all connected clients over WebSockets.

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Technology Used](#technology-used)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Running the Project](#running-the-project)
- [Using the Chat](#using-the-chat)
- [Socket.IO Events](#socketio-events)
- [Configuration](#configuration)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Possible Improvements](#possible-improvements)

## Features

- Serves an HTML chat interface with Express
- Establishes a real-time connection with Socket.IO
- Broadcasts every submitted message to every connected browser
- Uses Socket.IO's automatic WebSocket and HTTP fallback transports
- Requires no database or external chat service
- Runs locally on port `9000`

## How It Works

The server combines an Express HTTP application with a Node.js HTTP server.
The `Server` object from Socket.IO is attached to that HTTP server, allowing
the same port to serve both static files and real-time connections.

The message flow is:

1. A browser loads `public/index.html`.
2. The browser requests `/socket.io/socket.io.js`.
3. Socket.IO creates a connection to the server.
4. The user enters text and clicks **Send**.
5. The browser emits the `userMessage` event.
6. The server receives it and emits `message` to every connected client.
7. Each browser appends the message to the page.

## Project Structure

```text
17-WebSockets/
├── index.js           # Express and Socket.IO server
├── package.json       # npm script and dependencies
├── package-lock.json  # Reproducible dependency versions
├── node_modules/      # Installed dependencies
└── public/
    └── index.html     # Chat interface and browser-side Socket.IO code
```

## Technology Used

### Node.js

Runs the JavaScript server and its HTTP connections.

### Express

Creates the web server and serves files from the `public` directory.

### Socket.IO

Provides the bidirectional real-time connection between the browser and server.
It also handles reconnection and transport compatibility.

### HTML and vanilla JavaScript

The browser interface does not use a frontend framework. It listens for
Socket.IO events and creates paragraph elements for received messages.

## Prerequisites

- Node.js 18 or newer
- npm
- A modern web browser

No database, environment variables, or API keys are required.

## Installation

Open a terminal in the project directory and install the dependencies:

```bash
cd 17-WebSockets
npm install
```

The project depends on:

- `express` - HTTP server and static file hosting
- `socket.io` - Real-time server and browser communication

## Running the Project

Start the server with npm:

```bash
npm start
```

The server prints:

```text
server started at port 9000
```

Then open:

```text
http://localhost:9000
```

You can also start the entry point directly:

```bash
node index.js
```

Stop the server with `Ctrl+C`.

## Using the Chat

1. Open `http://localhost:9000` in one browser tab or window.
2. Enter a message in the input field.
3. Click **Send**.
4. Open the page in another tab or browser.
5. Both tabs should receive newly sent messages.

Messages are not stored. Refreshing the page or restarting the server removes
the previous chat history.

## Socket.IO Events

| Event | Direction | Payload | Behavior |
| --- | --- | --- | --- |
| `connection` | Server internal | Socket object | Runs when a client connects |
| `userMessage` | Browser to server | String | Sends a message entered in the input |
| `message` | Server to browser | String | Broadcasts a message to all connected clients |

Browser example:

```javascript
socket.emit("userMessage", "Hello");
```

Server behavior:

```javascript
socket.on("userMessage", (message) => {
  io.emit("message", message);
});
```

`io.emit` sends to all connected clients, including the client that sent the
original message.

## Configuration

The server port is currently hardcoded:

```javascript
server.listen(9000, console.log("server started at port 9000"));
```

To change it, replace `9000` in `index.js` with another available port. The
client uses `io()` and therefore connects to the same host and port without a
separate server URL.

The public directory is resolved from the current working directory:

```javascript
express.static(path.resolve("./public"))
```

For this reason, run the server from the `17-WebSockets` project directory.

## Limitations

- There is no user identity or username
- Messages are not persisted
- All clients share one global chat channel
- No rooms or private messaging are implemented
- Empty messages are currently accepted
- There is no input sanitization because the browser uses `innerText`
- There is no authentication or authorization
- All clients can send messages
- The port is fixed at `9000`
- No CORS configuration is included because client and server use the same origin

## Troubleshooting

### The server does not start

Run this command in the project directory:

```bash
npm install
npm start
```

If Node reports that port `9000` is already in use, stop the other process or
change the port in `index.js`.

### The page is not available

Confirm that the server is running and visit
`http://localhost:9000` exactly.

### Messages are not received

- Open the browser developer console and look for Socket.IO connection errors.
- Verify that both browsers have loaded the page.
- Confirm that the server process has not stopped.
- Refresh the page to create a new Socket.IO connection.

### Static files are missing

Make sure `public/index.html` exists and run `node index.js` from the
`17-WebSockets` directory.

## Possible Improvements

- Accept messages when the Enter key is pressed
- Add nicknames or authentication
- Preserve messages in a database
- Add multiple chat rooms
- Show connected-user count
- Disable or reject empty messages
- Use environment variables for host and port
- Add production error handling and logging
- Add automated tests for server events
