Messages are sent over WebSockets in *frames*. Usually, a frame contains one complete message. However, the WebSocket
protocol also allows messages to be split up across multiple frames. This is useful when the entire data isn't available at the time of sending, and you'd like to stream it to the other side. `StreamedIncomingMessage` is created automatically when the other side starts streaming a message to us.

This object is a [`Readable`](https://nodejs.org/api/stream.html#stream_class_stream_readable) stream. Usage of `StreamedIncomingMessage` allows you to receive chunks of data in real-time, instead of waiting for all chunks to be received.

The data type for this message is made available through the [`streamedMessage`](https://github.com/DoctorMcKay/node-websocket13/wiki/WebSocket#streamedmessage) event, or also through the `StreamedIncomingMessage#frameHeader.opcode` property. For example, if you have a `StreamedIncomingMessage` object `frame`, you can obtain its data type using `frame.frameHeader.opcode`.

The `data` event is emitted when a chunk of data is received. If the data type is `Text`, the single argument is a UTF-8 encoded string. If it's `Binary`, then the single argument is a `Buffer`.

The `end` event is emitted when all data is received. Once `end` is emitted, no more `data` events will be emitted.