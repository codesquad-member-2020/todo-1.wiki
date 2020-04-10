
# Todo Group1 API 문서

## 개요 
To Do Board에 카드의 추가, 삭제, 이동 시 요청되는 URL과 응답되는 결과를 표현한 API 문서

## 로그인 (POST)
Post http://15.165.109.128/api/login

Request (Body. JSON)


```
{
  "id": "sunny",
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
{"status" : 200}
```

### 로그인 이후 리퀘스트 속 쿠키 
```
GET /api/columns HTTP/1.1
Host: 15.165.109.128
Cookie: sunny_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiJzdW5ueSJ9.VFqpFXw1hHuQwXcL1FBB7PYYVe488miOCwJxhITbN0E
```

## 초기화면
GET http://15.165.109.128/api/columns
### 카드 데이터가 없을 때 
```
{
   "status":200,
   "columns":[
      {
         "id":1,
         "columnName":"Todo",
         "section":0,
         "cards":[

         ]
      },
      {
         "id":2,
         "columnName":"In Progress",
         "section":1,
         "cards":[

         ]
      },
      {
         "id":3,
         "columnName":"Done",
         "section":2,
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
    "section": 0,
    "cards": [
      {
        "id": 1,
        "userId": "1",
        "title": "아니",
        "contents": "배고프다",
        "device": "web",
        "row": 1
      }
      ]
  },
  {
    "id": 2,
    "columnName": "In Progress",
    "section": 1,
    "cards": [
      
      ]
  },
  {
    "id": 3,
    "columnName": "Done",
    "section": 2,
    "cards": [
      
      ]
    }
  ]
}

```
cards의 user_id는 user의 id값 (int)
<br />
여러개의 카드를 출력시 위에서 최근에 추가된 카드 순서대로 할 것.

<br />

## 추가 (POST)

Post http://15.165.109.128/api/card

request (Body. JSON)

```
{
  "id": "1",
  "column": 1,
  "title": "회고",
  "contents": "행아웃 17:00"
  "device": "iOS",
  "row": 1
}
```

response

```
{"status" : 200}
```

<br />

## 변경 (PUT)

Put http://15.165.109.128/api/card/1

request (Body. JSON)

```
{
  "id": 12,
  "column": 1,
  "title": "회고",
  "contents": "행아웃 17:00"
  "device": "iOS",
  "row": 1
}
```

response

```
{"status" : 200}
```

<br />

## 삭제 (DELETE)

Delete http://15.165.109.128/api/card/1

reqeust 

```
{
  "id": 1
}
```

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

Patch http://15.165.109.128/api/card/1

request (Body. JSON)

```
{
  "id": 1
  "fromColumn": 1
  "toColumn": 2
  "toRow": 3
}
```

```
성공 시 (ok)
{"status" : 200}
```
> - index 시작 1부터.

<br />


## Data information 

|속성|내용|
|------|---|
|id|Card의 고유한 키|
|columnName|Card의 상태 ex) "todo" = 1, "InProgress" = 2, "Done" = 3|
|section|column의 순서|
|title|Card의 제목 및 내용, (FE에서 요청시 contents 역할)|
|contents|Card의 내용|
|device|사용자가 Card 작성할 때 사용한 장치|
|row|Column 내 Card의 순서|
|fromColumn|Card가 이동할 때 기존 컬럼|
|toColumn|Card가 이동되는 컬럼|
|torow|Card가 이동될 때 변경되는 컬럼 내 순서|
