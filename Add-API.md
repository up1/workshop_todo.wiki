## Endpoint
* POST /api/todo

## Request
```
{
   "message": "ซื้อข้าว"
}
```

## Response

### Success  (HTTP code = 200)
```
{
   "id": 1,
   "message": "ซื้อข้าว",
   "created_at": <timestamp>
}
```

### Failure  
* (HTTP code = 422) ไม่สามารถเพิ่มได้