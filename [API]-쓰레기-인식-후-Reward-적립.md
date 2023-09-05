# Reward 적립

## Reward 적립 API

### 요약

- **URL:** `/api/rewards`
- **HTTP 메서드:** POST

### 요청

- **요청 예시:**

    ```http
    POST /api/rewards
    Content-Type: application/json
    ```

- **요청 바디 (Request Body):**

    - `trashRequest` (JSON 바디): Reward 적립을 위한 데이터를 담은 JSON 형식의 데이터.

- **예시:**

    ```json
    {
      "memberId": 123,
      "trashName": "종이 쓰레기",
      "reward": 10
    }
    ```

### 요청 필드 (Request Fields):

- `memberId` (number, 필수): Reward를 적립하는 회원의 고유 식별 번호.
- `trashName` (string, 필수): Reward를 적립하는 쓰레기의 이름.
- `reward` (number, 필수): 적립할 Reward 포인트.

### 응답

- **성공 시 응답 코드:** 200 OK
- **실패 시 응답 코드:** 400 Bad Request (올바르지 않은 요청 등)

#### 응답 본문 (성공 시):

```json
{
  "success": true,
  "code": 0,
  "msg": "Reward가 성공적으로 적립되었습니다."
}
