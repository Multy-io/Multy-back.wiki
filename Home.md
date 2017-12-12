## AUTHORIZATION

**POST** : /auth

**REQUEST BODY**

`{`
	`"userID":STRING,`
	`"deviceID":STRING,`
	`"deviceType":INT`
	`"pushToken":STRING`
`}`

**EXAMPLE OUTPUT:**

`{`
    `"expire": "TIME STAMP",`
    `"token": "TOKEN"`
`}`


____________________________________________________________________________________________________________
## ADD WALLET 

**POST** : /api/v1/wallet

**AUTHORIZATION  JWT**

**REQUEST BODY**

`{  `
	`"currencyID":INT,`
	`"address":STRING,`
	`"addressIndex":INT,`
	`"walletIndex":INT,`
	`"walletName":STRING`
`}`

**EXAMPLE OUTPUT:**

`{`
    `"code": 201,`
    `"message": "Created"`
`}`


____________________________________________________________________________________________________________
## ADD ADDRESS TO WALLET

**POST** : /api/v1/address

**AUTHORIZATION  JWT**

**REQUEST BODY**

`{  `
	`"walletIndex":INT,`
	`"address":STRING,`
	`"addressIndex":INT`
`}`


EXAMPLE OUTPUT:

`{`
    `"code": 200,`
    `"message": "OK"`
`}`

____________________________________________________________________________________________________________
## GET FEE RATE 

**GET** : /api/v1/transaction/feerate

**AUTHORIZATION  JWT**

**EXAMPLE OUTPUT:**

1)good case 

`{`
    `"Fast": INT,`
    `"Medium": INT,`
    `"Slow": INT,`
    `"VeryFast": INT,`
    `"VerySlow": INT`
`}`

2)bad case
`{`
   `"code":   INT,`
  `"message":STRING,`
`}`


____________________________________________________________________________________________________________
## GET SPENDABLE OUTPUTS

**GET** : /outputs/spendable/:currencyid/:addr

**AUTHORIZATION  JWT**

____________________________________________________________________________________________________________

____________________________________________________________________________________________________________
## GET ADDRESS BALLANCE

**GET** : /address/ballance/:currencyid/:address
1. currencyid == 0 bitcoin 
2. currencyid == 1 testnet bitcoin
3.full list : https://github.com/satoshilabs/slips/blob/master/slip-0044.md

**AUTHORIZATION  JWT**

____________________________________________________________________________________________________________