# 📘 API 명세서 (EDA 기반 이커머스 프로젝트)

서비스별 REST API 엔드포인트와 요청/반환 예시입니다.

---

## 🛍️ Order Service

### POST `/order/start-order` - 주문 생성

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 새로운 주문 생성             |
| 입력   | StartOrderDto (userId, productId, count) |
| 반환   | StartOrderResponseDto (orderId, paymentMethod, address) |

### POST `/order/finish-order` - 주문 완료

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 주문정보를 업데이트             |
| 입력   | FinishOrderDto (orderId, paymentMethodId, addressId) |
| 반환   | void |

### POST `/order/users/{userId}/orders` - 주문건 조회

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 사용자 ID로 주문 조회             |
| 입력   | userId |
| 반환   | List<ProductOrder> (orderId, userId, productId, count, orderStatus, paymentId, deliveryId)|

### POST `/order/orders/{orderId}` - 주문건 조회

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 주문 ID로 주문 조회             |
| 입력   | orderId |
| 반환   | ProductOrderDetailDto (orderId, userId, productId, count, orderStatus, paymentId, deliveryId, paymentStatus, deliveryStatus) |

---

## 💳 Payment Service

### POST `/payments` - 결제 처리

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 주문 ID 기반 결제 생성        |
| 입력   | orderId, paymentMethod, amount |
| 반환   | 결제 ID, 상태, 결제 시각       |

---

## 🚚 Delivery Service

### POST `/deliveries` - 배송 생성

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 결제 완료 후 배송 생성         |
| 입력   | orderId, recipient, address |
| 반환   | 배송 ID, 상태, 예상 도착일     |


---

## 🛒 Catalog Service

### GET `/products/{id}` - 상품 상세 조회

| 구분   | 내용             |
|--------|------------------|
| 설명   | 특정 상품 상세 정보 조회 |
| 입력   | PathVariable: id |
| 반환   | 상품 정보         |


---

## 👤 Member Service

### POST `/members` - 회원 가입

| 구분   | 내용                   |
|--------|------------------------|
| 설명   | 신규 회원 등록            |
| 입력   | name, email, password |
| 반환   | 회원 ID, 메시지           |

---

## 🔍 Search Service

### GET `/search/products?keyword=키보드` - 상품 검색

| 구분   | 내용             |
|--------|------------------|
| 설명   | 키워드 기반 상품 검색    |
| 입력   | RequestParam: keyword |
| 반환   | 검색된 상품 목록        |
