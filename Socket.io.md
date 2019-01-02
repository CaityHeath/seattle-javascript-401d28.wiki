Socket.io facilitates bi-directional communication between clients and a server. When a client writes a message it triggers an event which is sent across all of the clients connected to the server. 

### Socket.io is comprised of two parts:
* A server that integrates with Node.js
* socket.io-client which is a client library that loads in the browser. 

### Events
Data(JSON and Binary data) can be sent and received by way of emitted events. After events are emitted they are broadcasted to the rest of the users by way of `io.emit('an event', {foo: bar});` that line of code sends the message to everyone including the sender. To exclude the sender it can be written with the broadcast flag like so: `io.broadcast.emit('an event', {foo: bar});`
