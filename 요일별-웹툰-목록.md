## [GET] 요일별 웹툰 목록 조회
|메소드|경로|
|---|---|
|GET|/main/:day|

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
    "message": "요일별 웹툰 목록 조회 성공",
    "data": [
      {
        "thumbnail": "http://imageURI",
        "title": "제목1",
        "subtitle": "소제목1",
      },
      {
        "thumbnail": "http://imageURI",
        "title": "제목2",
        "subtitle": "소제목2",
      },
    ]
}
```
#### 실패
```json
{
    "status": 500,
    "success": false,
    "message": "요일 별 웹툰 목록 조회 실패"
}
```