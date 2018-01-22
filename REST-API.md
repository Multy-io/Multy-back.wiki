# AUTH

Auntheficate user to server

### HTTP Request

POST
```
localhost:7778/auth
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
localhost:7778/auth
```

#### Response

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
localhost:7778/api/v1/wallet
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

#### Request

```
localhost:7778/api/v1/wallet
```
#### REQUEST BODY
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
localhost:7778/api/v1/address
```
### Request body

| Parameter | Type |
|:----------|:-----|
| walletIndex | INT |
| address | STRING |
| addressIndex | INT |
| currencyID | INT |


### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
localhost:7778/api/v1/address
```
####REQUEST BODY
```
{  
	"walletIndex":2,
	"address":"mnebRrhavHjmjq4W5RdyoofAWjbBkbEqmZ",
	"addressIndex":0
	"currencyID":0,
}

```

#### Response

```
{
    "code": 200,
    "message": "addres created"
}
```

# ALL WALLETS DATA VERBOSE


### HTTP Request

GET
```
localhost:7778/api/v1/wallets/verbose/:currencyid
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
localhost:7778/api/v1/wallets/verbose
```

##### Response

```
{
	"code": 200,
	"message": "OK",
	"topindex": 2,
	"wallets": [
		{
			"currencyid": 2,
			"walletindex": 2,
			"walletname": "sobaka2",
			"lastactiontime": 1515575622,
			"dateofcreation": 1515575622,
			"addresses": [
				{
					"address": "mq9MHpAABk84zP5br9hD6s1QJaHjLZxND5",
					"addressindex": 1,
					"amount": 32500000,
					"spendableoutputs": [
						{
							"txid": "ca342696b8df0d4409ab523c87095422c551ccc1958f28644eb5381c2e068ae6",
							"txoutid": 0,
							"txoutamount": 32500000,
							"txoutscript": "76a914699b4d7ad2e1ebcd8417a9f3615d2bafcc7bf89288ac",
							"addressindex": 1,
							"txstatus": "in block confirmed",
							"stockexchangerate": [
								{
									"exchanges": {
										"usd_btc": 0.00007279927576095505,
										"eth_btc": 0.09107799828052521,
										"eth_usd": 1250.300048828125,
										"btc_usd": 13736.400390625
									},
									"timestamp": 1515577812,
									"stock_exchange": "Poloniex"
								},
								{
									"exchanges": {
										"eur_btc": 0.00008335729991378544,
										"usd_btc": 0.00007168474337946942,
										"eth_btc": 0.09094999730587006,
										"eth_usd": 1270.3900146484375,
										"eth_eur": 1089,
										"btc_usd": 13949.9697265625
									},
									"timestamp": 1515577812,
									"stock_exchange": "Gdax"
								}
							]
						}
					]
				}
			]
		}
	]
}
```
_____
# VERBOSE BY WALLET INDEX


### HTTP Request

GET
```
localhost:7778/api/v1/wallet/:walletindex/verbose/:currencyid
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
localhost:7778/api/v1/wallet/2/verbose/0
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
localhost:7778/api/v1/address/balance/:CURRENCY_ID/:ADDRESS
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
localhost:7778/api/v1/address/balance/1/n34J7cyue3NjttDeCdAn7XcPnVKNb2CxAg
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
localhost:7778/api/v1/outputs/spendable/:currencyid/:addr
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
localhost:7778/api/v1/outputs/spendable/0/n34J7cyue3NjttDeCdAn7XcPnVKNb2CxAg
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
localhost:7778/api/v1/transaction/feerate/:currencyid
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
localhost:7778/api/v1/transaction/feerate/0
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
localhost:7778/api/v1/transaction/send/:currencyid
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
localhost:7778/api/v1/wallet
```
####REQUEST BODY
```
{
	"transaction":"kek"
}
```
##### Response

```
{
    "code": 200,
    "message": "sent"
    "txid":"76a914ec4814cecf2cc4d2b87d02456928a26ccde9b66788ac"
}
```
_____
# TRANSACTION HISTORY

