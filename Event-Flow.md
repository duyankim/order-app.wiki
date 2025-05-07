# 이벤트 흐름

![Event flow (1)](https://github.com/user-attachments/assets/b5a9befb-7d6a-401a-a376-5fd38567dd29)

```mermaid
sequenceDiagram
participant Client
participant Order
participant Payment
participant Delivery
participant Catalog

Client->>Order: 주문 요청(상품 정보)
Order->>Payment: 결제 수단 조회
Payment-->>Order: 결제 수단 정보
Order->>Delivery: 배송지 조회
Delivery-->>Order: 배송지 정보
Order->>Payment: 결제 요청 (결제 수단, orderId)
Payment-->>Order: 결제 처리 결과
Order->>Delivery: 배송 요청 (orderId, 배송지 ID)
Delivery-->>Order: 배송 요청 결과
Order->>Catalog: 재고 수량 감소
Catalog-->>Order: 재고 수량 변경 응답
Order-->>Client: 주문 처리 결과
```

---

## 이벤트 구조
### Catalog → Search

이벤트 이름 | 설명 | 필드
-- | -- | --
ProductCreated | 상품이 새로 등록됨 | productId, tags
ProductDeleted | 상품이 삭제됨 | productId, tags

### Order → Payment

이벤트 이름 | 설명 | 필드
-- | -- | --
PaymentRequested | 주문에 대한 결제 요청 | orderId, userId, amountKRW, paymentMethodId

### Payment → Order

이벤트 이름 | 설명 | 필드
-- | -- | --
PaymentCompleted | 결제 완료됨 | orderId, paymentId, paymentStatus


### Order → Delivery

이벤트 이름 | 설명 | 필드
-- | -- | --
DeliveryRequested | 배송 시작 요청 | orderId, productName, productCount, address


### Delivery → Order

이벤트 이름 | 설명 | 필드
-- | -- | --
DeliveryStatusChanged | 배송 상태가 변경됨 | orderId, deliveryId, deliveryStatus


---

## 이벤트 발행 패턴

![Event flow](https://github.com/user-attachments/assets/4fd71306-ba9b-4599-b338-98f2615d77aa)

- Transactional Outbox Pattern으로 트랜잭션이 성공할 경우 outbox 테이블에 저장
- Polling Publisher Pattern으로 주문 메시지 폴링 배치 모듈에서 메세지 발행
