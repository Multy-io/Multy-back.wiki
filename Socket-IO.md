# SocketIO

## TODO
* Add version path to event endpoints

## Connection
Client must set next headers for creating a socketIO connection with server:
* `userID`: user identifier
* `deviceType`: field, which identifies device type: it could be `android` or `ios`
* `jwtToken`: JWT token for user authentication

## Events
Currently there is 2 event, which is represented by next JSON-object in `/transactionData` event:
```
{
   transactionType: "outcoming", // or "incoming"
   amount: 122,
   status: "statusType",
   txid: "tx_id"
}
```

### Get exchange from Poloniex (endpoint `/exchangePoloniex`) and Gdax (endpoint `/exchangeGdax`)

Response:
```
"ExchangeRate": {
	"eur_btc": float64,
	"usd_btc" float64,
	"eth_btc" float64,
	"eth_usd" float64,
	"eth_eur" float64,
	"btc_usd" float64
}
```
# Firebase 

For push notifications Multy uses Firebase Cloud Messaging. 
It is necessary to set `serverKey` and `topicName` in server config. When transaction for special user was done, back side is sending push notification to `/topicName/userID`. Currently topicName is `transactionData`.

Is user registered in several devices, all devices gets `transactionData`.

An event of transaction is similar to `socketio` event.