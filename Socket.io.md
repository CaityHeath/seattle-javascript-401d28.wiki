Socket.io facilitates bi-directional communication between clients and a server. When a client writes a message it triggers an event which is sent across all of the clients connected to the server. 

### Socket.io is comprised of two parts:
* A server that integrates with Node.js
* socket.io-client which is a client library that loads in the browser. 

### Events
Data(JSON and Binary data) can be sent and received by way of emitted events. After events are emitted they are broadcasted to the rest of the users by way of `io.emit('an event', {foo: bar});` that line of code sends the message to everyone including the sender. To exclude the sender it can be written with the broadcast flag like so: `io.broadcast.emit('an event', {foo: bar});`

### Yakker-Server set-up
A super simple server setup would look like this 

```javascript
const express = require('express');
const https = require('https');
const fs = require('fs');

const app = express();

const PORT = process.env.PORT || 3000;

const io = require('socket.io')(PORT);

io.on('connection', socket => {

  console.log('Connected', socket.id);

  socket.on('troll', (payload) => {
    console.log('broadcast', payload);
    socket.broadcast.emit('incoming', payload);
  });

});

```

The socket is listening for troll and broadcasting the emit event 'incoming'. 
Now we can set up socket.io on the client

### Socket.io on the Client
Fire up your server!

```javascript
import io from 'socket.io-client';
const url = 'http://localhost:3000';
const socket = io.connect(url);

class TrollJohn extends React.Component {  
constructor(props) {
    super(props);
    this.state = {
      typedInput: "",
      words: "",
      store: [],
      like: []
    };

socket.on("incoming", payload => this.updateWords(payload));

}
```

The client side connects its socket to the yakker-server. Now if they pass events that the other could register, they will hear each other and it will fire off an event. 
In this case the method `updateWords(payload)` is sending what ever the user enters into a form field to the server to be broadcasted to everyone subscribed and listening in the troll namespace. 