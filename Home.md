# AUTH

Auntheficate user to server

### HTTP Request

POST
```
88.198.47.112:7778/auth
```
### Request body

| Parameter | Type |
|:----------|:-----|
|userID| STRING |
| deviceID | STRING |
| deviceType | INT |
| pushToken | STRING |


Do not supply a request body with this method.

### Example

##### Request

```
88.198.47.112:7778/auth
```

##### Response

```
{
    "expire": "2017-12-18T23:25:54+01:00",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MTM2MzU5NTQsImlkIjoiamVrYWJvbHQ0Iiwib3JpZ19pYXQiOjE1MTM2MzIzNTR9.BTLduNmo90DEXM3HzsaL6gdHsSC9_yKCBQ4IDIlB_h8"
}
```
_____
# ADD WALLET

Create wallet

### HTTP Request

POST
```
88.198.47.112:7778/api/v1/wallet
```
### Request body

| Parameter | Type |
|:----------|:-----|
| currencyID | INT |
| address | STRING |
| addressIndex | INT |
| walletIndex | INT |
| walletName | STRING |


### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
88.198.47.112:7778/api/v1/wallet
```
######REQUEST BODY
```
{  
	"currencyID":0,
	"address":"mnbf5JSRmpKrzVhpYNCzhjbcMhMQFSTy9U",
	"addressIndex":44,
	"walletIndex":1,
	"walletName":"boi"
}
```
##### Response

```
{
    "code": 200,
    "message": "wallet created"
}
```
_____
# ADD ADDRESS TO WALLET

join address to wallet

### HTTP Request

POST
```
88.198.47.112:7778/api/v1/address
```
### Request body

| Parameter | Type |
|:----------|:-----|
| walletIndex | INT |
| address | STRING |
| addressIndex | INT |


### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
88.198.47.112:7778/api/v1/address
```
######REQUEST BODY
```
{  
	"walletIndex":2,
	"address":"mnebRrhavHjmjq4W5RdyoofAWjbBkbEqmZ",
	"addressIndex":0
}

```

##### Response

```
{
    "code": 200,
    "message": "addres created"
}
```
_____
# RESTORE WALLET DATA


### HTTP Request

GET
```
88.198.47.112:7778/api/v1/wallets/restore
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
88.198.47.112:7778/api/v1/wallets/restore
```



##### Response

```
{
    "code": 200,
    "message": "OK",
    "wallets": [
        {
            "currencyID": 0,
            "walletIndex": 0,
            "walletName": "boi",
            "lastActionTime": "2017-12-18T16:52:04.429+01:00",
            "dateOfCreation": "2017-12-18T16:52:04.429+01:00",
            "addresses": [
                {
                    "address": "mnbf5JSRmpKrzVhpYNCzhjbcMhMQFSTy9U",
                    "addressindex": 0,
                    "amount": 0,
                    "spendableoutputs": null
                },
                {
                    "address": "mnebRrhavHjmjq4W5RdyoofAWjbBkbEqmZ",
                    "addressindex": 1,
                    "amount": 0,
                    "spendableoutputs": []
                }
            ]
        },
        {
            "currencyID": 0,
            "walletIndex": 1,
            "walletName": "boi",
            "lastActionTime": "2017-12-18T23:02:48.285+01:00",
            "dateOfCreation": "2017-12-18T23:02:48.285+01:00",
            "addresses": [
                {
                    "address": "mnbf5JSRmpKrzVhpYNCzhjbcMhMQFSTy9U",
                    "addressindex": 44,
                    "amount": 0,
                    "spendableoutputs": []
                }
            ]
        }
    ]
}
```
_____
# WALLET DATA VERBOSE


### HTTP Request

GET
```
88.198.47.112:7778/api/v1/wallets/verbose
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
88.198.47.112:7778/api/v1/wallets/verbose
```



##### Response

