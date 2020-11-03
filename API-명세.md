# API 명세

# 로그인

### REQUEST

###### URL

```
GET /api/user/login/github
```

###### Parameter

| Name     | Type   | Description     | Required |
| -------- | ------ | --------------- | -------- |
| email    | STRING | 사용자 이메일   | O        |
| password | STRING | 사용자 비밀번호 | O        |

```json=
{
  "email": "사용자 이메일",
  "password": "사용자 비밀번호"
}
```

### RESPONSE

###### Key

| Name         | Type   | Description              |
| ------------ | ------ | ------------------------ |
| token_type   | STRING | 토큰 타입, bearer로 고정 |
| access_token | STRING | 사용자 액세스 토큰 값    |

```json=
{
  "token_type": "bearer",
  "access_token": "token"
}
```

---

# 이슈

### 목록 조회

#### REQUEST

##### URL

```
GET /api/issue
```

#### RESPONSE

###### Key

| Name           | Type    | Description          |
| -------------- | ------- | -------------------- |
| issueId        | INTEGER | 이슈 아이디          |
| title          | STRING  | 이슈 제목            |
| assigned       | STRING  | 담당자               |
| time           | STRING  | 이슈 생성 시간       |
| status         | BOOLEAN | 이슈 상태            |
| milestoneTitle | STRING  | 이슈의 마일스톤 이름 |

```json=
{
    [
        {
            "issueId": 0,
            "title": "이슈의 제목",
            "assigned": "담당자",
            "time": "2020-10-28 00:00:00",
            "status": true,
            "milestoneTitle": "이슈의 마일스톤 이름"
        },
    ]
}
```

### 조회

#### REQUEST

##### URL

```
GET /api/issue/:id
```

#### RESPONSE

###### Key

| Name           | Type    | Description          |
| -------------- | ------- | -------------------- |
| issueId        | INTEGER | 이슈 아이디          |
| title          | STRING  | 이슈 제목            |
| assigned       | STRING  | 담당자               |
| time           | STRING  | 이슈 생성 시간       |
| status         | BOOLEAN | 이슈 상태            |
| milestoneTitle | STRING  | 이슈의 마일스톤 이름 |
| content        | STRING  | 이슈의 내용          |

```json=
{
    {
        "issueId": 0,
        "title": "이슈의 제목",
        "assigned": "담당자",
        "time": "2020-10-28 00:00:00",
        "status": true,
        "milestoneTitle": "이슈의 마일스톤 이름",
        "content": "이슈의 내용"
    }
}
```

### 생성

#### REQUEST

##### URL

```
POST /api/issue
```

##### Parameter

| Name       | Type   | Description   | Required |
| ---------- | ------ | ------------- | :------: |
| issueTitle | STRING | 이슈 제목     |    O     |
| content    | STRING | 이슈 내용     |    X     |
| assignees  | STRING | 이슈 담당자   |    X     |
| label      | STRING | 이슈 레이블   |    X     |
| milestone  | STRING | 이슈 마일스톤 |    X     |

#### RESPONSE

###### Key

| Name   | Type    | Description        |
| ------ | ------- | ------------------ |
| status | INTEGER | 성공 200, 실패 400 |

```json=
SUCCESS { "code" : 200, "message" : "Success" }
FAIL { "code" : 400, "message" : error.message }
```

### 수정

#### REQUEST

##### URL

```
UPDATE /api/issue
```

##### Parameter

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |


#### RESPONSE

### 삭제

#### REQUEST

##### URL

```
DELETE /api/issue/:id
```

#### RESPONSE

###### Key

| Name   | Type    | Description        |
| ------ | ------- | ------------------ |
| status | INTEGER | 성공 200, 실패 400 |

```json=
SUCCESS { "code" : 200, "message" : "Success" }
FAIL { "code" : 400, "message" : error.message }
```

---

# 레이블

### 조회

#### REQUEST

##### URL

```
GET /api/label
```

#### RESPONSE

###### Key

