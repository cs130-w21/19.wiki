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


## User Authentication
![](http://www.plantuml.com/plantuml/png/hL3BhjD03DtFL_W78Fikq5KJ11985n7so4ryan6JSMHxMlhtUAAseBPBDicCvppEyOiQYfKb1HoC1OOKAHkWGXjMVub3ND47Id8agVC-Z6XuG2NehWSVT_iG9k6oGdo3ud38R91uccY4c4FxxaE_Ws-l_GzeiDZS24rHpN7VhuStTXATDlQTMCQ5e05QC2OOcNHJnoI4undejmk4VdFuZ3h3Ygedbj6vCKzm6EIysllPdoggs--WDnPwb6wWWcZyULE8sRYMw_QR_EkNYyzNdc86X4BYh4zaq3B_YgHR3INLo3a4IhuUjfda59KgjzrvOokIuQE8GnU7uaI1yXZ2uvfIzRcvrS3FDlEtyS3B8MOqTuUeVXMXmUv3w_zCVOT-se6BkNlzNUnlYVwPGUCc2n_fQQfgzUAVigG_)
```
@startuml
actor client as C
participant server as S
database Database as DB

group if user not logged in
C->S: POST /auth/register Register for new user

group if username / email does not already exist
S->S: Hash password using bcrypt.hash
S->DB: Store username / email / hashed_password into DB
DB->S: OK
S->S: Login a uer / Get Cookies for session

else otherwise
S->C: Return Error message
end


C->S: POST /auth/login Login a user
group if username / password combination is correct
S->S: Login a user / Get Cookies for session

else otherwise
S->C: Return Error message
end
else otherwise

C->S: POST /auth/logout Logout a user
S->S: Logout a user / Remove Cookies for session
end
@enduml
```

