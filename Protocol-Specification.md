## Stack
| Layer | Description |
|-------|-------------|
| Viewer Layer | The user's client software and any software they might be running with it such as physics simulators. |
| Simulation Layer | The representation of the virtual world that is assembled with information from the protocol and displayed by the client. |
|  Protocol Layer  | Encompasses the DHT and the syntax of messages sent between peers and also includes peer finding. |
| Connection Layer | The actual connections between peers that information is sent over. |


## Order of Operations

1. The user bootstraps the DHT using the address of a known peer.
2. The user looks up peers providing data for a desired area by
   looking up the hash of the coordinates on the DHT and makes connections with
   any addresses it finds.
3. The other peers in the area tell the user which objects they are providing
   for and the user tells other peers what objects they will be providing for.
4. The user decides which objects are close enough to display and requests the
   current state of them from each user that stated they would provide for
   them.
5. The user verifies the newest state of each object. If it's valid all other
   states are discarded. If it's invalid it gets discarded and the next newest
   state is tested.