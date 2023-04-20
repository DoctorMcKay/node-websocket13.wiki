A `WebSocket` is a connection to a remote endpoint. It may be an outgoing connection or an incoming one.
Once it's established, there is no real difference. Each `WebSocket` is single-use-only. Once disconnected, you need to
create a new one.

- [Constructor](#constructor)
- [Options](#options)
    - [pingInterval](#pinginterval)
    - [pingTimeout](#pingtimeout)
    - [pingFailures](#pingfailures)
    - [headers](#headers)
    - [cookies](#cookies)
    - [protocols](#protocols)
    - [connection](#connection)
    - [handshakeBody](#handshakebody)
    - [extensions](#extensions)
    - [httpProxy](#httpproxy)
    - [proxyTimeout](#proxytimeout)
- [Properties](#properties)
    - [options](#options-1)
    - [hostname](#hostname)
    - [port](#port)
    - [path](#path)
    - [headers](#headers-1)
    - [handshakeData](#handshakedata)
    - [remoteAddress](#remoteaddress)
    - [state](#state)
    - [extensions](#extensions-1)
    - [protocol](#protocol)
- [Methods](#methods)
    - [getPeerCertificate(\[detailed\])](#getpeercertificatedetailed)
    - [getSecurityProtocol()](#getsecurityprotocol)
    - [data(key\[, value\])](#datakey-value)
    - [disconnect(\[code\]\[, reason\])](#disconnectcode-reason)
    - [send(data)](#senddata)
    - [createMessageStream(type)](#createmessagestreamtype)
    - [sendPing(\[callback\])](#sendpingcallback)
    - [setTimeout(timeout\[, callback\])](#settimeouttimeout-callback)
- [Events](#events)
    - [connected](#connected)
    - [disconnected](#disconnected)
    - [error](#error)
    - [message](#message)
    - [streamedMessage](#streamedMessage)
    - [latency](#latency)
    - [timeout](#timeout)

# Constructor

To construct a new WebSocket client, use this signature:

    WebSocket(uri[, options])

`uri` should be a string containing the URI to which you want to connect. The protocol must be either `ws://` for
insecure, or `wss://` for secure. For example: `wss://username:password@echo.websocket.org:443/?query=string`. These portions are optional:

- auth: If you don't want to use HTTP basic authorization, omit this portion
- port: If omitted, port 80 will be used for insecure, or 443 for secure
- path: If omitted, the path `/` will be used
- query: Not sent to server if omitted

`options` should be an object containing zero or more of the properties in the following section. You can omit it if
you don't wish to pass any options.

The WebSocket will immediately attempt to connect after being constructed. If you want to reconnect after being
disconnected, you should construct a new one.

# Options

### pingInterval

Defaults to `10000`. The time in milliseconds between `Ping` requests that we send to the server automatically.

### pingTimeout

Defaults to `10000`. The time in milliseconds that we will wait for a `Pong` in reply to a `Ping` request (controlled
by the `pingInterval` option).

### pingFailures

Defaults to `3`. After this many `Ping` requests timeout, the WebSocket will be closed and `error` will be emitted
with `message` equaling `Ping timeout`.

### headers

An object containing any HTTP headers which will be added to the connection handshake. The following headers are
reserved for internal use and will be ignored:

- Upgrade
- Connection
- Cookie
- Sec-WebSocket-Version
- Sec-WebSocket-Protocol
- Sec-WebSocket-Extensions
- Sec-WebSocket-Key

As of v1.4.0, you can override the `Host` header. This might be useful if you need to connect securely by an IP but the server's certificate only contains hostnames. For example, this will work instead of failing with error `Hostname/IP doesn't match certificate's altnames: "IP: 174.129.224.73 is not in the cert's list: "`:

```js
new WebSocket("wss://174.129.224.73", {"headers": {"host": "echo.websocket.org"}});
```

### cookies

An object containing any cookies you wish to send in this connection. Keys are cookie names, and values are cookie values. Names cannot contain `=` or `;`, and values will be URL-encoded before being sent.

### protocols

An array of strings containing acceptable subprotocols. These will be sent to the server in the connection handshake
and if any are acceptable, the server will choose one. The chosen subprotocol will be assigned to the `protocol`
property in the [`connected`](#connected) event.

### connection

An object containing select properties from `http.request` (or `https.request`):

- `localAddress` - The local IP address to connect from
- `auth` - `username:password` string to use for HTTP Basic authorization
- `agent` - **v2.1.0** If you want to customize how connections are established, you can pass an instance of `http.Agent` (or `https.Agent`) here. **Note:** Using a custom Agent supersedes the `httpProxy` option. If you use a custom Agent, any specified `httpProxy` will be ignored. You are expected to handle proxying yourself if you want to use a custom Agent.

**The following only apply to secure connections:**

- `pfx` - Certificate, Private key and CA certificates to use for SSL. Default `null`.
- `key` - Private key to use for SSL. Default `null`.
- `passphrase` - A string of passphrase for the private key or pfx. Default `null`.
- `cert` - Public x509 certificate to use. Default `null`.
- `ca` - A string, `Buffer` or array of strings or `Buffer`s of trusted certificates in PEM format. If this is omitted several well known "root" CAs will be used, like VeriSign. These are used to authorize connections.
- `ciphers` - A string describing the ciphers to use or exclude. Consult [OpenSSL's docs](https://www.openssl.org/docs/apps/ciphers.html#CIPHER_LIST_FORMAT) for details on the format.
- `rejectUnauthorized` - If `true`, the server certificate is verified against the list of supplied CAs. An `error` event is emitted if verification fails. Verification happens at the connection level, before the handshake request is sent. Default `true`.
- `secureProtocol` - The SSL method to use, e.g. SSLv3_method to force SSL version 3. The possible values depend on your installation of OpenSSL and are defined in the constant [`SSL_METHODS`](https://www.openssl.org/docs/ssl/ssl.html#DEALING_WITH_PROTOCOL_METHODS).
- `servername` - **v2.1.0** The server name to use in SNI. Defaults to the host you're connecting to.

### handshakeBody

A string containing a request body to send in the handshake. Using this automatically adds a `Content-Length` header, but you should add a `Content-Type` header with the appropriate value.

### extensions

Should be a [`websocket-extensions`](https://www.npmjs.com/package/websocket-extensions) container with all extensions you want to support added to it. If not supplied, then one will be created automatically and populated with all built-in extensions (currently only permessage-deflate).

### httpProxy

**v1.6.0 or later is required to use this option**

If you want to connect via an HTTP(S) proxy, provide the proxy URL here. Include the username and password in the URL, if applicable. Example: `http://user:pass@1.2.3.4:12345`

A conformant HTTP proxy will allow both secure and insecure WebSocket connections; it is not necessary to use an HTTPS proxy for secure WebSocket connections. Secure WebSocket connections will establish a secure TLS tunnel through the proxy; the proxy will be unable to snoop on the traffic (provided you verify the remote certificate (the default behavior, unless `rejectUnauthorized` is set to false) and no untrusted CA certificates have been used). It is also possible to use an HTTPS proxy, although this is untested.

### proxyTimeout

**v1.6.0 or later is required to use this option**

If connecting via an [HTTP proxy](#httpproxy), you can customize the length of time (in milliseconds) that will be allowed for connecting to the proxy before it times out. Default is `5000` (5 seconds).

# Properties

### options

**Read-only.** The options object which you provided to the constructor.

### hostname

**Client socket only.** The hostname or IP address of the server to which we're connected.

### port

**Client socket only.** The port to which we're connected on the server.

### path

**Client socket only.** The request path of the handshake.

### headers

**Client socket only.** An object containing the HTTP headers we sent in the handshake.

### handshakeData

**Server socket only.** The data object from the `handshake` event.

### remoteAddress

The IP address of the remote endpoint. This is the socket's `remoteAddress` value, converted to IPv4 if applicable.

### state

A value from the `WS13.State` enum representing our current connection state.

### extensions

The [`websocket-extensions`](https://www.npmjs.com/package/websocket-extensions) container that's being used for this connection.

### protocol

The subprotocol chosen by the server, if any. `null` if none.

# Methods

### getPeerCertificate([detailed])

**v1.5.0 or later is required to use this method**

Same as [`tls.TLSSocket.getPeerCertificate`](https://nodejs.org/api/tls.html#tls_tlssocket_getpeercertificate_detailed). Returns `null` if the current connection is not secure.

### getSecurityProtocol()

**v1.5.0 or later is required to use this method**

Same as [`tls.TLSSocket.getProtocol`](https://nodejs.org/api/tls.html#tls_tlssocket_getprotocol). Returns `null` if the current connection is not secure.

### data(key[, value])

Associate any arbitrary data with this `WebSocket`. If `value` is undefined, returns the current value of `key`. If it's defined, sets `key` to that `value` and returns the previous value.

### disconnect([code][, reason])
- `code` - A value from the `WS13.StatusCode` enum describing why we're disconnecting. Defaults to `NormalClosure`.
- `reason` - An optional string explaining why we're disconnecting. Does not need to be human-readable. Defaults to empty. MUST be no more than 123 bytes when UTF-8 encoded.

Begins our side of the disconnection process. [`disconnected`](#disconnected) will be emitted when fully disconnected. You cannot send any more data after calling `disconnect()`.

This `code` and `reason` will be sent to the remote endpoint. Many endpoints will echo back the same values in their `Close` frame, resulting in the same `code` and `reason` in the [`disconnected`](#disconnected) event.

### send(data)
- `data` - Either a `string` or `Buffer` containing the data you want to send

Sends either UTF-8 string or binary data to the server. If `data` is a `string`, it must be valid UTF-8. Otherwise, it
must be a `Buffer` containing the binary data you wish to send. Since the WebSocket protocol has transparent framing,
unlike plain TCP, the data will be received in one whole message. Therefore, one `send()` call maps to exactly one
received message on the other side.

The message will be queued and sent after every message before it is sent. If you have an ongoing
[`StreamedOutgoingMessage`](https://github.com/DoctorMcKay/node-websocket13/wiki/StreamedOutgoingMessage), it will be delayed until after the entire stream is sent.

### createMessageStream(type)
- `type` - A value from the `WS13.FrameType.Data` enum representing what kind of data is to be sent

Creates and returns a new [`StreamedOutgoingMessage`](https://github.com/DoctorMcKay/node-websocket13/wiki/StreamedOutgoingMessage) object. See the [`StreamedOutgoingMessage` documentation](https://github.com/DoctorMcKay/node-websocket13/wiki/StreamedOutgoingMessage)
for more information.

### sendPing([callback])
- `callback` - A function to be called when a pong is recevied. Has no arguments.

**v1.3.0 or later is required to use this method**

Sends a ping frame to the other endpoint on demand. Once they reply (if they do), the provided callback will be fired. Callback is optional, and if omitted then the ping will just be sent and the reply will be ignored.

Note that this has no relation to the automatic ping options, and the reply to this will not emit the `latency` event.

### setTimeout(timeout[, callback])
- `timeout` - Your desired timeout, in milliseconds
- `callback` - Optional. If a function is passed here, it's added as a one-time event listener for the `timeout` event

**v1.7.0 or later is required to use this method**

This is functionally identical to Node.js' built-in [socket.setTimeout](https://nodejs.org/api/net.html#net_socket_settimeout_timeout_callback).

Sets the socket to timeout after `timeout` milliseconds of inactivity on the socket. By default `WebSocket` do not have a timeout.

When an idle timeout is triggered the socket will receive a `'timeout'` event but the connection will not be severed. The user must manually call [`socket.disconnect()`](#disconnectcode-reason) to end the connection.

If `timeout` is 0, then the existing idle timeout is disabled.

The optional `callback` parameter will be added as a one time listener for the [`'timeout'`](#timeout) event.

"Inactivity" is defined as a period of time that lacks either a connect event (i.e. the initial connection of a client WebSocket will reset the timeout) or the receipt of a full non-control frame (but not necessarily a message, i.e. the receipt of a continuation frame will reset the timeout).

# Events

### connected
- `details` - An object containing details about your connection
    - `httpVersion` - The HTTP version used by the server
    - `responseCode` - The HTTP response code sent by the server (always `101`)
    - `responseText` - The HTTP response text sent by the server (usually `Switching Protocols`)
    - `headers` - An object containing the HTTP headers received from the server

Emitted when we successfully establish a WebSocket connection to the server. At this point, the [`state`](#state)
property will equal `WS13.State.Connected` and the [`protocol`](#protocol) property will be defined with the subprotocol selected by the server, if any. You can now safely send and receive data.

### disconnected
- `code` - A value from the `WS13.StatusCode` enum
- `reason` - A string (possibly empty) which may or may not be human-readable describing why you disconnceted
- `initiatedByUs` - `true` if we initiated this disconnection, or `false` if the server condition did

Emitted when we're disconnected from the server (as a client) or on a child WebSocket when the client disconnects. Not emitted if we're disconnected due to an error; see [`error`](#error) in that case.

### error
- `err` - An `Error` object

Emitted when a fatal error causes our connection to fail (while connecting) or be disconnected (while connected). Under
certain conditions, `err` may contain zero or more of these properties:

- `responseCode` - The HTTP status code we received if the error occurred during the handshake
- `responseText` - The HTTP status text we received if the error occurred during the handshake
- `httpVersion` - The HTTP version employed by the server if the error occurred during the handshake
- `headers` - An object containing the HTTP headers we received from the server if the error occurred during the handshake
- `expected` - A string containing the `Sec-WebSocket-Accept` value we expected to receive, if the error occurred because we didn't
- `actual` - A string containing the actual `Sec-WebSocket-Accept` value we received, if the error occurred because it didn't match what we expected
- `state` - The connection state at the time of error. Always present.
- `code` - A value from the `WS13.StatusCode` enum, if the error occurred after the WebSocket connection was established

### message
- `type` - A value from the `WS13.FrameType.Data` enum describing what type of data we received
- `data` - The data we received

Emitted when we receive a complete message from the server. If `type` is `Text`, then `data` is a UTF-8 string.
If `type` is `Binary`, then `data` is a `Buffer`.

### streamedMessage
- `type` - A value from the `WS13.FrameType.Data` enum descrbing what type of data we're receiving
- `stream` - A [`StreamedIncomingMessage`](https://github.com/DoctorMcKay/node-websocket13/wiki/StreamedIncomingMessage) object

Emitted when we receive the first part of a fragmented frame. See [`StreamedIncomingMessage`](https://github.com/DoctorMcKay/node-websocket13/wiki/StreamedIncomingMessage)
for more information about this. If this event isn't handled, then fragmented incoming frames will be buffered
internally, and [`message`](#message) will be emitted when the entire message is received, as normal.

### latency
- `pingTime` - Round-trip time in milliseconds

**v1.1.1 or later is required to use this event.**

Emitted when we receive a `Pong` in response to one of our `Ping` requests.

### timeout

**v1.7.0 or later is required to use this event.**

Emitted if the socket times out from inactivity. This is only to notify that the socket has been idle. The user must manually close the connection.