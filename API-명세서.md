# 커뮤니티 서버
<img width="1051" alt="스크린샷 2024-06-20 19 22 03" src="https://github.com/hobbytrip/hobbytrip/assets/75834815/6508ca88-cf57-4098-a087-708935bc0545">


## 메인 화면 읽기

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 메인 화면 읽기 |
| **설명** | 서버, DM 목록을 보내줍니다. |
| **메소드** | `GET` |
| **REST API** | `/api/community/user/{userId}` |

### Request
(해당 없음)

### Response
```json
{
    "success": true,
    "code": 0,
    "data": {
        "servers": [
            {
                "serverId": 1,
                "name": "example",
                "profile": null
            },
            {
                "serverId": 2,
                "name": "example",
                "profile": null
            },
            {
                "serverId": 3,
                "name": "example",
                "profile": null
            }
        ],
        "dms": [
             {
                "dmId": 1,
                "name": "abc, abc",
                "profile": null
            },
            {
                "dmId": 2,
                "name": "abc, abc",
                "profile": null
            },
            {
                "dmId": 3,
                "name": "abc, abc",
                "profile": null
            },
            {   "success": true,    
                   "code": 0,    
                   "message": "Ok",    
                   "data": {"servers": [{"serverId": 1,
                                   "name": "example",
                                   "profile": null},
                                   {"serverId": 2,
                                      "name": "example","profile": null},            
                                     {"serverId": 3,"name": "example""profile": null}],        
                                     "dms": [{"dmId": 1, "name": "abc, abc","profile": null }, 
                                     { "dmId": 2,"name": "abc, abc", "profile": null },            
                                     {"dmId": 3, "name": "abc, abc", "profile": null},            
                                        {"dmId": 4, "name": "abc, abc","profile": null
            }
        ]
    }
}
```

## 유저 커뮤니티 회원가입

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 유저 커뮤니티 회원가입 |
| **설명** | 유저 서비스 로그인 하신 뒤 얻은 id값을 커뮤니티 서비스로 전송해주시면 됩니다. |
| **메소드** | `POST` |
| **REST API** | `/api/community/user` |

### Request
```json
{
    "originalId": 4
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "data": {
        "id": 1,
        "originalId": 4,
        "email": "abc4@naver.com",
        "name": "abc",
        "profile": "http://image.png"
    }
}
```

## 서버 생성

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 생성 |
| **설명** | JWT에 들어있는 유저id 값을 전송해주시면 됩니다. 또한, 프로필 사진은 선택입니다. |
| **메소드** | `POST` |
| **REST API** | `/api/community/server` |

### Request
```javascript
const formdata = new FormData();
formdata.append("userId", userId);
formdata.append("profileImage", profileImage);
```

### Response
```json
{
    "success": true,
    "code": 0,
    "data": {
        "serverId": 1,
        "managerId": 4,
        "profile": null,
        "description": null,
        "name": "example",
        "open": false
    }
}
```

## 서버 정보 읽기

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 정보 읽기 |
| **설명** | 서버 초기 채팅 목록, 유저 상태 정보 읽기, 채널, 카테고리, 서버 정보 전송 |
| **메소드** | `GET` |
| **REST API** | `/api/community/server/{serverId}/{userId}` |

### Request
(해당 없음)

### Response
```json
{
    "success": true,
    "code": 0,
    "data": {
         "server": {
            "serverId": 1,
            "managerId": 1,
            "profile": null,
            "description": null,
            "name": "example",
            "open": false
        },
        "serverUserInfos": [
            {
                "userId": 1,
                "name": "test123"
            }
        ],
        "categories": [
            {
                "categoryId": 1,
                "name": "채팅 채널"
            },
            {
                "categoryId": 2,
                "name": "음성 채널"
            }
        ],
        "channels": [
            {
                "channelId": 1,
                "categoryId": 1,
                "channelType": "CHAT",
                "name": "일반"
            },
            {
                "channelId": 2,
                "categoryId": 2,
                "channelType": "VOICE",
                "name": "일반"
            },
            {
                "channelId": 3,
                "categoryId": null,
                "channelType": "FORUM",
                "name": "테스트 포럼"
            }
        ],
        "usersState": null,
        "messages": null
    }
}
```

## 서버 초대코드 요청

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 초대코드 요청 |
| **설명** | 응답으로 초대코드를 반환하여 해당 도메인 주소 매핑진행주시면 됩니다. |
| **메소드** | `GET` |
| **REST API** | `/api/community/server/{serverId}/invitation` |

### Request
(해당 없음)

### Response
```json
{
    "success": true,
    "code": 0,
    "data": {
        "invitationCode": "초대코드"
    }
}
```

## 서버 초대코드 참가

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 초대코드 참가 |
| **설명** | 초대코드와 함께 서버 id, 유저 id 전송 |
| **메소드** | `POST` |
| **REST API** | `/api/community/server/invite` |

### Request
```json
{
    "invitationCode": "초대코드",
    "serverId": "serverId",
    "userId": "userId"
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "data": {
        "serverId": 1,
        "managerId": 1,
        "profile": null,
        "description": null,
        "name": "example",
        "open": false
    }
}
```

## 서버 참가(오픈 서버)

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 참가(오픈 서버) |
| **설명** | 초대코드 없이 서버 접속(오픈 서버). 만약 오픈 서버가 아닌 경우 초대 코드 없이 접속 불가 |
| **메소드** | `POST` |
| **REST API** | `/api/community/server/open` |

### Request
```json
{
    "serverId": "serverId",
    "userId": "userId"
}
```

### Response
```json
{
    "success": false,
    "code": 1,
    "message": "오픈 서버가 아닙니다."
}
```

## 서버 업데이트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 업데이트 |
| **설명** | 기존 서버 이름, 프로필 이미지 URL이 존재한다면 넣어주셔야 합니다. |
| **메소드** | `PUT` |
| **REST API** | `/api/community/server/{serverId}` |

### Request
```json
{
    "serverId": "serverId",
    "serverName": "serverName",
    "profileImage": "profileImageUrl"
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "data": {
        "serverId": 1,
        "managerId": 4,
        "profile": null,
        "description": null,
        "name": "example",
        "open": true
    }
}
```

## 서버 유저 닉네임 변경

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 유저 닉네임 변경 |
| **설명** | 서버 유저 개인 닉네임을 변경해주는 API 입니다. |
| **메소드** | `PUT` |
| **REST API** | `/api/community/server/{serverId}/user/{userId}/nickname` |

### Request
```json
{
    "nickname": "newNickname"
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "data": {
        "serverId": 1,
        "userId": 2,
        "name": "abcd"
    }
}
```

## 서버 프로필 삭제

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 프로필 삭제 |
| **설명** | 서버 프로필 삭제 |
| **메소드** | `DELETE` |
| **REST API** | `/api/community/server/{serverId}/profile` |

### Request
(해당 없음)

### Response
```json
{
    "success": true,
    "code": 0,
    "data": {
        "serverId": 1,
        "managerId": 1,
        "profile": null,
        "description": null,
        "name": "example",
        "open": false
    }
}
```

## 서버 삭제

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 삭제 |
| **설명** | 서버 삭제 API입니다. 서버의 담당자가 아니면 거부됩니다. |
| **메소드** | `DELETE` |
| **REST API** | `/api/community/server/{serverId}` |

### Request
```json
{
    "serverId" : 1,
    "userId" : 4
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": "Server delete success!!"
}
```

## 서버 내 유저 삭제

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 내 유저 삭제 |
| **설명** | 서버 안에 있는 개인 유저 삭제입니다. |
| **메소드** | `DELETE` |
| **REST API** | `/api/community/server/{serverId}/user/{userId}` |

### Request
```json
{
    "userId" : 1,
    "serverId" : 1,
    "serverUserId" : 2
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": "ServerUser delete success!!"
}
```

## 오픈 서버 탑 목록

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 오픈 서버 탑 목록 |
| **설명** | 가장 많은 사용자가 존재하는 인기 오픈 서버 9개를 반환합니다. |
| **메소드** | `GET` |
| **REST API** | `/api/community/servers/top` |

### Request
(해당 없음)

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": [
        {
            "serverId": 1,
            "managerId": 1,
            "profile": "image.png",
            "description": null,
            "open": true,
            "userCount": 3
        },
        {
            "serverId": 11,
            "managerId": 1,
            "profile": "image.png",
            "description": null,
            "open": true,
            "userCount": 1
        },
        {
            "serverId": 10,
            "managerId": 1,
            "profile": "image.png",
            "description": null,
            "open": true,
            "userCount": 1
        },
        {
            "serverId": 9,
            "managerId": 1,
            "profile": "image.png",
            "description": null,
            "open": true,
            "userCount": 1
        },
        {
            "serverId": 8,
            "managerId": 1,
            "profile": "image.png",
            "description": null,
            "open": true,
            "userCount": 1
        },
        {
            "serverId": 7,
            "managerId": 1,
            "profile": "image.png",
            "description": null,
            "open": true,
            "userCount": 1
        },
        {
            "serverId": 2,
            "managerId": 1,
            "profile": "image.png",
            "description": null,
            "open": true,
            "userCount": 1
        },
        {
            "serverId": 4,
            "managerId": 1,
            "profile": "image.png",
            "description": null,
            "open": true,
            "userCount": 1
        },
        {
            "serverId": 3,
            "managerId": 1,
            "profile": "image.png",
            "description": null,
            "open": true,
            "userCount": 1
        }
    ]
}
```

## 오픈 서버 이름 검색

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 오픈 서버 이름 검색 |
| **설명** | 페이지 번호는 선택이고 미입력시 0으로 고정됩니다. |
| **메소드** | `GET` |
| **REST API** | `/api/community/server/open/search?name=example&page=0` |

### Request
(해당 없음)

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": {
        "numberOfElements": 1,
        "totalPages": 1,
        "hasNext": false,
        "data": [
            {
                "serverId": 1,
                "serverName": "example",
                "userCount": 2
            }
        ]
    }
}
```

