# 멀티몰 통합 연계 설계

## 1. 멀티몰 구조

```
본사 쇼핑몰 (Main Mall)
├── 자사 운영 채널
└── API 제공 플랫폼

파생 쇼핑몰 (Derived Malls)
├── 채널 1: 소셜커머스 (예: 쿠팡)
├── 채널 2: 오픈마켓 (예: 네이버쇼핑)
├── 채널 3: 모바일앱 (예: 모바일 앱)
├── 채널 4: B2B 거래처
└── 채널 5: 해외 마켓플레이스
```

| 채널 | 특징 | 수수료 | 우선순위 |
|------|------|--------|---------|
| **본사** | 자사 운영, 최대 마진 | 0% | P0 |
| **소셜커머스** | 고트래픽, SNS 연동 | 3-5% | P1 |
| **오픈마켓** | 대량 고객, 브랜드 | 2-4% | P1 |
| **모바일앱** | 앱 전용 프로모션 | 1% | P0 |
| **B2B** | 대량 주문, 낮은 가격 | 0.5% | P2 |
| **해외** | 국제 확장 | 5-10% | P2 |

---

## 2. 멀티몰 연동 아키텍처

```mermaid
graph TB
    subgraph MainMall["본사 쇼핑몰<br/>Core System"]
        MAIN_DB["Main DB<br/>Product, Inventory"]
        MAIN_API["Main API"]
        PRODUCT_SERVICE["상품 서비스"]
        INVENTORY_SERVICE["재고 서비스"]
    end

    subgraph Channels["채널별 쇼핑몰"]
        CHANNEL1["채널 1<br/>소셜커머스"]
        CHANNEL2["채널 2<br/>오픈마켓"]
        CHANNEL3["채널 3<br/>모바일앱"]
        CHANNEL4["채널 4<br/>B2B"]
    end

    subgraph Sync["동기화 계층"]
        SYNC_ENGINE["동기화 엔진"]
        DATA_MAPPER["데이터 매핑"]
        SCHEDULER["스케줄러"]
        MESSAGE_QUEUE["메시지 큐<br/>Kafka"]
    end

    subgraph Connectors["채널 커넥터"]
        SOCIAL_CONNECTOR["소셜커머스<br/>API"]
        MARKET_CONNECTOR["오픈마켓<br/>API"]
        APP_CONNECTOR["앱<br/>SDK"]
        B2B_CONNECTOR["B2B<br/>API"]
    end

    subgraph Storage["분산 저장소"]
        CHANNEL1_DB["Channel 1<br/>로컬 DB"]
        CHANNEL2_DB["Channel 2<br/>로컬 DB"]
        CACHE["Redis<br/>캐시"]
    end

    MAIN_DB --> PRODUCT_SERVICE
    MAIN_DB --> INVENTORY_SERVICE
    PRODUCT_SERVICE --> SYNC_ENGINE
    INVENTORY_SERVICE --> SYNC_ENGINE

    SYNC_ENGINE --> DATA_MAPPER
    DATA_MAPPER --> SCHEDULER
    SCHEDULER --> MESSAGE_QUEUE

    MESSAGE_QUEUE --> SOCIAL_CONNECTOR
    MESSAGE_QUEUE --> MARKET_CONNECTOR
    MESSAGE_QUEUE --> APP_CONNECTOR
    MESSAGE_QUEUE --> B2B_CONNECTOR

    SOCIAL_CONNECTOR --> CHANNEL1
    MARKET_CONNECTOR --> CHANNEL2
    APP_CONNECTOR --> CHANNEL3
    B2B_CONNECTOR --> CHANNEL4

    CHANNEL1 --> CHANNEL1_DB
    CHANNEL2 --> CHANNEL2_DB
    SYNC_ENGINE --> CACHE
```

---

## 3. 상품 데이터 동기화

