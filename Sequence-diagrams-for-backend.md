# Sequence diagrams

## Buy and sell routes

![](http://www.plantuml.com/plantuml/png/JL71Jkim4BpxA-PKjT9hS-_XgKtI4mWgfGTko4tMnSBOrjgcGeX_PzFImCLQpUxCpgmtAMlEvSqftUV0w9qbdw4J6XMbOtiRjG29-9run3irwAoFEX7QMp7YRQrKi_pVhL7fQAlCUh3-L7qUoyU_HCvz8HYa7FfNTD0PaMrFsAlkmZbHHb_u-OhAP8VP2F3e9WRE9ZWRSDHE-vxKYKE9i0RpL8mHa-EOANv8gAvBqWAp6UQ_cjkcsUqFs_f-X_bvnQkC_MAX8ElRUetB6N1uUfYG4YKdtGuoMPZwrYSIYgSpngmaViaFLucsNbvIFTx9k9JD6aoviFzH7VxgaKkIEByGdssYYM2qTJGeqLGRUUIBlW40)
```
@startuml
actor client as C
participant server as S
database Database  as DB

C->S: /api/trading/{buy,sell} of stock S at price P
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
@enduml
```