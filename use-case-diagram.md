@startuml
' Optional styling
skinparam backgroundColor transparent
skinparam actorStyle awesome
skinparam usecaseFontColor #333333
skinparam usecaseBackgroundColor #EEEEEE
skinparam usecaseBorderColor #999999

actor "Peer A" as A
actor "Peer B" as B
actor "Relay Node" as R

rectangle "Central Server (System)" as Sys {
  usecase "Register" as UC_Register
  usecase "Connect Request" as UC_Connect
  usecase "Accept Connection" as UC_Accept
  usecase "Relay Assignment" as UC_Assign
  usecase "Relay Coordination" as UC_Coord
}

' Peer A interacts with:
A -- UC_Register
A -- UC_Connect

' Peer B interacts with:
B -- UC_Accept

' Relay Node interacts with:
R -- UC_Coord

' The system itself “performs” Relay Assignment
Sys -- UC_Assign

@enduml
