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
    "userid" : 423
    "token" : "12345678qwerty",
    "reftoken" : "qwerty12345678"
  }
]
```
 # `GET` **/auth/refreshtoken** : refresh api token key using the refresh token

parameters:

|Name|Description|
|----|-----------|
|userid*|user id|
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
    "userid" : 423,
    "token" : "ssswww12345678"
  }
]
```
 # `GET` **/userprofile** : returns user's relevant data to prepare the search page

parameters:

|Name|Description|
|----|-----------|
|userid*|patent's applicant|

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
      "id" : 423,
      "user_display_name" : "Marty McFly",
      "quotawarning" : green
    },
    "pa_list" : [
      "Emmett Brown",
      "Einstein",
      "Archimede"
    ],
    "tecarea_list" : [
      {
        "id" : "534223",
        "name" : "Time travel machine"
      },
      { "id" : "54325",
        "name" : "Teletrasportation"
      },
      ...
    ]
  }
]

```
|read_history|Description|
|------------|-----------|
|new|It's the first time this doc is shown in the results|
|old|This doc was already listed previously but was never opened|
|oldopened|This doc has already been opened|

 # `GET` **/search** : search patent documents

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
    "userinfo" : {
      "id" : 423,
      "quotawarning" : green
    },
    "invention_title" : "Time machine",
    "doc_num" : "1234asd",
    "inventor_name" : "Emmett Brown",
    "date" : "25092020",
    "ops_link" : "https://ops.abcd.com/doc/1234asd",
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