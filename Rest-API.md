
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