```mermaid
graph LR
    subgraph Source["데이터 원본<br/>Main Mall"]
        PRODUCT["상품 정보<br/>수정/추가"]
        IMAGE["이미지<br/>변경"]
        PRICE["가격<br/>변경"]
    end

    subgraph Processing["처리"]
        VALIDATION["검증"]
        TRANSFORM["변환"]
        ENRICH["데이터 보강"]
    end

    subgraph Distribution["배포"]
        SYNC_EVENT["동기화 이벤트<br/>Kafka"]
        BATCH["배치 동기화<br/>일일"]
        REALTIME["실시간 동기화<br/>WebSocket"]
    end

    subgraph Destinations["대상 채널"]
        SOCIAL["소셜커머스"]
        MARKET["오픈마켓"]
        APP["모바일앱"]
        B2B["B2B"]
    end

    PRODUCT --> VALIDATION
    IMAGE --> VALIDATION
    PRICE --> VALIDATION

    VALIDATION --> TRANSFORM
    TRANSFORM --> ENRICH

    ENRICH --> SYNC_EVENT
    ENRICH --> BATCH
    ENRICH --> REALTIME

    SYNC_EVENT --> SOCIAL
    SYNC_EVENT --> MARKET
    BATCH --> APP
    REALTIME --> B2B
```

---

## 4. 상품 정보 매핑

```javascript
// 본사 상품 구조
const mainProduct = {
  id: 12345,
  name: "프리미엄 노트북",
  description: "고성능 노트북 상세 설명",
  price: 1500000,
  discount_rate: 10,
  category: "전자제품 > 노트북",
  images: ["url1", "url2"],
  specs: {
    cpu: "Intel Core i7",
    ram: "16GB",
    ssd: "512GB"
  },
  seller_id: 999
};

// 채널별 매핑 (소셜커머스 예시)
const socialCommerceProduct = {
  // 채널 ID (자동 생성)
  channel_product_id: "SC_12345_67890",

  // 상품 정보 (채널 형식 변환)
  title: "프리미엄 노트북 - 높은 성능 | 고품질", // SEO 최적화
  description_html: "<div>고성능 노트북...</div>", // HTML 형식

  // 가격 (채널 수수료 반영)
  original_price: 1500000,
  discount_rate: 10,
  selling_price: 1350000,
  channel_commission_rate: 4, // 채널 수수료
  final_seller_price: 1296000, // 최종 판매자 수익

  // 카테고리 (채널 형식)
  category: "디지털기기 > 노트북", // 채널 카테고리로 변환
  category_code: "SC_CAT_001",

  // 이미지 (채널 규격)
  images: [
    { url: "url1", size: "500x500", main: true },
    { url: "url2", size: "500x500" }
  ],

  // 상세 정보
  attributes: {
    "프로세서": "Intel Core i7",
    "메모리": "16GB",
    "저장장치": "512GB SSD"
  },

  // 배송 정보
  shipping: {
    type: "무료배송",
    days: 2
  },

  // 기타
  seller_id: "SC_SELLER_999",
  sync_status: "synced",
  last_sync_at: "2026-03-12T10:00:00Z"
};

// 채널별 매핑 테이블
const channelMappings = {
  "소셜커머스": {
    category_mapping: { "전자제품": "디지털기기", "노트북": "노트북" },
    price_formula: (price) => price * 0.96, // 4% 수수료 반영
    image_specs: { width: 500, height: 500, format: "jpg" },
    description_format: "html"
  },
  "오픈마켓": {
    category_mapping: { ... },
    price_formula: (price) => price * 0.98, // 2% 수수료
    image_specs: { width: 800, height: 800, format: "jpg" },
    description_format: "text"
  },
  // ... 다른 채널
};
```

---

## 5. 재고 동기화

```
재고 관리 구조:

본사 재고 (Master Inventory)
├── 총 재고: 1000개
└── 배치 단위 재고 할당

채널별 재고:
├── 소셜커머스: 300개
├── 오픈마켓: 400개
├── 모바일앱: 250개
└── B2B: 50개

동기화 메커니즘:

1. 실시간 동기화 (주문 발생 시)
   ├── 채널 A에서 주문 발생
   ├── 본사 재고 -1
   ├── 다른 채널 재고 업데이트
   └── Webhook으로 즉시 전달

2. 배치 동기화 (매시간)
   ├── 모든 채널 재고 수집
   ├── 본사와 비교
   ├── 차이 계산
   └── 조정

3. 재고 부족 처리:
   ├── 임계값 < 10개: 판매 중지 가능
   ├── 재고 0: 자동 비활성화
   └── 복구: 수동 승인 후 활성화
```

