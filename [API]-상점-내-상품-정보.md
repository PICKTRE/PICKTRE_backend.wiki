# 상품 등록

## 상품 등록 API

### 요약

- **URL:** `/api/products`
- **HTTP 메서드:** POST

### 요청

- **요청 예시:**

    ```http
    GET /api/products
    Content-Type: multipart/form-data; boundary=--------------------------697774127785263894562294
    ```

- **요청 바디(Request Body):**

    - `productRequest` (파트): 상품 정보를 담은 JSON 형식의 데이터
    - `file` (파트): 상품 이미지 파일

- **예시:**
```json
{
  "productName": "샘플 상품",
  "price": 5000,
  "quantity": 10
}

```

### 응답

- **성공 시 응답 코드:** 200 OK
- **실패 시 응답 코드:** 404 Not Found (만약 해당 회원이나 사용 내역이 없는 경우)

#### 응답 본문 (성공 시):

```json
{
  "success": true,
  "code": 0,
  "msg": "상품이 성공적으로 등록되었습니다."
}

```

#### 응답 본문 (실패 시):

```json
{
  "success": false,
  "code": -1,
  "msg": "상품 등록에 실패했습니다."
}
```


# 상품 수정

# 상품 삭제