### URL: https://nodejsappgetir.azurewebsites.net/api/caseStudy/filter

### Request Payload, Sample:
`{
    "startDate": "2015-01-01",
    "endDate": "2015-01-03",
    "minCount": 0,
    "maxCount": 2000
}`

* All fields are mandatory
* startDate, endDate has to be in YYYY-MM-DD format
* minCount, maxCount are integers values

### Sample output
`{
    "code": 200,
    "msg": "Success",
    "records": [
        {
            "key": "5ee215d5e07f053f990cf19a",
            "createdAt": "2015-01-02T21:02:42.536Z",
            "totalCount": 164
        },
        {
            "key": "5ee215d5e07f053f990cf234",
            "createdAt": "2015-01-02T14:24:03.408Z",
            "totalCount": 85
        },
        {
            "key": "5ee21588e07f053f990cec4d",
            "createdAt": "2015-01-01T17:50:42.596Z",
            "totalCount": 1724
        }
    ]
}`