```
{
    "code": 200,
    "message": "OK",
    "wallets": [
        {
            "walletindex": 0,
            "addresses": [
                {
                    "address": "mnbf5JSRmpKrzVhpYNCzhjbcMhMQFSTy9U",
                    "addressindex": 0,
                    "amount": 0,
                    "spendableoutputs": null
                },
                {
                    "address": "n34J7cyue3NjttDeCdAn7XcPnVKNb2CxAg",
                    "addressindex": 1,
                    "amount": 373959251,
                    "spendableoutputs": [
                        {
                            "txid": "4745ad96ec7fe551f693b63982764bc284afba077f19180c64efd757a7658786",
                            "txoutid": 0,
                            "txoutamount": 449218,
                            "txoutscript": "76a914ec4814cecf2cc4d2b87d02456928a26ccde9b66788ac"
                        },
                        {
                            "txid": "647f606017217d781c34fc0b98f85846c9eade1b315b28ad3ebe781df427e8f8",
                            "txoutid": 0,
                            "txoutamount": 112304,
                            "txoutscript": "76a914ec4814cecf2cc4d2b87d02456928a26ccde9b66788ac"
                        }
                    ]
                }
            ]
        }
    ]
}
```
_____
# VERBOSE BY WALLET ID


### HTTP Request

GET
```
88.198.47.112:7778/api/v1/wallet/:WALLET_INDEX/verbose/
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
88.198.47.112:7778/api/v1/wallet/0/verbose/
```



##### Response

```
{
    "code": 200,
    "message": "OK",
    "wallet": [
        {
            "address": "mnbf5JSRmpKrzVhpYNCzhjbcMhMQFSTy9U",
            "addressindex": 0,
            "amount": 0,
            "spendableoutputs": null
        },
        {
            "address": "n34J7cyue3NjttDeCdAn7XcPnVKNb2CxAg",
            "addressindex": 1,
            "amount": 373959251,
            "spendableoutputs": [
                {
                    "txid": "4745ad96ec7fe551f693b63982764bc284afba077f19180c64efd757a7658786",
                    "txoutid": 0,
                    "txoutamount": 449218,
                    "txoutscript": "76a914ec4814cecf2cc4d2b87d02456928a26ccde9b66788ac"
                },
                {
                    "txid": "647f606017217d781c34fc0b98f85846c9eade1b315b28ad3ebe781df427e8f8",
                    "txoutid": 0,
                    "txoutamount": 112304,
                    "txoutscript": "76a914ec4814cecf2cc4d2b87d02456928a26ccde9b66788ac"
                }            
            ]
        }
    ]
}
```
_____
# ADDRESS BALLANCE


### HTTP Request

GET
```
88.198.47.112:7778/api/v1/address/balance/:CURRENCY_ID/:ADDRESS
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
88.198.47.112:7778/api/v1/address/balance/1/n34J7cyue3NjttDeCdAn7XcPnVKNb2CxAg
```



##### Response

```
{
    "ballance": 373959251,
    "code": 200,
    "message": "OK"
}
```
_____
# ADDRESS SPENDABLE OUTPUTS


### HTTP Request

GET
```
88.198.47.112:7778/api/v1/outputs/spendable/:CURRENCY_ID/:ADDRESS
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
88.198.47.112:7778/api/v1/outputs/spendable/1/n34J7cyue3NjttDeCdAn7XcPnVKNb2CxAg
```



##### Response

```
{
    "code": 200,
    "message": "OK",
    "outs": [
        {
            "txid": "4745ad96ec7fe551f693b63982764bc284afba077f19180c64efd757a7658786",
            "txoutid": 0,
            "txoutamount": 449218,
            "txoutscript": "76a914ec4814cecf2cc4d2b87d02456928a26ccde9b66788ac"
        },
        {
            "txid": "647f606017217d781c34fc0b98f85846c9eade1b315b28ad3ebe781df427e8f8",
            "txoutid": 0,
            "txoutamount": 112304,
            "txoutscript": "76a914ec4814cecf2cc4d2b87d02456928a26ccde9b66788ac"
        }
    ]
}
```
_____
# FEE RATE


### HTTP Request

GET
```
88.198.47.112:7778/api/v1/transaction/feerate
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
88.198.47.112:7778/api/v1/transaction/feerate
```



##### Response

```
{
    "code": 200,
    "message": "OK",
    "speeds": {
        "VerySlow": 0,
        "Slow": 0,
        "Medium": 0,
        "Fast": 0,
        "VeryFast": 0
    }
}
```
_____
# SEND RAW TRANSACTION

### HTTP Request

POST
```
88.198.47.112:7778/api/v1/transaction/send/1
```
### Request body

| Parameter | Type |
|:----------|:-----|
| transaction | STRING |



### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
88.198.47.112:7778/api/v1/wallet
```
######REQUEST BODY
```
{
	"transaction":"kek"
}
```
##### Response

```
{
    "code": 200,
    "message": "wallet created"
    "txid":"76a914ec4814cecf2cc4d2b87d02456928a26ccde9b66788ac"
}
```
