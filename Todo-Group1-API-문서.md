# Todo Group1 API 문서

## 개요 
To Do Board에 카드의 추가, 삭제, 이동 시 요청되는 URL과 응답되는 결과를 표현한 API 문서

## 로그인 (POST)
Post http://15.165.109.128/api/login

Request (Body. JSON)


```
{
  "id": "reese123",
  "password": "pw111"
}
```

## 초기화면
GET http://15.165.109.128/api/columns
### 카드 데이터가 없을 때 
```
[
  {
    "id": 1,
    "columnName": "Todo",
    "section": 0,
    "cards": [
      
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
```


### 카드 데이터가 있을 때 
```
[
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
```
cards의 user_id는 user의 id값 (int)
<br />
여러개의 카드를 출력시 위에서 최근에 추가된 카드 순서대로 할 것.

> - server -> client JWT 전달 방식 추후 추가 예정

<br />

## 추가 (POST)

Post http://15.165.109.128/api/columns/1/cards
- FE 개발자도 title에 정보 입력해서 전달하는 걸로

request (Body. JSON)

```
{
  "id": "1",
  "column": "todo",
  "title": "회고",
  "contents": "행아웃 17:00"
  "device": "iOS",
  "row": 1
}
```

response

```
HTTP/1.1 200 OK
```

<br />

## 변경 (PUT)

Put http://15.165.109.128/api/columns/1/cards/1

request (Body. JSON)

```
{
  "id": 12,
  "column": "todo",
  "title": "회고",
  "contents": "행아웃 17:00"
  "device": "iOS",
  "row": 1
}
```

response

```
HTTP/1.1 200 OK
```

<br />

## 삭제 (DELETE)

Delete http://15.165.109.128/api/columns/1/cards/1

reqeust 

```
{
  "id": 13
}
```

resonse 

```
HTTP/1.1 200 OK
```



> - 이동, 삭제 index 업데이트 백엔드에서 처리

<br />

## 이동 (Drag n Drop)

Patch http://15.165.109.128/api/columns/2/cards/1

request (Body. JSON)

```
{
  "id": 1
  "fromColumn": "toDo"
  "toColumn": "done"
  "toRow": 3
}
```
> - index 시작 1부터.

<br />


## Data information 

|속성|내용|
|------|---|
|id|Card의 고유한 키|
|columnName|Card의 상태 ex) "todo", "InProgress"|
|section|column의 순서|
|title|Card의 제목 및 내용, (FE에서 요청시 contents 역할)|
|contents|Card의 내용|
|device|사용자가 Card 작성할 때 사용한 장치|
|row|Column 내 Card의 순서|
|fromColumn|Card가 이동할 때 기존 컬럼|
|toColumn|Card가 이동되는 컬럼|
|torow|Card가 이동될 때 변경되는 컬럼 내 순서|
