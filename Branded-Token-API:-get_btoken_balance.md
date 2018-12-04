**Description** : get brander token balance by `ledger id` **or** `eos account`

***

**URL** : https://www.tapx.io/api/v0.1/get_btoken_balance

***

**Method** : `POST`

***

**Request Parameters** :


| Name              | Required | Type       | Default | Description           | 
| ----------------- |:--------:|:----------:|:-------:|:----------------------|
| `appid`           | true     | string     |         | app id for branded token |
| `appkey`          | true     | string     |         | app key for branded token |
| `symbol`        | true     | string     |         | the symbol for branded token. |
| `lgid`           | false     | string      |         | the ledger id (a-z 0-5)|
| `eos_account`           | false     | string      |         | the eos account name|

***

**Response** : 

***

The response is a json string. The json string include follows.

|                   | Required | Type       | default | Description           | 
| ----------------- |:--------:|:----------:|:-------:|:----------------------|
| `result`          | true     | bool       |         | The result of operation |
| `result_text`     | false    | string     |         | The reason of failed operation|
| `data`     | false    | json     |         | The reason of balance data|

***
