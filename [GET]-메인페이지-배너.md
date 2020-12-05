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
    "message": "배너 조회 성공",
    "data": [
      {
        "thumbnail": "http://imageURI",
        "title": "제목",
        "author": "작가이름",
      },
    ]
}
```
#### 실패
```json
{
    "status": 500,
    "success": false,
    "message": "배너 조회 실패"
}
```