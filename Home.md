This is the documentation wiki for [`node-websocket13`](https://www.npmjs.com/package/websocket13).
This is a module for Node.js which allows you to create clients and servers for the
[WebSocket protocol](https://github.com/DoctorMcKay/node-websocket13/wiki/WebSocket+Protocol).

- [Installation](#installation)
- [Features](#features)
- [Example](#example)

# Installation

Just install it from npm:

    $ npm install websocket13

### Importing

When using ES6 module syntax:

```js
import {
	// Classes you can directly instantiate
	WebSocket,
    WebSocketServer,
    
    // Enums
	State,
    FrameType,
    StatusCode,
    
    // Following are only useful for their TypeScript definitions
    WebSocketServerConnection,
    StreamedIncomingMessage,
    StreamedOutgoingMessage,
    HandshakeData    
} from 'websocket13';
```

When using CommonJS require():

```js
const WS13 = require('websocket13');

// You can now access:
// WS13.WebSocket, WS13.WebSocketServer, WS13.State, WS13.FrameType, WS13.StatusCode
```

### Object Documentation

- Enums
    - [State](https://github.com/DoctorMcKay/node-websocket13/blob/master/src/enums/State.ts)
    - [FrameType](https://github.com/DoctorMcKay/node-websocket13/blob/master/src/enums/FrameType.ts)
    - [StatusCode](https://github.com/DoctorMcKay/node-websocket13/blob/master/src/enums/StatusCode.ts)
- Classes
    - [WebSocket](https://github.com/DoctorMcKay/node-websocket13/wiki/WebSocket)
    - [WebSocketServer](https://github.com/DoctorMcKay/node-websocket13/wiki/WebSocketServer)

# Features

- Very lightweight
- No native dependencies
- Easy-to-use API
- Supports the latest version of the WebSocket protocol
- TLS support
- Supports WebSocket subprotocols
- Able to automatically send ping requests to the server at a customizable interval, and tear down the connection when
  the server stops responding
- Supports both UTF-8 and binary data
- Transparent framing removes the need to buffer the TCP connection yourself
- `Stream` interface to which data can be written or piped, and appear on the other side as a single message
- Supports deflate compression both as a client and as a server

# Example

This example connects to the [Postman echo server](https://blog.postman.com/introducing-postman-websocket-echo-service/)
securely and sends/receives some data. There are some more examples available in the
[examples](https://github.com/DoctorMcKay/node-websocket13/tree/master/examples) directory.

*Note:* The postman-echo.com echo server isn't a very good example of an echo server. It chokes on binary messages and
doesn't properly echo back the disconnect reason message, but it's the best public echo server I could find. You'd do
better to run the included echo-server.ts script in the examples directory.

```js
import {WebSocket, FrameType, StatusCode} from 'websocket13';

var socket = new WebSocket('wss://ws.postman-echo.com/raw', {
  pingInterval: 10000, // default
  pingTimeout: 10000,  // default
  pingFailures: 3,     // default
  headers: {
    Origin: 'http://example.com'
  },
  protocols: ['some_subprotocol', 'some_other_subprotocol'],
  connection: {
    auth: 'aladdin:opensesame',       // HTTP Basic authorization
    rejectUnauthorized: false         // to not reject self-signed or otherwise invalid certificates
  }
});

socket.on('connected', (info) => {
  console.log(`Successfully connected to echo server with HTTP version ${info.httpVersion}, HTTP status code ${info.responseCode}, and HTTP status text ${info.responseText}. Headers follow.`);
  console.log(info.headers);

  socket.send('This is a string message.');

  // postman's echo server seems to choke on binary messages
  /*let buffer = Buffer.alloc(8);
  buffer.writeUInt32BE(1337, 0);
  buffer.writeUInt32BE(8675309, 4);
  socket.send(buffer);*/

  setTimeout(() => {
    socket.disconnect(StatusCode.NormalClosure, 'Bye bye!');
  }, 5000);
});

socket.on('message', (type, data) => {
  switch (type) {
    case FrameType.Data.Text:
      console.log(`Received text: ${data}`);
      break;

    case FrameType.Data.Binary:
      console.log(`Received binary data containing two integers: ${data.readUInt32BE(0)} and ${data.readUInt32BE(4)}`);
      break;
  }
});

socket.on('disconnected', function (code, reason, initiatedByUs) {
  console.log(`Disconnected from echo server with code ${code} and reason string '${reason}'. Disconnection ${initiatedByUs ? 'was' : 'was NOT'} initiated by us.`);
});

socket.on('error', function (err) {
  console.log(`Fatal error: ${err.message}`);
});

```
