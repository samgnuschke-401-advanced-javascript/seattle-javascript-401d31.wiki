## Rooms and Name Spaces

**Default Namespaces**
* We call the default namespace /
* Socket.io connects automatically
* Each namespace emits a connection that takes a socket as an argument

**Custon Namespaces**
* to set up a custom namespace, you can call the of function on the server-side
* client side, you tell Socket.IO client to connect to that namespace
* Within each namespace, you can also define arbitrary channels that sockets can join and leave

**Joining and Leaving**
* Call join to subscribe to a socket
* Call leave to leave the channel





