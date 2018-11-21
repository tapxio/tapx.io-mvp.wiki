**Description** : transfer branded token in token ledger when both users do not have EOS account,

***

**URL** : http://www.tapx.io/v0.1/transfer_in_lg

***

**Method** : `POST`

***

**Request Parameters** :


| Name              | Required | Type       | Default | Description           | 
| ----------------- |:--------:|:----------:|:-------:|:----------------------|
| `appid`           | true     | string     |         | app id for branded token |
| `appkey`          | true     | string     |         | app key for branded token |
| `from_lgid`           | true     | string      |         | ledger account id of transfer from |
| `to_lgid`        | true     | string     |         | ledger account id of transfer to  |
| `symbol`        | true     | string     |         | the symbol of branded token. |
| `asset`        | true     | float     |         | the count of transfer branded token. |

***

**Response** : 

***

The response is a json string. The json string include follows.

|                   | Required | Type       | default | Description           | 
| ----------------- |:--------:|:----------:|:-------:|:----------------------|
| `result`          | true     | bool       |         | The result of operate. |
| `result_text`     | false    | string     |         | The reason of failure in this operate. |

***

**Sample** : 

***

http://www.tapx.io/v0.1/create_lgid?appid=1&appkey=j13Yk21Jzx108&lgid=u_121&lgid=u_123&symbol=gdp&asset=100