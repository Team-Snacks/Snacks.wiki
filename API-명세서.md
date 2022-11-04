## Auth

### POST /auth
회원가입

#### Request Body

```js
{
    "email": "string",
    "password": "string"
}
```

#### Response

##### 200 회원가입 성공

##### 400 회원가입 실패

1. 잘못된 값 (null or 빈문자열)
2. email 중복
<br>

### GET /auth/login
로그인

#### Request Body

```js
{
    "email": "string",
    "password": "string"
}
```

#### Response

##### 200 로그인 성공

##### 400 로그인 실패

1. 잘못된 값 (null or 빈문자열)
2. 없는 email
3. password 불일치
<br>

## User

### GET /user/widgets

#### 설명

유저가 사용중인 위젯 정보들 서버로부터 다운로드. (uuid는 jwt토큰 통해 얻어옴)

#### Response

##### 200 다운로드 성공

```js
[
    {
        "name": "widget1",
        "uuid": "userWidget의 uuid"
        "x": 0,
        "y": 0,
        "w": 1,
        "h": 1,
        "data": {
            "content": string
        }
    },
    {
        "name": "widget2",
        "uuid" : "userWidget의 uuid",
        "x": 0,
        "y": 0,
        "w": 2,
        "h": 2,
        "data": {
            "content": string
        }
    }
]
```

##### 400 다운로드 실패
1. 잘못된 uuid
<br>

### POST /user/widgets/{id}

#### 설명

유저의 해당 위젯에 대한 정보를 서버로 업로드

#### Request Body

```js
//ex) 메모
{
    "uuid" : "userWidget의 uuid",
    "data": {
        "title" : string,
        "content": string
    }
}
```

#### Response

##### 200 업로드 성공

##### 400 업로드 실패
1. 잘못된 uuid
<br>

## Widget

### EVENT: add-widget

#### 설명

마켓에서 대시보드로 위젯 추가

send

```js
{
    "name": "위젯명",
    "x": 0,
    "y": 0,
    "w": 1,
    "h": 1
}
```

receive

```js
{
    "status": 200,
    "uuid": "userWidget의 uuid",
}
```
<br>

### GET /widget

마켓? 스토어? 위젯저장소?에 등록되어있는 위젯 정보를 조회

#### Request Body

없음.

#### Response

##### 200 조회 성공

```js
[
    {
        "name" : "위젯명"
        "description" : "위젯 설명"
        "image" : "위젯 이미지"
    },
]
```

##### 400 조회 실패
<br>

### EVENT: delete-widget

send

```js
{
    "uuid": "위젯 고유 id",
}
```

receive

```js
{
"status": 200
}
```
<br>

### EVENT: widget-data-update

send
```js
{
    "uuid": 200,
    "data" : "json-string"//아래 widget data 참조
}
```

receive
```js
{
    "uuid": 200,
    "data" : "json-string"//아래 widget data 참조
}
```
<br>

## Widget data

### 메모

```js
"data": {
    "content" : string
}
```

### 북마크
```js
"data": [
    {
        "emoji" : "⭐️",
        "title" : "string",
        "link" : "string"
    },
    {
        "emoji" : "⭐️",
        "title" : "string",
        "link" : "string"
    },
]
```