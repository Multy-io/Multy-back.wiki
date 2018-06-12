# SocketIO

## TODO
* Add version path to event endpoints

## Connection
Client must set next headers for creating a socketIO connection with server:
* `userID`: user identifier
* `deviceType`: field, which identifies device type: it could be `android` or `ios`
* `jwtToken`: JWT token for user authentication

## Events
Currently there is 2 event, which is represented by next JSON-object in `TransactionUpdate` event:
```
{
   transactionType: "outcoming", // or "incoming"
   amount: 122,
   status: "statusType",
   txid: "tx_id"
}
```

### Get exchange from Poloniex (endpoint `exchangePoloniex`) and Gdax (endpoint `exchangeGdax`)

Response:
```
{
"EURtoBTC":0,
"USDtoBTC":7.418815768634956e-05,
"ETHtoBTC":0.08747900277376175, 
"ETHtoUSD":1182.2099609375,
"ETHtoEUR":0,
"BTCtoUSD":13479.240234375
}
```

Notice, that there are similar responces for this two events, but in `Poloniex` case `ETHtoEUR` and `EURtoBTC` are always empty, because this exchange doesn't supports this rates. It is possible to ignore this fields.

# Firebase 

For push notifications Multy uses Firebase Cloud Messaging. 
It is necessary to set `serverKey`in server config. When transaction for special user was done, back side is sending push notification to `btcTransactionUpdate-userID`.

Is user registered in several devices, all devices gets `TransactionUpdate`.
```
{
"score":           "1",
"time":            "2:00AM",
"amount":          "1000000",
"transactionType": "1",
"currencyid":      "60",
"networkid":       "4",
"walletindex":     "2",
"txid":            "0xTxID",
}
```
An event of transaction is similar to `socketio` event.