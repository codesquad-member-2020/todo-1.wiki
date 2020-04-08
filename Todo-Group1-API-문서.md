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

Response

### 카드 데이터가 없을 때 
```
{
    "columns": [
    {
        "columnName": "todo",
        "id": 1,
        "index" : 0,
        "cards": [
        ]
    },
    {
        "columnName": "in progress",
        "id": 2,
        "index" : 1,
        "cards": [
        ]
    }
  ]
}
```


### 카드 데이터가 있을 때 
```
{
    "columns": [
    {
        "columnName": "todo",
        "id": 1,
        "index" : 0,
        "cards": [
            {
                "id": "1",
                "title": "hi",
                "contents": "hey you",
                "userid": "sunny",
                "device": "web",
                "index": 1
            },
            {
                "id": "2",
                "title": "no",
                "contents": "hate you",
                "userid": "honux",
                "device": "web",
                "index": 2
            }
        ]
    },
    {
        "columnName": "in progress",
        "id": 2,
        "index" : 1,
        "cards": [
            {
                "id": "1",
                "title": "hi",
                "contents": "hey you",
                "userid": "sunny",
                "device": "web",
                "index": 1
            },
            {
                "id": "2",
                "title": "no",
                "contents": "hate you",
                "userid": "honux",
                "device": "web",
                "index": 2
            }
        ]
    }
  ]
}
```

> - server -> client JWT 전달 방식 추후 추가 예정

<br />

## 추가 (POST)

Post http://15.165.109.128/api/card/1
- FE 개발자도 title에 정보 입력해서 전달하는 걸로

request (Body. JSON)

```
{
  "id": "1",
  "column": "todo",
  "title": "회고",
  "contents": "행아웃 17:00"
  "device": "iOS",
  "index": 1
}
```

response

```
HTTP/1.1 200 OK
```

<br />

## 변경 (PUT)

Put http://15.165.109.128/api/card/1

request (Body. JSON)

```
{
  "id": 12,
  "column": "todo",
  "title": "회고",
  "contents": "행아웃 17:00"
  "device": "iOS",
  "index": 1
}
```

response

```
HTTP/1.1 200 OK
```

<br />

## 삭제 (DELETE)

Delete http://15.165.109.128/api/card/1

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

Put http://15.165.109.128/api/card/move/1

request (Body. JSON)

```
{
  "id": 1
  "fromColumn": "toDo"
  "toColumn": "done"
  "toIndex": 3
}
```
> - index 시작 1부터.

<br />


## Data information 

|속성|내용|
|------|---|
|id|Card의 고유한 키|
|column|Card의 상태 ex) "todo", "InProgress"|
|title|Card의 제목 및 내용, (FE에서 요청시 contents 역할)|
|contents|Card의 내용|
|device|사용자가 Card 작성할 때 사용한 장치|
|index|Column 내 Card의 순서|
|fromColumn|Card가 이동할 때 기존 컬럼|
|toColumn|Card가 이동되는 컬럼|
|toIndex|Card가 이동될 때 변경되는 컬럼 내 순서|
