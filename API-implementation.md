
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
        }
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
|pn**|publication number|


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
|bookmark|1 set bookmark, 0 removes bookmark

responses:
|Code|Description|
|----|-----------|
|200|Ok|
----------------
 # `GET` **/searchbookmark** (work in progress) : returns a list of results as the search method, but taken from user's bookmarks
version: 2

parameters:
* If you wish to retrieve _all user's bookmarked documents_, just avoid specifying any parameters.
* ~~If you want to run a search, this method supports the same parameters as the [/search](#search)~~

responses:
|Code|Description|
|----|-----------|
|200|Ok|
|400|Parameters are invalid or missing|

responses content example:
see [/search](#search)