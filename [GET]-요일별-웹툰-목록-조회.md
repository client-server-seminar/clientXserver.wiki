## [GET] 웹툰 목록 조회
|메소드|경로|
|---|---|
|GET|/main/list|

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
    "message": "get list success",
    "data": {
        "image": "https://github.com/client-server-seminar/clientxserver/blob/main/images/optimize.jpeg",
        "title": "대제목",
        "subtitle": "소제목",
      }
}
```
#### 실패
```json
{
    "status": 500,
    "success": false,
    "message": "get list fail"
}
```