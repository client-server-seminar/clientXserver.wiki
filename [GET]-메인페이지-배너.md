## [GET] 메인페이지 배너
|메소드|경로|
|---|---|
|GET|/main/top|

## Request Header
```
Content-Type: application/json
```

## Response Body
#### 성공
```json
{
    "status": 200,
    "success": true,
    "message": "get top success",
    "data": {
        "thumbnail": "https://github.com/client-server-seminar/clientxserver/blob/main/images/optimize.jpeg",
        "title": "포커페이스 진",
        "author": "장미나",
      }
}
```
#### 실패
```json
{
    "status": 500,
    "success": false,
    "message": "get top fail"
}
```