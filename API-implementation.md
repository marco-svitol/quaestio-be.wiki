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


responses content example:

```
[
  {
    "token": "12345678qwerty",
    "refreshtoken": "qwerty12345678"
  }
]
```

 ## `GET` **/search** : search patent documents

parameters:

|Name|Description|
|----|-----------|
|pa*|patent's applicant|
|tecarea*|patent tech area|
|txt|search text pattern|
|pdfrom|starting date. Date format must match YYYYMMDD|
|pdto|ending date. Format as above|

One of pa or tecarea must be present. Other parameters are optional.

responses:
|Code|Description|
|----|-----------|
|200|Ok|
|400|Parameters are invalid or missing|



responses content example:

```
[
{
		"invention_title" : "Time machine",
		"doc_num" : "1234asd",
		"inventor_name" : "Emmett Brown",
		"date" : "25092020",
		"ops_link" : "https://ops.abcd.com/doc/1234asd"
    "read_history" : "new"
	},
	{
	...
	},
	....
]

```
|read_history|Description|
|------------|-----------|
|new|It's the first time this doc is shown in the results|
|old|This doc was already listed previously but was never opened|
|oldopened|This doc has already been opened|