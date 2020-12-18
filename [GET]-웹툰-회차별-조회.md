## [GET] 회차별 조회
|메소드|경로|
|---|---|
|GET|/detail|

## Request Header
```
Content-Type: application/json
```

## Response Body
```json
{
    "status": 200,
    "success": true,
    "message": "get list success",
    "data": [
        {
            "thumbnailImageUrl": "https://github.com/client-server-seminar/clientXserver/blob/main/images/optimize.jpeg",
            "num": 1,
            "title": "제목"
        },
        {
            "thumbnailImageUrl": "https://github.com/client-server-seminar/clientXserver/blob/main/images/optimize.jpeg",
            "num": 2,
            "title": "제목"
        },
        {
            "thumbnailImageUrl": "https://github.com/client-server-seminar/clientXserver/blob/main/images/optimize.jpeg",
            "num": 3,
            "title": "제목"
        },
        {
            "thumbnailImageUrl": "https://github.com/client-server-seminar/clientXserver/blob/main/images/optimize.jpeg",
            "num": 4,
            "title": "제목"
        },
        {
            "thumbnailImageUrl": "https://github.com/client-server-seminar/clientXserver/blob/main/images/optimize.jpeg",
            "num": 5,
            "title": "제목"
        },
        {
            "thumbnailImageUrl": "https://github.com/client-server-seminar/clientXserver/blob/main/images/optimize.jpeg",
            "num": 6,
            "title": "제목"
        }
    ]
}
```