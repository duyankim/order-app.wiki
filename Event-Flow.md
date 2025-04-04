# 이벤트 흐름

![Documentation and Implementation Level 2](https://github.com/user-attachments/assets/3a6ec409-d5e3-4ef7-90ca-4556ad34f5ca)

## 이벤트 발행 패턴

![Event flow](https://github.com/user-attachments/assets/4fd71306-ba9b-4599-b338-98f2615d77aa)

- Transactional Outbox Pattern으로 트랜잭션이 성공할 경우 outbox 테이블에 저장
- Polling Publisher Pattern으로 주문 메시지 폴링 배치 모듈에서 메세지 발행
