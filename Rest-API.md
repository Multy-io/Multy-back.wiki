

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
| networkID | INT |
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
	"networkID":0,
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
| networkID | INT |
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
	"networkID":0,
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
localhost:7778/api/v1/wallets/verbose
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
	"topindexes": [
		{
			"currencyid": 0,
                        "networkid":0,
			"topindex": 3
		},
                {
			"currencyid": 60,
                        "networkid":0,
			"topindex": 1
		}
	],
	"wallets": [

                { 
                    "currencyid":60,
                    "networkid":0,
                    "walletindex":0,
                    "walletname":"mY awesome Ethereum wallet",
                    "lastactiontime":1234553,
                    "dateofcreation":12312312,
                    "nonce":1
                    "balance":123456789123456789,
                    "pending":"true",
                    "addresses":[
                                {
                                        "lastActionTime": 1517320476,
					"address": "0xMiGR2q7nSFawjifK5vhixSAeHoH2Do5yKu",
					"addressindex": 0,
					"amount": 123456789012345678,
                                }
                                ]
                    
                },

		{
			"currencyid": 0,
			"walletindex": 0,
			"walletname": "leshhhhha",
			"lastactiontime": 1517322474,
			"dateofcreation": 1517320476,
			"addresses": [
				{
					"lastActionTime": 1517320476,
					"address": "miGR2q7nSFawjifK5vhixSAeHoH2Do5yKu",
					"addressindex": 0,
					"amount": 130000000,
					"spendableoutputs": [
						{
							"txid": "01d47c5995f9f0ea5f9f8e2a99be2c5c0f0ab7d18af899261ac136059b33e09d",
							"txoutid": 0,
							"txoutamount": 130000000,
							"txoutscript": "76a9141e287510abb23911b17dcf0a55e2aa84966231b988ac",
							"address": "miGR2q7nSFawjifK5vhixSAeHoH2Do5yKu",
							"userid": "2bPz7hrZ1wAMUASVQMq1iMPTA5tvqjrsVcf4rGpSWyJ619YYzG",
							"walletindex": 0,
							"addressindex": 0,
							"txstatus": 2,
							"stockexchangerate": [
								{
									"exchanges": {
										"eur_btc": 0,
										"usd_btc": 0.00009417854283537195,
										"eth_btc": 0.10689699649810791,
										"eth_usd": 1135.949951171875,
										"eth_eur": 0,
										"btc_usd": 10618.1298828125
									},
									"timestamp": 1517320472,
									"stock_exchange": "Poloniex"
								},
								{
									"exchanges": {
										"eur_btc": 0.00011664759372189893,
										"usd_btc": 0.00009510187277319754,
										"eth_btc": 0.10696999728679657,
										"eth_usd": 1125,
										"eth_eur": 913.8499755859375,
										"btc_usd": 10515.0400390625
									},
									"timestamp": 1517320472,
									"stock_exchange": "Gdax"
								}
							]
						}
					]
				}
			]
		},
		{
			"currencyid": 0,
			"walletindex": 1,
			"walletname": "Personal",
			"lastactiontime": 1517322474,
			"dateofcreation": 1517322474,
			"addresses": [
				{
					"lastActionTime": 1517322474,
					"address": "mnFuUUTBjrYS4SaAYpMxqQMKhu1E7fTgR6",
					"addressindex": 0,
					"amount": 4978940,
					"spendableoutputs": [
						{
							"txid": "ad94a40e1989303b62e613ab67a301b5cfb0eb5b988febf6b5542973c89e01c3",
							"txoutid": 0,
							"txoutamount": 4978940,
							"txoutscript": "76a91449f04968d246a0728af15972c5524c46623f6c9988ac",
							"address": "mnFuUUTBjrYS4SaAYpMxqQMKhu1E7fTgR6",
							"userid": "2bPz7hrZ1wAMUASVQMq1iMPTA5tvqjrsVcf4rGpSWyJ619YYzG",
							"walletindex": 1,
							"addressindex": 0,
							"txstatus": 2,
							"stockexchangerate": [
								{
									"exchanges": {
										"eur_btc": 0,
										"usd_btc": 0.0000943649908832729,
										"eth_btc": 0.10753200203180313,
										"eth_usd": 1138.989990234375,
										"eth_eur": 0,
										"btc_usd": 10597.150390625
									},
									"timestamp": 1517322473,
									"stock_exchange": "Poloniex"
								},
								{
									"exchanges": {
										"eur_btc": 0.00011651888453649891,
										"usd_btc": 0.00009501187648456056,
										"eth_btc": 0.10739000141620636,
										"eth_usd": 1127.5,
										"eth_eur": 917.8900146484375,
										"btc_usd": 10525
									},
									"timestamp": 1517322473,
									"stock_exchange": "Gdax"
								}
							]
						}
					]
				},
				{
					"lastActionTime": 1517323545,
					"address": "mpcoJoFaLg4StZEap3rfP3j9c2vHFyMdxh",
					"addressindex": 1,
					"amount": 0,
					"spendableoutputs": []
				},
				{
					"lastActionTime": 1517324057,
					"address": "mtB3R4yyk6A6hzvXJ57xKXzk1M3TcXCJJz",
					"addressindex": 2,
					"amount": 0,
					"spendableoutputs": []
				}
			]
		},
		{
			"currencyid": 0,
			"walletindex": 2,
			"walletname": "Personal",
			"lastactiontime": 1517322480,
			"dateofcreation": 1517322480,
			"addresses": [
				{
					"lastActionTime": 1517322480,
					"address": "miiu7vfVGHF273MwJYyu4VEsvqPn7BhYsx",
					"addressindex": 0,
					"amount": 0,
					"spendableoutputs": []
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
localhost:7778/api/v1/wallets/transactions/:currencyid/:networkid/:walletindex
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
localhost:7778/api/v1/wallet/2/verbose/0/0/0
```



##### Response

```
Ethereum wallet

{
	"code": 200,
	"message": "OK",
	"wallet":{
 
                    "currencyid":60,
                    "networkid":0,
                    "walletindex":0,
                    "walletname":"mY awesome Ethereum wallet",
                    "lastactiontime":1234553,
                    "dateofcreation":12312312,
                    "nonce":1,
                    "balance":123456789123456789,
                    "pending":"true",
                    "addresses":[
                                {
                                        "lastActionTime": 1517320476,
					"address": "0xMiGR2q7nSFawjifK5vhixSAeHoH2Do5yKu",
					"addressindex": 0,
					"amount": 123456789012345678,
                                }
                                ]
                    
                }
}
	
Bitcoin wallet

{
	"code": 200,
	"message": "OK",
	"wallet":{
   
			"currencyid": 0,
			"walletindex": 0,
                        "networkid":0,
			"walletname": "leshhhhha",
			"lastactiontime": 1517322474,
			"dateofcreation": 1517320476,
			"addresses": [
				{
					"lastActionTime": 1517320476,
					"address": "miGR2q7nSFawjifK5vhixSAeHoH2Do5yKu",
					"addressindex": 0,
					"amount": 130000000,
					"spendableoutputs": [
						{
							"txid": "01d47c5995f9f0ea5f9f8e2a99be2c5c0f0ab7d18af899261ac136059b33e09d",
							"txoutid": 0,
							"txoutamount": 130000000,
							"txoutscript": "76a9141e287510abb23911b17dcf0a55e2aa84966231b988ac",
							"address": "miGR2q7nSFawjifK5vhixSAeHoH2Do5yKu",
							"userid": "2bPz7hrZ1wAMUASVQMq1iMPTA5tvqjrsVcf4rGpSWyJ619YYzG",
							"walletindex": 0,
							"addressindex": 0,
							"txstatus": 2,
							"stockexchangerate": [
								{
									"exchanges": {
										"eur_btc": 0,
										"usd_btc": 0.00009417854283537195,
										"eth_btc": 0.10689699649810791,
										"eth_usd": 1135.949951171875,
										"eth_eur": 0,
										"btc_usd": 10618.1298828125
									},
									"timestamp": 1517320472,
									"stock_exchange": "Poloniex"
								},
								{
									"exchanges": {
										"eur_btc": 0.00011664759372189893,
										"usd_btc": 0.00009510187277319754,
										"eth_btc": 0.10696999728679657,
										"eth_usd": 1125,
										"eth_eur": 913.8499755859375,
										"btc_usd": 10515.0400390625
									},
									"timestamp": 1517320472,
									"stock_exchange": "Gdax"
								}
							]
						}
					]
				}
			]
		 
                }
}


```
_____
# ADDRESS SPENDABLE OUTPUTS


### HTTP Request

GET
```
localhost:7778/api/v1/outputs/spendable/:currencyid/:networkid/:addr
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
localhost:7778/api/v1/outputs/spendable/0/0/n34J7cyue3NjttDeCdAn7XcPnVKNb2CxAg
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
localhost:7778/api/v1/transaction/feerate/:currencyid/:networkid
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

##### Request

```
localhost:7778/api/v1/transaction/feerate/0/0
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

```
##### Response

```
{
    "code": 200,
    "message": "sent"
    "txid":"76a914ec4814cecf2cc4d2b87d02456928a26ccde9b66788ac"
}
```
# SEND HD RAW TRANSACTION

### HTTP Request

POST
```
localhost:7778/api/v1/transaction/send
```
### Request body

| Parameter | Type |
|:----------|:-----|
| currencyid | INT |
| networkid | INT |
| payload | STRUCT |

	Payload struct
| Parameter | Type |
|:----------|:-----|
| address | STRING |
| addressindex | INT |
| walletindex | INT |
| transaction | STRING |
| ishd | BOOL |

IsHD field  needed set to true if you make an hd transaction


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
 "currencyid": 0,
  "networkid" :0
 "payload": {
  "address": "kke",
  "addressindex": 1,
  "walletindex": 0,
  "transaction": "kke",
  "ishd": true
 }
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
localhost:7778/api/v1/wallets/transactions/:currencyid/:networkid/:walletindex
```

### Aunthefication header
| Key | Value |
|:----------|:-----|
|Authorization|Bearer token|

### Example

#### Request

```
localhost:7778/api/v1/wallets/transactions/0/0/0
```

#### Response

```
... { 
        address =         ( 
            mzNZBhim9XGy66FkdzrehHwdWNgbiTYXCQ 
        ); 
        blockheight = 0; 
        blocktime = "-1"; 
        mempooltime = 1516786024; 
        stockexchangerate =         ( 
                        { 
                exchanges =                 { 
                    "btc_usd" = "10278.6103515625"; 
                    "eth_btc" = "0.09116999804973602"; 
                    "eth_usd" = "937.0399780273438"; 
                    "usd_btc" = "9.728941615614268e-05"; 
                }; 
                "stock_exchange" = Poloniex; 
                timestamp = 1516786024; 
            }, 
                        { 
                exchanges =                 { 
                    "btc_usd" = 10800; 
                    "eth_btc" = "0.09150999784469604"; 
                    "eth_eur" = "810.5"; 
                    "eth_usd" = "986.9400024414062"; 
                    "eur_btc" = "0.0001124355965828363"; 
                    "usd_btc" = "9.259259259259259e-05"; 
                }; 
                "stock_exchange" = Gdax; 
                timestamp = 1516786024; 
            } 
        ); 
        txfee = 100000; 
        txhash = 8f07cbfaed675bce28086899bbbfde7c0d90e08e75348c8c70aa9833ae2b59cd; 
        txid = fb499ad342efd90479449a1f27e2a7ce21202bae4dedcfef5dde74b860d8469f; 
        txinputs =         ( 
                        { 
                address = 2N8qYei4s3wn6JhJCQzF2y4PJkcYv4hL8u6; 
                amount = 993075473654; 
            } 
        ); 
        txoutamount = 32500000; 
        txoutputs =         ( 
                        { 
                address = mzNZBhim9XGy66FkdzrehHwdWNgbiTYXCQ; 
                amount = 32500000; 
            }, 
                        { 
                address = 2N93BCBXjxQNvYt2uoUzMwUQGVk26bz3y5D; 
                amount = 993042873654; 
            } 
        ); 
        txoutscript = 01000000000101d2055a1c419ce0ed45f6fff87f0fa4fb5140a37da2e651ba3dccf2eec78ee33c0100000017160014ec6948a430069b2e4ddfbb4b0cf9199b7b8e2dbaffffffff0220e9ef01000000001976a914ced3c5779ce102ecd2bf448435a50378ed62a61688ac36bdf735e700000017a914ad3ab01ee816c040f61489a7192c4a34e937642b8702483045022100d8c380b54715f91d2ed930811a86cfbfd611e534420996f3ce734fd8dcf12ed902204007c44320f487b77f54996130d26dcddb19cc96c2e10b0f71f553396e12ee690121038e6178337ce1322112653fc70da2cd35ac7ea532df118aadc53bc4f97ede80cc00000000; 
        txstatus = 1; 
        walletsinput =         ( 
        ); 
        walletsoutput =         ( 
                        { 
                address =                 { 
                    addresoutindex = 0; 
                    address = mzNZBhim9XGy66FkdzrehHwdWNgbiTYXCQ; 
                    addressindex = 0; 
                    amount = 32500000; 
                }; 
                userid = 26DBGGC21DxBp6e5crWQg9L4NyTURnUVYcfmfAKSUySjVgSvGh; 
                walletindex = 0; 
            } 
        ); 
    }, 
        { 
        address =         ( 
            mzNZBhim9XGy66FkdzrehHwdWNgbiTYXCQ 
        ); 
        blockheight = 0; 
        blocktime = "-1"; 
        mempooltime = 1516786113; 
        stockexchangerate =         ( 
                        { 
                exchanges =                 { 
                    "btc_usd" = "10278.6103515625"; 
                    "eth_btc" = "0.09116999804973602"; 
                    "eth_usd" = "937.0399780273438"; 
                    "usd_btc" = "9.728941615614268e-05"; 
                }; 
                "stock_exchange" = Poloniex; 
                timestamp = 1516786104; 
            }, 
                        { 
                exchanges =                 { 
                    "btc_usd" = 10800; 
                    "eth_btc" = "0.09149999916553497"; 
                    "eth_eur" = "810.5"; 
                    "eth_usd" = "986.9400024414062"; 
                    "eur_btc" = "0.0001123917502260183"; 
                    "usd_btc" = "9.259259259259259e-05"; 
                };

"stock_exchange" = Gdax; 
                timestamp = 1516786104; 
            } 
        ); 
        txfee = 100000; 
        txhash = 7c81955b7ad6929857d6ba540292f92e98353130512c997871d090c42047c0ac; 
        txid = 1f560c82ced79ed5019198beea43524ef287b4a37dd2320c80042b7c047251cf; 
        txinputs =         ( 
                        { 
                address = 2MsY2VjG5JVo72zGsR6SNP6QgaDvw9pkS3Q; 
                amount = 21200001786; 
            } 
        ); 
        txoutamount = 16250000; 
        txoutputs =         ( 
                        { 
                address = mzNZBhim9XGy66FkdzrehHwdWNgbiTYXCQ; 
                amount = 16250000; 
            }, 
                        { 
                address = 2MtdWGpR4A6HedMoaNjgSwDzyd8okj5nJXZ; 
                amount = 21183651786; 
            } 
        );...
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
	"donate": [
		{
			"FeatureCode": 10000,
			"DonationAddress": "1FPv9f8EGRDNod7mSvJnUFonUioA3Pw5ng"
		},
		{
			"FeatureCode": 10100,
			"DonationAddress": "1EyoGcD8sWzHikPPiJmzGiHyUyTHZzHtGU"
		},
		{
			"FeatureCode": 10101,
			"DonationAddress": "1Eo3U9PVSr3XyFhaH5sm1hWNpMmk1bCKQR"
		},
		{
			"FeatureCode": 10102,
			"DonationAddress": "1LtLD3W2uqABssS1SZxeYi75xvpZpYFZ1B"
		},
		{
			"FeatureCode": 10103,
			"DonationAddress": "14REwuBJQTTEF8PNCF2vmKtanoK7u1NbHr"
		},
		{
			"FeatureCode": 10104,
			"DonationAddress": "1DVmNPZgSUmdsBd5cmYUMgvmFH7rmDzyRY"
		},
		{
			"FeatureCode": 10105,
			"DonationAddress": "17wvEWAqnY5qmitVzTR9DiV8jPz3GK8GD1"
		},
		{
			"FeatureCode": 10106,
			"DonationAddress": "12bfndjvvj6FeXPN29Q16zvFxYZRR9zxQ4"
		},
		{
			"FeatureCode": 10107,
			"DonationAddress": "1Fp9JeCdcrz9ankvbktXiiQNtb55ZcBN3t"
		},
		{
			"FeatureCode": 10108,
			"DonationAddress": "1MtBFKke5JUJHYhxEt1NLzNtyiJTPvM5oX"
		},
		{
			"FeatureCode": 10109,
			"DonationAddress": "18LUgSbx5ugbAUCJoHwoymtMgvwjh6qr9Y"
		},
		{
			"FeatureCode": 10110,
			"DonationAddress": "1Ctw3VrQUvSiSRQrrRMpaAEuoBiwZP6HnU"
		},
		{
			"FeatureCode": 10111,
			"DonationAddress": "14BaepJbbLb6Dwe2Xk8A2QTmon3txgcbZf"
		},
		{
			"FeatureCode": 10200,
			"DonationAddress": "1NsjWawSRS7vgTjkYgRDMfsmSkjbmbDsrg"
		},
		{
			"FeatureCode": 10201,
			"DonationAddress": "1ChaYAgqzBMiwFKHk52CJf7TKxHGKcScDy"
		},
		{
			"FeatureCode": 10202,
			"DonationAddress": "1KqPGUb8eT2uP1UAwRvNuk2b4UgxXa3Sc9"
		},
		{
			"FeatureCode": 10203,
			"DonationAddress": "1Gjk2tkBi42o9TAen9VEWWNoDkYf5L9qgC"
		},
		{
			"FeatureCode": 10300,
			"DonationAddress": "1PXWUeabhszE71ND4fTFA6s4CqihKf4QVd"
		},
		{
			"FeatureCode": 10301,
			"DonationAddress": "17Tnp8H6m3mqWExQD3gAX9HSYwvuMSLoWG"
		},
		{
			"FeatureCode": 10302,
			"DonationAddress": "1PzdBkuL9RjnLhSgAh4So5ZkpSjti6jjs9"
		},
		{
			"FeatureCode": 10400,
			"DonationAddress": "16Ys7ARTJNaw1DqikX5ufjJbo7kdG3jUXj"
		},
		{
			"FeatureCode": 10401,
			"DonationAddress": "16qEnyvofjqnRupPd8kARzsNbavauVHoSj"
		},
		{
			"FeatureCode": 10402,
			"DonationAddress": "198RLNrbvomzEe54T5zvfqibpM8BWMJqvh"
		},
		{
			"FeatureCode": 10403,
			"DonationAddress": "1D3nrQ1PoBjpCAvGqzBEQguYDTeuYi53yu"
		},
		{
			"FeatureCode": 10404,
			"DonationAddress": "19ui7qnsfk8x64b6sArBUs7Zag4fwdBZjR"
		},
		{
			"FeatureCode": 10405,
			"DonationAddress": "1MgNGDvasvnoyHLMLE5fivNKEzkNB7mxBp"
		},
		{
			"FeatureCode": 10406,
			"DonationAddress": "15oBGfmAUeUAhYrKpZuax5wXaFM5f5ziET"
		},
		{
			"FeatureCode": 10407,
			"DonationAddress": "1AqYfNpPP3QysShKkYWEFMJQ8oMhi5p7J2"
		},
		{
			"FeatureCode": 10408,
			"DonationAddress": "1Eqse35Q9E3a8e8meibBFUTp426ymTuusR"
		},
		{
			"FeatureCode": 10409,
			"DonationAddress": "164DrBqBmw4Xsj2Cbs2AQWiGGBoKDCvQF4"
		},
		{
			"FeatureCode": 20000,
			"DonationAddress": "1FPv9f8EGRDNod7mSvJnUFonUioA3Pw5ng"
		},
		{
			"FeatureCode": 20100,
			"DonationAddress": "1EyoGcD8sWzHikPPiJmzGiHyUyTHZzHtGU"
		},
		{
			"FeatureCode": 20101,
			"DonationAddress": "1Eo3U9PVSr3XyFhaH5sm1hWNpMmk1bCKQR"
		},
		{
			"FeatureCode": 20102,
			"DonationAddress": "1LtLD3W2uqABssS1SZxeYi75xvpZpYFZ1B"
		},
		{
			"FeatureCode": 20103,
			"DonationAddress": "14REwuBJQTTEF8PNCF2vmKtanoK7u1NbHr"
		},
		{
			"FeatureCode": 20104,
			"DonationAddress": "1DVmNPZgSUmdsBd5cmYUMgvmFH7rmDzyRY"
		},
		{
			"FeatureCode": 20105,
			"DonationAddress": "17wvEWAqnY5qmitVzTR9DiV8jPz3GK8GD1"
		},
		{
			"FeatureCode": 20106,
			"DonationAddress": "12bfndjvvj6FeXPN29Q16zvFxYZRR9zxQ4"
		},
		{
			"FeatureCode": 20107,
			"DonationAddress": "1Fp9JeCdcrz9ankvbktXiiQNtb55ZcBN3t"
		},
		{
			"FeatureCode": 20108,
			"DonationAddress": "1MtBFKke5JUJHYhxEt1NLzNtyiJTPvM5oX"
		},
		{
			"FeatureCode": 20109,
			"DonationAddress": "18LUgSbx5ugbAUCJoHwoymtMgvwjh6qr9Y"
		},
		{
			"FeatureCode": 20110,
			"DonationAddress": "1Ctw3VrQUvSiSRQrrRMpaAEuoBiwZP6HnU"
		},
		{
			"FeatureCode": 20111,
			"DonationAddress": "14BaepJbbLb6Dwe2Xk8A2QTmon3txgcbZf"
		},
		{
			"FeatureCode": 20200,
			"DonationAddress": "1NsjWawSRS7vgTjkYgRDMfsmSkjbmbDsrg"
		},
		{
			"FeatureCode": 20201,
			"DonationAddress": "1ChaYAgqzBMiwFKHk52CJf7TKxHGKcScDy"
		},
		{
			"FeatureCode": 20202,
			"DonationAddress": "1KqPGUb8eT2uP1UAwRvNuk2b4UgxXa3Sc9"
		},
		{
			"FeatureCode": 20203,
			"DonationAddress": "1Gjk2tkBi42o9TAen9VEWWNoDkYf5L9qgC"
		},
		{
			"FeatureCode": 20300,
			"DonationAddress": "1PXWUeabhszE71ND4fTFA6s4CqihKf4QVd"
		},
		{
			"FeatureCode": 20301,
			"DonationAddress": "17Tnp8H6m3mqWExQD3gAX9HSYwvuMSLoWG"
		},
		{
			"FeatureCode": 20302,
			"DonationAddress": "1PzdBkuL9RjnLhSgAh4So5ZkpSjti6jjs9"
		},
		{
			"FeatureCode": 20400,
			"DonationAddress": "16Ys7ARTJNaw1DqikX5ufjJbo7kdG3jUXj"
		},
		{
			"FeatureCode": 20401,
			"DonationAddress": "16qEnyvofjqnRupPd8kARzsNbavauVHoSj"
		},
		{
			"FeatureCode": 20402,
			"DonationAddress": "198RLNrbvomzEe54T5zvfqibpM8BWMJqvh"
		},
		{
			"FeatureCode": 20403,
			"DonationAddress": "1D3nrQ1PoBjpCAvGqzBEQguYDTeuYi53yu"
		},
		{
			"FeatureCode": 20404,
			"DonationAddress": "19ui7qnsfk8x64b6sArBUs7Zag4fwdBZjR"
		},
		{
			"FeatureCode": 20405,
			"DonationAddress": "1MgNGDvasvnoyHLMLE5fivNKEzkNB7mxBp"
		},
		{
			"FeatureCode": 20406,
			"DonationAddress": "15oBGfmAUeUAhYrKpZuax5wXaFM5f5ziET"
		},
		{
			"FeatureCode": 20407,
			"DonationAddress": "1AqYfNpPP3QysShKkYWEFMJQ8oMhi5p7J2"
		},
		{
			"FeatureCode": 20408,
			"DonationAddress": "1Eqse35Q9E3a8e8meibBFUTp426ymTuusR"
		},
		{
			"FeatureCode": 20409,
			"DonationAddress": "164DrBqBmw4Xsj2Cbs2AQWiGGBoKDCvQF4"
		}
	],
	"ios": {
		"hard": 1,
		"soft": 18
	},
	"servertime": 1521627014,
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
localhost:7778/api/v1/wallet/:currencyid/:networkid/:walletindex
```

### Example

#### Request

```
localhost:7778/api/v1/wallet/0/0/0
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
localhost:7778/api/v1/wallet/name
```
| Parameter | Type |
|:----------|:-----|
|walletname| STRING |
|currencyID| INT |
|walletIndex| INT |
|networkID| INT |

### Example

#### Request

```
localhost:7778/api/v1/wallet/name/2

{
 "walletname": "kek",
 "currencyID": 0,
 "walletIndex": 0
 "networkID": 0
}
```
#### Response

```
{
	"code": 200,
	"message": "OK"
}
```