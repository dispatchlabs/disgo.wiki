The Disgo API is organized around [REST](https://en.wikipedia.org/wiki/Representational_state_transfer). Our API has predictable, resource-oriented URLs, and uses HTTP response codes to indicate API errors. We use built-in HTTP features, like HTTP authentication and HTTP verbs, which are understood by off-the-shelf HTTP clients. We support cross-origin resource sharing, allowing you to interact securely with our API from a client-side web application. [JSON](http://www.json.org) is returned by all API responses, including errors, although our API libraries convert responses to appropriate language-specific objects.

### Errors
Disgo uses conventional HTTP response codes to indicate the success or failure of an API request. In general, codes in the 2xx range indicate success, codes in the 4xx range indicate an error that failed given the information provided, and codes in the 5xx range indicate an error with Disgo's nodes (these are rare).
Not all errors map cleanly onto HTTP response codes, however. When a request is valid but does not complete successfully, we return a 402 error code.

#### HTTP Status Code Summary
| Status Code.          | Summary                         | 
| --------------------- |:-------------------------------:| 
200 - OK                |Everything worked as expected.
400 - Bad Request       |The request was unacceptable, often due to missing a required parameter.
401 - Unauthorized      |No valid API key provided.
402 - Request Failed    |The parameters were valid but the request failed.
404 - Not Found	        |The requested resource doesn't exist.
409 - Conflict	        |The request conflicts with another request 
429 - Too Many Requests |Too many requests hit the API too quickly. We recommend an exponential backoff of your requests.
500, 502, 503, 504 -    |Server Errors	Something went wrong on Disgo's end. (These are rare.)

#### Wallet Account
This is an object representing your Disgo wallet account comprising of your address and balance. You can create a wallet account or retrieve it.

#### The wallet account object
| Attribute | Type    | Description                          |
| --------- |:-------:| :----------------------------------: |
| id        |string   | Unique identifier for the object.    |
| address   |string   | Address of the object                |
| balance   |number   | Balance of the object                |

#### Create wallet account object

#### Example request
```shell
curl -X POST -d '{}' 'http://localhost:1975/v1/wallet'
```

#### Example response
```javascript
{
	"status": "OK",
	"walletAccount": {
		"id": "ID",
		"address": "aef26adf2dd6a622dbd9c66f34b4722b1c63524b",
		"balance": 0
	}
}
```

#### Retrieve wallet account object

#### Example request
```shell
curl 'http://localhost:1975/v1/wallet/aef26adf2dd6a622dbd9c66f34b4722b1c63524bba9dd3d11394c4bcdd7eaf86'
```

#### Example response
~~~javascript
{
	"status": "OK",
	"walletAccount": {
		"id": "ID",
		"address": "aef26adf2dd6a622dbd9c66f34b4722b1c63524b",
		"balance": 0
	}
}
~~~

#### Transaction
This is an object representing your Disgo transfer of tokens. You can create a transaction or retrieve them.

#### The transaction object
| Attribute | Type    | Description                                |
| --------- |:-------:| :----------------------------------------: |
| id        |string   | Unique identifier for the object.          |
| hash      |string   | SHA3 hash of the object.                   |
| to        |string   | Address of where to transfer the tokens    |
| from      |string   | Address of from where the tokens came from |
| value     |number   | Number of tokens to transfer               |
| time      |string   | Time of the transfer formatted in [ISO 1806](https://en.wikipedia.org/wiki/ISO_8601) |

#### Create transaction object

#### Example request
```shell
curl -X POST -d '{"from": "123f681646d4a755815f9cb19e1acc8565a0c2ac", "to": "553f681646d4a755815f9cb19e1acc8533a0c2ac", "value": 1}' 'http://localhost:1975/v1/transactions'
```

#### Example response
```javascript
{
	"status": "OK",
	"transaction": {
		"hash": "603378477301a29ecb064bc5c806458b10bc4ef4b531b519fc9123ba07d02c6d",
		"from": "123f681646d4a755815f9cb19e1acc8565a0c2ac",
		"to": "553f681646d4a755815f9cb19e1acc8533a0c2ac",
		"value": 1,
		"time": "2018-02-25T11:40:23.367223-08:00"
	}
}
```

#### Retrieve transactions objects

#### Example request
```shell
curl 'http://localhost:1975/v1/transactions/123f681646d4a755815f9cb19e1acc8565a0c2ac'
```

#### Example response
~~~javascript
{
	"status": "OK",
	"transactions": [{
		"hash": "34962196b64999109c60701c5200ce4bae1f7b986fb38eb9518816584de637fe",
		"from": "123f681646d4a755815f9cb19e1acc8565a0c2ac",
		"to": "cc3f682246d4a755833f9cb19e1acc8565a0c2ba",
		"value": 2,
		"time": "2018-02-25T11:41:28.288582-08:00"
	}, {
		"hash": "f6c1270ccb2986ed582d1d46a850e68771184827814f733d4267ae514a7f0058",
		"from": "123f681646d4a755815f9cb19e1acc8565a0c2ac",
		"to": "cc3f682246d4a755833f9cb19e1acc8565a0c2ba",
		"value": 4,
		"time": "2018-02-25T11:41:28.288587-08:00"
	}]
}
~~~