A `WebSocketServer` is a server which accepts incoming WebSocket connections. It catches the `upgrade` event from Node's built-in [HTTP server](https://nodejs.org/api/http.html#http_class_http_server) and so you can serve HTTP content and WebSockets on the same port. You can even use the same HTTP server with node-websocket13 and some other HTTP framework at the same time.

- [Constructor](#constructor)
- [Options](#options)
    - [pingInterval](#pinginterval)
    - [pingTimeout](#pingtimeout)
    - [pingFailures](#pingfailures)
    - [protocols](#protocols)
    - [permessageDeflate](#permessagedeflate)
- [Properties](#properties)
    - [options](#options-1)
    - [protocols](#protocols-1)
- [Methods](#methods)
    - [http(server)](#httpserver)
- [Events](#events)
    - [handshake](#handshake)
    - [connection](#connection)

# Constructor

To construct a new WebSocket server, use this signature:

    WebSocketServer(options)

`options` should be an object containing zero or more of the properties in the following section. You can omit it if you don't wish to pass any options.

Immediately after being constructed, the server isn't actually listening for any connections yet. See the [`http`](#httpserver) method to actually listen for connections.

# Options

### pingInterval

Defaults to `10000`. The default [`pingInterval`](https://github.com/DoctorMcKay/node-websocket13/wiki/WebSocket#pinginterval) value for child sockets.

### pingTimeout

Defaults to `10000`. The default [`pingTimeout`](https://github.com/DoctorMcKay/node-websocket13/wiki/WebSocket#pingtimeout) value for child sockets.

### pingFailures

Defaults to `3`. The default [`pingFailures`](https://github.com/DoctorMcKay/node-websocket13/wiki/WebSocket#pingfailures) value for child sockets.

### protocols

Defaults to `[]`. An array of strings containing the subprotocols that this server supports. On connection, the server will choose the first subprotocol sent by the client which is in this array. If none match, the server won't choose a subprotocol. The chosen subprotocol [can be overridden per-connection](#handshake).

### permessageDeflate

**v2.2.0 or later is required to use this option**

Defaults to `true`. If true, then incoming connections will automatically have `permessage-deflate` added to their supported extensions. This can be overridden per-connection in the `handshake` event if you wish.

# Properties

### options

**Read-only.** The options object which you provided to the constructor.

### protocols

The array of subprotocols supported by this server. Populated from the [`protocols`](#protocols) constructor option.

# Methods

### http(server)
- `server` - Either an [`http.Server`](https://nodejs.org/api/http.html#http_class_http_server) or an [`https.Server`](https://nodejs.org/api/https.html#https_class_https_server)

Listen for WebSocket connections on this server. You can call this for more than one HTTP(S) server, but you shouldn't call it more than once per server. For example, if you're accepting both secure and insecure connections, you should call this once with an HTTP server, and once with an HTTPS server.

This binds to the server's `upgrade` event. If nothing else has bound to that event, then `node-websocket13` will respond to bad handshakes with an HTTP 400 response. Otherwise, it will do nothing. Bad handshakes are those which match any of the following criteria:

- `Upgrade` header does not match the value `websocket` (case-insensitively)
- `Connection` header does not contain the value `upgrade` (case-insensitively, interpreting the header value as a comma-separated list)
    - For example, `Connection: keep-alive, upgrade` is valid, but `Connection: keep-alive upgrade` is not
- Client HTTP version is not at least 1.1
- Client request method is not `GET`
- Client request is missing `Sec-WebSocket-Key` header or when base64-decoded, it is not 16 bytes in length
- Client request is missing `Sec-WebSocket-Version` header or the header's value is not `13`

# Events

### handshake
- `handshakeData` - An object containing the following properties. Examples are assuming the connection URI was `ws://aladdin:opensesame@example.com/foo/bar?q=baz`
    - `path` - The path of the HTTP request. For example, `/foo/bar`
    - `query` - An object containing the parsed HTTP query string. For example, `{"q": "baz"}`
    - `headers` - An object containing the HTTP request's headers
    - `httpVersion` - The client's HTTP version. For example, `1.1`
    - `origin` - The value of the client's `Origin` HTTP header, or `null` if none. If you expect browser connections and your data is sensitive or uses client authorization (for example, cookies or HTTP authentication), **you should validate this**.
    - `extensions` - A [`websocket-extensions`](https://www.npmjs.com/package/websocket-extensions) container which is already initialized with built-in extensions (currently only permessage-deflate).
    - `selectedExtensions` - The value of the `Sec-WebSocket-Extensions` header that we will send back, containing all activated extensions.
    - `protocols` - An array containing the client's supported subprotocols. Empty array if none.
    - `selectedProtocol` - A string containing the first subprotocol sent by the client which the server also supports. This subprotocol will be used for this connection. `null` if none.
    - `auth` - A string containing the client's HTTP authentication credentials. For example, `aladdin:opensesame`. `null` if none.
    - `cookies` - An object containing the cookies sent by the client. Keys are cookie names and values are cookie values.
    - `remoteAddress` - The IP address of the client. For example, `192.168.0.5` or `2001:cdba::3257:9652`
    - `socket` - The raw `Socket` object for this connection
- `reject` - A function which you should call if you want to reject this connection. Returns nothing.
- `accept` - A function which you should call if you want to accept this connection. Returns a new [`WebSocket`](https://github.com/DoctorMcKay/node-websocket13/wiki/WebSocket) object.

Emitted when a client attempts to connect.

The signature of `reject` is:

    reject([statusCode][, body][, headers])

- `statusCode` - Optional. The HTTP status code to send back. Default `403`
- `body` - Optional. A string containing the response body you want to send back. Empty string if none. If this is an object, it will be stringified using `JSON.stringify` and a `Content-Type: application/json` header will be added.
- `headers` - Optional. An object containing the HTTP headers you want to send back.

The signature of `accept` is:

    accept([response])

- `response` - Optional. An object containing zero or more of the following properties
    - `headers` - An object containing the HTTP headers you want to send back
    - `protocol` - A string containing the subprotocol you want to use for this connection. You only need to use this if you want to override the one that was selected by the server automatically. `null` to use none.
    - `options` - An object containing the [options](https://github.com/DoctorMcKay/node-websocket13/wiki/WebSocket#options) you want to use for the new `WebSocket` object which will be created, if you want to override any defaults.
    - `extensions` - If you want to override which extensions this connection will use, this should be a `websocket-extensions` container with your desired extensions added to it. Make sure you haven't called `generateResponse()` yet; that will be done internally.

### connection
- `socket` - A [`WebSocket`](https://github.com/DoctorMcKay/node-websocket13/wiki/WebSocket) object

Emitted when a new WebSocket connection is accepted and established. Emitted immediately before `accept` (in [handshake](#handshake)) returns.