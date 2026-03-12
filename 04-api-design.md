# API 설계 문서

## 1. API 개요

| 항목 | 설명 |
|------|------|
| **기본 URL** | `https://api.shopping-mall.com/v1` |
| **프로토콜** | REST (JSON) |
| **인증** | JWT Bearer Token |
| **응답 형식** | JSON |
| **버전 관리** | URL 기반 (v1, v2) |

---

## 2. 인증 & 권한

### 2.1 OAuth 2.0 Flow

```mermaid
graph LR
    CLIENT["클라이언트<br/>앱"]
    AUTH["인증 서버<br/>OAuth"]
    RESOURCE["리소스 서버<br/>API"]

    CLIENT -->|1. 로그인 요청| AUTH
    AUTH -->|2. 토큰 발급| CLIENT
    CLIENT -->|3. API 요청<br/>+ 토큰| RESOURCE
    RESOURCE -->|4. 토큰 검증| AUTH
    AUTH -->|5. 토큰 유효| RESOURCE
    RESOURCE -->|6. 응답| CLIENT
```

### 2.2 권한 정의 (RBAC)

| 역할 | 권한 |
|------|------|
| **ADMIN** | 모든 시스템 관리 기능 |
| **SELLER** | 자신의 상품, 주문 관리 |
| **CUSTOMER** | 상품 조회, 주문, 결제 |
| **GUEST** | 상품 조회만 가능 |

---

## 3. 주요 API 엔드포인트

### 3.1 사용자 API

```
POST   /auth/register           - 회원가입
POST   /auth/login              - 로그인
POST   /auth/logout             - 로그아웃
POST   /auth/refresh            - 토큰 갱신
GET    /users/{userId}          - 사용자 정보 조회
PUT    /users/{userId}          - 사용자 정보 수정
GET    /users/{userId}/addresses - 배송지 목록
POST   /users/{userId}/addresses - 배송지 추가
DELETE /users/{userId}          - 회원 탈퇴
```

### 3.2 상품 API

```
GET    /products                 - 상품 목록 (검색, 필터)
GET    /products/{productId}     - 상품 상세 정보
POST   /products                 - 상품 생성 (판매자)
PUT    /products/{productId}     - 상품 수정 (판매자)
DELETE /products/{productId}     - 상품 삭제 (판매자)
GET    /products/{productId}/reviews - 리뷰 목록
POST   /products/{productId}/reviews - 리뷰 작성
GET    /categories               - 카테고리 목록
```

### 3.3 주문 API

```
POST   /orders                   - 주문 생성
GET    /orders                   - 주문 목록 (사용자)
GET    /orders/{orderId}         - 주문 상세 정보
PUT    /orders/{orderId}         - 주문 취소/수정
GET    /orders/{orderId}/shipment - 배송 정보
POST   /orders/{orderId}/cancel  - 주문 취소
POST   /orders/{orderId}/refund  - 환불 요청
```

### 3.4 결제 API

```
POST   /payments                 - 결제 생성
GET    /payments/{paymentId}     - 결제 정보 조회
POST   /payments/{paymentId}/verify - 결제 검증
POST   /payments/{paymentId}/refund - 환불 처리
GET    /payments/callbacks       - PG 콜백 처리
```

### 3.5 추천 API

```
GET    /recommendations          - 개인화 추천
GET    /recommendations/trending - 인기상품
GET    /recommendations/for-you  - 맞춤형 추천
GET    /products/{productId}/related - 유사상품
```

### 3.6 장바구니 API

```
GET    /cart                     - 장바구니 조회
POST   /cart/items               - 상품 추가
PUT    /cart/items/{itemId}      - 수량 수정
DELETE /cart/items/{itemId}      - 상품 제거
DELETE /cart                     - 장바구니 비우기
```

### 3.7 찜하기 API

```
GET    /wishlists                - 찜하기 목록
POST   /wishlists/items          - 상품 찜하기
DELETE /wishlists/items/{itemId} - 찜하기 제거
```

### 3.8 판매자 API

```
GET    /sellers/me               - 자신의 판매자 정보
PUT    /sellers/me               - 판매자 정보 수정
GET    /sellers/me/dashboard     - 판매자 대시보드
GET    /sellers/me/sales         - 판매량 현황
GET    /sellers/me/settlements   - 정산 현황
POST   /sellers/me/products      - 상품 등록
```

### 3.9 관리자 API

```
GET    /admin/users              - 사용자 관리
GET    /admin/sellers            - 판매자 관리
GET    /admin/orders             - 주문 관리
GET    /admin/payments           - 결제 관리
GET    /admin/settlements        - 정산 관리
GET    /admin/dashboard          - 관리자 대시보드
POST   /admin/coupons            - 쿠폰 관리
```

---

## 4. API 요청/응답 예시

### 4.1 상품 목록 조회

```
GET /products?category=electronics&sort=popularity&limit=20&offset=0

Query Parameters:
- category: 카테고리 ID
- keyword: 검색 키워드
- sort: popularity|newest|price_asc|price_desc|rating
- limit: 페이지 크기 (기본값: 20)
- offset: 페이지 오프셋 (기본값: 0)
- min_price: 최소 가격
- max_price: 최대 가격
- rating: 최소 평점 (1-5)

Response (200 OK):
{
  "success": true,
  "data": {
    "products": [
      {
        "id": 12345,
        "name": "상품명",
        "price": 29900,
        "discount_price": 24900,
        "rating": 4.5,
        "review_count": 156,
        "image_url": "https://...",
        "seller": {
          "id": 999,
          "shop_name": "판매자명"
        }
      }
    ],
    "total": 1500,
    "limit": 20,
    "offset": 0
  }
}
```

