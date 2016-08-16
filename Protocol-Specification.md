## Stack
| Layer | Description |
|-------|-------------|
| Viewer Layer | The user's client software and any software they might be running with it such as physics simulators. |
| Simulation Layer | The representation of the virtual world that is assembled with information from the protocol and displayed by the client. |
|  Protocol Layer  | Encompasses the DHT and the syntax of messages sent between peers and also includes peer finding. |
| Connection Layer | The actual connections between peers that information is sent over. |


## Order of Operations

1. The user bootstraps the DHT using the address of a known peer.
2. The user looks up peers providing data for a desired world on the DHT using
   a unique world ID.
3. The other peers give the user a signed list of user permissions and object IDs.
4. The user determines which objects are in their general area and looks up a hash
   of the current object and a list of users providing it by looking up the object
   ID on the DHT.
5. The user renders the objects.