| Name        | Type   | Description |
| ----------- | ------ | ----------- |
| labelName   | STRING | 레이블 이름 |
| color       | STRING | 레이블 색깔 |
| description | STRING | 레이블 설명 |

```json=
{
    [
        {
            "labelName": "레이블 이름",
            "color": "레이블 색깔 ex.#ffffff",
            "description": "레이블 설명"
        },
    ]
}
```

### 생성

#### REQUEST

##### URL

```
POST /api/label
```

##### Parameter

| Name        | Type   | Description | Required |
| ----------- | ------ | ----------- | :------: |
| labelName   | STRING | 레이블 이름 |    O     |
| color       | STRING | 레이블 색깔 |    O     |
| description | STRING | 레이블 설명 |    X     |

```json=
{
  "labelName": "레이블 이름",
  "color": "레이블 색깔 ex.#ffffff",
  "description": "레이블 설명"
}
```

#### RESPONSE

###### Key

| Name   | Type    | Description        |
| ------ | ------- | ------------------ |
| status | INTEGER | 성공 200, 실패 400 |

```json=
SUCCESS { "code" : 200, "message" : "Success" }
FAIL { "code" : 400, "message" : error.message }
```

### 수정

#### REQUEST

##### URL

```
UPDATE /api/label
```

##### Parameter

| Name        | Type   | Description | Required |
| ----------- | ------ | ----------- | :------: |
| labelName   | STRING | 레이블 이름 |    O     |
| color       | STRING | 레이블 색깔 |    O     |
| description | STRING | 레이블 설명 |    X     |

```json=
{
  "labelName": "레이블 이름",
  "color": "레이블 색깔 ex.#ffffff",
  "description": "레이블 설명"
}
```

#### RESPONSE

###### Key

| Name   | Type    | Description        |
| ------ | ------- | ------------------ |
| status | INTEGER | 성공 200, 실패 400 |

```json=
SUCCESS { "code" : 200, "message" : "Success" }
FAIL { "code" : 400, "message" : error.message }
```

### 삭제

#### REQUEST

##### URL

```
DELETE /api/label
```

##### Parameter

| Name      | Type   | Description | Required |
| --------- | ------ | ----------- | :------: |
| labelName | STRING | 레이블 이름 |    O     |

```json=
{
  "labelName": "레이블 이름"
}
```

#### RESPONSE

###### Key

| Name   | Type    | Description        |
| ------ | ------- | ------------------ |
| status | INTEGER | 성공 200, 실패 400 |

```json=
SUCCESS { "code" : 200, "message" : "Success" }
FAIL { "code" : 400, "message" : error.message }
```

---

# 마일스톤

### 목록 조회

#### REQUEST

##### URL

```
GET /api/milestone
```

#### RESPONSE

###### Key

| Name           | Type   | Description     |
| -------------- | ------ | --------------- |
| title          | STRING | 마일스톤 제목   |
| dueDate        | STRING | 마일스톤 완료일 |

```json=
{
    [
        {
            "title": "마일스톤 제목",
            "dueDate": "마일스톤 완료일",
        },
    ]
}

```

### 상세 목록 조회

#### REQUEST

##### URL

```
GET /api/milestone/detail
```

#### RESPONSE

###### Key

| Name           | Type    | Description        |
| -------------- | ------- | ------------------ |
| title          | STRING  | 마일스톤 제목      |
| dueDate        | STRING  | 마일스톤 완료일    |
| description    | STRING  | 마일스톤 설명      |
| openIssues     | INTEGER | 오픈 이슈의 개수   |
| closeIssues    | INTEGER | 클로즈 이슈의 개수 |

```json=
{
    [
        {
            "title": "마일스톤 제목",
            "dueDate": "마일스톤 완료일",
            "description": "레이블 설명",
            "openIssues": 0,
            "closeIssues": 0
        },
    ]
}
```

### 생성

#### REQUEST

##### URL

```
POST /api/milestone
```

##### Parameter

