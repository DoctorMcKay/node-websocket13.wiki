This is the documentation wiki for [`node-websocket13`](https://www.npmjs.com/package/websocket13). This is a module for node.js which allows you to create clients and servers for the [WebSocket v13 protocol](https://github.com/DoctorMcKay/node-websocket13/wiki/WebSocket+Protocol).

- [Installation](#installation)
- [Features](#features)
- [Example](#example)

# Installation

Just install it from npm:

    $ npm install websocket13

Exports the `WS13` namespace-object, which contains some [enums](https://github.com/DoctorMcKay/node-websocket13/blob/master/lib/index.js), [`WebSocket`](https://github.com/DoctorMcKay/node-websocket13/wiki/WebSocket), and [`WebSocketServer`](https://github.com/DoctorMcKay/node-websocket13/wiki/WebSocketServer).

# Features

- Very lightweight. Only four dependencies (directly; seven counting nested dependencies).
- No native dependencies
- Easy-to-use API
- Supports the latest version of the WebSocket protocol
- TLS support
- Supports WebSocket subprotocols
- Able to automatically send ping requests to the server at a customizable interval, and tear down the connection when the server stops responding
- Supports both UTF-8 and binary data
- Transparent framing removes the need to buffer the TCP connection yourself
- `Stream` interface to which data can be written or piped, and appear on the other side as a single message
- Supports deflate compression both as a client and as a server

# Example

This example connects to the [websocket.org](https://www.websocket.org) echo server securely and sends/receives some data. There are some more examples available in the [examples](https://github.com/DoctorMcKay/node-websocket13/tree/master/examples) directory.

```js
var WS13 = require('websocket13');

var socket = new WebSocket('wss://echo.websocket.org', {
    "pingInterval": 10000, // default
    "pingTimeout": 10000,  // default
    "pingFailures": 3      // default
    "headers": {
        "Origin": "http://example.com"
    },
    "protocols": ["some_subprotocol", "some_other_subprotocol"],
    "connection": {
        "auth": "aladdin:opensesame",       // HTTP Basic authorization
        "rejectUnauthorized": false         // to not reject self-signed or otherwise invalid certificates
    }
});

socket.on('connected', function(info) {
    console.log("Successfully connected to echo server with HTTP version %s, HTTP status code %d, and HTTP status text %s. Headers follow.",
        info.httpVersion, info.responseCode, info.responseText);
    console.log(info.headers);

    socket.send("This is a string message.");

    var buffer = new Buffer(8);
    buffer.writeUInt32BE(1337, 0);
    buffer.writeUInt32BE(8675309, 4);
    socket.send(buffer);

    setTimeout(() => {
        socket.disconnect(WS13.StatusCode.NormalClosure, "Bye bye!");
    }, 5000);
});

socket.on('message', function(type, data) {
    switch (type) {
        case WS13.FrameType.Data.Text:
            console.log("Received text: %s", data);
            break;

        case WS13.FrameType.Data.Binary:
            console.log("Received binary data containing two integers: %d and %d.",
                data.readUInt32BE(0), data.readUInt32BE(4));
            break;
    }
});

socket.on('disconnected', function(code, reason, initiatedByUs) {
	console.log("Disconnected from echo server with code %d and reason string '%s'. Disconnection %s initiated by us.",
	    code, reason, initiatedByUs ? "was" : "was NOT");
});

socket.on('error', function(err) {
    console.log("Fatal error: %s", err.message);
});
```