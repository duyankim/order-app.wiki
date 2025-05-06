# 📘 API 명세서 (EDA 기반 이커머스 프로젝트)

서비스별 REST API 엔드포인트와 요청/반환 예시입니다.

---

## 🛍️ Order Service

역할: 주문처리를 수행하고 상태를 관리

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

### GET `/order/users/{userId}/orders` - 주문건 조회

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 사용자 ID로 주문 조회             |
| 입력   | userId |
| 반환   | List<ProductOrder> (orderId, userId, productId, count, orderStatus, paymentId, deliveryId)|

### GET `/order/orders/{orderId}` - 주문건 조회

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 주문 ID로 주문 조회             |
| 입력   | orderId |
| 반환   | orderId, userId, productId, count, orderStatus, paymentId, deliveryId, paymentStatus, deliveryStatus |

---

## 💳 Payment Service

역할: 결제 처리와 관련된 작업을 한다.

### POST `/payments/methods` - 결제 수단 등록

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 카드, 이체 등 결제수단 등록        |
| 입력   | userId, paymentMethodType, creditCardNumber |
| 반환   | paymentMethodId, userId, paymentMethodType, creditCardNumber |

### POST `/payments/process-payment` - 결제 처리

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 결제 진행       |
| 입력   | userId, orderId, amountKRW, paymentMethodId |
| 반환   | paymentId, userId, orderId, amountKRW, paymentMethod, paymentData, paymentData, referenceCode |

### GET `/payment/users/{userId}/first-method` - 결제 수단 조회

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 사용자의 기본 결제수단 조회             |
| 입력   | userId |
| 반환   | paymentMethodId, userId, paymentMethodType, creditCardNumber|

### GET `/payment/payments/{paymentId}` - 결제건 조회

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 결제 id로 결제건 조회             |
| 입력   | paymentId |
| 반환   | paymentId, userId, orderId, amountKRW, paymentMethod, paymentData, paymentData, referenceCode|

---

## 🚚 Delivery Service

역할: 주문 완료된 제품의 배송 상태 관리

### POST `/delivery/addresses` - 배송지 등록

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 새로운 배송지 주소 등록             |
| 입력   | userId, address, alias |
| 반환   | UserAddress (addressId, userId, address, alias) |

### POST `/delivery/process-delivery` - 배송 처리

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 주문에 대한 배송 처리 시작             |
| 입력   | orderId, productName, productCount, address |
| 반환   | Delivery (deliveryId, orderId, productName, productCount, address, deliveryStatus) |

### GET `/delivery/deliveries/{deliveryId}` - 배송건 조회

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 배송 ID로 배송 정보 조회             |
| 입력   | deliveryId |
| 반환   | Delivery (deliveryId, orderId, productName, productCount, address, deliveryStatus) |

### GET `/delivery/address/{addressId}` - 배송지 조회

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 배송지 ID로 배송지 정보 조회             |
| 입력   | addressId |
| 반환   | UserAddress (addressId, userId, address, alias) |

### GET `/delivery/users/{userId}/first-address` - 사용자 기본 배송지 조회

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 사용자의 기본 배송지 정보 조회             |
| 입력   | userId |
| 반환   | UserAddress (addressId, userId, address, alias) |


---

## 👤 Member Service

역할: 회원 등록 관리와 인증

### POST `/member/registration` - 회원 가입

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 새로운 회원 등록             |
| 입력   | loginId, userName |
| 반환   | UserEntity (userId, loginId, userName) |

### PUT `/member/users/{userId}/modify` - 회원 정보 수정

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 회원 정보 수정             |
| 입력   | userId, userName |
| 반환   | UserEntity (userId, loginId, userName) |

### POST `/member/users/{loginId}/login` - 로그인

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 로그인 ID로 회원 정보 조회             |
| 입력   | loginId |
| 반환   | UserEntity (userId, loginId, userName) |

---


## 🛒 Catalog Service

역할: 상품 정보 관리

### POST `/catalog/products` - 상품 등록

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 새로운 상품 등록             |
| 입력   | sellerId, name, description, price, stockCount, tags |
| 반환   | Product (productId, sellerId, name, description, price, stockCount, tags) |

### DELETE `/catalog/products/{productId}` - 상품 삭제

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 상품 ID로 상품 삭제             |
| 입력   | productId |
| 반환   | void |

### GET `/catalog/products/{productId}` - 상품 조회

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 상품 ID로 상품 정보 조회             |
| 입력   | productId |
| 반환   | Product (productId, sellerId, name, description, price, stockCount, tags) |

### GET `/catalog/sellers/{sellerId}/products` - 판매자별 상품 조회

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 판매자 ID로 등록된 상품 목록 조회             |
| 입력   | sellerId |
| 반환   | List<Product> (productId, sellerId, name, description, price, stockCount, tags) |

### GET `/catalog/products/{productId}/decreaseStockCount` - 재고 감소

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 상품의 재고 수량 감소             |
| 입력   | productId, decreaseCount |
| 반환   | Product (productId, sellerId, name, description, price, stockCount, tags) |


---

## 🔍 Search Service

역할: Redis를 사용한 캐시 기반 상품 검색

### POST `/search/addTagCache` - 태그 캐시 추가

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 상품의 태그 정보를 캐시에 추가             |
| 입력   | productId, tags |
| 반환   | void |

### POST `/search/removeTagCache` - 태그 캐시 제거

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 상품의 태그 정보를 캐시에서 제거             |
| 입력   | productId, tags |
| 반환   | void |

### POST `/search/tags/{tag}/productIds` - 태그별 상품 ID 조회

| 구분   | 내용                       |
|--------|----------------------------|
| 설명   | 특정 태그를 가진 상품들의 ID 목록 조회             |
| 입력   | tag |
| 반환   | List<Long> (productId 목록) |

