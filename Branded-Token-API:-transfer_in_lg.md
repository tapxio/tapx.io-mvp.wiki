**Description** : transfer branded token between accounts in the token ledger. 

***

**URL** : https://www.tapx.io/api/v0.1/transfer_in_lg

***

**Method** : `POST`

***

**Request Parameters** :


| Name              | Required | Type       | Default | Description           | 
| ----------------- |:--------:|:----------:|:-------:|:----------------------|
| `appid`           | true     | string     |         | app id for branded token |
| `appkey`          | true     | string     |         | app key for branded token |
| `from_lgid`           | true     | string      |         | transfer from ledger account id |
| `to_lgid`        | true     | string     |         | transfer to ledger account id |
| `symbol`        | true     | string     |         | the symbol for branded token. |
| `asset`        | true     | float     |         | the count of transferred branded token. |

***

**Response** : 

***

The response is a json string. The json string include follows.

|                   | Required | Type       | default | Description           | 
| ----------------- |:--------:|:----------:|:-------:|:----------------------|
| `result`          | true     | bool       |         | The result of the operation |
| `result_text`     | false    | string     |         | The reason for the failed operation |

***

**Sample** : 

***

https://www.tapx.io/api/v0.1/transfer_in_lg?appid=YOU_APP_ID&appkey=YOU_APP_KEY&symbol=YOU_SYMBOL&lgid=YOU_LGID&asset=100