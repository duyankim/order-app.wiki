# 트랜잭션 및 일관성 전략

이벤트 성공/실패 처리 시퀀스 (💥는 retry + DLQ + 보상 트랜잭션이 필요한 포인트)

```mermaid
sequenceDiagram
    participant C as Customer
    participant S as Search
    participant R as Redis
    participant Cat as Catalog
    participant O as Order
    participant P as Payment
    participant PG as External PG Adapter
    participant EB as Event Broker
    participant D as Delivery
    participant DA as External Delivery Adapter

    C->>S: 검색 요청
    S->>R: 캐시 조회
    alt Cache Miss
        S->>Cat: Catalog 조회
    end

    C->>O: 상품 주문
    O->>P: 결제 요청 이벤트 전송 (Kafka) 💥
    P->>PG: 외부 결제 API 호출 💥
    alt 결제 성공
        PG-->>P: 결제 성공 응답
        P->>EB: 결제 완료 이벤트 발행
        EB->>O: 결제 완료 이벤트 수신
        O->>EB: 배송 요청 이벤트 발행
        EB->>D: 배송 요청 이벤트 전달
        D->>DA: 외부 배송사 API 호출 💥
        DA-->>D: 배송 접수 완료
        D->>EB: 배송 상태 변경 이벤트
        EB->>O: 배송 상태 업데이트 이벤트
    else 결제 실패
        PG-->>P: 결제 실패 응답
        P->>EB: 결제 실패 이벤트 발행
        EB->>O: 결제 실패 이벤트 수신
    end
```