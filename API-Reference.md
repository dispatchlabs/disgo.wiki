The Disgo API is a modern HTTP interface that follows the REST architecture (https://en.wikipedia.org/wiki/Representational_state_transfer) with a JSON format. Our API has predictable, resource-oriented URLs, and uses HTTP response codes to indicate API errors. We use built-in HTTP features, like HTTP authentication and HTTP verbs, which are understood by off-the-shelf HTTP clients. We support cross-origin resource sharing, allowing you to interact securely with our API from a client-side web application. [JSON](http://www.json.org) is returned by all API responses, including errors, although our API libraries convert responses to appropriate language-specific objects.

#### Types of Requests
| Request | Description |
| --------- |:------- |
| [RequestNewTransaction](#Transaction) | Send a New Transaction |
| [RequestGetStatus](#Receipt) | Get Transaction Status |
| [RequestGetAccount](#Account) | Get Account info |
| [RequestGetTransactionsByAddress](#Retrieve) | Get all transactions for an address|
| [RequestAccounts](#Accounts) | Get Account(s) |


<a name="Delegates"></a>
### List the Dispatch Delegates
This API call will retrieve all delegates on the Dispatch network.

#### Example request
```shell
curl 'http://seed.dispatchlabs.io:1975/v1/delegates'
```

#### Example response
```shell
{
    "status": "Ok",
    "humanReadableStatus": "Ok",
    "data": [
        {
            "address": "fbaadf32f8fc1d33eed36e4125d4926b65cf6085",
            "grpcEndpoint": {
                "host": "35.203.147.207",
                "port": 1973
            },
            "httpEndpoint": {
                "host": "35.203.147.207",
                "port": 1975
            },
            "type": "Delegate"
        },
        {
            "address": "4fe151d2a963b6d962cd26f132ae420a901be2a6",
            "grpcEndpoint": {
                "host": "35.185.224.243",
                "port": 1973
            },
            "httpEndpoint": {
                "host": "35.185.224.243",
                "port": 1975
            },
            "type": "Delegate"
        },
        {
            "address": "dea18bfabd1ebb0e2249652031a0f7c12c5f09ed",
            "grpcEndpoint": {
                "host": "35.230.19.149",
                "port": 1973
            },
            "httpEndpoint": {
                "host": "35.230.19.149",
                "port": 1975
            },
            "type": "Delegate"
        },
        {
            "address": "61f93e079669e5f0845bad36c77fdf29446c7f6d",
            "grpcEndpoint": {
                "host": "35.233.190.183",
                "port": 1973
            },
            "httpEndpoint": {
                "host": "35.233.190.183",
                "port": 1975
            },
            "type": "Delegate"
        },
        {
            "address": "c919d749b1af9a1e606ff0ff082f230c6ceef986",
            "grpcEndpoint": {
                "host": "104.198.6.12",
                "port": 1973
            },
            "httpEndpoint": {
                "host": "104.198.6.12",
                "port": 1975
            },
            "type": "Delegate"
        }
    ],
    "created": "2018-09-05T22:30:28.845499275Z"
}
```

### Troubleshooting Errors
Disgo uses conventional HTTP response codes to indicate the success or failure of an API request. In general, codes in the 2xx range indicate success, codes in the 4xx range indicate an error that failed given the information provided, and codes in the 5xx range indicate an error with Disgo's nodes (these are rare).
Not all errors map cleanly onto HTTP response codes, however. When a request is valid but does not complete successfully, we return a 402 error code.

#### HTTP Status Codes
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

<a name="Transaction"></a>
### Transaction
This is an object representing your Disgo transfer of tokens, deployment of smart contract, and smart contract execution. These are our 3 different types of transactions, respectively 0, 1, and 2. Note that any parameter that says optional you should include, but leave as either an empty string or 0; with the exception of params which should be an  if empty.

#### The transaction object
| Attribute | Type    | Description                                | Optional | Example |
| --------- |:------- |:----------------------------------------   |:--------:|:--------|
| hash      |string   | SHA3 hash of the object                    | NO       | "603378477301a29..." |
| type      |number   | The type of the transaction                | NO       | 0 |
| from      |string   | Address of from where the tokens came from | NO       | "7777f2b40aa..."|
| to        |string   | Address of where to transfer the tokens    | YES      | "c296220327589..."|
| value     |number   | Number of tokens to transfer               | YES      | 999 |
| code      |string   | Smart contract deployment code             | YES      | "608060405234..."|
| abi       |string   | Smart contract guide                       | YES      | "5b7b0a202..." |
| method    |string   | Name of Method being called                | YES      | "getVar5" |
| params    |JSON array| Parameters for Method                     | YES      | ["5555"] , or []|
| time      |string   | Time of the transfer formatted in [ISO 1806](https://en.wikipedia.org/wiki/ISO_8601) |NO| 1528923572369|
| Signature |string   | Hash owner's signature                     | NO       | "7b60acd9e8f972..." |
| hertz     |number   | Amount of bandwidth to use                 | YES      | 0 |
| fromName  |string   | From account nickname                      | YES      | "" |
| toName    |string   | To account nickname                        | YES      | "" |

#### Create transaction

#### Example request
```shell
curl -X POST -d '{"hash":"419fdf66583316a14fb98a60888a0e70972dc0437f8e9c18b355495b00e73507","type":0,"from":"3ed25f42484d517cdfc72cafb7ebc9e8baa52c2c","to":"d70613f93152c84050e7826c4e2b0cc02c1c3b99","value":999,"code":"","abi":"","method":"","params":null,"time":1528409587556,"signature":"4264dea5973016e917a3aa0d92865b63b8e6404d50fb864717430acfc718c58704e1e146c0e5fcdce02ff98e96303b2a84375bf1de68ce9c452cd4454d87d1e800","hertz":0,"fromName":"","toName":""}' 'http://seed.dispatchlabs.io/v1/transactions'
```

#### Example response
```javascript
{
	{"id":"480fd9bc-4962-4e98-825e-387e5ea83c14","type":"NewTransaction","status":"Pending","created":"2018-06-26T21:22:46.229254106Z"}
}
```

<a name="Retrieve"></a>
### Retrieving all your transactions
Call to retrieve all transactions you have sent call with the from parameter (or to).

#### Example request
```shell
curl 'http://seed.dispatchlabs.io/v1/transactions/from/3ed25f42484d517cdfc72cafb7ebc9e8baa52c2c'
```

#### Example response
```shell
{"id":"60aeb595-ab71-4c49-a8a6-bf60776b1f52","type":"GetTransactionsByFromAddress","status":"Ok","data":[{(transaction data)},{(transaction data)},{(transaction data)}]
```

<a name="Receipt"></a>
### Check the status of a transaction
To check on the status of your transaction, ask a delegate with the id of the receipt that you received.

#### Example request
```shell 
curl 'http://35.185.218.82:1975/v1/receipt/{hash}'
```
#### Example response
```shell 
{"id":"480fd9bc-4962-4e98-825e-387e5ea83c14","type":"NewTransaction","status":"Pending","created":"2018-06-26T21:22:46.229254106Z"}
```

<a name="Account"></a>
### Retrieve Account info
This endpoint retrieves the balance and other info of the provided address.

#### Example request
```shell
curl 'http://35.185.218.82:1975/v1/accounts/3ed25f42484d517cdfc72cafb7ebc9e8baa52c2c'
```

#### Example response
```shell
{"id":"b439663b-39d5-4e5e-9f1d-058676d67df1","type":"GetAccount","status":"Ok","data":{"address":"3ed25f42484d517cdfc72cafb7ebc9e8baa52c2c","privateKey":"","name":"Dispatch Labs","balance":10000000,"updated":"2018-06-20T00:43:25.317112158Z","created":"2018-06-20T00:33:55.046862679Z","nonce":0},"created":"2018-06-26T22:09:20.699284944Z"}
```
