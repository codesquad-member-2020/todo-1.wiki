# Todo Group1 API 문서

## 개요 

To Do Board에 카드의 추가, 삭제, 이동 시 요청되는 URL과 응답되는 결과를 표현한 API 문서

## 로그인 (POST)

Post http://13.124.169.123/api/login

Request (Body. JSON)


```
{
  "userId": "sunny",
  "password": "1234"
}
```

Response (Header, JSON) : 헤더 속 쿠키에 JWT 토큰이 담겨서 응답. 

```
HTTP/1.0 200 OK
Content-type: text/html
Set-Cookie: sunny_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiJzdW5ueSJ9.VFqpFXw1hHuQwXcL1FBB7PYYVe488miOCwJxhITbN0E
```

Response (Body, JSON) 

```
{"status" : 200,
 "jwt" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiJzdW5ueSJ9.VFqpFXw1hHuQwXcL1FBB7PYYVe488miOCwJxhITbN0E"
}
```

로그인 실패 시 Response(Body, JSON)

```
{
    "status": 401,
    "jwt": null
}
```

### 로그인 이후 리퀘스트 속 쿠키 

```
GET /api/columns HTTP/1.1
Host: 15.165.109.128
Cookie: sunny_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiJzdW5ueSJ9.VFqpFXw1hHuQwXcL1FBB7PYYVe488miOCwJxhITbN0E
```

## 유저 정보

GET http://13.124.169.123/api/userInfo

```
{
  "status": 200,
  "userId": "sunny",
  "imageUrl": "https://github.com/corykim0829/todo-1/blob/ios/feature/user-info-view/client-mobile/profileImages/sunny.png?raw=true",
  "message": "OK"
}
```

로그인 실패 시

```json
{
    "status": 401,
    "userId": null,
    "imageUrl": null,
    "message": "Unauthorized"
}
```



## 초기화면

GET http://13.124.169.123/api/columns

### 카드 데이터가 없을 때

```
{
   "status":200,
   "columns":[
      {
         "id":1,
         "columnName":"Todo",
         "cards":[

         ]
      },
      {
         "id":2,
         "columnName":"In Progress",
         "cards":[

         ]
      },
      {
         "id":3,
         "columnName":"Done",
         "cards":[

         ]
      }
   ]
}
```

### 카드 데이터가 있을 때 

```
{
"status" : 200,
"columns" : [
  {
    "id": 1,
    "columnName": "Todo",
    "cards": [
      {
        "id": 1,
        "userId": "sunny",
        "title": "아니",
        "contents": "배고프다",
        "device": "web",
      }
      ]
  },
  {
    "id": 2,
    "columnName": "In Progress",
    "cards": [
      
      ]
  },
  {
    "id": 3,
    "columnName": "Done",
    "cards": [
      
      ]
    }
  ]
}

```

<br />
여러개의 카드를 출력시 위에서 최근에 추가된 카드 순서대로 할 것.

<br />

## 추가 (POST)

Post http://13.124.169.123/api/columns/{id}/cards

request (Body. JSON)

```
{
  "userId": "sunny",
  "title": "회고",
  "contents": "행아웃 17:00",
  "device": "iOS"
}
```

response

```
{
 "status" : 200,
 "card": {
      "id" : 1,
      "userId": "sunny",
      "title": "회고",
      "contents": "행아웃 17:00",
      "device": "iOS"
  },
 "message": "OK"
}
```

DB저장 실패 시 response

```json
{
    "status": 204, 
    "card": null,
    "message": "Bad Request"
}
```

<br />

## 변경 (PUT)

Put http://13.124.169.123/api/columns/{id}/cards/{id}

앞에 id는 column의 id, 뒤에 id는 cards의 id
request (Body. JSON)

```
{
  "userId": "sunny",
  "title": "회고",
  "contents": "행아웃 안함",
  "device": "iOS"
}
```

response

```
{
 "status" : 200,
 "card": {
      "id" : 1,
      "userId": "sunny",
      "title": "회고",
      "contents": "행아웃 17:00",
      "device": "iOS"
  },
 "message": "OK"
}
```

DB저장 실패 시 response

```
{
    "status": 204, 
    "card": null,
    "message": "No Content"
}
```

<br />

## 삭제 (DELETE)

Delete http://13.124.169.123/api/columns/{id}/cards/{id}

reqeust

resonse 

```
성공 시 (ok)
{"status" : 200}

데이터 없을 경우 (no content) 
{"status" : 204}
```

> - 이동, 삭제 index 업데이트 백엔드에서 처리

<br />

## 이동 (Drag n Drop)

Patch http://13.124.169.123/api/columns/{id}/cards/{id}

> column id는 fromColumn의 id

request (Body. JSON)

```
{
  "toColumn": 2,
  "toRow": 3
}
```

```
성공 시 (ok)
{
 "status" : 200,
 "card": {
      "id" : 1,
      "userId": "sunny",
      "title": "회고",
      "contents": "행아웃 17:00",
      "device": "iOS"
  },
 "message": "OK"
}
```

> - toRow 시작 0부터.

DB저장 실패 시 response

```
{
    "status": 204, 
    "card": null,
    "message": "Not Json"
}
```

<br />

## activity (GET)

http://13.124.169.123/api/activity

response

```json
{
    "status": 200,
    "activities": [
        {
            "id": 21,
            "userId": "sunny",
            "profileUrl": "https://github.com/corykim0829/todo-1/blob/ios/feature/user-info-view/client-mobile/profileImages/sunny.png?raw=true",
            "action": "remove",
            "title": "해물파전 2",
            "fromColumn": "1",
            "toColumn": "1",
            "actionTime": "2020-04-17 00:16:00.0"
        },
        {
            "id": 18,
            "userId": "sunny",
            "profileUrl": "https://github.com/corykim0829/todo-1/blob/ios/feature/user-info-view/client-mobile/profileImages/sunny.png?raw=true",
            "action": "add",
            "title": "Daily scrum",
            "fromColumn": "1",
            "toColumn": "1",
            "actionTime": "2020-04-17 00:15:00.0"
        },
...
        {
            "id": 1,
            "userId": "sunny",
            "profileUrl": "https://github.com/corykim0829/todo-1/blob/ios/feature/user-info-view/client-mobile/profileImages/sunny.png?raw=true",
            "action": "add",
            "title": "해물파전",
            "fromColumn": "To Do",
            "toColumn": "To Do",
            "actionTime": "2020-04-16 23:47:00.0"
        }
    ],
    "message": "OK"
}
```



실패 시 

```json
{
    "status": 204, 
    "activities": null,
    "message": "Unauthorized"
}
```


## Data information 

| 속성 | 내용             |
| ---- | ---------------- |
| id   | Card의 고유한 키 |

|columnName|Card의 상태
|title|Card의 제목 및 내용, (FE에서 요청시 contents 역할)|
|contents|Card의 내용|
|device|사용자가 Card 작성할 때 사용한 장치|
|fromColumn|Card가 이동할 때 기존 컬럼|
|toColumn|Card가 이동되는 컬럼|
|toRow|Card가 이동될 때 변경되는 컬럼 내 순서|