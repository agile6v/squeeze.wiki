# Introduction
<img src="https://github.com/agile6v/squeeze/blob/master/squeeze.jpg" width="60%" height="50%">

# API
<a name='top'></a>

* [/api/create](#/api/create)    
* [/api/delete](#/api/delete)
* [/api/search](#/api/search)
* [/api/list](#/api/list)
* [/api/start](#/api/start)
* [/api/stop](#/api/stop)

<a name='/api/create'></a>
## /api/create
URL: `http://apiserver/api/create`     
Method: `POST`    
Description:     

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

**Success**
```
{
    "data":null,
    "error":""
}
```
**Failure**
```

{
    "data":null,
    "error":"error message"
}
```

[Back to TOC](#top)

<a name='/api/delete'></a>
## /api/delete
URL: `http://apiserver/api/delete`     
Method: `POST`    
Description:     

### Request
```
{"ID": 10}
```

### Response
**Success**
```
{
    "data":null,
    "error":""
}
```
**Failure**
```

{
    "data":null,
    "error":"error message"
}
```

[Back to TOC](#top)

<a name='/api/search'></a>
## /api/search
URL: `http://apiserver/api/search`     
Method: `POST`    
Description:     

### Request
```
{"ID": 10}
```

### Response
**Success**
```
{
    "data":null,
    "error":""
}
```
**Failure**
```

{
    "data":null,
    "error":"error message"
}
```
[Back to TOC](#top)

<a name='/api/list'></a>
## /api/list
URL: `http://apiserver/api/list`     
Method: `GET`    
Description:     

### Request
```
NONE
```

### Response
```
{
    "data":[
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
    ],
    "error":""
}
```
[Back to TOC](#top)

<a name='/api/start'></a>
## /api/start
URL: `http://apiserver/api/start`     
Method: `POST`    
Description:     

### Request
```
{"ID": 10}
```

### Response
**Success**
```
{
    "data":null,
    "error":""
}
```
**Failure**
```

{
    "data":null,
    "error":"error message"
}
```
[Back to TOC](#top)

<a name='/api/stop'></a>
## /api/stop
URL: `http://apiserver/api/stop`     
Method: `POST`    
Description:     

### Request
```
{"ID": 10}
```

### Response
**Success**
```
{
    "data":null,
    "error":""
}
```
**Failure**
```

{
    "data":null,
    "error":"error message"
}
```
[Back to TOC](#top)

