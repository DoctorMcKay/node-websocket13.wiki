The WebSocket protocol is built on TCP. As such, it has all the features of TCP, including:

- Data is guaranteed to be received in order. If data is received out of order, it is buffered until everything before
  it is received.
- Data is guaranteed to be received, or else the connection will be lost. If an endpoint doesn't receive an
  acknowledgement of data being received, it will resend it automatically.

The WebSocket protocol also extends TCP with several features, including:

- An HTTP-based handshake, allowing WebSocket connections and HTTP to be served on the same port.
- Arbitrary data can be communicated in the handshake through headers and the HTTP path and query string.
- Subprotocols. The client can provide a list of supported application-level subprotocols in the handshake. The server
  chooses the first one that it also supports, or none if none are supported.
- Extensions. The client can provide a list of supported connection-level extensions in the handshake. The server
  chooses all the ones it supports and that don't conflict, or none if none are supported.
- TCP is a stream of data, with no defined message boundaries. The WebSocket protocol bounds messages in *frames*. Each
  frame contains at most one message. A message can be *fragmented* across multiple frames, or sent completely in one
  frame.
- Connections can be closed with a reason code and string provided to the other side.
- Connection-level ping/pong to verify that the other side is still there.
