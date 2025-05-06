# 도메인 모델

```mermaid
classDiagram
    %% Order Service
    class ProductOrder {
        +Long orderId
        +Long userId
        +Long productId
        +Long quantity
        +OrderStatus orderStatus
        +Long paymentId
        +Long deliveryId
    }

    %% Delivery Service
    class Delivery {
        +Long deliveryId
        +Long orderId
        +String productName
        +Long productCount
        +String address
        +DeliveryStatus deliveryStatus
    }

    class UserAddress {
        +Long addressId
        +Long userId
        +String address
        +String alias
    }

    %% Catalog Service
    class Product {
        +Long productId
        +Long sellerId
        +String name
        +String description
        +Long price
        +Long stockCount
        +List<String> tags
    }

    %% Member Service
    class UserEntity {
        +Long userId
        +String loginId
        +String userName
    }

    %% Payment Service
    class Payment {
        +Long paymentId
        +Long orderId
        +Long userId
        +Long amount
        +PaymentStatus paymentStatus
        +PaymentMethod paymentMethod
    }

    class PaymentMethod {
        +Long paymentMethodId
        +Long userId
        +PaymentMethodType type
        +String details
    }

    %% Relationships
    ProductOrder "1" -- "1" Delivery : has
    ProductOrder "1" -- "1" Payment : has
    ProductOrder "1" -- "1" Product : references
    ProductOrder "1" -- "1" UserEntity : belongs to
    Delivery "1" -- "1" UserAddress : uses
    Payment "1" -- "1" PaymentMethod : uses
    PaymentMethod "1" -- "1" UserEntity : belongs to
    Product "1" -- "1" UserEntity : sold by
```