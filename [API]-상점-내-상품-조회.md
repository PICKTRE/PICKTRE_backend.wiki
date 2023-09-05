# 상품 전체 조회

## 상품 전체 조회 API

### 요약

- **URL:** `/api/products`
- **HTTP 메서드:** GET

### 요청

- **요청 예시:**

    ```http
    GET /api/products
    ```

### 응답

- **성공 시 응답 코드:** 200 OK


- **응답 본문 (성공 시):**

```json
{
  "success": true,
  "code": 0,
  "msg": "상품 조회에 성공하였습니다.",
  "list": [
    {
      "productId": 3,
      "productName": "PICKTRE SpringNote",
      "imagePath": "https://kr.object.ncloudstorage.com/picktreimages/product/KakaoTalk_Photo_2023-08-22-15-40-50.png",
      "price": 4000,
      "quantity": 50,
      "viewCount": 143
    },
    {
      "productId": 4,
      "productName": "PICKTRE Gray T-Shirt",
      "imagePath": "https://kr.object.ncloudstorage.com/picktreimages/product/KakaoTalk_Photo_2023-08-22-15-40-32%20002.png",
      "price": 10000,
      "quantity": 50,
      "viewCount": 100
    },
    {
      "productId": 7,
      "productName": "PICKTRE Key ring",
      "imagePath": "https://kr.object.ncloudstorage.com/picktreimages/product/KakaoTalk_Photo_2023-08-22-15-40-33%20006.png",
      "price": 8000,
      "quantity": 50,
      "viewCount": 21
    }
  ]
}
```
- **응답 필드 (성공 시):**

    - `success` (boolean): 성공 여부를 나타내는 플래그. `true`가 성공, `false`가 실패를 의미합니다.
    - `code` (number): 상태 코드. 성공 시 `0`, 실패 시 다른 코드가 반환됩니다.
    - `msg` (string): 간단한 성공 또는 실패 메시지.
    - `list` (array): 조회된 상품 목록.
        - `productId` (number): 상품의 고유 식별 번호.
        - `productName` (string): 상품 이름.
        - `imagePath` (string): 상품 이미지 파일 경로.
        - `price` (number): 상품 가격.
        - `quantity` (number): 상품 수량.
        - `viewCount` (number): 상품 조회 수.

- **응답 필드 (실패 시):**

    - `success` (boolean): 성공 여부를 나타내는 플래그. `false`가 실패를 의미합니다.
    - `code` (number): 상태 코드. `0` 이외의 코드가 반환됩니다.
    - `msg` (string): 실패 메시지.


# 상품 상세 조회

## 상품 단일 조회 API

### 요약

- **URL:** `/api/products/{msrl}`
- **HTTP 메서드:** GET

### 요청

- **요청 예시:**

  ```http
  GET /api/products/123
  ```
- **요청 매개변수:**

- `{msrl}` (경로 매개변수): 조회하려는 상품의 고유 식별 번호(msrl).

### 응답

- **성공 시 응답 코드:** 200 OK
- **실패 시 응답 코드:** 404 Not Found (상품이 없는 경우)

- **응답 본문 (성공 시):**

```json
{
    "success": true,
    "code": 0,
    "msg": "성공하였습니다.",
    "data": {
        "productId": 1,
        "productName": "PICKTRE PEN",
        "imagePath": "https://kr.object.ncloudstorage.com/picktreimages/product/KakaoTalk_Photo_2023-08-22-15-40-32%20001.png",
        "price": 3000,
        "quantity": 50,
        "viewCount": 2
    }
}
```
- **응답 필드:**

- `success` (boolean): 요청이 성공적으로 처리되었는지 나타내는 플래그. 성공한 경우 `true`, 그렇지 않으면 `false`.
- `code` (number): 요청 처리 결과에 대한 상태 코드. 성공한 경우 `0`을 사용하고, 실패한 경우 다른 코드를 사용할 수 있습니다.
- `msg` (string): 요청 처리 결과에 대한 간단한 메시지. 예를 들어, "상품 조회에 성공하였습니다." 또는 "상품 조회에 실패했습니다."와 같은 메시지입니다.
- `data` (object): 상품 정보가 포함된 객체.
  - `productId` (number): 상품의 고유 식별 번호.
  - `productName` (string): 상품 이름.
  - `imagePath` (string): 상품 이미지 파일 경로.
  - `price` (number): 상품 가격.
  - `quantity` (number): 상품 수량.
  - `viewCount` (number): 상품 조회 수.

# 인기별 상품 조회
