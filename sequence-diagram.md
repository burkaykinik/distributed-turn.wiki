@startuml
' Optional styling
title Detailed Sequence Diagram: P2P Connection via Relay

skinparam backgroundColor transparent
skinparam actorStyle awesome
skinparam sequenceArrowColor #333
skinparam sequenceParticipantBackgroundColor #EEEEEE
skinparam sequenceParticipantBorderColor #999999

actor "Peer A" as A
actor "Peer B" as B
participant "Central Server" as S
participant "Relay Node" as R

' 1. Peer A registers
A -> S : register
activate A
activate S
S --> A : ok
deactivate S

' 2. Peer B registers
B -> S : register
activate B
activate S
S --> B : ok
deactivate S

' 3. Peer A requests connection to Peer B
A -> S : connect_request
activate S

' 4. Server notifies B of incoming connection
S -> B : incoming_connection

' 5. B accepts
activate B
B -> S : accept_connection
deactivate B

' 6. Server picks a relay node
S -> S : pick_relay_node (internal logic)

' 7. Server sets up relay
S -> R : relay_setup
activate R
R -> R : bind_sockets
R --> S : relay_ready
deactivate R

' 8. Server sends relay info to A and B
S --> A : relay_info (IP, ports)
S --> B : relay_info (IP, ports)
deactivate S

' 9. Peers send data via relay
A -> R : data (encrypted)
activate A
activate R
R -> B : data
deactivate A

B -> R : data (encrypted)
activate B
R -> A : data
deactivate B
deactivate R

@enduml