## DM 생성

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | DM 생성 |
| **설명** | 개인 DM을 생성하는 API 입니다. |
| **메소드** | `POST` |
| **REST API** | `/api/community/dm` |

### Request
```json
{
    "userIds": [1, 2]
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": {
        "dmId": 1,
        "name": "abc, abc",
        "profile": null
    }
}
```

## DM 읽기

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | DM 읽기 |
| **설명** | DM 유저 상태 정보, 초기 채팅 목록 |
| **메소드** | `GET` |
| **REST API** | `/api/community/dm/{dmId}` |

### Request
(해당 없음)

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": {
        "dm": {
            "dmId": 1,
            "name": "abc, abc, abc, abc",
            "profile": null
        },
        "dmUserInfos": [
            {
                "userId": 1,
                "name": "test123"
            }
        ],
        "userOnOff": {
            "connectionStates": {
                "1": "online",
                "2": "offline",
                "3": "online",
                "4": "offline"
            }
        },
        "messages": null
    }
}
```

## DM에 유저 추가

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | DM에 유저 추가 |
| **설명** | DM에 유저를 추가합니다. |
| **메소드** | `POST` |
| **REST API** | `/api/community/dm/join` |

### Request
```json
{
    "dmId": 1,
    "userIds": [3, 4]
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": {
        "dmId": 1,
        "name": "abc, abc, abc, abc",
        "profile": null
    }
}
```

## DM 이름 업데이트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | DM 이름 업데이트 |
| **설명** | DM 이름을 업데이트 합니다. |
| **메소드** | `PATCH` |
| **REST API** | `/api/community/dm` |

### Request
```json
{
    "dmId": 1,
    "name": "hello"
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": {
        "dmId": 1,
        "name": "hello",
        "profile": null
    }
}
```

## DM 프로필 업데이트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | DM 프로필 업데이트 |
| **설명** | DM 프로필을 업데이트 합니다. |
| **메소드** | `PATCH` |
| **REST API** | `/api/community/dm/profile` |

### Request
```javascript
const formdata = new FormData();
formdata.append("requestDto", "{\"dmId\":1}");
formdata.append("profile", fileInput.files[0], "image.png");

const requestOptions = {
  method: "PATCH",
  body: formdata,
  redirect: "follow"
};
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": {
        "dmId": 1,
        "name": "hello",
        "profile": "http://image.png"
    }
}
```

## DM 프로필 삭제

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | DM 프로필 삭제 |
| **설명** | DM 프로필 삭제 |
| **메소드** | `DELETE` |
| **REST API** | `/api/community/dm/profile` |

### Request
```json
{
    "dmId" : 1,
    "profile" : "http://image.png"
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": "Dm profile delete success!!"
}
```

## DM에서 유저 삭제

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | DM에서 유저 삭제 |
| **설명** | DM 개인 유저 삭제입니다. (DM 방 나가기) |
| **메소드** | `DELETE` |
| **REST API** | `/api/community/dm/user` |

### Request
```json
{
    "dmId": 1,
    "userId": 1
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": "DmUser delete success!!"
}
```

## 카테고리 생성

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 카테고리 생성 |
| **설명** | 카테고리 생성입니다. |
| **메소드** | `POST` |
| **REST API** | `/api/community/category` |

### Request
```json
{
    "userId" : 1,
    "serverId" : 1,
    "name" : "채팅채널5"
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": {
        "categoryId": 3,
        "name": "채팅채널5"
    }
}
```

## 카테고리 업데이트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 카테고리 업데이트 |
| **설명** | 카테고리 이름 업데이트입니다. |
| **메소드** | `PATCH` |
| **REST API** | `/api/community/category` |

### Request
```json
{
    "userId" : 1,
    "serverId" : 1,
    "categoryId" : 3,
    "name" : "채팅채널12"
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": {
        "categoryId": 3,
        "name": "채팅채널12"
    }
}
```

## 카테고리 삭제

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 카테고리 삭제 |
| **설명** | 카테고리 삭제입니다. |
| **메소드** | `DELETE` |
| **REST API** | `/api/community/category` |

### Request
```json
{
    "userId" : 1,
    "serverId" : 1,
    "categoryId" : 3
}
```


### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": "Category delete success!"
}
```

## 채널 생성

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 채널 생성 |
| **설명** | 채널 생성입니다. 카테고리 내부에 채널이 존재하는 경우 |
| **메소드** | `POST` |
| **REST API** | `/api/community/channel` |

### Request
```json
{
    "userId" : 1,
    "serverId" : 1,
    "categoryId" : 1,
    "channelType" : "CHAT",
    "name" : "테스트 채널"
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": {
        "channelId": 3,
        "categoryId": 1,
        "channelType": "CHAT",
        "name": "테스트 채널"
    }
}
```

## 채널 읽기

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 채널 읽기 |
| **설명** | 포럼 목록을 불러옵니다. |
| **메소드** | `GET` |
| **REST API** | `/api/community/channel/{channelId}/{userId}?title=3&page=1` |

### Request
(해당없음)


### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": {
        "content": [
            {
                "forumId": 10,
                "channelId": 3,
                "title": "테스트 포럼3",
                "writer": "abc",
                "content": "테스트 포럼3",
                "forumCategory": "CHALLENGE66",
                "createAt": "2024-05-11T19:45:33.102408",
                "updateAt": "2024-05-11T19:45:33.102408",
                "files": [
                    {
                        "fileId": 21,
                        "fileUrl": "http://image.png"
                    },
                    {
                        "fileId": 22,
                        "fileUrl": "http://image.png"
                    }
                ],
                "forumMessageCount" : 1
            },
            {
                "forumId": 8,
                "channelId": 3,
                "title": "테스트 포럼3",
                "writer": "abc",
                "content": "테스트 포럼3",
                "forumCategory": "CHALLENGE66",
                "createAt": "2024-05-09T13:19:51.189937",
                "updateAt": "2024-05-09T13:19:51.189937",
                "files": [
                    {
                        "fileId": 15,
                        "fileUrl": "http://image.png"
                    },
                    {
                        "fileId": 16,
                        "fileUrl": "http://image.png"
                    }
                ],
                "forumMessageCount" : 1
            },
            {
                "forumId": 7,
                "channelId": 3,
                "title": "테스트 포럼3",
                "writer": "abc",
                "content": "테스트 포럼3",
                "forumCategory": "CHALLENGE66",
                "createAt": "2024-05-09T13:19:50.629682",
                "updateAt": "2024-05-09T13:19:50.629682",
                "files": [
                    {
                        "fileId": 13,
                        "fileUrl": "http://image.png"
                    },
                    {
                        "fileId": 14,
                        "fileUrl": "http://image.png"
                    }
                ],
                "forumMessageCount" : 1
            },
            {
                "forumId": 6,
                "channelId": 3,
                "title": "테스트 포럼3",
                "writer": "abc",
                "content": "테스트 포럼3",
                "forumCategory": "CHALLENGE66",
                "createAt": "2024-05-09T13:19:50.1436",
                "updateAt": "2024-05-09T13:19:50.1436",
                "files": [
                    {
                        "fileId": 11,
                        "fileUrl": "http://image.png"
                    },
                    {
                        "fileId": 12,
                        "fileUrl": "http://image.png"
                    }
                ],
                "forumMessageCount" : 1
            },
            {
                "forumId": 5,
                "channelId": 3,
                "title": "테스트 포럼3",
                "writer": "abc",
                "content": "테스트 포럼3",
                 "forumCategory": "CHALLENGE66",
                "createAt": "2024-05-09T13:19:49.710342",
                "updateAt": "2024-05-09T13:19:49.710342",
                "files": [
                    {
                        "fileId": 9,
                        "fileUrl": "http://image.png"
                    },
                    {
                        "fileId": 10,
                        "fileUrl": "http://image.png"
                    }
                ],
                "forumMessageCount" : 1
            },
            {
                "forumId": 4,
                "channelId": 3,
                "title": "테스트 포럼3",
                "writer": "abc",
                "content": "테스트 포럼3",
                "forumCategory": "CHALLENGE66",
                "createAt": "2024-05-09T13:19:49.223886",
                "updateAt": "2024-05-09T13:19:49.223886",
                "files": [
                    {
                        "fileId": 7,
                        "fileUrl": "http://image.png"
                    },
                    {
                        "fileId": 8,
                        "fileUrl": "http://image.png"
                    }
                ],
                "forumMessageCount" : 1
            },
            {
                "forumId": 3,
                "channelId": 3,
                "title": "테스트 포럼3",
                "writer": "abc",
                "content": "테스트 포럼3",
                "forumCategory": "CHALLENGE66",
                "createAt": "2024-05-09T13:19:48.758317",
                "updateAt": "2024-05-09T13:19:48.758317",
                "files": [
                    {
                        "fileId": 5,
                        "fileUrl": "http://image.png"
                    },
                    {
                        "fileId": 6,
                        "fileUrl": "http://image.png"
                    }
                ],
                "forumMessageCount" : 1
            },
            {
                "forumId": 2,
                "channelId": 3,
                "title": "테스트 포럼3",
                "writer": "abc",
                "content": "테스트 포럼3",
                "forumCategory": "CHALLENGE66",
                "createAt": "2024-05-09T13:19:48.156112",
                "updateAt": "2024-05-09T13:19:48.156112",
                "files": [
                    {
                        "fileId": 3,
                        "fileUrl": "http://image.png"
                    },
                    {
                        "fileId": 4,
                        "fileUrl": "http://image.png"
                    }
                ],
                "forumMessageCount" : 1
            }
        ],
        "sort": {
            "sorted": true,
            "direction": "DESC",
            "orderProperty": "createdAt"
        },
        "currentPage": 0,
        "size": 15,
        "first": true,
        "last": true
    }
}
```



## 채널 업데이트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 채널 업데이트 |
| **설명** | 채널 이름 업데이트입니다. |
| **메소드** | `PATCH` |
| **REST API** | `/api/community/channel` |

### Request
```json
{
    "userId" : 1,
    "serverId" : 1,
    "channelId" : 3,
    "categoryId" : 1,
    "name" : "테스트 업데이트 채널"
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": {
        "channelId": 3,
        "categoryId": 1,
        "channelType": "CHAT",
        "name": "테스트 업데이트 채널"
    }
}
```

## 채널 삭제

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 채널 삭제 |
| **설명** | 채널 삭제입니다. |
| **메소드** | `DELETE` |
| **REST API** | `/api/community/channel` |

### Request
```json
{
    "userId" : 1,
    "serverId" : 1,
    "channelId" : 3
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": "Channel delete success!"
}
```

## 포럼 생성

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 포럼 생성 |
| **설명** | 포럼 생성입니다. 여러 파일 전송이 가능합니다.(우선은 이미지 구현) |
| **메소드** | `POST` |
| **REST API** | `/api/community/forum` |

### Request
```javascript
const formdata = new FormData();
formdata.append("requestDto", "{\"userId\":1, \"serverId\":1, \"channelId\":3, \"title\":\"테스트 포럼3\", \"content\":\"테스트 포럼3\", \"forumCategory\":\"CHALLENGE66\"}");
formdata.append("files", fileInput.files[0], "도서 검색1-1.png");
formdata.append("files", fileInput.files[0], "도서 검색2-2.png");
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": {
        "forumId": 1,
        "channelId": 3,
        "title": "테스트 포럼3",
        "writer": "test123",
        "content": "테스트 포럼3",
        "forumCategory": "CHALLENGE66",
        "createAt": "2024-06-01T12:55:23.275569",
        "updateAt": "2024-06-01T12:55:23.275569",
        "files": [
            {
                "fileId": 1,
                "fileUrl": "https://fittrip-bucket.s3.ap-northeast-2.amazonaws.com/community/b1ad4645-18fc-472c-ad8a-e8bea4de557a.png"
            },
            {
                "fileId": 2,
                "fileUrl": "https://fittrip-bucket.s3.ap-northeast-2.amazonaws.com/community/a379461b-03c2-4dfa-a978-b3eaf650de65.png"
            }
        ]
    }
}
```

## 포럼 읽기

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 포럼 읽기 |
| **설명** | 포럼 읽기입니다. 포럼과 포럼 최초 메시지 반환 |
| **메소드** | `GET` |
| **REST API** | `/api/community/forum/{forumId}` |

### Request
(해당 없음)

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": {
        "forum": {
            "forumId": 10,
            "channelId": 3,
            "title": "테스트 포럼3",
            "writer": "abc",
            "content": "테스트 포럼3",
            "forumCategory": "CHALLENGE66",
            "createAt": "2024-05-11T19:45:33.102408",
            "updateAt": "2024-05-11T19:45:33.102408",
            "files": [
                {
                    "fileId": 21,
                    "fileUrl": "http://image.png"
                },
                {
                    "fileId": 22,
                    "fileUrl": "http://image.png"
                }
            ]
        },
        "messages": null
    }
}
```

