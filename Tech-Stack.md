### 🛠️ **기술 스택 정리 **

#### 📦 **백엔드 프레임워크**

* **Spring Boot 3.4.4**
* **Spring Data JPA**
* **Spring Web**
* **Spring Cloud OpenFeign** (서버 간 통신, 마이크로서비스 간 API 호출용)

#### ☁️ **클라우드/마이크로서비스 관련**

* **Spring Cloud**

  * OpenFeign을 포함하여 마이크로서비스 간 통신 지원

#### 🧵 **비동기 메시징**

* **Apache Kafka**

  * `spring-kafka` 사용

#### 🧩 **직렬화 / 통신 프로토콜**

* **Protocol Buffers (protobuf)**

  * Gradle 플러그인: `com.google.protobuf` 사용

#### 🧾 **문서화**

* **SpringDoc OpenAPI 2.3.0**

  * API 스펙 자동 문서화 (Swagger UI 제공)

#### 🧪 **테스트**

* **Spring Boot Test**
* **JUnit Platform**

#### 💾 **데이터베이스**

* **MySQL**
* **Redis**
* **Cassandra**

#### 💡 **개발 언어 및 버전**

* **Java 17**

#### 📚 **기타 유틸**

* **Lombok**

  * 반복되는 코드 제거 (`@Getter`, `@Builder` 등)
  * `compileOnly` 및 `annotationProcessor`로 설정