### 4.2 주문 생성

```
POST /orders

Request Body:
{
  "items": [
    {
      "product_id": 12345,
      "quantity": 2,
      "price": 24900
    }
  ],
  "shipping_address_id": 5,
  "coupon_code": "SAVE10",
  "payment_method": "card",
  "memo": "배송 메모"
}

Response (201 Created):
{
  "success": true,
  "data": {
    "id": 67890,
    "order_number": "ORD20260312001",
    "status": "pending",
    "total_amount": 49800,
    "discount_amount": 5000,
    "tax_amount": 4000,
    "shipping_fee": 3000,
    "final_amount": 51800,
    "created_at": "2026-03-12T10:00:00Z"
  }
}
```

### 4.3 에러 응답

```
Response (400 Bad Request):
{
  "success": false,
  "error": {
    "code": "INVALID_REQUEST",
    "message": "필수 파라미터가 누락되었습니다",
    "details": {
      "shipping_address_id": "배송지가 선택되지 않았습니다"
    }
  }
}

Response (401 Unauthorized):
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "유효한 토큰이 필요합니다"
  }
}

Response (500 Internal Server Error):
{
  "success": false,
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "서버 오류가 발생했습니다",
    "request_id": "req_12345678"
  }
}
```

---

## 5. 상태 코드 정의

| 코드 | 의미 | 설명 |
|------|------|------|
| **200** | OK | 요청 성공 |
| **201** | Created | 리소스 생성 성공 |
| **204** | No Content | 응답 본문 없음 |
| **400** | Bad Request | 요청 형식 오류 |
| **401** | Unauthorized | 인증 필요 |
| **403** | Forbidden | 권한 없음 |
| **404** | Not Found | 리소스 없음 |
| **429** | Too Many Requests | 요청 제한 초과 |
| **500** | Internal Server Error | 서버 오류 |
| **503** | Service Unavailable | 서비스 점검 중 |

---

## 6. Rate Limiting

```
Request Headers:
X-Rate-Limit-Limit: 1000
X-Rate-Limit-Remaining: 999
X-Rate-Limit-Reset: 1647062400

Limits:
- 기본: 1,000 요청/시간
- 프리미엄: 10,000 요청/시간
- 관리자: 무제한
- 결제 API: 100 요청/분
```

---

## 7. 페이지네이션

```json
{
  "success": true,
  "data": {
    "items": [],
    "pagination": {
      "total": 1500,
      "limit": 20,
      "offset": 0,
      "page": 1,
      "total_pages": 75
    }
  },
  "links": {
    "first": "/products?limit=20&offset=0",
    "last": "/products?limit=20&offset=1480",
    "next": "/products?limit=20&offset=20",
    "prev": null
  }
}
```

---

## 8. 필터링 & 검색

```
검색 예시:
GET /products?keyword=노트북&category=electronics&rating=4&sort=price_asc

필터링 연산자:
- eq: 같음
- neq: 다름
- gt: 초과
- gte: 이상
- lt: 미만
- lte: 이하
- in: 포함
- like: 포함 (텍스트)

고급 검색:
GET /products?q=name:노트북 AND category:electronics AND price:[50000 TO 200000]
```

---

## 9. 정렬 옵션

| 옵션 | 설명 |
|------|------|
| `popularity` | 인기도 (판매량 + 조회수) |
| `newest` | 최신 등록순 |
| `price_asc` | 가격 낮은순 |
| `price_desc` | 가격 높은순 |
| `rating` | 평점 높은순 |
| `review_count` | 리뷰 많은순 |

---

## 10. 버전 관리

```
현재 버전: v1
├── 기본 쇼핑 기능
├── REST API
└── JSON 응답

계획된 버전: v2
├── GraphQL 지원
├── 구독 쿼리
├── 뮤테이션 최적화
└── 웹훅 지원

마이그레이션 기간:
├── v1 지원 종료: 2026년 12월
└── v2 강제 전환: 2027년 1월
```

---

## 11. 보안 헤더

```
모든 응답에 포함:
- X-Content-Type-Options: nosniff
- X-Frame-Options: DENY
- X-XSS-Protection: 1; mode=block
- Strict-Transport-Security: max-age=31536000
- Content-Security-Policy: default-src 'self'
- CORS-Allow-Origin: https://trusted-domain.com
```

---

## 12. 웹훅 (향후)

```
등록된 이벤트:
- order.created
- order.shipped
- order.delivered
- payment.completed
- payment.failed
- product.reviewed
- settlement.ready

예시:
POST https://seller-webhook.com/events
Content-Type: application/json
X-Webhook-Signature: sha256=...

{
  "event": "order.shipped",
  "timestamp": "2026-03-12T10:00:00Z",
  "data": {
    "order_id": 67890,
    "tracking_number": "1234567890"
  }
}
```

---

**작성일**: 2026-03-12
**상태**: 초안
**버전**: 1.0