## 포럼 업데이트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 포럼 업데이트 |
| **설명** | 포럼 업데이트입니다. 파일 변경 시 파일 아이디 리스트를 보내면 삭제 한 후 새로 업로드합니다. |
| **메소드** | `PATCH` |
| **REST API** | `/api/community/forum` |

### Request
```javascript
const formdata = new FormData();
formdata.append("requestDto", "{\"userId\":1, \"serverId\":1, \"channelId\":3, \"forumId\":2, \"title\":\"테스트 포럼2\", \"content\":\"테스트 포럼2\"}");
formdata.append("filesId", "[1]");
formdata.append("files", fileInput.files[0], "도서 검색3-1.png");

const requestOptions = {
  method: "PATCH",
  body: formdata,
  redirect: "follow"
};

fetch("http://localhost:8080/forum", requestOptions)
  .then((response) => response.text())
  .then((result) => console.log(result))
  .catch((error) => console.error(error));
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": {
        "title": "테스트 포럼2",
        "content": "테스트 포럼2",
        "createAt": "2024-05-09T13:19:42.910085",
        "updateAt": "2024-05-09T13:19:42.910085",
        "files": [
            {
                "fileId": 19,
                "fileUrl": "http://image.png"
            },
            {
                "fileId": 20,
                "fileUrl": "http://image.png"
            }
        ]
    }
}
```

## 포럼 삭제

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 포럼 삭제 |
| **설명** | 포럼 삭제입니다. |
| **메소드** | `DELETE` |
| **REST API** | `/api/community/forum` |

### Request
```json
{
    "serverId" : 1,
    "channelId":3,
    "forumId":9,
    "userId": 1
}
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": "Forum delete success!!"
}
```


***


# 채팅 서버

## DM 구독

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | DM 메시지 구독 경로 |
| **설명** | DM 메시지 구독 경로 |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/topic/direct/{directId}` |

### Request
(해당 없음)

### Response
(해당 없음)

---

## 서버 구독

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 길드에 초대되고 수락 누르면 해당 길드 구독(길드번호를) |
| **설명** | 길드에 초대되고 수락 누르면 해당 길드 구독(길드번호를) |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/topic/server/{serverId}` |

### Request
(해당 없음)

### Response
(해당 없음)

---

## 서버 채팅 전송

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 채팅 전송 |
| **설명** | 서버 채팅 전송 |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/ws/chat/server/message/send` |

### Request
```json
{
  "serverId": 1,
  "channelId": 4,
  "userId": 1,
  "parentId": 0,
  "profileImage": "ho",
  "writer": "메로나",
  "content": "ㅎㅇㅎㅇ",
  "receiverIds": [1, 2, 3],
  "mentionType": "EVERYONE"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "messageId": 96,
    "serverId": 1,
    "channelId": 4,
    "userId": 1,
    "parentId": 0,
    "count": 0,
    "profileImage": "ho",
    "writer": "메로나",
    "content": "ㅎㅇㅎㅇ",
    "chatType": "SERVER",
    "actionType": "SEND",
    "files": null,
    "createdAt": "2024-05-17T18:00:04.17766",
    "deleted": false
  }
}
```

---

## 서버 채팅 수정

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 채팅 수정 |
| **설명** | 서버 채팅 수정 |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/ws/chat/server/message/modify` |

### Request
```json
{
  "serverId": 1,
  "messageId": 92,
  "content": "수정했습니다.~"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "serverId": 1,
    "messageId": 92,
    "content": "수정했습니다.~",
    "chatType": "SERVER",
    "actionType": "MODIFY",
    "modifiedAt": "2024-05-17T18:00:45.2489124"
  }
}
```

---

## 서버 채팅 삭제

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 채팅 삭제 |
| **설명** | 서버 채팅 삭제 |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/ws/chat/server/message/delete` |

### Request
```json
{
  "serverId": 1,
  "messageId": 92
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "messageId": 92,
    "chatType": "SERVER",
    "actionType": "DELETE"
  }
}
```

---

## 서버 채팅 타이핑

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버에서 타이핑 중인지 체크 |
| **설명** | 서버에서 타이핑 중인지 체크 |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/ws/chat/server/message/typing` |

### Request
```json
{
  "serverId": 1,
  "channelId": 1,
  "writer": "JohnDoe"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "serverId": 1,
    "channelId": 1,
    "writer": "JohnDoe",
    "chatType": "SERVER",
    "actionType": "TYPING"
  }
}
```

---

