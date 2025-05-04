# 📘 API 명세서 (EDA 기반 이커머스 프로젝트)

서비스별 REST API 엔드포인트와 요청/응답 예시를 정리했습니다.

---

## 🛍️ Order Service

### POST `/order/start-order` - 주문 생성

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 새로운 주문 생성             |
| 입력   | userId, productId, count |
| 반환   | orderId, paymentMethod, address |

### POST `/order/finish-order` - 주문 완료

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 주문정보를 업데이트             |
| 입력   | orderId, paymentMethodId, addressId |
| 반환   | void |

### POST `/order/users/{userId}/orders` - 주문건 조회

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 사용자 ID로 주문 조회             |
| 입력   | userId |
| 반환   | ProductOrder |

#### 📤 요청 예시
```json
{
  "memberId": 1,
  "productId": 1001,
  "quantity": 2,
  "address": "서울특별시 강남구 테헤란로 123"
}
```

#### 📥 응답 예시
```json
{
  "orderId": 501,
  "status": "PENDING",
  "createdAt": "2025-05-04T12:34:56",
  "message": "주문이 접수되었습니다."
}
```

---

## 💳 Payment Service

### POST `/payments` - 결제 처리

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 주문 ID 기반 결제 생성        |
| 입력   | orderId, paymentMethod, amount |
| 반환   | 결제 ID, 상태, 결제 시각       |

#### 📤 요청 예시
```json
{
  "orderId": 501,
  "paymentMethod": "CARD",
  "amount": 39000
}
```

#### 📥 응답 예시
```json
{
  "paymentId": 9001,
  "status": "COMPLETED",
  "paidAt": "2025-05-04T12:35:45",
  "message": "결제가 완료되었습니다."
}
```

---

## 🚚 Delivery Service

### POST `/deliveries` - 배송 생성

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 결제 완료 후 배송 생성         |
| 입력   | orderId, recipient, address |
| 반환   | 배송 ID, 상태, 예상 도착일     |

#### 📤 요청 예시
```json
{
  "orderId": 501,
  "recipient": "김도연",
  "address": "서울특별시 강남구 테헤란로 123"
}
```

#### 📥 응답 예시
```json
{
  "deliveryId": 3001,
  "status": "PREPARING",
  "estimatedArrival": "2025-05-06",
  "message": "배송 준비 중입니다."
}
```

---

## 🛒 Catalog Service

### GET `/products/{id}` - 상품 상세 조회

| 구분   | 내용             |
|--------|------------------|
| 설명   | 특정 상품 상세 정보 조회 |
| 입력   | PathVariable: id |
| 반환   | 상품 정보         |

#### 📥 응답 예시
```json
{
  "productId": 1001,
  "name": "게이밍 키보드",
  "price": 19500,
  "stock": 25,
  "description": "RGB 백라이트 탑재된 기계식 키보드"
}
```

---

## 👤 Member Service

### POST `/members` - 회원 가입

| 구분   | 내용                   |
|--------|------------------------|
| 설명   | 신규 회원 등록            |
| 입력   | name, email, password |
| 반환   | 회원 ID, 메시지           |

#### 📤 요청 예시
```json
{
  "name": "김도연",
  "email": "doyeon@example.com",
  "password": "encrypted_password"
}
```

#### 📥 응답 예시
```json
{
  "memberId": 1,
  "message": "회원 가입이 완료되었습니다."
}
```

---

## 🔍 Search Service

### GET `/search/products?keyword=키보드` - 상품 검색

| 구분   | 내용             |
|--------|------------------|
| 설명   | 키워드 기반 상품 검색    |
| 입력   | RequestParam: keyword |
| 반환   | 검색된 상품 목록        |

#### 📥 응답 예시
```json
[
  {
    "productId": 1001,
    "name": "게이밍 키보드",
    "price": 19500
  },
  {
    "productId": 1002,
    "name": "무선 키보드",
    "price": 25900
  }
]
```