---

## 6. 주문 통합 관리

```mermaid
graph TB
    subgraph Orders["주문 발생"]
        ORDER1["채널 1<br/>주문"]
        ORDER2["채널 2<br/>주문"]
        ORDER3["채널 3<br/>주문"]
    end

    subgraph Aggregation["통합"]
        AGGREGATE["주문 집계"]
        NORMALIZE["정규화"]
        ENRICH["데이터 보강"]
    end

    subgraph Processing["처리"]
        VALIDATE["검증"]
        PAYMENT_CHECK["결제 확인"]
        INVENTORY_CHECK["재고 확인"]
    end

    subgraph Management["관리"]
        UNIFIED_DASHBOARD["통합 대시보드"]
        BATCH_PROCESSING["일괄 처리"]
        TRACKING["주문 추적"]
    end

    ORDER1 --> AGGREGATE
    ORDER2 --> AGGREGATE
    ORDER3 --> AGGREGATE

    AGGREGATE --> NORMALIZE
    NORMALIZE --> ENRICH
    ENRICH --> VALIDATE
    VALIDATE --> PAYMENT_CHECK
    PAYMENT_CHECK --> INVENTORY_CHECK
    INVENTORY_CHECK --> UNIFIED_DASHBOARD
    UNIFIED_DASHBOARD --> BATCH_PROCESSING
    BATCH_PROCESSING --> TRACKING
```

### 주문 상태 흐름

```
주문 생성:
├── 채널에서 수신
├── 본사 주문으로 변환
├── 중복 제거
└── 통합 주문 생성

주문 처리:
├── 결제 확인
├── 재고 예약
├── 배송 준비
└── 배송 완료

주문 추적:
├── 사용자 알림
├── 채널별 상태 업데이트
└── 통합 대시보드 표시
```

---

## 7. 결제 & 정산

```
채널별 결제 흐름:

본사 (Main Mall):
├── 직접 결제 처리
├── PG와 계약
├── 수익: 100%
└── 정산주기: 월 1회

소셜커머스:
├── 채널이 결제 수집
├── 채널에서 정산 이체
├── 수익: 96% (4% 수수료)
└── 정산주기: 월 2회 (15일, 말일)

오픈마켓:
├── 채널이 결제 수집
├── 채널에서 정산 이체
├── 수익: 98% (2% 수수료)
└── 정산주기: 월 1회 (말일)

정산 계산:
총 판매액 500,000원 (소셜커머스)
├── 채널 수수료: 20,000원 (4%)
├── 판매자 수익: 480,000원
└── 본사 마진: 20,000원 (기여금)
```

---

## 8. 동기화 정책

| 항목 | 실시간 | 배치 | 주기 |
|------|--------|------|------|
| **상품 추가** | 30분 | 불가 | 실시간 |
| **상품 수정** | 1분 | 매시간 | 실시간 우선 |
| **가격 변경** | 실시간 | 매시간 | 실시간 필수 |
| **재고 감소** | 실시간 | 매시간 | 실시간 필수 |
| **상태 변경** | 5분 | 매일 | 실시간 우선 |
| **이미지 업데이트** | 불가 | 매일 | 배치만 |

---

## 9. 오류 처리 & 복구

```
동기화 오류:

1. 네트워크 오류
   ├── 재시도: 지수 백오프 (1초, 2초, 4초)
   ├── 최대 시도: 5회
   └── 실패 시: Dead Letter Queue로 이동

2. 데이터 변환 오류
   ├── 검증 실패
   ├── 알림: 관리자에게 이메일
   └── 수동 검토 필요

3. 부분 동기화 실패
   ├── 일부 채널만 실패
   ├── 성공한 채널 유지
   ├── 실패 채널만 재시도
   └── 일관성 점검

4. 데이터 불일치
   ├── 정기 검증 (매일 자정)
   ├── 차이 발견 시 알림
   ├── 수동 조정 옵션
   └── 로그 기록
```

