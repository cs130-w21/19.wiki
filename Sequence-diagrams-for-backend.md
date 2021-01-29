# Sequence diagrams

## Buy and sell routes

![](http://www.plantuml.com/plantuml/png/NP0nRy8m48Lt_uetHI0LiZDKa8IfLOiKXcwLIIxKmjZMsIv2LVzx7GAXxH9PxzxxSlUMFaWEyQY5R89bD5gH2P0UfN1feXhbP18yyITnhzUYbK7kf2TKjqUlLuKGvUonNY2NJkM1PQlCFl_QnVE39ws_OJluO9i3QiW0nweXRCIURNHG7OwI3nJGHEQqWZx3EZ82ehv0zyFeVOWbL8tiveMp73ghbSLEQcaQkbCdFdPTkgAtTT6q7lcmXPyYop2vCrTbkTviLyNp6fFJdES1c-bK8Fs-AXQuz8JjsykeH9UAe5jZumhZN1bFAMBeXBuCGWOoxO2eYjdbgjUdP4_FSW6c4DbSgUrl7cbFiE63-AGyZO5EAasjI4pnp_77WDdOhBR-6bYcJppg7m00)
```
@startuml
actor client as C
participant server as S
database Database  as DB

C->S: /api/trading/{buy,sell} of stock S at price P
group if market currently open
 
S->S: get cur_price of S & current portfolio balance
group if (sufficient funds / stocks) && (cur_price ACCEPTABLE (w.r.t P))
 S->DB: start TXN
 S->DB: update client portfolio
 S->DB: insert new trade & end TXN
 DB-->S: OK
 S-->C: return updated portfolio
 else otherwise
 S-->C: failed
end
else otherwise
S-->C: failed - market closed
end
@enduml
```