## 서버 채널 채팅 목록 조회

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 채널 조회시 채팅 전송(20개) |
| **설명** | 서버 채널 조회시 채팅 전송(20개) |
| **메소드** | `GET` |
| **REST API** | `/api/chat/server/messages/channel?channelId=1&page=0&size=20` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "numberOfElements": 10,
    "totalPages": 1,
    "hasNext": false,
    "data": [
      {
        "messageId": 58,
        "serverId": 1,
        "channelId": 1,
        "userId": 20,
        "parentId": 0,
        "count": 1,
        "profileImage": "ho",
        "type": "send",
        "writer": "메로나",
        "content": "ㅎㅇㅎㅇ",
        "files": null,
        "emojis": [],
        "createdAt": "2024-05-02T21:04:29.519",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 40,
        "serverId": 1,
        "channelId": 1,
        "userId": 20,
        "parentId": 0,
        "count": 1,
        "profileImage": "ho",
        "type": "send",
        "writer": "메로나",
        "content": "ㅎㅇㅎㅇ",
        "files": null,
        "emojis": [
          {
            "emojiId": 13,
            "serverId": 1,
            "channelId": 1,
            "dmId": 0,
            "serverMessageId": 40,
            "forumMessageId": 0,
            "directMessageId": 0,
            "userId": 1,
            "typeId": 1,
            "type": "save"
          },
          {
            "emojiId": 14,
            "serverId": 1,
            "channelId": 1,
            "dmId": 0,
            "serverMessageId": 40,
            "forumMessageId": 0,
            "directMessageId": 0,
            "userId": 1,
            "typeId": 1,
            "type": "save"
          }
        ],
        "createdAt": "2024-04-09T20:23:18.926",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 39,
        "serverId": 1,
        "channelId": 1,
        "userId": 20,
        "parentId": 0,
        "count": 4,
        "profileImage": "ho",
        "type": "send",
        "writer": "메로나",
        "content": "ㅎㅇㅎㅇ",
        "files": null,
        "emojis": [],
        "createdAt": "2024-04-09T20:23:16.692",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 38,
        "serverId": 1,
        "channelId": 1,
        "userId": 20,
        "parentId": 0,
        "count": 0,
        "profileImage": "ho",
        "type": "send",
        "writer": "메로나",
        "content": "ㅎㅇㅎㅇ",
        "files": null,
        "emojis": [],
        "createdAt": "2024-04-09T20:23:16.524",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 37,
        "serverId": 1,
        "channelId": 1,
        "userId": 20,
        "parentId": 0,
        "count": 0,
        "profileImage": "ho",
        "type": "send",
        "writer": "메로나",
        "content": "ㅎㅇㅎㅇ",
        "files": null,
        "emojis": [],
        "createdAt": "2024-04-09T20:23:16.013",
        "modifiedAt": null,
        "deleted": false
      }
    ]
  }
}
```

---

## 서버 채널 댓글 목록 조회

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 채팅 메시지에 달린 댓글 조회 |
| **설명** | 서버 채팅 메시지에 달린 댓글 조회 |
| **메소드** | `GET` |
| **REST API** | `/api/chat/server/comments/message?parentId=40&page=0&size=20` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "numberOfElements": 2,
    "totalPages": 1,
    "hasNext": false,
    "data": [
      {
        "messageId": 73,
        "serverId": 1,
        "channelId": 4,
        "userId": 20,
        "parentId": 60,
        "count": 0,
        "profileImage": "ho",
        "type": "send",
        "writer": "메로나",
        "content": "ㅎㅇㅎㅇ",
        "files": null,
        "emojis": [],
        "createdAt": "2024-05-03T13:32:26.4",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 72,
        "serverId": 1,
        "channelId": 4,
        "userId": 20,
        "parentId": 60,
        "count": 0,
        "profileImage": "ho",
        "type": "send",
        "writer": "메로나",
        "content": "ㅎㅇㅎㅇ",
        "files": null,
        "emojis": [],
        "createdAt": "2024-05-03T13:24:29.567",
        "modifiedAt": null,
        "deleted": false
      }
    ]
  }
}
```

---

## 서버 커뮤니티 채팅 + 파일 업로드

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 파일을 업로드하는 커뮤니티 채팅 |
| **설명** | 파일을 업로드하는 커뮤니티 채팅 |
| **메소드** | `POST` |
| **REST API** | `/api/chat/server/message/file` |

### Request
```json
{
  "serverId": 1,
  "channelId": 4,
  "userId": 1,
  "parentId": 0,
  "profileImage": "ho",
  "writer": "메로나",
  "content": "ㅎㅇㅎㅇ"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "messageId": 116,
    "serverId": 1,
    "channelId": 4,
    "userId": 1,
    "parentId": 0,
    "count": 0,
    "profileImage": "ho",
    "writer": "메로나",
    "content": "ㅎㅇㅎㅇ",
    "chatType": "SERVER",
    "actionType": "SEND",
    "files": [
      {
        "fileUrl": "https://fittrip-bucket.s3.ap-northeast-2.amazonaws.com/chatfeb9e7ca-aea6-4a55-bb37-7bbbc42cd894.png",
        "storeFileName": "chatfeb9e7ca-aea6-4a55-bb37-7bbbc42cd894.png",
        "originalFilename": "테스트이미지.png"
      }
    ],
    "createdAt": "2024-05-26T17:30:31.4680672",
    "deleted": false
  }
}
```

---

## DM 채팅 전송

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | DM 메시지 전송 |
| **설명** | DM 메시지 전송 |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/ws/chat/direct/message/send` |

### Request
```json
{
  "dmRoomId": 1,
  "userId": 1,
  "parentId": 0,
  "profileImage": "profile.jpg",
  "writer": "JohnDoe",
  "content": "Hello!",
  "receiverIds": [1, 2, 3]
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "messageId": 51,
    "dmRoomId": 1,
    "userId": 1,
    "parentId": 0,
    "profileImage": "profile.jpg",
    "writer": "JohnDoe",
    "content": "Hello!",
    "chatType": "DM",
    "actionType": "SEND",
    "files": null,
    "createdAt": "2024-05-18T00:35:41.6310431",
    "deleted": false
  }
}
```

---

## DM 채팅 수정

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | DM 채팅 수정 |
| **설명** | DM 채팅 수정 |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/ws/chat/direct/message/modify` |

### Request
```json
{
  "dmRoomId": 1,
  "messageId": 4,
  "content": "수정했습니다!"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "dmRoomId": 1,
    "messageId": 4,
    "content": "수정했습니다!",
    "chatType": "DM",
    "actionType": "MODIFY",
    "modifiedAt": "2024-05-18T00:36:00.4925181"
  }
}
```

---

## DM 채팅 삭제

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | DM 채팅 삭제 |
| **설명** | DM 채팅 삭제 |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/ws/chat/direct/message/delete` |

### Request
```json
{
  "dmRoomId": 1,
  "messageId": 4
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "messageId": 4,
    "chatType": "DM",
    "actionType": "DELETE"
  }
}
```

---

## DM 채팅 타이핑

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | DM에서 타이핑 중인지 체크 |
| **설명** | DM에서 타이핑 중인지 체크 |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/ws/chat/direct/message/typing` |

### Request
```json
{
  "dmRoomId": 1,
  "writer": "gdgd"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "dmRoomId": 1,
    "writer": "gdgd",
    "chatType": "DM",
    "actionType": "TYPING"
  }
}
```

---

## DM 채팅 목록 조회

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | DM 채팅 조회(20개씩) |
| **설명** | DM 채팅 조회(20개씩) |
| **메소드** | `GET` |
| **REST API** | `/api/chat/direct/messages/room?roomId=1&page=0&size=20` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "numberOfElements": 16,
    "totalPages": 1,
    "hasNext": false,
    "data": [
      {
        "messageId": 47,
        "parentId": 0,
        "dmRoomId": 1,
        "userId": 1,
        "count": 0,
        "profileImage": "profile.jpg",
        "type": "send",
        "writer": "JohnDoe",
        "content": "Hello!",
        "files": null,
        "emojis": [],
        "createdAt": "2024-05-05T18:39:30.773",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 32,
        "parentId": 0,
        "dmRoomId": 1,
        "userId": 1,
        "count": 1,
        "profileImage": "profile.jpg",
        "type": "send",
        "writer": "JohnDoe",
        "content": "Hello!",
        "files": null,
        "emojis": [
          {
            "emojiId": 56,
            "serverId": 1,
            "channelId": 9,
            "dmId": 0,
            "serverMessageId": 0,
            "forumMessageId": 0,
            "directMessageId": 32,
            "userId": 2,
            "typeId": 9,
            "type": "save"
          }
        ],
        "createdAt": "2024-05-03T02:01:24.53",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 11,
        "parentId": 0,
        "dmRoomId": 1,
        "userId": 1,
        "count": 5,
        "profileImage": "profile.jpg",
        "type": "send",
        "writer": "JohnDoe",
        "content": "Hello!",
        "files": null,
        "emojis": [
          {
            "emojiId": 22,
            "serverId": 0,
            "channelId": 0,
            "dmId": 1,
            "serverMessageId": 0,
            "forumMessageId": 0,
            "directMessageId": 11,
            "userId": 1,
            "typeId": 1,
            "type": "save"
          },
          {
            "emojiId": 24,
            "serverId": 0,
            "channelId": 0,
            "dmId": 1,
            "serverMessageId": 0,
            "forumMessageId": 0,
            "directMessageId": 11,
            "userId": 2,
            "typeId": 1,
            "type": "save"
          }
        ],
        "createdAt": "2024-04-11T01:59:45.095",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 8,
        "parentId": 0,
        "dmRoomId": 1,
        "userId": 1,
        "count": 0,
        "profileImage": "profile.jpg",
        "type": "send",
        "writer": "JohnDoe",
        "content": "Hello!",
        "files": null,
        "emojis": [],
        "createdAt": "2024-04-11T01:59:44.43",
        "modifiedAt": null,
        "deleted": false
      }
    ]
  }
}
```

---

## DM 댓글 목록 조회

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | DM 채팅 메시지에 달린 댓글 조회 |
| **설명** | DM 채팅 메시지에 달린 댓글 조회 |
| **메소드** | `GET` |
| **REST API** | `/api/chat/direct/comments?parentId=10&page=0&size=20` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "numberOfElements": 5,
    "totalPages": 1,
    "hasNext": false,
    "data": [
      {
        "messageId": 16,
        "parentId": 11,
        "dmRoomId": 1,
        "userId": 2,
        "count": 0,
        "profileImage": "profile.jpg",
        "type": "send",
        "writer": "JohnDoe",
        "content": "Hello!",
        "files": null,
        "emojis": [],
        "createdAt": "2024-04-11T02:07:45.499",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 15,
        "parentId": 11,
        "dmRoomId": 1,
        "userId": 2,
        "count": 0,
        "profileImage": "profile.jpg",
        "type": "send",
        "writer": "JohnDoe",
        "content": "Hello!",
        "files": null,
        "emojis": [],
        "createdAt": "2024-04-11T02:07:45.214",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 14,
        "parentId": 11,
        "dmRoomId": 1,
        "userId": 2,
        "count": 0,
        "profileImage": "profile.jpg",
        "type": "send",
        "writer": "JohnDoe",
        "content": "Hello!",
        "files": null,
        "emojis": [],
        "createdAt": "2024-04-11T02:07:44.799",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 13,
        "parentId": 11,
        "dmRoomId": 1,
        "userId": 2,
        "count": 0,
        "profileImage": "profile.jpg",
        "type": "send",
        "writer": "JohnDoe",
        "content": "Hello!",
        "files": null,
        "emojis": [],
        "createdAt": "2024-04-11T02:07:43.172",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 12,
        "parentId": 11,
        "dmRoomId": 1,
        "userId": 2,
        "count": 0,
        "profileImage": "profile.jpg",
        "type": "send",
        "writer": "JohnDoe",
        "content": "Hello!",
        "files": null,
        "emojis": [],
        "createdAt": "2024-04-11T02:07:41.093",
        "modifiedAt": null,
        "deleted": false
      }
    ]
  }
}
```

