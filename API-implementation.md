 # `GET` **/auth/login** : user authentication

parameters:

|Name|Description|
|----|-----------|
|username*||
|password*||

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
    "uid" : 423
    "token" : "12345678qwerty",
    "reftoken" : "qwerty12345678"
  }
]
```
 # `GET` **/auth/refreshtoken** : refresh api token key using the refresh token

parameters:

|Name|Description|
|----|-----------|
|uid*|user id|
|reftoken*|refresh token|

responses:
|Code|Description|
|----|-----------|
|200|Ok|
|401|Unauthorized|
|400|Invalid or missing parameters|


responses content example:

```
[
  {
    "token" : "ssswww12345678"
  }
]
```
-------
# Authorization
## The auth key (aka API token) must be provided in the request's Header using the "Authorization" key and the Bearer token value. You may also want to add the "Accept" key to specify wich data type you are allowed to accept in the response: 

            Authorization : "Bearer this_is_a_token",
            Accept : 'application/json, application/pdf, application/jpeg, application/gif'
##  _All the following methods require an authorization key_ :
 ----------------
 # `GET` **/userprofile** : returns user's relevant data to prepare the search page

parameters:

|Name|Description|
|----|-----------|
|uid*|user id|

responses:
|Code|Description|
|----|-----------|
|200|Ok|
|400|Userid not valid|



responses content example:

```
[
  {
    "userinfo" : {
      "displayname" : "Marty McFly"
    },
    "searchvalues": {
	  "applicants" : 
	  [
	    "Emmett Brown",
	    "Einstein",
	    "Archimede"
	  ],
	  "tecareas" : 
	  [
	    {
              "id" : "534223",
              "name" : "Time travel machine"
            },
            {
	      "id" : "54325",
              "name" : "Teletrasportation"
            },
            ...
          ]
      }
   }
]

```
 # `GET` **/search** : search patent documents

parameters:

|Name|Description|
|----|-----------|
|uid*|user id|
|pa*|patent's applicant|
|tecarea*|patent tech area|
|txt|search text pattern|
|pdfrom|starting date. Date format must match YYYYMMDD|
|pdto|ending date. Format as above|

\* One of pa or tecarea must be present. Other parameters are optional.

responses:
|Code|Description|
|----|-----------|
|200|Ok|
|400|Parameters are invalid or missing|



responses content example:

```
[
    {
      "doc_num": "BR.112020019905.A2",
      "type": "docdb",
      "invention_title" : "Time machine",
      "date": "20210105",
      "abstract": "A machine to travel in the past and in the future",
      "applicant": "Emmmet INC.",
      "inventor_name" : "Emmett Brown",
      "ops_link" : "https://ops.abcd.com/doc/1234asd",
      "read_history" : "new"
    },
    {
      ...
    },
    ....
        {
        "userinfo": {
            "throttling-control": [
                [
                    "idle"
                ],
                [
                    "images",
                    "green:200"
                ],
                [
                    "inpadoc",
                    "green:60,"
                ],
                [
                    "other",
                    "green:1000,"
                ],
                [
                    "retrieval",
                    "green:200,"
                ],
                [
                    "search",
                    "green:30"
                ]
            ],
            "individualquotaperhour-used": "541368",
            "registeredquotaperweek-used": "1567113"
        }
    }
]

```
|read_history|Description|
|------------|-----------|
|new|It's the first time this doc is shown in the results|
|listed|This doc was already listed previously but not viewed|
|viewed|This doc has already been opened|

 ----------------
 # `GET` **/opendoc** : returns URL to OPS original doc

parameters:

|Name|Description|
|----|-----------|
|uid*|user id|
|doc_num|Document identification code|

responses:
|Code|Description|
|----|-----------|
|200|Ok|

responses content example:

```
[
  {
    "ops_link" : "https://ops.abcd.com/doc/1234asd"
  }
]

```