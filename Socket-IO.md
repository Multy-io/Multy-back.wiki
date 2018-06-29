## Contents
*  [Connection](Socket-IO#conn)
*  [Socket events](Socket-IO#events)
*  [Exchange service](Socket-IO#exchange)
*  [Firebase](Socket-IO#firebase)

<a name="conn"></a>
## Connection
Client must set next headers for creating a socketIO connection with server:
* `userID`: user identifier
* `deviceType`: field, which identifies device type: it could be `Android` or `iOS`
* `jwtToken`: JWT token for user authentication
<a name="events"></a>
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
<a name="exchange"></a>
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

Notice, that there are similar responses for this two events, but in `Poloniex` case `ETH to EUR` and `EUR to BTC` are always empty, because this exchange doesn't supports this rates. It is possible to ignore this fields.
<a name="firebase"></a>
## Firebase 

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