| Name           | Type    | Description     | Required |
| -------------- | ------- | --------------- | :------: |
| title          | STRING  | 마일스톤 제목   |    O     |
| dueDate        | STRING  | 마일스톤 완료일 |    X     |
| description    | STRING  | 마일스톤 설명   |    X     |

```json=
{
  "title": "마일스톤 제목",
  "dueDate": "마일스톤 완료일",
  "description": "마일스톤 설명"
}
```

#### RESPONSE

###### Key

| Name   | Type    | Description        |
| ------ | ------- | ------------------ |
| status | INTEGER | 성공 200, 실패 400 |

```json=
SUCCESS { "code" : 200, "message" : "Success" }
FAIL { "code" : 400, "message" : error.message }
```

### 수정

#### REQUEST

##### URL

```
UPDATE /api/milestone/:id
```

##### Parameter

| Name           | Type   | Description     | Required |
| -------------- | ------ | --------------- | :------: |
| milestoneTitle | STRING | 마일스톤 제목   |    O     |
| dueDate        | STRING | 마일스톤 완료일 |    X     |
| description    | STRING | 마일스톤 설명   |    X     |

```json=
{
  "milestoneTitle": "마일스톤 제목",
  "dueDate": "마일스톤 완료일",
  "description": "마일스톤 설명"
}
```

#### RESPONSE

###### Key

| Name   | Type    | Description        |
| ------ | ------- | ------------------ |
| status | INTEGER | 성공 200, 실패 400 |

```json=
SUCCESS { "code" : 200, "message" : "Success" }
FAIL { "code" : 400, "message" : error.message }
```

### 삭제

#### REQUEST

##### URL

```
DELETE /api/milestone/:id
```

#### RESPONSE

###### Key

| Name   | Type    | Description        |
| ------ | ------- | ------------------ |
| status | INTEGER | 성공 200, 실패 400 |

```json=
SUCCESS { "code" : 200, "message" : "Success" }
FAIL { "code" : 400, "message" : error.message }
```

---

# 댓글

### 목록 조회

#### REQUEST

##### URL

```
GET /api/comment/:issueId
```

#### RESPONSE

###### Key

| Name    | Type   | Description |
| ------- | ------ | ----------- |
| userId  | STRING | 작성자      |
| content | STRING | 댓글 내용   |
| time    | STRING | 댓길 시간   |

```json=
{
    [
        {
            "userId": "작성자",
            "content": "댓글 내용",
            "time": "댓글 시간"
        },
    ]
}
```

### 생성

#### REQUEST

##### URL

```
POST /api/comment/:issueId
```

##### Parameter

| Name    | Type   | Description | Required |
| ------- | ------ | ----------- | :------: |
| content | STRING | 댓글 내용   |    O     |

```json=
{
  "content": "댓글 내용"
}
```

#### RESPONSE

###### Key

| Name   | Type    | Description        |
| ------ | ------- | ------------------ |
| status | INTEGER | 성공 200, 실패 400 |

```json=
SUCCESS { "code" : 200, "message" : "Success" }
FAIL { "code" : 400, "message" : error.message }
```

### 수정

#### REQUEST

##### URL

```
UPDATE /api/comment/:id
```

##### Parameter

| Name    | Type   | Description | Required |
| ------- | ------ | ----------- | :------: |
| content | STRING | 댓글 내용   |    O     |

```json=
{
  "content": "댓글 내용"
}
```

#### RESPONSE

###### Key

| Name   | Type    | Description        |
| ------ | ------- | ------------------ |
| status | INTEGER | 성공 200, 실패 400 |

```json=
SUCCESS { "code" : 200, "message" : "Success" }
FAIL { "code" : 400, "message" : error.message }
```

### 삭제

#### REQUEST

##### URL

```
DELETE /api/comment/:id
```

#### RESPONSE

###### Key

| Name   | Type    | Description        |
| ------ | ------- | ------------------ |
| status | INTEGER | 성공 200, 실패 400 |

```json=
SUCCESS { "code" : 200, "message" : "Success" }
FAIL { "code" : 400, "message" : error.message }
```
