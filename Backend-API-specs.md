# Trading routes
### `POST /api/trading/buy`  parameters (in json body):
- quantity number of stocks to buy
- ticker the stock ticker in capital letters e.g. PLTR, GME

### `POST /api/trading/sell`  parameters (in json body):
- quantity number of stocks to sell
- ticker the stock ticker in capital letters e.g. PLTR, GME

Response codes are:
- 200 (filled order) 
- 400 (bad arguments in request) 
- 401 (unauthorized - need to set cookie obtained from login / register)
- 500 (something bad in server - lmk if this happens)

Response types for both are JSON encoded and are as follows:
```
{
  "success": true, // or false
  "errorMessage": "this will be a string if request is a 4xx or 5xx as per above", // or undefined if successful
  "message": "string if request is successful", // or undefined if fail
}
```