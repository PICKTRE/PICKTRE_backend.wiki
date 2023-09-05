# 회원 단일 조회

## Member 단일 조회 API

### 요약

- **URL:** `/api/members/{msrl}`
- **HTTP 메서드:** GET

### 요청

- **요청 예시:**

    ```http
    GET /api/members/1
    ```

- **요청 매개변수:**

    - `{msrl}` (경로 매개변수): 조회하려는 회원(Member)의 고유 식별 번호(msrl).

### 응답

- **성공 시 응답 코드:** 0 OK

#### 응답 본문 (성공 시):

```json
{
    "success": true,
    "code": 0,
    "msg": "성공하였습니다.",
    "data": {
        "mail": "hys339631@gmail.com",
        "username": "황효성",
        "picture": "https://lh3.googleusercontent.com/a/AAcHTtdreBhLg2qe89Gm1tKyKhovaLpqpWlsx1afw5Lb2_Z0uw=s96-c",
        "memberTier": "TIER1",
        "tierPath": "https://kr.object.ncloudstorage.com/picktreimages/KakaoTalk_Photo_2023-08-23-01-48-56%20002.png",
        "trashCount": 0,
        "rewardPoints": 0,
        "todayReward": 0
    }
}
```



# 회원 전체 조회

## Member 전체 조회 API

### 요약

- **URL:** `/api/members`
- **HTTP 메서드:** GET

### 요청

- **요청 예시:**

    ```http
    GET /api/members
    ```

### 응답

- **성공 시 응답 코드:** 200 OK

#### 응답 본문 (성공 시):

```json
{
    "success": true,
    "code": 0,
    "msg": "성공하였습니다.",
    "list": [
        {
            "mail": "hys339631@gmail.com",
            "username": "황효성",
            "picture": "https://lh3.googleusercontent.com/a/AAcHTtdreBhLg2qe89Gm1tKyKhovaLpqpWlsx1afw5Lb2_Z0uw=s96-c",
            "memberTier": "TIER1",
            "tierPath": "https://kr.object.ncloudstorage.com/picktreimages/KakaoTalk_Photo_2023-08-23-01-48-56%20002.png",
            "trashCount": 0,
            "rewardPoints": 0,
            "todayReward": 0
        },
        {
            "mail": "hysee2@knu.ac.kr",
            "username": "황효성",
            "picture": "https://lh3.googleusercontent.com/a/AAcHTteLwHdNGPAJscA2n7tqUBUPMMrnZn1u6RfKHA1lUyGv=s96-c",
            "memberTier": "TIER1",
            "tierPath": "https://kr.object.ncloudstorage.com/picktreimages/KakaoTalk_Photo_2023-08-23-01-48-56%20002.png",
            "trashCount": 0,
            "rewardPoints": 0,
            "todayReward": 0
        }
    ]
}
```

- **응답 필드:**

- `success` (boolean): 요청이 성공적으로 처리되었는지 나타내는 플래그. 성공한 경우 `true`, 그렇지 않으면 `false`.
- `code` (number): 요청 처리 결과에 대한 상태 코드. 성공한 경우 `0`을 사용하고, 실패한 경우 다른 코드를 사용할 수 있습니다.
- `msg` (string): 요청 처리 결과에 대한 간단한 메시지. 예를 들어, "성공하였습니다."와 같은 메시지입니다.
- `data` (object): 응답 데이터 객체.

    - `mail` (string): 회원의 이메일 주소.
    - `username` (string): 회원의 사용자 이름.
    - `picture` (string): 회원의 프로필 사진 URL.
    - `memberTier` (string): 회원의 등급.
    - `tierPath` (string): 회원 등급에 따른 아이콘 이미지 URL.
    - `trashCount` (number): 회원의 쓰레기 수량.
    - `rewardPoints` (number): 회원의 리워드 포인트.
    - `todayReward` (number): 오늘 획득한 리워드 포인트.

이렇게 응답 필드를 마크다운 문법으로 작성했습니다. 필요한 추가 정보가 있으면 알려주세요.