---

## 10. 통합 대시보드

```
통합 관리자 뷰:

┌─────────────────────────────────────────┐
│ 전체 주문 통계                          │
├─────────────────────────────────────────┤
│                                         │
│ 총 주문: 1,234개  총 판매액: 5,678,900원│
│                                         │
│ 채널별 분석:                            │
│ ┌───────────────────────────────────┐  │
│ │ 본사:    450개 | 2,345,600원 (41%) │  │
│ │ 소셜:    400개 | 2,000,000원 (35%) │  │
│ │ 오픈:    300개 | 1,200,000원 (21%) │  │
│ │ 모바일:  84개  | 133,300원  (2%) │  │
│ │ B2B:     0개   | 0원         (0%) │  │
│ └───────────────────────────────────┘  │
│                                         │
├─────────────────────────────────────────┤
│ 동기화 상태:                            │
│ ✅ 본사: 정상                          │
│ ✅ 소셜: 정상                          │
│ ⚠️ 오픈: 3개 항목 미동기               │
│ ✅ 모바일: 정상                        │
│ ❌ B2B: 연결 끊김                      │
├─────────────────────────────────────────┤
│ 최근 주문:                              │
│ [주문번호] [채널] [상태] [금액] [시간] │
│ ...                                     │
└─────────────────────────────────────────┘
```

---

## 11. 채널 커넥터 개발

### 소셜커머스 커넥터

```javascript
class SocialCommerceConnector {
  constructor(config) {
    this.apiUrl = config.apiUrl;
    this.apiKey = config.apiKey;
  }

  // 상품 동기화
  async syncProduct(product) {
    const payload = this.mapProduct(product);
    const response = await this.post("/products", payload);
    return response.product_id;
  }

  // 주문 수집
  async fetchOrders(since) {
    const orders = await this.get("/orders", { since });
    return orders.map(o => this.normalizeOrder(o));
  }

  // 결제 확인
  async verifyPayment(orderId) {
    const payment = await this.get(`/orders/${orderId}/payment`);
    return payment.status === "completed";
  }

  mapProduct(product) {
    return {
      channel_id: product.sku,
      title: this.optimizeTitle(product.name),
      price: this.calculatePrice(product.price),
      // ... 매핑
    };
  }

  normalizeOrder(channelOrder) {
    return {
      channel: "social_commerce",
      channel_order_id: channelOrder.id,
      main_order_id: null, // 나중에 할당
      items: channelOrder.items,
      // ... 정규화
    };
  }
}
```

---

## 12. 모니터링 & 알림

```
실시간 모니터링:
├── 동기화 상태
│   ├── 성공률 (목표: 99.9%)
│   ├── 평균 동기화 시간
│   └── 실패한 항목 수
│
├── 데이터 일관성
│   ├── 재고 차이 (목표: 0)
│   ├── 주문 중복 없음
│   └── 가격 일관성
│
└── 채널 연결
    ├── 각 채널 상태
    ├── API 응답 시간
    └── 오류율

알림 기준:
- 동기화 실패율 > 1%: 경고
- 동기화 시간 > 5분: 성능 저하
- 재고 차이 > 10개: 조사 필요
- 채널 연결 끊김: 즉시 알림
```

---

## 13. 보안 & 규정준수

```
데이터 보안:
├── API 토큰 암호화 (Vault)
├── HTTPS 필수
├── Rate Limiting
└── IP 화이트리스트

PII 보호:
├── 고객 정보 최소화
├── 결제 정보 분리
├── 접근 제어 (RBAC)
└── 감시 로깅

규정준수:
├── GDPR (EU 고객)
├── CCPA (미국 고객)
├── 각 플랫폼 약관 준수
└── 세금 신고
```

---

**작성일**: 2026-03-12
**상태**: 초안
**버전**: 1.0