---

## DM 채팅 + 파일 업로드

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 파일을 업로드하는 다이렉트 채팅 |
| **설명** | 파일을 업로드하는 다이렉트 채팅 |
| **메소드** | `POST` |
| **REST API** | `/api/chat/direct/message/file` |

### Request
```json
{
  "dmRoomId": 1,
  "userId": 1,
  "parentId": 0,
  "profileImage": "profile.jpg",
  "writer": "JohnDoe",
  "content": "Hello!"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "messageId": 55,
    "dmRoomId": 1,
    "userId": 1,
    "parentId": 0,
    "profileImage": "profile.jpg",
    "writer": "JohnDoe",
    "content": "Hello!",
    "chatType": "DM",
    "actionType": "SEND",
    "files": [
      {
        "fileUrl": "https://fittrip-bucket.s3.ap-northeast-2.amazonaws.com/chat/dacea1c5-e176-4d0c-8b20-a4c14be3a39c.png",
        "storeFileName": "chat/dacea1c5-e176-4d0c-8b20-a4c14be3a39c.png",
        "originalFilename": "테스트이미지.png"
      },
      {
        "fileUrl": "https://fittrip-bucket.s3.ap-northeast-2.amazonaws.com/chat/7a13cce5-cf6b-4ce5-a768-c0527154a109.png",
        "storeFileName": "chat/7a13cce5-cf6b-4ce5-a768-c0527154a109.png",
        "originalFilename": "bd476f6e-b893-4402-8999-749031421f13.png"
      }
    ],
    "createdAt": "2024-05-26T17:45:17.4768141",
    "deleted": false
  }
}
```

---

## 포럼 채팅 전송

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 포럼 채팅 전송 |
| **설명** | 포럼 채팅 전송 |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/ws/chat/forum/message/send` |

### Request
```json
{
  "serverId": 1,
  "forumId": 2,
  "channelId": 9,
  "userId": 25,
  "parentId": 0,
  "profileImage": "ho",
  "writer": "바밤바",
  "content": "댓글",
  "forumCategory": "TODAY"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "messageId": 56,
    "forumId": 2,
    "serverId": 1,
    "channelId": 9,
    "userId": 25,
    "parentId": 0,
    "count": 0,
    "profileImage": "ho",
    "writer": "바밤바",
    "content": "댓글",
    "chatType": "FORUM",
    "actionType": "SEND",
    "forumCategory": "TODAY",
    "files": null,
    "createdAt": "2024-05-18T01:15:41.5502819",
    "deleted": false
  }
}
```

---

## 포럼 채팅 수정

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 포럼 채팅 수정 |
| **설명** | 포럼 채팅 수정 |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/ws/chat/forum/message/modify` |

### Request
```json
{
  "serverId": 1,
  "messageId": 56,
  "content": "수정했습니다!"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "messageId": 56,
    "serverId": 1,
    "forumId": 2,
    "content": "수정했습니다!",
    "chatType": "FORUM",
    "actionType": "MODIFY",
    "modifiedAt": "2024-05-18T01:16:55.1900265"
  }
}
```

---

## 포럼 채팅 삭제

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 포럼 채팅 삭제 |
| **설명** | 포럼 채팅 삭제 |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/ws/chat/forum/message/delete` |

### Request
```json
{
  "serverId": 1,
  "messageId": 56
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "messageId": 56,
    "chatType": "FORUM",
    "actionType": "DELETE"
  }
}
```

---

## 포럼 채팅 타이핑

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 포럼에서 타이핑 중인지 체크 |
| **설명** | 포럼에서 타이핑 중인지 체크 |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/ws/chat/forum/message/typing` |

### Request
```json
{
  "serverId": 1,
  "forumId": 1,
  "writer": "JohnDoe"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "serverId": 1,
    "forumId": 1,
    "writer": "JohnDoe",
    "chatType": "FORUM",
    "actionType": "TYPING"
  }
}
```

---

## 포럼 채널 채팅 목록 조회

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 포럼 조회시 채팅 전송(20개) |
| **설명** | 포럼 조회시 채팅 전송(20개) |
| **메소드** | `GET` |
| **REST API** | `/api/chat/forum/messages/forum?forumId=1&page=0&size=20` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "numberOfElements": 19,
    "totalPages": 1,
    "hasNext": false,
    "data": [
      {
        "messageId": 53,
        "forumId": 2,
        "serverId": 1,
        "channelId": 9,
        "userId": 25,
        "parentId": 0,
        "count": 0,
        "profileImage": "ho",
        "type": "send",
        "writer": "바밤바",
        "content": "댓글",
        "files": null,
        "emojis": [],
        "createdAt": "2024-05-05T18:44:54.377",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 19,
        "forumId": 2,
        "serverId": 1,
        "channelId": 9,
        "userId": 25,
        "parentId": 0,
        "count": 8,
        "profileImage": "ho",
        "type": "send",
        "writer": "메로나",
        "content": "ㅎㅇㅎㅇ",
        "files": null,
        "emojis": [
          {
            "emojiId": 29,
            "serverId": 1,
            "channelId": 9,
            "dmId": 0,
            "serverMessageId": 0,
            "forumMessageId": 19,
            "directMessageId": 0,
            "userId": 2,
            "typeId": 9,
            "type": "save"
          }
        ],
        "createdAt": "2024-04-16T00:45:18.627",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 18,
        "forumId": 2,
        "serverId": 1,
        "channelId": 9,
        "userId": 25,
        "parentId": 0,
        "count": 2,
        "profileImage": "ho",
        "type": "send",
        "writer": "메로나",
        "content": "ㅎㅇㅎㅇ",
        "files": null,
        "emojis": [
          {
            "emojiId": 35,
            "serverId": 1,
            "channelId": 9,
            "dmId": 0,
            "serverMessageId": 0,
            "forumMessageId": 18,
            "directMessageId": 0,
            "userId": 2,
            "typeId": 9,
            "type": "save"
          },
          {
            "emojiId": 36,
            "serverId": 1,
            "channelId": 9,
            "dmId": 0,
            "serverMessageId": 0,
            "forumMessageId": 18,
            "directMessageId": 0,
            "userId": 2,
            "typeId": 9,
            "type": "save"
          }
        ],
        "createdAt": "2024-04-16T00:45:17.955",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 16,
        "forumId": 2,
        "serverId": 1,
        "channelId": 9,
        "userId": 25,
        "parentId": 0,
        "count": 7,
        "profileImage": "ho",
        "type": "send",
        "writer": "메로나",
        "content": "ㅎㅇㅎㅇ",
        "files": null,
        "emojis": [
          {
            "emojiId": 38,
            "serverId": 1,
            "channelId": 9,
            "dmId": 0,
            "serverMessageId": 0,
            "forumMessageId": 16,
            "directMessageId": 0,
            "userId": 2,
            "typeId": 9,
            "type": "save"
          }
        ],
        "createdAt": "2024-04-16T00:40:36.693",
        "modifiedAt": null,
        "deleted": false
      }
    ]
  }
}
```

---

## 포럼 채널 댓글 목록 조회

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 포럼 채팅 메시지에 달린 댓글 조회 |
| **설명** | 포럼 채팅 메시지에 달린 댓글 조회 |
| **메소드** | `GET` |
| **REST API** | `/api/chat/forum/comments/message?parentId=40&page=0&size=20` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "numberOfElements": 8,
    "totalPages": 1,
    "hasNext": false,
    "data": [
      {
        "messageId": 36,
        "forumId": 2,
        "serverId": 1,
        "channelId": 9,
        "userId": 25,
        "parentId": 19,
        "count": 0,
        "profileImage": "ho",
        "type": "modify",
        "writer": "바밤바",
        "content": "수정했습니다!",
        "files": null,
        "emojis": [],
        "createdAt": "2024-05-03T01:20:02.243",
        "modifiedAt": "2024-05-03T01:20:30.31",
        "deleted": false
      },
      {
        "messageId": 26,
        "forumId": 2,
        "serverId": 1,
        "channelId": 9,
        "userId": 25,
        "parentId": 19,
        "count": 0,
        "profileImage": "ho",
        "type": "send",
        "writer": "바밤바",
        "content": "댓글",
        "files": null,
        "emojis": [
          {
            "emojiId": 43,
            "serverId": 1,
            "channelId": 9,
            "dmId": 0,
            "serverMessageId": 0,
            "forumMessageId": 26,
            "directMessageId": 0,
            "userId": 2,
            "typeId": 9,
            "type": "save"
          }
        ],
        "createdAt": "2024-04-16T00:46:00.282",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 25,
        "forumId": 2,
        "serverId": 1,
        "channelId": 9,
        "userId": 25,
        "parentId": 19,
        "count": 0,
        "profileImage": "ho",
        "type": "send",
        "writer": "바밤바",
        "content": "댓글",
        "files": null,
        "emojis": [],
        "createdAt": "2024-04-16T00:46:00.028",
        "modifiedAt": null,
        "deleted": false
      },
      {
        "messageId": 24,
        "forumId": 2,
        "serverId": 1,
        "channelId": 9,
        "userId": 25,
        "parentId": 19,
        "count": 0,
        "profileImage": "ho",
        "type": "send",
        "writer": "바밤바",
        "content": "댓글",
        "files": null,
        "emojis": [],
        "createdAt": "2024-04-16T00:45:59.88",
        "modifiedAt": null,
        "deleted": false
      }
    ]
  }
}
```

