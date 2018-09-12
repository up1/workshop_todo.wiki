## Endpoint
* GET /api/todo

## Request


## Response

### Success  (HTTP code = 200)
```
[
    {
        "id": 1,
        "message": "ซื้อข้าว",
        "created_at": <timestamp>
    },
    {
        "id": 2,
        "message": "Sleep",
        "created_at": <timestamp>
    }
]
```

### Failure  
* (HTTP code = 500)  System down 