# 트랜잭션 및 일관성 전략

주문 배송 이벤트 성공/실패 처리 시퀀스 (💥는 retry + DLQ + 보상 트랜잭션이 필요한 포인트)

```mermaid
sequenceDiagram
    participant C as Customer
    participant O as Order
    participant P as Payment
    participant PG as External PG Adapter
    participant EB as Event Broker
    participant D as Delivery
    participant DA as External Delivery Adapter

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


결제 이벤트 retry + DLQ 시퀀스

```mermaid
sequenceDiagram
    participant O as Order Service
    participant K as Kafka Broker
    participant P as Payment Service
    participant PG as External PG Adapter
    participant R as Retry Topic
    participant DLQ as DLQ Topic
    participant A as Alert / 보상 핸들러

    O->>K: 결제요청 이벤트 전송 (payment.request)
    K->>P: 결제요청 메시지 전달

    P->>PG: PG사 API 호출 💥
    alt 성공
        PG-->>P: 결제 완료
        P->>K: 결제 완료 이벤트 전송
    else 실패 (예외 발생)
        P-->>K: 예외 발생, 재시도 준비
        K->>R: Retry Topic으로 이동 (1차 재시도)
        R->>P: 메시지 재전송
        P->>PG: 재시도 호출 💥

        alt 재시도 모두 실패
            R->>DLQ: 메시지 최종 이동
            DLQ->>A: DLQ Consumer 수신
            A->>O: 보상 트랜잭션 수행 (예: 주문 취소)
            A->>알림 시스템: 장애 알림 전송
        else 재시도 성공
            PG-->>P: 결제 완료
            P->>K: 결제 완료 이벤트 재전송
        end
    end
```