---

## 포럼 채팅 + 파일 업로드

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 파일을 업로드하는 포럼 채팅 |
| **설명** | 파일을 업로드하는 포럼 채팅 |
| **메소드** | `POST` |
| **REST API** | `/api/chat/forum/message/file` |

### Request
```json
{
  "serverId": 1,
  "forumId": 2,
  "channelId": 9,
  "userId": 25,
  "parentId": 0,
  "profileImage": "ho",
  "writer": "바밤바",
  "content": "댓글"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "messageId": 76,
    "forumId": 2,
    "serverId": 1,
    "channelId": 9,
    "userId": 25,
    "parentId": 0,
    "count": 0,
    "profileImage": "ho",
    "writer": "바밤바",
    "content": "댓글",
    "chatType": "FORUM",
    "actionType": "SEND",
    "files": [
      {
        "fileUrl": "https://fittrip-bucket.s3.ap-northeast-2.amazonaws.com/chat/4c209438-faff-437d-a687-d8aaebc79476.png",
        "storeFileName": "chat/4c209438-faff-437d-a687-d8aaebc79476.png",
        "originalFilename": "bd476f6e-b893-4402-8999-749031421f13.png"
      },
      {
        "fileUrl": "https://fittrip-bucket.s3.ap-northeast-2.amazonaws.com/chat/998eabcd-f1a5-4ced-a4f5-32912a3a9142.png",
        "storeFileName": "chat/998eabcd-f1a5-4ced-a4f5-32912a3a9142.png",
        "originalFilename": "테스트이미지.png"
      },
      {
        "fileUrl": "https://fittrip-bucket.s3.ap-northeast-2.amazonaws.com/chat/98ce7c29-2306-4200-962e-dc75c378d932.png",
        "storeFileName": "chat/98ce7c29-2306-4200-962e-dc75c378d932.png",
        "originalFilename": "bd476f6e-b893-4402-8999-749031421f13 (1).png"
      }
    ],
    "createdAt": "2024-05-26T17:46:04.1305033",
    "deleted": false
  }
}
```

---

## 이모지 저장

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 이모지 저장 |
| **설명** | 이모지 저장 |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/ws/chat/emoji/save` |

### Request
(해당 없음)

### Response
(해당 없음)

---

## 이모지 삭제

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 이모지 삭제 |
| **설명** | 이모지 삭제 |
| **메소드** | `WEBSOCKET` |
| **REST API** | `/ws/chat/emoji/delete` |

### Request
(해당 없음)

### Response
(해당 없음)

---

## 유저 텍스트 채널 위치 저장

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 유저 텍스트 채널 위치 저장 |
| **설명** | 반환값은 없고 요청값만 존재 |
| **메소드** | `POST` |
| **REST API** | `/server/user/location` |

### Request
(해당 없음)

### Response
(해당 없음)

---

## 포럼 채팅 개수 조회

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 포럼 별로 포럼에 달린 채팅 개수를 조회 |
| **설명** | 포럼 별로 포럼에 달린 채팅 개수를 조회 |
| **메소드** | `GET` |
| **REST API** | `/feign/forum/messages/count` |

### Request
(해당 없음)

### Response
(해당 없음)

---

## 예외처리

| 항목 | 내용 |
|---|---|
| **설계 완료** | No |

---

## 커뮤니티 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |

---

## 카테고리 있는 채널 생성 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | createChannelWithCategory |
| **설명** | createChannelWithCategory |
| **메소드** | `POST` |
| **REST API** | `http://localhost:8080/channel` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "type": "channel-create",
    "serverId": 1,
    "userId": null,
    "channelId": 4,
    "categoryId": 1,
    "channelType": "CHAT",
    "name": "테스트 채널"
  }
}
```

---

## 카테고리 없는 채널 생성 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | createChannelWithoutCategory |
| **설명** | createChannelWithoutCategory |
| **메소드** | `POST` |
| **REST API** | `http://localhost:8080/channel` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "type": "channel-create",
    "serverId": 1,
    "userId": null,
    "channelId": 5,
    "categoryId": 1,
    "channelType": "CHAT",
    "name": "테스트 채널"
  }
}
```

---

## 서버 업데이트 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | updateServerWithoutOpen |
| **설명** | updateServerWithoutOpen |
| **메소드** | `PATCH` |
| **REST API** | `http://localhost:8080/server` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "type": "server-update",
    "serverId": 1,
    "profile": "http.image.png",
    "name": "example2"
  }
}
```

---

## 서버 삭제 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | deleteServer |
| **설명** | deleteServer |
| **메소드** | `DELETE` |
| **REST API** | `http://localhost:8080/server` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "type": "server-delete",
    "serverId": 3,
    "profile": null,
    "name": "example"
  }
}
```

---

## DM 업데이트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | updateDm |
| **설명** | updateDm |
| **메소드** | `PATCH` |
| **REST API** | `http://localhost:8080/dm` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "type": "dm-update",
    "dmId": 1,
    "name": "hello",
    "profile": null
  }
}
```

---

## 채널 생성 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | createChannelWithCategory |
| **설명** | createChannelWithCategory |
| **메소드** | `POST` |
| **REST API** | `http://localhost:8080/channel` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "type": "channel-create",
    "serverId": 1,
    "userId": null,
    "channelId": 3,
    "categoryId": 1,
    "channelType": "CHAT",
    "name": "테스트 채널"
  }
}
```

---

## 채널 업데이트 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | updateChannel |
| **설명** | updateChannel |
| **메소드** | `PATCH` |
| **REST API** | `http://localhost:8080/channel` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "type": "channel-update",
    "serverId": 1,
    "userId": null,
    "channelId": 1,
    "categoryId": 1,
    "channelType": "CHAT",
    "name": "테스트 업데이트 채널"
  }
}
```

---

## 채널 삭제 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | deleteChannel |
| **설명** | deleteChannel |
| **메소드** | `DELETE` |
| **REST API** | `http://localhost:8080/channel` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "type": "channel-delete",
    "serverId": 1,
    "userId": null,
    "channelId": 1,
    "categoryId": 1,
    "channelType": "CHAT",
    "name": "테스트 업데이트 채널"
  }
}
```

---

## 포럼 생성 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | createForum |
| **설명** | createForum |
| **메소드** | `POST` |
| **REST API** | `http://localhost:8080/forum` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "type": "forum-create",
    "serverId": 1,
    "forumId": 1,
    "channelId": 14,
    "title": "테스트 포럼3",
    "writer": "abc",
    "content": "테스트 포럼3",
    "createAt": "2024-05-20T19:55:16.946008567",
    "updateAt": "2024-05-20T19:55:16.946008567",
    "files": [
      {
        "fileId": 1,
        "fileUrl": "http://image.png"
      },
      {
        "fileId": 2,
        "fileUrl": "http://image.png"
      }
    ]
  }
}
```

---

## 포럼 업데이트 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | updateForum |
| **설명** | updateForum |
| **메소드** | `PATCH` |
| **REST API** | `http://localhost:8080/forum` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "type": "forum-create",
    "serverId": 1,
    "forumId": 1,
    "channelId": 14,
    "title": "테스트 포럼3",
    "writer": "abc",
    "content": "테스트 포럼3",
    "createAt": "2024-05-20T19:55:16.946008567",
    "updateAt": "2024-05-20T19:55:16.946008567",
    "files": [
      {
        "fileId": 1,
        "fileUrl": "http://image.png"
      },
      {
        "fileId": 2,
        "fileUrl": "http://image.png"
      }
    ]
  }
}
```

---

## 포럼 삭제 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | deleteForum |
| **설명** | deleteForum |
| **메소드** | `DELETE` |
| **REST API** | `http://localhost:8080/forum` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "type": "forum-delete",
    "serverId": 1,
    "forumId": 2,
    "channelId": 14,
    "title": null,
    "writer": null,
    "content": null,
    "createAt": null,
    "updateAt": null,
    "files": null
  }
}
```

---

## 카테고리 생성 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | createCategory |
| **설명** | createCategory |
| **메소드** | `POST` |
| **REST API** | `http://localhost:8080/category` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "type": "category-create",
    "serverId": 1,
    "categoryId": 9,
    "name": "채팅채널5"
  }
}
```

---

## 카테고리 업데이트 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | updateCategory |
| **설명** | updateCategory |
| **메소드** | `PATCH` |
| **REST API** | `http://localhost:8080/category` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "type": "category-update",
    "serverId": 1,
    "categoryId": 9,
    "name": "채팅채널12"
  }
}
```

---

## 카테고리 삭제 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | deleteCategory |
| **설명** | deleteCategory |
| **메소드** | `DELETE` |
| **REST API** | `http://localhost:8080/category` |

