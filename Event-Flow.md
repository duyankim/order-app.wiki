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

#### 트랜잭션 아웃박스 패턴을 이용한 주문 생성과 수량 감소

- Transactional Outbox Pattern으로 트랜잭션이 성공할 경우 outbox 테이블에 저장
- Polling Publisher Pattern으로 주문 메시지 폴링 배치 모듈에서 메세지 발행

트랜잭션 아웃박스 패턴을 사용하여 결제 완료와 주문 상태 변경을 구현할 때, 다음과 같이 동작합니다.

결제(Payment) 서비스에서 결제 작업을 시작합니다. 결제 정보는 데이터베이스에 저장되며, 해당 작업은 트랜잭션 내에서 처리됩니다.

결제 처리 작업이 성공하면 결제 서비스는 결제 완료 이벤트를 메시지 브로커(Kafka 등)를 통해 발행합니다. 이 이벤트는 다른 마이크로서비스에게 결제가 완료되었음을 알립니다.

주문(Order) 서비스는 결제 완료 이벤트를 구독하고, 해당 이벤트를 수신하여 주문 상태를 결제완료로 변경시킵니다. 이때, 주문상태를 결제완료로 변경하는 작업은 외부 시스템과의 통신이 필요하므로 트랜잭션 아웃박스 패턴을 사용합니다. 결제완료 트랜잭션과는 별개로 처리됩니다.

이러한 방식으로 트랜잭션 아웃박스 패턴을 사용하면 주문 생성과 수량 감소를 각각의 마이크로서비스에서 독립적으로 처리할 수 있습니다. 데이터베이스 트랜잭션은 각 마이크로서비스 내에서 유지되며, 외부 시스템과의 통신은 트랜잭션 아웃박스 패턴을 활용하여 안전하게 처리됩니다.