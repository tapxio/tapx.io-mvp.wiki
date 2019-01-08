**Description** : Create an account in ledger. Ledger is to help community users to transition from regular community accounts to blockchain accounts easily. It also helps users to avoid potential account creation cost with EOS. 

***

**URL** : https://www.tapx.io/api/v0.1/create_lgid

***

**Method** : `POST`

***

**Request Parameters** :


| Name              | Required | Type       | Default | Description           | 
| ----------------- |:--------:|:----------:|:-------:|:----------------------|
| `appid`           | true     | string     |         | app id for branded token |
| `appkey`          | true     | string     |         | app key for branded token |
| `lgid`           | true     | string      |         | the ledger id ("a-z" and "1-5") `e.g:` 52ac1 , maximum length: `12`|
| `symbol`        | true     | string     |         | the symbol for branded token. |

***

**Response** : 

***

The response is a json string. The json string include follows.

|                   | Required | Type       | default | Description           | 
| ----------------- |:--------:|:----------:|:-------:|:----------------------|
| `result`          | true     | bool       |         | The result of operation |
| `result_text`     | false    | string     |         | The reason of failed operation|

***

**Sample** : 

***

https://www.tapx.io/api/v0.1/create_lgid?appid=YOU_APP_ID&appkey=YOU_APP_KEY&symbol=YOU_SYMBOL&lgid=YOU_LGID