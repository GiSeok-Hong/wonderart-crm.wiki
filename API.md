## API

로그인 | 선생님 | 학생 | 시간표
-- | -- | -- | --
[login](https://github.com/GiSeok-Hong/wonderart-crm/wiki/API#login) | teacher | student | schedule

<br />

## login
Method | 요청 URL | Descriptions
-- | -- | -- 
POST | /api/login | [로그인](https://github.com/GiSeok-Hong/wonderart-crm/wiki/API#%EB%A1%9C%EA%B7%B8%EC%9D%B8)

<br />


***

### 로그인
* 프론트에서 메일주소, 비밀번호를 이용해 로그인합니다. 백엔드에서는 유저의 정보와 토큰을 반환합니다.

**Request**
Method | 요청 URL 
-- | -- 
POST | /api/login 

**Request Header**
Parameter | Type | 필수 여부 | Description
-- | -- | -- | --
Content-Type | String | 필수 | application/json

**Request Body**
Parameter | Type | 필수 여부 | Description
-- | -- | -- | --
username | String | 필수 | 유저(선생님)의 이메일입니다.
password | String | 필수 | 유저(선생님)의 비밀번호입니다.

<br />

**Response**
* Success
```
{
    "user": {
        "message": "로그인에 성공하였습니다.",
        "success": true,
        "status": 200,
        "result": {
            "id": 1,
            "name": "마스터계정",
            "phone": "01012345678",
            "email": "hgsok3056@naver.com",
            "role": "MASTER",
            "accessToken": "eyJhbGciOiJ"
        },
        "iat": 1696056985,
        "exp": 1698648985,
        "jti": "a5608485-61a7-4576-a97a-e95979c4ed7d"
    },
    "expires": "2023-10-30T06:56:25.430Z"
}
```
* Fail
```
{}
```
**Response Elements**
필드 | Type | 필수 여부 | Description
-- | -- | -- | --
user | Object | 필수 | 유저(선생님)의 상세정보

[⬆ 맨 위로](https://github.com/GiSeok-Hong/wonderart-crm/wiki/API#api)



<br /><br /><br />
## Reference
* [kakaoenterprise - [TW] API 문서 톺아보기](https://tech.kakaoenterprise.com/127)