### HTTP Request

GET
```
localhost:7778/api/v1/wallets/transactions/:currencyid/:walletindex/
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

#### Request

```
localhost:7778/api/v1/wallets/transactions/0/2
```

#### Response

```
{
	"code": 200,
	"history": [
		{
			"txid": "1b487fea796bf967b1f1d7bcf9f70719690279a11007e2b4ade16a58a29bd034",
			"txhash": "720430b020e34bdbc2101758c8a7f740d6b4925c3fdd3b571b72838b34675f9c",
			"txoutscript": "76a914699b4d7ad2e1ebcd8417a9f3615d2bafcc7bf89288ac",
			"address": "mq9MHpAABk84zP5br9hD6s1QJaHjLZxND5",
			"txstatus": "in block confirmed",
			"txoutamount": 0.65,
			"txoutid": 0,
			"walletindex": 2,
			"blocktime": 1515576630,
			"blockheight": -1,
			"txfee": 100000,
			"stockexchangerate": [
				{
					"exchanges": {
						"usd_btc": 0.0000732726334442059,
						"eth_btc": 0.09473499655723572,
						"eth_usd": 1291.1199951171875,
						"btc_usd": 13647.66015625
					},
					"timestamp": 1515576622,
					"stock_exchange": "Poloniex"
				},
				{
					"exchanges": {
						"eur_btc": 0.00008382250943801346,
						"usd_btc": 0.00007258142427294358,
						"eth_btc": 0.09474000334739685,
						"eth_usd": 1309,
						"eth_eur": 1119,
						"btc_usd": 13777.6298828125
					},
					"timestamp": 1515576622,
					"stock_exchange": "Gdax"
				}
			],
			"txinputs": [
				{
					"address": "2NFcjdpshq9BmsgW8qCSENQ1aetZtVXHHRA",
					"amount": 1760928119
				}
			],
			"txoutputs": [
				{
					"address": "mq9MHpAABk84zP5br9hD6s1QJaHjLZxND5",
					"amount": 65000000
				},
				{
					"address": "2N1GvwyyGPmxoux7SJV1nZMwyhC3czjwVx7",
					"amount": 1695828119
				}
			]
		}
	],
	"message": "OK"
}
```
# SERVER CONFIG
### HTTP Request

GET
```
localhost:7778/server/config
```

### Example

##### Request

```
localhost:7778/server/config
```
#### Response

```
{
	"android": {
		"hard": 1,
		"soft": 1
	},
	"api": "0.01",
	"donate": {
		"BTC": "mzNZBhim9XGy66FkdzrehHwdWNgbiTYXCQ",
		"ETH": "0x54f46318d8f83c28b719ccf01ab4628e1e8f65fa"
	},
	"ios": {
		"hard": 1,
		"soft": 18
	},
	"servertime": 1516633810,
	"stockexchanges": {
		"gdax": [
			"eur_btc",
			"usd_btc",
			"eth_btc",
			"eth_usd",
			"eth_eur",
			"btc_usd"
		],
		"poloniex": [
			"usd_btc",
			"eth_btc",
			"eth_usd",
			"btc_usd"
		]
	}
}
```
___
# DELETE WALLET
### HTTP Request

DELETE
```
localhost:7778/api/v1/wallet/:currencyid/:walletindex
```

### Example

#### Request

```
localhost:7778/api/v1/wallet/0/0
```



#### Response

```
{
	"code": 20,
	"message": "OK"
}
```
___
# CHANGE WALLET NAME
### HTTP Request

POST
```
localhost:7778/api/v1/wallet/name/:currencyid/:walletindex
```
| Parameter | Type |
|:----------|:-----|
|walletname| STRING |



### Example

#### Request

```
localhost:7778/api/v1/wallet/name/2

{
	"walletname":"kek"
}
```
#### Response

```
{
	"code": 200,
	"message": "OK"
}
```