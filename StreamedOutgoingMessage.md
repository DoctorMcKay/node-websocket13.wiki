Messages are sent over WebSockets in *frames*. Usually, a frame contains one complete message. However, the WebSocket
protocol also allows messages to be split up across multiple frames. This is useful when the entire data isn't available at the time of sending, and you'd like to stream it to the other side. In this case, call
[`createMessageStream`](https://github.com/DoctorMcKay/node-websocket13/wiki/WebSocket#createmessagestreamtype), which returns a `StreamedOutgoingMessage` object.

`StreamedOutgoingMessage` implements the [`Writable`](https://nodejs.org/api/stream.html#stream_class_stream_writable) interface. To send a chunk of data to the server, just call `frame.write(chunk)`. When you're done, call `frame.end()`.

Because this implements the `Writable` interface, you can `pipe()` a `ReadableStream` into it. One use-case would be to pipe a download or a file on the disk into a WebSocket.

One frame can contain only one type of data. This data type is set in the `createMessageStream` method, and is fixed
for the lifetime of the `StreamedOutgoingMessage`. Therefore, if your data type is `Text`, you must only call `write()` with UTF-8 strings. If it's `Binary`, you must only call `write()` with `Buffer` objects. If you call `write()` with the
wrong data type, the `StreamedOutgoingMessage` will emit an `error`.

You *can* call `send()` or create new `StreamedOutgoingMessage`s while you have one ongoing, but they will be queued and cannot be sent to the server until the currently-active `StreamedOutgoingMessage` is ended. Be sure to call `end()` when you're done writing data to it.