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
