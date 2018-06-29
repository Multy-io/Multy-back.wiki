
## Authentification
Here's an example of authentification method. It returns your JWT token.

`Request:`
```bash
curl --request POST \
  --url http://test.multy.io/auth \
  --header 'content-type: application/json' \
  --data '{
	"userID": "sample",
	"deviceID": "sample",
	"deviceType": 1,
	"pushToken": "no",
	"appversion": "1"
}'
```

`Response:`
```bash
curl --request POST \
  --url http://test.multy.io/auth \
  --header 'content-type: application/json' \
  --data '{
	"userID": "sample",
	"deviceID": "sample",
	"deviceType": 1,
	"pushToken": "no",
	"appversion": "1"
}'
```

## Getting server config

It return server configuration.

`Request:`
```bash
curl --request GET \
  --url http://test.multy.io/server/config \
  --header 'content-type: application/json'
```

`Response:`
```
{
	"android": {
		"hard": 7,
		"soft": 7
	},
	"api": "0.01",
	"donate": [
		{
			"FeatureCode": 10000,
			"DonationAddress": "1FPv9f8EGRDNod7mSvJnUFonUioA3Pw5ng"
		},
		...
		{
			"FeatureCode": 20409,
			"DonationAddress": "1KbRaapwNnTJMZcpbTQfb7xJnymKFJDyC1"
		}
	],
	"ios": {
		"hard": 29,
		"soft": 29
	},
	"servertime": 1530269261,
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
	},
	"version": {
		"branch": "release_1.1",
		"commit": "161a198",
		"build_time": "2018-06-22T15:57:34+0300",
		"tag": ""
	}
}
```

## Getting server config

It return server configuration.

`Request:`
`Response:`
## Getting server config

It return server configuration.

`Request:`
`Response:`
## Getting server config

It return server configuration.

`Request:`
`Response:`
## Getting server config

It return server configuration.

`Request:`
`Response:`
## Getting server config

It return server configuration.

`Request:`
`Response:`
## Getting server config

It return server configuration.

`Request:`
`Response:`
## Getting server config

It return server configuration.

`Request:`
`Response:`
## Getting server config

It return server configuration.

`Request:`
`Response:`
## Getting server config

It return server configuration.

`Request:`
`Response:`
## Getting server config

It return server configuration.

`Request:`
`Response:`
## Getting server config

It return server configuration.

`Request:`
`Response:`
## Getting server config

It return server configuration.

`Request:`
`Response:`


