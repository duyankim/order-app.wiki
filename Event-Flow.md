# 이벤트 흐름

![Event flow](https://github.com/user-attachments/assets/4eb1cad5-ea27-41cc-bb07-f878642b5d91)

## 이벤트 발행 패턴

![Event flow](https://github.com/user-attachments/assets/4fd71306-ba9b-4599-b338-98f2615d77aa)

- Transactional Outbox Pattern으로 트랜잭션이 성공할 경우 outbox 테이블에 저장
- Polling Publisher Pattern으로 주문 메시지 폴링 배치 모듈에서 메세지 발행
