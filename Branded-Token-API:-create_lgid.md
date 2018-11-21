**Description** : Create an account in ledger. Since most of community users do not have EOS account. We provide ledger feature to help them transition from regular community account to blockchain account easily. And helps to avoid potential account creation cost.

***

**URL** : http://www.tapx.io/v0.1/create_lgid

***

**Method** : `GET`

***

**Request Parameters** :


| Name              | Required | Type       | Default | Description           | 
| ----------------- |:--------:|:----------:|:-------:|:----------------------|
| `appid`           | true     | string     |         | app id for branded token |
| `appkey`          | true     | string     |         | app key for branded token |
| `lgid`           | true     | string      |         | the ledger id will be created |
| `symbol`        | true     | string     |         | the symbol of branded token. |

***

**Response** : 

***

The response is a json string. The json string include follows.

|                   | Required | Type       | default | Description           | 
| ----------------- |:--------:|:----------:|:-------:|:----------------------|
| `result`          | true     | bool       |         | The result of operate. |
| `lgid`      | false    | int        |         | If operate success, it will return product id. |
| `result_text`     | false    | string     |         | The reason of failure in this operate. |

***

**Sample** : 

***

http://www.tapx.io/v0.1/create_lgid?appid=1&appkey=j123&k21J@*123&lgid=u_121&symbol=gdp