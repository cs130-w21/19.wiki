# Sequence diagrams

## Buy and sell routes

![](http://www.plantuml.com/plantuml/png/PLBBRjim4BppA-Pas8WjtNKe4iifKBHeZ2g7tWgQNBb4MP9OaZ62el_UPQpqWLu4ShWpExkZsrmqb_hTAsrAP1ZlA1JeZ54bUN769Ir09duYRlYah2xwf3FXy7fe-66lrBXxCztS3EXrSdrXRLquzpzEzNcRoVkVY3DoYUOR9kY2nCuGZceIre0p5PZANwweL4vODO2RdnIvpD6xY9FsEXXIPuurmSrOvphFOhELpJNOZFxQ96-mMc7zH_Dk7E-FZtVx3_TONphk2ewRZOAqF-oRwvTLuF7pnmKRK9FCIcqf_vZu_Uv29g44kg1DI-AOWhrA7FOxcMkt6_3mNWXo6GSmbSfXqRL_AvBFX5Y-4bzSfeNGsBDsdgn2Y4KAMWZJLiB1My4h4vXqZc70k_3V8Y8lcu32mwTcSzbv3TeOIfAUfqw1kdFNOPPoYKeYGu-Mbvos44SBoGNJUf4LNGLBhpUcdCWKzqJ-kOa5--9LoK7ToaT-hby0)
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