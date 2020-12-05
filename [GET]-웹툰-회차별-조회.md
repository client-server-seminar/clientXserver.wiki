## [GET] 회차별 조회
|메소드|경로|
|---|---|
|GET|/detail/:webtoonIdx|

## Request Header
```
Content-Type: application/json
```

## Response Body
```json
{
    "status": 200,
    "success": true,
    "message": "회차별 조회 성공.",
    "data": [
      {
        "thumbnail": "http://imageURI",
        "episodeNum": 1,
        "title": "제목1",
        "rate": 9.5,
        "updatedAt": "2020.10.23"
      },
      {
        "thumbnail": "http://imageURI",
        "episodeNum": 2,
        "title": "제목2",
        "rate": 9.0,
        "updatedAt": "2020.10.25"
      },
    ]
}
```