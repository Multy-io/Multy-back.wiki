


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

## Messaging

For multisig interaction we use ws messaging over socketio

Base message is looks like :

```
{  
"type":"join:multisig",  // it's kinda signature method eg: join:multisig.
"from":"multy",  
"to":"ur userid",  
"date":1531820490, // time unix 
"status":0,  
"payload":{}, // any    
}
```
`Types: `

"type": **"join:multisig"** can everyone who have an invite code 

"type":**"check:multisig"** can everyone who have an invite code 

"type":**"leave:multisig"** can only who already have invited 

"type":**"delete:multisig"** only creator can 

"type":**"kick:multisig"** only creator can 


`Payload: `
```
{  
"userid":"userid",  
"address":"0xAddress",  
"invitecode":"kek",  
"addressto":"0xAddressTo", //omitempty
"walletindex":0,  
"currencyid":60,  
"networkid":1  
}
```

 Userid related updates and responses from server will goes to: 
 `msgRecieve  =  "message:recieve:userid"`

e.g.: 
`join:multisig`
1. Joiner 
```
{  
"type":"ok:multisig",
"from":"multy",  
"to":"ur userid",  
"date":1531820490, 
"payload":"join:multisig:ok"  
}
```
2. Members if online 
```
{  
    "currencyid":0,
    "networkid":0,
    "confirmations":0,
    "walletName":"",
    "factoryAddress":"",
    "contractAddress":"",
    "txOfCreation":"",
    "lastActionTime":0,
    "dateOfCreation":0,
    "owners":[  
        {  
            "userID":"",
            "address":"",
            "associated":false,
            "creator":false,
            "walletIndex":0,
            "addressIndex":0
        }
    ],
    "deployStatus":false,
    "status":"",
    "inviteCode":"",
    "ownersCount":0
}

```

`leave:multisig` && `:multisig`
1. Reqester 
```
{  
"type":"ok:multisig",
"from":"multy",  
"to":"ur userid",  
"date":1531820490, 
"payload":"leave:multisig:ok"  || ":multisig:ok" 
}
```
2. Members if online 

same as `join:multisig`


`delete:multisig`

1. Reqester 
```
{  
"type":"ok:multisig",
"from":"multy",  
"to":"ur userid",  
"date":1531820490, 
"payload":"delete:multisig:ok"
}
```
2. Members if online 
```
{  
"type":"deleted:multisig",
"from":"multy",  
"to":"ur userid",  
"date":1531820490, 
"payload":"invitecode"
}
```

`check:multisig`:

1. Reqester 
```
{  
"type":"invitecode:info",
"from":"multy",  
"to":"ur userid",  
"date":1531820490, 
"payload":{
	currencyid:60,
	networkid:4,
	exists: true,
}
}
```
