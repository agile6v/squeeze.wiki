<a name='top'></a>

* [/api/create](#/api/create)    
* [/api/delete](#serveraddiso)
* [/api/search](#serveraddiso)
* [/api/list](#serveraddiso)
* [/api/start](#serveraddiso)
* [/api/stop](#serveraddiso)

<a name='/api/create'></a>
# /api/create
URL: `http://squeeze.domain/api/create`     
Method: `POST`

### Request
```
{
    "Protocol": "HTTP",
    "Data": {
        "URL":              "http://127.0.0.1:8080",
        "Requests":         0,
        "Method":           "GET",
        "Concurrency":      5,
        "Timeout":          30,
        "Duration":         10,
        "ContentType":      "text/plain",
        "MaxResults":       1000000,
        "DisableKeepAlive": true
    }
}

```

### Response
```
[
    {
        "Id":1,
        "Status":0,
        "Result":0,
        "Request":"{ "Protocol": "HTTP", "Data": { "URL": "http://127.0.0.1:8080", "Requests": 0, "Method": "GET", "Concurrency": 5, "Timeout": 30, "Duration": 10, "ContentType": "text/plain", "MaxResults": 1000000, "DisableKeepAlive": true }}",
        "Response":"",
        "CreatedAt":"2019-03-01T17:32:40+08:00",
        "UpdatedAt":"2019-03-01T17:32:40+08:00"
    },
    {
        "Id":2,
        "Status":0,
        "Result":0,
        "Request":"{ "Protocol": "HTTP", "Data": { "URL": "http://127.0.0.1:8080", "Requests": 0, "Method": "GET", "Concurrency": 5, "Timeout": 30, "Duration": 10, "ContentType": "text/plain", "MaxResults": 1000000, "DisableKeepAlive": true }}",
        "Response":"",
        "CreatedAt":"2019-03-01T18:10:40+08:00",
        "UpdatedAt":"2019-03-01T18:10:40+08:00"
    }
]
```
[Back to TOC](#top)