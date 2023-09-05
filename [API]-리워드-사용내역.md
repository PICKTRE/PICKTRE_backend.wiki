# 리워드 사용 내역 조회

## Reward 사용내역 조회 API

### 요약

- **URL:** `/api/reward-transactions/{msrl}`
- **HTTP 메서드:** GET

### 요청

- **요청 예시:**

    ```http
    GET /api/reward-transactions/123
    ```

- **요청 매개변수:**

    - `{msrl}` (경로 매개변수): 조회하려는 회원(Member)의 고유 식별 번호(msrl).

### 응답

- **성공 시 응답 코드:** 200 OK
- **실패 시 응답 코드:** 404 Not Found (만약 해당 회원이나 사용 내역이 없는 경우)

#### 응답 본문 (성공 시):

```json
{
  "code": 200,
  "message": "Success",
  "data": [
    {
      "transactionId": 1,
      "transactionType": "Reward Redemption",
      "description": "Used 100 reward points for order #12345",
      "transactionDate": "2023-08-15 10:30:45",
      "amount": -100
    },
    {
      "transactionId": 2,
      "transactionType": "Reward Earning",
      "description": "Earned 50 reward points for purchase #67890",
      "transactionDate": "2023-08-16 14:20:15",
      "amount": 50
    }
  ]
}