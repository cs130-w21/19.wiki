# Sequence diagrams

## Buy and sell routes

![](http://www.plantuml.com/plantuml/png/JP51Jm8n48Nl_HLp8f08U-TWO7SvQPHaENWZmtQAZRLjfbE9CVvtkukiNfgNhwylRwQR9CYItvt2NW93xonv0KpGg8WijhSH2qZ47yG3xvH6mHCcWlOc1jxMIZNB-suD5KPR2QEs_bnzdVBdNIBdlY4Ow0058jkUOA-wqNqcWJxpSQHNpsm0FFI8WSK4PmESqA4lXdWiIfqvv0ZMm3nbOqh9mMoormagI1BwjxI0sGpcVydRfjdj3zlwSGVpoufN0ll5Ga4fqTPh6DS0XvUdYUIeKUYsaAd8T6zz8XRmT85XLYgjoUjhH5ilnzcU7ugzo6ODJ9BP_wRg_tda4a6GL-ABJJGzC6WTQLKorQOSvOj-0000)
```
@startuml
actor client as C
participant server as S
database Database  as DB

C->S: /api/trading/{buy,sell} of S at price P
S->S: get cur_price of S & current portfolio balance p_bal
group if enough funds / stocks owned 
 group if P = cur_price OR current price ACCEPTABLE
 S->DB: start TXN
 S->DB: update client portfolio
 S->DB: insert new trade & end TXN
 DB-->S: OK
 S-->C: return updated portfolio
 else otherwise
 S-->C: failed, new price detected
 end
else otherwise
S-->C: insufficient funds (buy) / stocks owned (sell)
end
@enduml
```