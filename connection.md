a -> central server (connection request to b)
central -> b (sent the connection request to b)
central -> a,b (give me a port and IP)

central -> c (send a relay request to c, for a,b)
c -> central (available or not available)
if available, also in the message
central -> a,b (connect to c using IP_c, port_central)
a -> c (register_to_relay)
c -> a (IP_c,port_a)

b -> c (register_to_relay)
c -> b (IP_c,port_b)

from now on, c will relay all messages coming to port_a to a
same goes for b.


# optional steps
a -> central (IP_c, port_a)
b -> central (IP_c, port_b)

central -> a (IP_c, port_b)
central -> b (IP_c, port_a)











a,b -> central (send a message to central, addrs to relayed to b and a)
***