### Request
(해당 없음)

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "type": "category-delete",
    "serverId": 1,
    "categoryId": 9,
    "name": "채팅채널12"
  }
}
```

---

## 음성 채널 입/퇴장 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | No |

---

## 음성 채널 입장 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 음성 채널 입장 이벤트 |
| **설명** | 음성 채널 입장 이벤트 |
| **메소드** | `POST` |
| **REST API** | `http://localhost:5000/api/sessions/SessionA/connections` |

### Request
```json
{
  "userId": 1,
  "serverId": 1,
  "channelId": 1,
  "voiceConnectionState": "VOICE_JOIN"
}
```

### Response
(해당 없음)

---

## 음성 채널 퇴장 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 음성 채널 퇴장 이벤트 |
| **설명** | 음성 채널 퇴장 이벤트 |
| **메소드** | `DELETE` |
| **REST API** | `http://localhost:5000/api/sessions/SessionA/disconnect` |

### Request
```json
{
  "userId": 1,
  "serverId": 1,
  "channelId": 1,
  "voiceConnectionState": "VOICE_LEAVE"
}
```

### Response
(해당 없음)

---

## 온/오프 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | No |

---

## 유저 접속 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 유저 접속 이벤트 |
| **설명** | 유저 접속 이벤트 |
| **메소드** | `WEBSOCKET` |
| **REST API** | (해당 없음) |

### Request
```json
{
  "userId": 1,
  "type": "CONNECT",
  "state": "ONLINE"
}
```

### Response
(해당 없음)

---

## 유저 접속 끊김 이벤트

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 유저 접속 끊김 이벤트 |
| **설명** | 유저 접속 끊김 이벤트 |
| **메소드** | `WEBSOCKET` |
| **REST API** | (해당 없음) |

### Request
```json
{
  "userId": 1,
  "type": "DISCONNECT",
  "state": "OFFLINE"
}
```

### Response
(해당 없음)


***


# 알림 서버
<img width="1212" alt="스크린샷 2024-06-20 19 29 38" src="https://github.com/hobbytrip/hobbytrip/assets/75834815/8e069b52-3f3c-4fda-92f7-cc0d3a16fa1f">


## DM 알림

| 항목 | 내용 |
|---|---|
| **기능** | DM 알림 |
| **설명** | sse 연결 된 클라이언트쪽으로 실시간 알림 전송, 미수신한 알림을 확인하기 위한 Last-Event-ID존재 헤더가 들어올 수 있고, 들어오지 않을 수 있음 |
| **메소드** | `GET` |
| **REST API** | `api/notice/dm/subscribe` |

### Request
```json
"sse endpoint: api/notice/dm/subscribe"
"RequestHeade: Last-Event-ID"
```

### Response
```json
{
  "알림 주는 유저 ID" : "userID"
  "DmRoomId": "DmRoomId"
  "AlarmTyep: AlarmTyep(enum: DM(DM-ALARM), SERVER(SERVER-ALARM))"
  "Content": "Content"
  "알림 받는 유저(들)": "ReceiverIds"
  "Read" : "isRead (True/false)"
}
```

## Server 알림

| 항목 | 내용 |
|---|---|
| **기능** | Server 알림 |
| **설명** | sse 연결 된 클라이언트쪽으로 실시간 알림 전송, 미수신한 알림을 확인하기 위한 Last-Event-ID존재 헤더가 들어올 수 있고, 들어오지 않을 수 있음 |
| **메소드** | `GET` |
| **REST API** | `api/notice/Server/subscribe` |

### Request
```json
"sse endpoint: api/notice/Server/subscribe"
"RequestHeade: Last-Event-ID"
```

### Response
```json
{
  "알림 주는 유저 ID" : "userID"
  "ServerId": "ServerId"
  "AlarmTyep: AlarmTyep(enum: DM(DM-ALARM), SERVER(SERVER-ALARM)"
  "Content": "Content"
  "알림 받는 유저(들)": "ReceiverIds"
  "Mention : MentionType (enum: EVERYONE(MENTION-EVERYONE), HERE(MENTION-HERE), USER(MENTION-USER)"
  "Read" : "isRead (True/false)"
}
```

## dm 알림 확인

| 항목 | 내용 |
|---|---|
| **기능** | dm 알림 읽음처리 |
| **설명** | dm방에 들어가는 순간 알림을 읽음 처리 하기 때문에 delete 요청을 서버쪽에 보내줍니다. |
| **메소드** | `DELTE` |
| **REST API** | `api/notice/dmRoom/{dmRoomId}` |

### Request
```json
"PathVariable": "dmRoomId(현재 들어간 dm 방 ID)"
"ReqeustParam": "userId"
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": "True,False"
}
```
## server 알림 확인

| 항목 | 내용 |
|---|---|
| **기능** | server 알림 읽음 처리 |
| **설명** | server에 들어가는 순간 알림을 읽음 처리 하기 때문에 delete 요청을 서버쪽에 보내줍니다. |
| **메소드** | `DELTE` |
| **REST API** | `api/notice/server/{serverId}` |

### Request
```json
"PathVariable": "serverId(현재 들어간 server 방 ID)"
"ReqeustParam": "userId"
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": "True,False"
}
```

## server 알림 확인

| 항목 | 내용 |
|---|---|
| **기능** | server 알림 확인 |
| **설명** | server에 들어가는 순간 알림을 읽음 처리 하기 때문에 delete 요청을 서버쪽에 보내줍니다. |
| **메소드** | `DELTE` |
| **REST API** | `api/notice/server/{serverId}` |

### Request
```json
"PathVariable": "serverId(현재 들어간 server 방 ID)"
"ReqeustParam": "userId"
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": "True,False"
}
```

## dm 알림 확인

| 항목 | 내용 |
|---|---|
| **기능** | dm 알림 확인 |
| **설명** | Main View에 알림 띄우기 위한 요청 (디엠방에 읽지 않은 알림이 있으면 빨간불떠야하는 기능) |
| **메소드** | `GET` |
| **REST API** | `api/notice/dm/dmRoomIds` |

### Request
```json
"ReqeustParam": "userId"
"Header" : "Authorization: Bearer {access_token}"
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": "True,False"
}
```

## server 알림 확인

| 항목 | 내용 |
|---|---|
| **기능** | server 알림 확인 |
| **설명** | Main View에 알림 띄우기 위한 요청 (서버에 읽지 않은 알림이 있으면 빨간불떠야하는 기능) |
| **메소드** | `GET` |
| **REST API** | `api/notice/server/serverIds` |

### Request
```json
"ReqeustParam": "userId"
"Header" : "Authorization: Bearer {access_token}"
```

### Response
```json
{
    "success": true,
    "code": 0,
    "message": "Ok",
    "data": "True,False"
}
```


***


# 미디어 시그널링 서버
<img width="1169" alt="스크린샷 2024-06-20 19 16 55" src="https://github.com/hobbytrip/hobbytrip/assets/75834815/c2651d10-3f48-49b8-b888-7e44a67ebb34">

## 세션 생성

| 항목 | 내용 |
|---|---|
| **기능** | 세션 생성 |
| **설명** | 세션 생성 |
| **메소드** | `POST` |
| **REST API** | `/api/sessions` |

### Request
```json
{
  "type": "video",
  "title": "Sample Session"
}
```

### Response
```json
{
  "sessionId": "sessionId",
  "createdAt": "timestamp"
}
```

## 통화 참여

| 항목 | 내용 |
|---|---|
| **기능** | 통화 참여 |
| **설명** | 커넥션 생성 |
| **메소드** | `POST` |
| **REST API** | `/api/sessions/{sessionId}/connections` |

### Request
```json
{
  "userId": "userId",
  "channelId": "channelId",
  "serverId": "serverId"
}
```

### Response
```plaintext
ws://fittrip.site:5443/sessionId=sessionId&token=tok_token
```

## 통화 퇴장

| 항목 | 내용 |
|---|---|
| **기능** | 통화 퇴장 |
| **설명** | 퇴장 |
| **메소드** | `DELETE` |
| **REST API** | `/api/sessions/newSessionId/disconnect` |

### Request
```json
{
  "userId": "userId",
  "sessionId": "sessionId"
}
```

### Response
```json
{
  "status": "success",
  "message": "User has left the session"
}
```


***


## 서버 유저 상태 정보 요청
| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 서버 유저 상태 정보 요청 |
| **설명** | 서버 음성 채널 유저 입,퇴장 상태와 유저 on/off 상태 정보를 반환 |
| **메소드** | `GET` |
| **REST API** | `/api/state/feign/server/user/state?serverId=1&userIds=1,2,3,4,5,6` |

    {
        "voiceChannelUsersState": {
            "1": [13, 22, 11],
            "2": [16, 25],
            "3": [29]
        },
        "usersConnectionState": {
            "1": "OFFLINE",
            "2": "OFFLINE",
            "5": "ONLINE",
            "6": "ONLINE"
        }
    }


