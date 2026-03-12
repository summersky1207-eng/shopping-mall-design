# 데이터베이스 설계

## 1. 데이터베이스 선택

| DB | 용도 | 이유 |
|----|----|------|
| **PostgreSQL** | 트랜잭션, OLTP | ACID, JSON, 확장성 |
| **Redis** | 세션, 캐시 | 고속, In-Memory |
| **Elasticsearch** | 텍스트 검색 | 전문 검색, 로그 |
| **MongoDB** | 로그, 이벤트 | 유연한 스키마 |

---

## 2. PostgreSQL ERD (전체 구조)

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    USERS ||--o{ REVIEWS : writes
    USERS ||--o{ ADDRESSES : has
    USERS ||--o{ PAYMENTS : makes
    USERS ||--o{ WISHLISTS : creates

    SELLERS ||--o{ PRODUCTS : sells
    SELLERS ||--o{ SETTLEMENTS : receives

    CATEGORIES ||--o{ PRODUCTS : contains
    PRODUCTS ||--o{ PRODUCT_IMAGES : has
    PRODUCTS ||--o{ REVIEWS : receives
    PRODUCTS ||--o{ INVENTORIES : has
    PRODUCTS ||--o{ ORDER_ITEMS : "included in"

    ORDERS ||--o{ ORDER_ITEMS : contains
    ORDERS ||--o{ PAYMENTS : "pays with"
    ORDERS ||--o{ SHIPMENTS : has

    COUPONS ||--o{ ORDER_COUPONS : "used in"
    ORDERS ||--o{ ORDER_COUPONS : "applies"
```

---

## 3. 테이블 상세 설계

### 3.1 Users (사용자)

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(100) NOT NULL,
    nickname VARCHAR(100) UNIQUE,
    avatar_url TEXT,
    birth_date DATE,
    gender CHAR(1), -- M, F, O
    status VARCHAR(20) DEFAULT 'active', -- active, suspended, deleted
    email_verified BOOLEAN DEFAULT FALSE,
    phone_verified BOOLEAN DEFAULT FALSE,
    marketing_agreement BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP,
    INDEX idx_email(email),
    INDEX idx_phone(phone),
    INDEX idx_status(status)
);
```

### 3.2 Products (상품)

```sql
CREATE TABLE products (
    id BIGSERIAL PRIMARY KEY,
    seller_id BIGINT NOT NULL REFERENCES sellers(id),
    category_id BIGINT NOT NULL REFERENCES categories(id),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    sku VARCHAR(100) UNIQUE NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    discount_price DECIMAL(10, 2),
    cost DECIMAL(10, 2),
    status VARCHAR(20) DEFAULT 'active', -- active, inactive, discontinued
    rating DECIMAL(3, 2),
    review_count INT DEFAULT 0,
    sale_count INT DEFAULT 0,
    is_live_commerce BOOLEAN DEFAULT FALSE,
    meta_keywords TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_seller_id(seller_id),
    INDEX idx_category_id(category_id),
    INDEX idx_sku(sku),
    INDEX idx_status(status)
);
```

### 3.3 Orders (주문)

```sql
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    order_number VARCHAR(50) UNIQUE NOT NULL,
    user_id BIGINT NOT NULL REFERENCES users(id),
    total_amount DECIMAL(12, 2) NOT NULL,
    discount_amount DECIMAL(12, 2) DEFAULT 0,
    tax_amount DECIMAL(12, 2) DEFAULT 0,
    shipping_fee DECIMAL(10, 2) DEFAULT 0,
    final_amount DECIMAL(12, 2) NOT NULL,
    status VARCHAR(20) DEFAULT 'pending', -- pending, paid, shipped, delivered, cancelled, refunded
    payment_method VARCHAR(20),
    shipping_address_id BIGINT REFERENCES addresses(id),
    memo TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    paid_at TIMESTAMP,
    shipped_at TIMESTAMP,
    delivered_at TIMESTAMP,
    INDEX idx_user_id(user_id),
    INDEX idx_order_number(order_number),
    INDEX idx_status(status),
    INDEX idx_created_at(created_at)
);
```

### 3.4 Payments (결제)

```sql
CREATE TABLE payments (
    id BIGSERIAL PRIMARY KEY,
    order_id BIGINT NOT NULL REFERENCES orders(id),
    user_id BIGINT NOT NULL REFERENCES users(id),
    amount DECIMAL(12, 2) NOT NULL,
    payment_method VARCHAR(20) NOT NULL, -- card, wallet, bank_transfer, mixed
    payment_gateway VARCHAR(50), -- nice, kcp, paypal
    transaction_id VARCHAR(100) UNIQUE,
    receipt_url TEXT,
    status VARCHAR(20) DEFAULT 'pending', -- pending, completed, failed, cancelled, refunded
    refund_amount DECIMAL(12, 2) DEFAULT 0,
    refund_reason TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP,
    refunded_at TIMESTAMP,
    INDEX idx_order_id(order_id),
    INDEX idx_user_id(user_id),
    INDEX idx_transaction_id(transaction_id),
    INDEX idx_status(status)
);
```

### 3.5 Inventories (재고)

```sql
CREATE TABLE inventories (
    id BIGSERIAL PRIMARY KEY,
    product_id BIGINT NOT NULL REFERENCES products(id),
    warehouse_id BIGINT NOT NULL REFERENCES warehouses(id),
    quantity_on_hand INT NOT NULL DEFAULT 0,
    quantity_reserved INT NOT NULL DEFAULT 0,
    quantity_available INT GENERATED ALWAYS AS (quantity_on_hand - quantity_reserved) STORED,
    reorder_point INT DEFAULT 10,
    last_restock_date TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(product_id, warehouse_id),
    INDEX idx_product_id(product_id),
    INDEX idx_warehouse_id(warehouse_id)
);
```

### 3.6 Reviews (리뷰)

```sql
CREATE TABLE reviews (
    id BIGSERIAL PRIMARY KEY,
    product_id BIGINT NOT NULL REFERENCES products(id),
    user_id BIGINT NOT NULL REFERENCES users(id),
    order_id BIGINT NOT NULL REFERENCES orders(id),
    rating INT NOT NULL CHECK (rating >= 1 AND rating <= 5),
    title VARCHAR(255),
    content TEXT NOT NULL,
    helpful_count INT DEFAULT 0,
    seller_reply TEXT,
    seller_reply_at TIMESTAMP,
    status VARCHAR(20) DEFAULT 'active', -- active, hidden, deleted
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(product_id, user_id, order_id),
    INDEX idx_product_id(product_id),
    INDEX idx_user_id(user_id),
    INDEX idx_rating(rating)
);
```

### 3.7 Settlements (정산)

```sql
CREATE TABLE settlements (
    id BIGSERIAL PRIMARY KEY,
    settlement_number VARCHAR(50) UNIQUE NOT NULL,
    seller_id BIGINT NOT NULL REFERENCES sellers(id),
    settlement_period_start DATE NOT NULL,
    settlement_period_end DATE NOT NULL,
    total_sales DECIMAL(12, 2) NOT NULL,
    commission_rate DECIMAL(5, 2) NOT NULL,
    commission_amount DECIMAL(12, 2) NOT NULL,
    refund_amount DECIMAL(12, 2) DEFAULT 0,
    payout_amount DECIMAL(12, 2) NOT NULL,
    status VARCHAR(20) DEFAULT 'pending', -- pending, approved, paid, cancelled
    payment_method VARCHAR(20), -- bank_transfer, card
    bank_account VARCHAR(50),
    paid_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_seller_id(seller_id),
    INDEX idx_status(status),
    INDEX idx_created_at(created_at)
);
```

### 3.8 Sellers (판매자)

```sql
CREATE TABLE sellers (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id),
    shop_name VARCHAR(255) UNIQUE NOT NULL,
    shop_description TEXT,
    shop_logo_url TEXT,
    status VARCHAR(20) DEFAULT 'pending', -- pending, active, inactive, suspended
    commission_rate DECIMAL(5, 2) DEFAULT 2.5,
    business_number VARCHAR(20) UNIQUE NOT NULL,
    business_name VARCHAR(255) NOT NULL,
    representative_name VARCHAR(100),
    business_address TEXT,
    bank_name VARCHAR(50),
    bank_account VARCHAR(50),
    verified_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user_id(user_id),
    INDEX idx_status(status)
);
```

### 3.9 Coupons (쿠폰)

```sql
CREATE TABLE coupons (
    id BIGSERIAL PRIMARY KEY,
    code VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    discount_type VARCHAR(20), -- percentage, fixed
    discount_value DECIMAL(10, 2) NOT NULL,
    min_purchase_amount DECIMAL(10, 2) DEFAULT 0,
    max_discount_amount DECIMAL(10, 2),
    max_use_count INT,
    used_count INT DEFAULT 0,
    status VARCHAR(20) DEFAULT 'active', -- active, inactive, expired
    valid_from TIMESTAMP NOT NULL,
    valid_until TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_code(code),
    INDEX idx_status(status)
);
```

---

## 4. 인덱싱 전략

| 테이블 | 인덱스 | 목적 |
|--------|--------|------|
| **users** | email, phone, status | 로그인, 검색 빠른 조회 |
| **products** | category_id, status, seller_id | 상품 검색 및 필터링 |
| **orders** | user_id, status, created_at | 주문 조회, 정렬 |
| **payments** | order_id, status, transaction_id | 결제 조회, 검증 |
| **reviews** | product_id, rating, user_id | 리뷰 조회, 평점 계산 |
| **inventories** | product_id, warehouse_id | 재고 실시간 조회 |

---

## 5. 파티셔닝 전략

```
Orders 테이블 (대용량):
├── 월간 파티션 (orders_2026_01, orders_2026_02...)
└── 이유: 시계열 데이터, 쿼리 성능

Logs 테이블 (MongoDB):
├── 일일 컬렉션 (logs_2026_03_12...)
└── 이유: TTL 인덱스로 자동 삭제, 로그 분리
```

---

## 6. 백업 전략

| 항목 | 정책 | 빈도 |
|------|------|------|
| **풀 백업** | 전체 데이터 | 주 1회 (일요일) |
| **증분 백업** | 변경분만 | 일 1회 |
| **트랜잭션 로그** | WAL 아카이빙 | 연속 |
| **복구 시간** | RPO < 15분 | SLA 준수 |
| **저장 위치** | S3 교차 리전 | 지역 재해 대비 |

---

## 7. 캐싱 전략 (Redis)

| 데이터 | TTL | 정책 |
|--------|-----|------|
| **세션** | 24시간 | 사용자 인증 |
| **상품 정보** | 1시간 | LRU 제거 |
| **카테고리** | 6시간 | 변경 시 무효화 |
| **추천 목록** | 30분 | 개인화된 캐시 |
| **주문 상태** | 5분 | 실시간 추적 |
| **가격 정보** | 10분 | 갱신 빈번 |

---

## 8. 데이터 일관성 전략

```mermaid
graph TB
    subgraph Transaction["트랜잭션 일관성"]
        ACID["ACID 속성<br/>PostgreSQL"]
        LOCK["행 잠금<br/>동시성 제어"]
    end

    subgraph Eventual["최종 일관성"]
        SAGA["SAGA 패턴<br/>분산 트랜잭션"]
        EVENT["이벤트 기반<br/>비동기"]
    end

    subgraph Validation["데이터 검증"]
        CHECK["제약 조건<br/>Foreign Key"]
        TRIGGER["트리거<br/>자동 계산"]
    end

    Transaction --> ACID
    ACID --> LOCK
    SAGA --> EVENT
    CHECK --> TRIGGER
```

---

## 9. 보안 설계

| 항목 | 방법 |
|------|------|
| **암호화** | TLS 1.3 (전송), KMS (저장) |
| **접근 제어** | IAM 롤 기반 |
| **감시** | CloudTrail, 쿼리 로깅 |
| **백업** | 암호화 백업, 접근 제한 |

---

## 10. 스케일링 계획

```
데이터 증가 시나리오:

Year 1: 1M 사용자, 10M 상품
├── 파티셔닝 시작 (Orders)
└── 읽기 레플리카 추가

Year 2: 10M 사용자, 100M 상품
├── 샤딩 도입 (user_id 기준)
├── 캐시 확대 (Redis Cluster)
└── 검색 노드 증가 (Elasticsearch)

Year 3: 100M 사용자
├── 전체 샤딩 운영
├── 다중 데이터센터 배포
└── 글로벌 DB 복제
```

---

**작성일**: 2026-03-12
**상태**: 초안
**버전**: 1.0
