
# Authorization
We use an external identity provider -currently Auth0- who provides the Access token that must be provided in any request's Header using the "Authorization" key. 

You may want to add the "Accept" key to specify wich data type you are allowed to accept in the response: 

            Accept : 'application/json, application/pdf, application/jpeg, application/gif'

 ----------------
 # `GET` **/userprofile** : returns user's relevant data to prepare the search page
 version: 2

parameters: ---

responses:
|Code|Description|
|----|-----------|
|200|Ok|
|400|Userid not valid|

 responses example:
 ```
[
    {
        "searchvalues": {
            "applicants": [
                {
                    "id": "1",
                    "name": "JOHNNY"
                },
                {
                    "id": "2",
                    "name": "GEPPO"
                },
               ...
            ],
            "tecareas": [
                {
                    "id": "1",
                    "name": "Flying Cars"
                },
                {
                    "id": "2",
                    "name": "Motus perpetuus"
                },
                ...
            ]
        },
        "userinfo":{
            "displayname": "acme",
            "logopath": 'https://core.windows.net/quaestio/logo_default'
        },
        "bmfolders": [
            {
                "id": "1",
                "name": "Miei preferiti 1",
                "scope": "private"
            },
            {   "id": "2",
                "name": "Preferiti condivisi con organizzazione",
                "scope": "org"    
            }
        ] 
    }
]
```
<a name="search"></a> 
 # `GET` **/search** : search patent documents
version: 2

parameters:

|Name|Description|
|----|-----------|
|pa*|patent's applicant id|
|tecarea|patent tech area id|
|pdfrom|starting date. Date format must match YYYYMMDD|
|pdto|ending date. Format as above|
|doc_num**|publication number|


\* must be present, others are optional.

\** if pn is present, all other parameters are ignored 

responses:
|Code|Description|
|----|-----------|
|200|Ok|
|400|Parameters are invalid or missing|



responses content example:

```
[
    {
      "abstract": "A machine to travel in the past and in the future",
      "applicant": "Emmmet INC.",
      "bookmark": true,
      "bmfolderid": "247552AE-5CF5-415D-8C69-2C69685CDBC6",
      "notes": "This is a personal note."
      "country": 'DE',
      "date": '20230602',
      "doc_num": "BR.112020019905.A2",
      "familyid": "8256708",
      "invention_title" : "Time machine",
      "inventor_name" : "Emmett Brown",
      "ops_link" : "https://ops.abcd.com/doc/1234asd",
      "read_history" : "new",
      "type": "docdb",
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
    },
    {
        "resultsinfo": {
            "total_count" : "631",
            "range": {
                "begin": 1,
                "end": 12
            }
        } 
    }
]

```
|read_history|Description|
|------------|-----------|
|new|It's the first time this doc is shown in the results|
|listed|This doc was already listed previously but not viewed|
|viewed|This doc has already been opened|

|bookmark|Description|
|------------|-----------|
|0|No bookmark|
|>0|Bookmark id|


----------------
 # `GET` **/opendoc** : returns URL to OPS original doc and list of available images (drawings)
version: 2

parameters:

|Name|Description|
|----|-----------|
|doc_num|Document identification code|

responses:
|Code|Description|
|----|-----------|
|200|Ok|

responses content example:

```
[
  {
    "ops_link" : "https://worldwide.espacenet.com/patent/search/family/85988853/publication/WO2023064419A1?q=pn%3DWO2023064419A1",
    "images_links" : [
        {
            "desc": "FullDocument",
            "nofpages": "62",
            "format": "pdf",
            "link": "published-data/images/WO/2023064419/A1/fullimage"
        },
        {
            "desc": "Drawing",
            "nofpages": "6",
            "format": "pdf",
            "link": "published-data/images/WO/2023064419/A1/thumbnail"
        },
        {
            "desc": "FirstPageClipping",
            "nofpages": "1",
            "format": "png",
            "link": "published-data/images/WO/2023064419/PA/firstpage"
        }
        ...
    ],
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
        "individualquotaperhour-used": "278556",
        "registeredquotaperweek-used": "6195630"
     }
  }
]

```
 ----------------
 # `GET` **/firstpageClipping** : returns the modal image
version: 2

parameters:

|Name|Description|
|----|-----------|
|fpcImage* |link to the image as it was provided by the _opendoc_ API. `i.e.: published-data/images/WO/2023064419/PA/firstpage` |
|fpcImageFormat*|format of the image : png, jpg, pdf, tiff. Should match the format specified by the response of _opendoc_

responses:
|Code|Description|
|----|-----------|
|200|Ok|

response: a **binary stream** of data containing the image data.

----------------
 # `PATCH` **/bookmark** : bookmark the document
version: 2

parameters:

|Name|Description|
|----|-----------|
|doc_num|Document identification code|
|bookmark|Pass a bmfolderid to set the bookmark to a specific category. You can get the list of bmfolders from the /userprofile API. The bmfolder ids are of type _UNIQUEIDENTIFIER_, but you can set this value to 0 to remove the bookmark.

responses:
|Code|Description|
|----|-----------|
|200|Ok|
----------------
 # `GET` **/searchbookmark** : returns a list of results as the search method, but taken from user's bookmarks
version: 2

parameters:
* If you wish to retrieve _all user's bookmarked documents_, just avoid specifying any parameters.
* If you want to run a search, this method supports pdfrom, pdto and doc_num parameters (see [/search](#search))

responses:
|Code|Description|
|----|-----------|
|200|Ok|
|400|Parameters are invalid or missing|

responses content example:
see [/search](#search)

----------------
 # `PATCH` **/notes** : modify the personal notes value
version: 2

parameters:

|Name|Description|
|----|-----------|
|doc_num|Document identification code|
|notes|note content. To remove a note just set this value to ""|


responses:
|Code|Description|
|----|-----------|
|200|Ok|
|400|Parameters are invalid or missing|

----------------
 # `POST` **/bmfolder** : 
version: 2

parameters:

|Name|Description|
|----|-----------|
|id|Bookmark folder id. Note: you can't update or delete a default bmfolder. Default bmfolder Id always starts with 00000000- |
|name|If set to "" deletes the bm folder. Any other value sets the folder name if the bm folder id exists. If bmfolder id is not passed, a new bmfolder is created. |


responses:
- Delete:
```
{
    "action": "DELETE",
    "bmfolderid": "5208A6B6-D1F9-4BD7-9056-91D104810F01"
}
```
- Update:
```
{
    "action": "UPDATE",
    "bmfolderid": "5208A6B6-D1F9-4BD7-9056-91D104810F01"
}
```
- Insert:
```
{
    "action": "INSERT",
    "bmfolderid": "5208A6B6-D1F9-4BD7-9056-91D104810F01"
}
```
|Code|Description|
|----|-----------|
|200|Ok|
|400|Parameters are invalid or missing|
|403|can't modify or delete default bookmark folder 00000000-....
----------------
 # `PATCH` **/changepassword** : 
version: 2

body: 
```
{
    "oldpassword": "theoldpassword",
    "newpassword": "thenewpassword"
}
```

|Name|Description|
|----|-----------|
|oldpassword|the old password|
|newpassword|the new password*|

*\*The new password should meet Auth0 "Good" level criteria for password strength that is:*

*at least 8 characters including at least 3 of the following 4 types of characters:*

- *a lower-case letter*
- *an upper-case letter*
- *a number*
- *a special character (such as !@#$%^&*)


responses:
|Code|Description|
|----|-----------|
|200|Ok|
|400| PasswordStrenghtError|
|403| Wrong email or password| 

