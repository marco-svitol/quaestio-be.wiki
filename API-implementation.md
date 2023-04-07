 ## `GET` **/login** : user authentication

parameters:

|Name|Description|
|----|-----------|
|username(*)||
|password(*)||

responses:
|Code|Description|
|----|-----------|
|200|Ok|
|401|Unauthorized|
|400|Invalid or missing username or password|


responses content:

```
[
  {
    "token": "12345678qwerty",
    "refreshtoken": "qwerty12345678"
  }
]
```

 ## `GET` **/login** : user authentication

parameters:

|Name|Description|
|----|-----------|
|username(*)||
|password(*)||

responses:
|Code|Description|
|----|-----------|
|200|Ok|
|401|Unauthorized|
|400|Invalid or missing username or password|


responses content:

```
[
  {
    "token": "12345678qwerty",
    "refreshtoken": "qwerty12345678"
  }
]
```