## 유저 접속 상태 정보 요청
| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 유저 접속 상태 정보 요청 |
| **설명** | 유저 on/off 상태 정보를 반환 |
| **메소드** | `GET` |
| **REST API** | `/api/state/feign/user/connection/state?userIds=1,2,3,4,5,6,11,12` |

    {
        "usersConnectionState": {
            "1": "OFFLINE",
            "2": "OFFLINE",
            "5": "ONLINE",
            "6": "ONLINE",
            "11": "ONLINE",
            "12": "ONLINE"
        }
    }


## 유저 서버 위치 요청
| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 유저 서버 위치 요청 |
| **설명** | 사용자의 마지막 채널 위치값 반환 |
| **메소드** | `GET` |
| **REST API** | `/api/state/feign/1/1` |

    {
        "channelId": 3
    }

## 유저의 연결 상태 정보 업데이트
| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 유저의 연결 상태 정보 업데이트 |
| **설명** | 유저의 온라인, 오프라인 상태 정보 업데이트(웹 소켓 연결되면 온라인, 끊기면 오프라인) |
| **메소드** | `POST` |
| **REST API** | `/api/state/connection/info` |

    {
        "success": true,
        "code": 0,
        "message": "Ok",
        "data": {
            "userId": 1
        }
    }


***


# 유저 서비스 API 명세서
<img width="1173" alt="스크린샷 2024-06-20 19 15 44" src="https://github.com/hobbytrip/hobbytrip/assets/75834815/6909766c-28aa-46bc-ad97-732d013c9861">

## 로그인

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 로그인 |
| **설명** | 유저 로그인 기능 |
| **메소드** | `POST` |
| **REST API** | `api/user/login` |

### Request
```json
{
  "email": "사용자 이메일",
  "password": "비밀번호"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "email": "사용자 이메일",
    "password": "비밀번호"
  }
}
```

## 회원가입

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 회원가입 |
| **설명** | 유저 회원가입 기능 |
| **메소드** | `POST` |
| **REST API** | `api/user/signup` |

### Request
```json
{
  "email": "사용자 이메일",
  "nickname": "닉네임",
  "username": "사용자명",
  "password": "비밀번호",
  "birthdate": "생년월일",
  "notificationEnabled": "알림 설정 (true/false)"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "userId": "생성된 사용자 ID",
    "email": "사용자 이메일",
    "nickname": "닉네임",
    "username": "사용자명",
    "birthdate": "생년월일",
    "notificationEnabled": "알림 설정(true, false)",
    "createAt": "회원가입 날짜"
  }
}
```


## 로그아웃

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 로그아웃 |
| **설명** | 시큐리티와 logout 경로가 겹치면서 user-logout으로 경로 수정 |
| **메소드** | `POST` |
| **REST API** | `api/user/user-logout` |

### Request
```json
{
  "accesstoken": "accesstoken",
  "refreshtoken": "refreshtoken"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": true
}
```
## 회원탈퇴

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 회원탈퇴 |
| **설명** | 유저 회원 탈퇴 기능 유저 데이터 완전히 삭제 |
| **메소드** | `DELETE` |
| **REST API** | `/api/user/delete` |

### Request
```json
{
  "email" : "이메일",
  "password" : "비밀 번호"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": true
}
```
## 토큰 재발급

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 토큰 재발급 |
| **설명** | 토큰 만료시 재발급 받는 기능 |
| **메소드** | `POST` |
| **REST API** | `/api/user/reissue` |

### Request
```json
{
  "accessToken": "엑세스 토큰",
  "refreshToken": "리프레쉬 토큰"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "accessToken": "엑세스 토큰",
    "refreshToken": "리프레쉬 토큰"
  }
}
```

## 사용자 프로필 조회

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 사용자 프로필 조회 |
| **설명** | 사용자 본인 계정 프로필 조회 |
| **메소드** | `POST` |
| **REST API** | `/api/user/profile` |

### Request
```json
"Header: Authorization: Bearer {access_token}"
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "id": "사용자 ID",
    "name": "사용자명",
    "nickname": "별명",
    "email": "이메일@example.com",
    "profileImage": "프로필 이미지 경로",
    "phone": "010-1234-2123",
    "statusMessage": "상태 메시지",
    "modifiedAt": "2023-03-29T15:00:00Z"
  }
}
```

## 프로필 사진 수정

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 프로필 사진 수정 |
| **설명** | 사용자 본인 프로필 사진 수정 기능 |
| **메소드** | `POST` |
| **REST API** | `/api/user/profile/image` |

### Request
```json
"Header : Authorization: Bearer {access_token}"
"Parameter : image: 업로드 할 이미지 파일 (Form Data)"
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "profileImage": "프로필 사진 URL",
    "modifiedAt": "수정 시간"
  }
}
```

## 프로필 사진 삭제

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 프로필 사진 삭제 |
| **설명** | 사용자 프로필 삭제, 기본 이미지로 변경됨 |
| **메소드** | `GET` |
| **REST API** | `/api/user/profile/image?delete={이미지 경로}` |

### Request
```json
"Header : Authorization: Bearer {access_token}"
"Parameter : key: delete value: 업로드 할 이미지 파일 ( Quary parameter )"
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": true
}
```

## 별명 수정(닉네임)

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 별명 수정(닉네임) |
| **설명** | 사용자 본인 프로필 별명 수정 기능 |
| **메소드** | `PATCH` |
| **REST API** | `/api/user/profile/nickname` |

### Request
```json
{
  "nickname": "새로운 닉네임"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "nickName": "새로운 닉네임",
    "modifiedAt": "2024-04-15T19:46:25.355216"
  }
}
```

## 소개 수정

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 소개 수정 |
| **설명** | 사용자 본인 프로필 소개 수정 기능 |
| **메소드** | `PATCH` |
| **REST API** | `/api/user/profile/statusmessage` |

### Request
```json
{
  "statusMessage": "프로필 상태메시지 내용"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "userId" : "유저 아이디",
    "statusMessage": "프로필 상태메시지 변경 내용",
    "modifiedAt" : "변경 시간"
  }
}
```
## 알림 설정

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 알림 설정 |
| **설명** | 사용자 알림 설정 |
| **메소드** | `PATCH` |
| **REST API** | `/api/user/profile/notification` |

### Request
```json
{
  "notice": "true/false"
}
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": {
    "userId" : "사용자 아이디",
    "notice" : "true/false"
  }
}
```

## 친구 대기 중인 친구 목록

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 친구 대기 중인 친구 목록 |
| **설명** | 대기 중인 친구 목록 조회 기능 |
| **메소드** | `GET` |
| **REST API** | `/api/user/friends/received` |

### Request
```json
"Header: Authorization: Bearer {access_token}"
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": [
    {
      "friendshipId": "친구요청ID(친구ID 아니고, 요청ID)",
      "friendEmail": "친구 이메일",
      "friendName": "친구 이름",
      "status": "대기 상태(WAITTING)",
      "imageUrl": "이미지 링크"
    }
  ]
}
```

## 친구 목록 (온 & 오프라인)

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 친구 목록 (온 & 오프라인) |
| **설명** | 친구 목록 조회 기능, 온/오프라인 친구 확인 가능 |
| **메소드** | `GET` |
| **REST API** | `/api/user/friends/friendList` |

### Request
```json
"Header: Authorization: Bearer {access_token}"
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": [
    {
      "userId": "현재로그인된유저",
      "friendId": "친구 Id(friend.getUserId())",
      "friendImageUrl": "친구의 프로필 링크",
      "friendName": "친구 이름",
      "connectionState" : "(enum: ONLINE, OFFLINE)"
    },
     {
      "userId": "현재로그인된유저",
      "friendId": "친구 Id(friend.getUserId())",
      "friendImageUrl": "친구의 프로필 링크",
      "friendName": "친구 이름",
      "connectionState" : "(enum: ONLINE, OFFLINE)"
    }
  ]
}
```

## 친구 추가

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 친구 추가 |
| **설명** | 친구를 맺고자 하는 사용자에게 요청 전송 |
| **메소드** | `POST` |
| **REST API** | `/api/user/friends/{email}` |

### Request
```json
"PathVariable: email : 요청 보낼 친구의 이메일"
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": "ok"
}
```

## 친구 삭제 및 거절

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 친구 삭제 및 거절 |
| **설명** | 친구의 ID 값으로 친구 삭제 및 거절 |
| **메소드** | `DELETE` |
| **REST API** | `/api/user/friends/delete/{friendshipId}` |

### Request
```json
"PathVariable: friendId : 친구 Id"
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": "ok"
}
```

## 친구 요청 수락

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 친구 요청 수락 |
| **설명** | 친구 요청의 ID 값으로 친구 요청 수락 |
| **메소드** | `POST` |
| **REST API** | `/api/user/friends/approve/{friendshipId}` |

### Request
```json
"PathVariable: friendshipId : 친구 요청 Id"
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": "ok"
}
```

## 친구요청 있는 지 확인

| 항목 | 내용 |
|---|---|
| **설계 완료** | Yes |
| **기능** | 친구요청 있는 지 확인 |
| **설명** | main에서 현재 와 있는 친구 대기 요청이 있는 지 확인 |
| **메소드** | `GET` |
| **REST API** | `/api/user/friends/checkFriendship` |

### Request
```json
"Header: Authorization: Bearer {access_token}"
```

### Response
```json
{
  "success": true,
  "code": 0,
  "message": "Ok",
  "data": "true / false // 요청이 있으면 true, 없으면 fasle"
}
```
