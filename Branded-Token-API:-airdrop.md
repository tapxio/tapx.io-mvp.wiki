**Description** : airdrop branded token. 

***

**URL** : https://www.tapx.io/api/v0.1/airdrop

***

**Method** : `POST`

***

**Request Parameters** :


| Name              | Required | Type       | Default | Description           | 
| ----------------- |:--------:|:----------:|:-------:|:----------------------|
| `appid`           | true     | string     |         | app id for branded token |
| `appkey`          | true     | string     |         | app key for branded token |
| `symbol`        | true     | string     |         | the symbol for branded token. |
| `to_lgid`        | true     | string     |         | airdrop to ledger account id |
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
