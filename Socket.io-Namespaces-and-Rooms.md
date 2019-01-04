## Namespaces
When you create a namespace with socket.io you are essentially assigning different endpoints/paths/routes to you server url. It gives you separation between communication channels. 

### Default namespace 
The default namespace is the one with the '/' endpoint. It's the one that socket.IO clients connect to by default and the one that the server listens to by default. 


### Custom namespaces 
* To create a custom namespace you call the of function on the server-side
* On the client-side you tell socket.io to connect to the namespace

### Rooms 
A namespace can have n rooms. Rooms can be joined inside of namespaces. To initialize that connection join function must be called 
```
io.on('connection', function(socket){
  socket.join('some room');
});
```
Rooms can be left in the same way but using the leave function instead. 

### Additional modules
* socket.io-rediss
* socket.io-r