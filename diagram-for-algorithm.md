@startuml
title P2P NAT Traversal Algorithm with Relay

actor "Peer A" as A
actor "Peer B" as B
participant "Central Server" as S
participant "Relay Node" as R

'---------------------------
group 1) Initial Signaling
'A wants to establish a connection to B
A -> S : connect_request
activate A
activate S
S --> A : ack (request recorded)
deactivate A
deactivate S
end group

'---------------------------
group 2) Central Server Coordination
'Server notifies B, picks a suitable relay node
S -> B : incoming_connection (from A)
activate B
B -> S : accept_connection
deactivate B

S -> S : select_relay_node (internal logic)
S --> R : relay_setup_request
activate R
R -> R : bind_sockets
R --> S : relay_ready
deactivate R
end group

'---------------------------
group 3) Connection Establishment (ICE)
'Both A and B gather ICE candidates, including the relay
A -> A : gather ICE candidates
B -> B : gather ICE candidates

A -> S : get_relay_info
S --> A : relay_addr, port_for_A
B -> S : get_relay_info
S --> B : relay_addr, port_for_B

'A/B try local, public candidates first
'A/B eventually fallback to relay if direct fails
A -> R : connect_via_relay (if direct fails)
B -> R : connect_via_relay (if direct fails)
end group

'---------------------------
group 4) Data Relay
'Relay node now relays encrypted traffic A <-> B
A -> R : encrypted_data
activate A
activate R
R -> B : encrypted_data forwarded
deactivate A

B -> R : encrypted_data
activate B
R -> A : encrypted_data forwarded
deactivate B
deactivate R
end group

'---------------------------
group 5) Fallback Mechanism
'If the relay node fails, or the connection is lost
A -> S : relay_failed
B -> S : relay_failed
S -> S : pick_alternate_relay_node
S -> R : new_relay_setup
R -> S : new_relay_ready

A -> S : get_new_relay_info
B -> S : get_new_relay_info
A -> R : re_establish_connection
B -> R : re_establish_connection
end group

@enduml
