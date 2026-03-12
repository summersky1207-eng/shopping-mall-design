# 정산 및 세금계산서 시스템 설계

## 1. 정산 시스템 개요

| 항목 | 설명 |
|------|------|
| **정의** | 판매자의 판매액을 수수료 차감 후 정산 |
| **정산주기** | 월 1회 (말일 정산) |
| **정산방식** | 은행 계좌 이체 (수수료 없음) |
| **세금계산서** | 자동 발행 (매월 또는 일괄) |
| **환율** | 해외 판매자는 월 평균 환율 적용 |
| **보증금** | 신규 판매자 100만원 (위약금 담보) |

---

## 2. 정산 프로세스 흐름

```mermaid
graph TB
    subgraph Period["정산 기간<br/>1개월"]
        ORDER["주문 발생"]
        PAYMENT["결제 완료"]
        SHIPMENT["배송/반품"]
    end

    subgraph Collection["정산액 집계<br/>말일"]
        AGGREGATE["주문 집계"]
        CALCULATE["수수료 계산"]
        DEDUCT["기타 공제"]
    end

    subgraph Review["검수<br/>1-2일"]
        VERIFY["정산액 검증"]
        DISPUTE["이의 제기 기간"]
        APPROVE["관리자 승인"]
    end

    subgraph Settlement["정산 처리<br/>3-5일"]
        TRANSFER["계좌 이체"]
        NOTIFY["판매자 알림"]
    end

    subgraph Reporting["세금 보고<br/>익월 10일"]
        TAX_INVOICE["세금계산서 발행"]
        REPORT["세무 신고"]
    end

    ORDER --> PAYMENT
    PAYMENT --> SHIPMENT
    SHIPMENT --> AGGREGATE
    AGGREGATE --> CALCULATE
    CALCULATE --> DEDUCT
    DEDUCT --> VERIFY
    VERIFY --> DISPUTE
    DISPUTE --> APPROVE
    APPROVE --> TRANSFER
    TRANSFER --> NOTIFY
    NOTIFY --> TAX_INVOICE
    TAX_INVOICE --> REPORT

    style Period fill:#FFE4B5
    style Collection fill:#87CEEB
    style Review fill:#DDA0DD
    style Settlement fill:#90EE90
    style Reporting fill:#FFB6C6
```

---

## 3. 정산 계산 로직

```javascript
// 정산 계산 예시
const settlementCalculation = {
  // 1. 주문 집계 (월간)
  orders: {
    total_orders: 100,
    total_sales: 10000000, // 10,000,000원
    cancelled_orders: 5,
    cancelled_amount: 500000 // 500,000원
  },

  // 2. 정산 대상 매출
  settlement_base: 10000000 - 500000, // 9,500,000원

  // 3. 수수료 계산
  commission: {
    commission_rate: 0.03, // 3%
    commission_amount: 9500000 * 0.03, // 285,000원
  },

  // 4. 기타 공제
  deductions: {
    advertising_cost: 100000, // 광고비 (판매자 부담)
    refund_amount: 0, // 환불액
    adjustment: 0, // 조정액
    total_deductions: 100000
  },

  // 5. 최종 정산액
  final_settlement: {
    gross_sales: 10000000,
    commission_fee: -285000,
    other_deductions: -100000,
    tax: -1150000, // 부가세 (10%)
    net_amount: 8465000 // 최종 정산액
  },

  // 6. 상세 항목
  itemization: {
    매출액: 10000000,
    할인액: -500000,
    결제수수료: -285000,
    광고비: -100000,
    부가세: -1150000,
    "최종 이체액": 8465000
  },

  // 7. 정산 기간
  settlement_period: {
    start_date: "2026-02-01",
    end_date: "2026-02-28",
    settlement_date: "2026-03-01",
    payout_date: "2026-03-05"
  }
};
```

---

## 4. 정산 상태 흐름

```
상태: PENDING → CALCULATING → UNDER_REVIEW → APPROVED → IN_TRANSIT → COMPLETED

1. PENDING (대기)
   └── 정산 기간 진행 중

2. CALCULATING (계산 중)
   └── 시스템 자동 계산

3. UNDER_REVIEW (검수 중)
   ├── 판매자 이의 제기 가능 (24시간)
   └── 관리자 검증

4. APPROVED (승인)
   └── 정산액 확정

5. IN_TRANSIT (이체 중)
   └── 은행 처리 중 (1-3일)

6. COMPLETED (완료)
   └── 계좌 입금 완료

예외 상태:
- DISPUTE: 이의 제기 중
- REJECTED: 승인 거절
- CANCELLED: 정산 취소
```

---

## 5. 정산 DB 스키마

```sql
CREATE TABLE settlements (
    id BIGSERIAL PRIMARY KEY,
    settlement_number VARCHAR(50) UNIQUE NOT NULL,
    seller_id BIGINT NOT NULL REFERENCES sellers(id),

    -- 정산 기간
    settlement_period_start DATE NOT NULL,
    settlement_period_end DATE NOT NULL,

    -- 매출 정보
    gross_sales DECIMAL(12, 2) NOT NULL DEFAULT 0,
    refund_amount DECIMAL(12, 2) NOT NULL DEFAULT 0,
    net_sales DECIMAL(12, 2) GENERATED ALWAYS AS
        (gross_sales - refund_amount) STORED,

    -- 수수료
    commission_rate DECIMAL(5, 2) NOT NULL DEFAULT 3.0,
    commission_amount DECIMAL(12, 2) NOT NULL DEFAULT 0,

    -- 공제액
    advertising_cost DECIMAL(12, 2) DEFAULT 0,
    adjustment_amount DECIMAL(12, 2) DEFAULT 0,
    total_deductions DECIMAL(12, 2) GENERATED ALWAYS AS
        (commission_amount + advertising_cost + adjustment_amount) STORED,

    -- 세금
    tax_rate DECIMAL(5, 2) DEFAULT 10.0,
    tax_amount DECIMAL(12, 2) NOT NULL DEFAULT 0,

    -- 최종 정산액
    payout_amount DECIMAL(12, 2) NOT NULL DEFAULT 0,

    -- 상태
    status VARCHAR(20) DEFAULT 'pending', -- pending, calculating, under_review, approved, in_transit, completed, dispute, cancelled
    settlement_date DATE,
    payout_date DATE,

    -- 은행 정보
    bank_name VARCHAR(50),
    bank_account VARCHAR(50),
    bank_account_holder VARCHAR(100),

    -- 기록
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP,

    INDEX idx_seller_id(seller_id),
    INDEX idx_status(status),
    INDEX idx_settlement_date(settlement_date),
    INDEX idx_period(settlement_period_start, settlement_period_end)
);

-- 정산 상세 (주문별)
CREATE TABLE settlement_details (
    id BIGSERIAL PRIMARY KEY,
    settlement_id BIGINT NOT NULL REFERENCES settlements(id),
    order_id BIGINT NOT NULL REFERENCES orders(id),
    product_id BIGINT NOT NULL REFERENCES products(id),

    -- 주문 정보
    order_number VARCHAR(50),
    order_date TIMESTAMP,
    product_name VARCHAR(255),
    quantity INT,
    unit_price DECIMAL(10, 2),
    order_amount DECIMAL(12, 2),

    -- 정산액
    refund_amount DECIMAL(12, 2) DEFAULT 0,
    commission_amount DECIMAL(12, 2),
    payout_amount DECIMAL(12, 2),

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_settlement_id(settlement_id),
    INDEX idx_order_id(order_id)
);

-- 정산 거래 기록 (이력)
CREATE TABLE settlement_transactions (
    id BIGSERIAL PRIMARY KEY,
    settlement_id BIGINT NOT NULL REFERENCES settlements(id),

    -- 거래 정보
    transaction_type VARCHAR(20), -- transfer, cancellation, adjustment
    transaction_amount DECIMAL(12, 2),
    description TEXT,

    -- 은행 정보
    bank_transaction_id VARCHAR(100),
    bank_response_code VARCHAR(20),
    bank_response_message TEXT,

    -- 기록
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP,
    INDEX idx_settlement_id(settlement_id)
);
```

---

## 6. 세금계산서 발행

### 6.1 세금계산서 시스템

```
발행 기준:
├── 과세 판매자만 (면세 판매자 제외)
├── 월간 합계 30만원 이상
└── 자동 발행 (일괄 또는 건별)

발행 시점:
├── 자동: 익월 10일 (정산 완료 후)
├── 수동: 판매자 요청 시 즉시 발행
└── 재발행: 7일 이내 가능 (3회)

포함 정보:
├── 발급사: 본사 (사업자등록번호)
├── 공급받는자: 판매자 (사업자등록번호)
├── 공급가액: 정산액 (수수료 제외)
├── 세액: 공급가액 × 10%
└── 합계: 공급가액 + 세액
```

### 6.2 세금계산서 DB

```sql
CREATE TABLE tax_invoices (
    id BIGSERIAL PRIMARY KEY,
    invoice_number VARCHAR(50) UNIQUE NOT NULL,
    settlement_id BIGINT REFERENCES settlements(id),

    -- 발급자 (본사)
    issuer_business_number VARCHAR(20) NOT NULL,
    issuer_name VARCHAR(255) NOT NULL,
    issuer_address TEXT,
    issuer_phone VARCHAR(20),

    -- 공급받는자 (판매자)
    supplier_business_number VARCHAR(20) NOT NULL,
    supplier_name VARCHAR(255) NOT NULL,
    supplier_address TEXT,
    supplier_phone VARCHAR(20),

    -- 금액 정보
    supply_price DECIMAL(12, 2) NOT NULL,
    tax_amount DECIMAL(12, 2) NOT NULL,
    total_amount DECIMAL(12, 2) NOT NULL,

    -- 공급 기간
    supply_date DATE NOT NULL,
    issue_date DATE NOT NULL,

    -- 상태
    status VARCHAR(20) DEFAULT 'issued', -- issued, confirmed, cancelled
    confirmed_at TIMESTAMP,
    cancelled_at TIMESTAMP,

    -- 파일
    pdf_url TEXT,
    xml_data JSONB,

    -- 기록
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_settlement_id(settlement_id),
    INDEX idx_supplier_business_number(supplier_business_number),
    INDEX idx_issue_date(issue_date)
);
```

### 6.3 세금계산서 예시

```
┌─────────────────────────────────────────┐
│           세금계산서                     │
├─────────────────────────────────────────┤
│                                         │
│ 발급번호: 2026-000001                   │
│ 발급일자: 2026-03-10                   │
│ 공급기간: 2026-02-01 ~ 2026-02-28      │
│                                         │
├─────────────────────────────────────────┤
│ 발급사                                  │
│ (주)쇼핑몰                              │
│ 사업자번호: 123-45-67890                │
│                                         │
├─────────────────────────────────────────┤
│ 공급받는자                              │
│ (주)홍길동                              │
│ 사업자번호: 987-65-43210                │
│                                         │
├─────────────────────────────────────────┤
│ 금액                                    │
│ 공급가액: 9,000,000원                   │
│ 세액:     900,000원                     │
│ 합계:     9,900,000원                   │
│                                         │
├─────────────────────────────────────────┤
│ 공급 내용                               │
│ 온라인 쇼핑몰 중개 수수료               │
│                                         │
└─────────────────────────────────────────┘
```

---

## 7. 정산 분석 및 대시보드

```
판매자 정산 대시보드:

┌────────────────────────────────────┐
│ 이번 달 예상 정산액                │
│ 8,465,000원 (3월 5일 입금 예정)    │
├────────────────────────────────────┤
│                                    │
│ 지표 분석:                         │
│ ├─ 매출액: 10,000,000원           │
│ ├─ 반품: -500,000원               │
│ ├─ 수수료: -285,000원 (3%)        │
│ ├─ 부가세: -1,150,000원           │
│ └─ 광고비: -100,000원             │
│                                    │
├────────────────────────────────────┤
│ 최근 6개월 정산:                   │
│                                    │
│ 월별 정산액 그래프                 │
│ 9월: 7,200,000원                  │
│ 10월: 7,800,000원                 │
│ 11월: 8,100,000원                 │
│ 12월: 8,500,000원                 │
│ 1월: 8,200,000원                  │
│ 2월: 8,465,000원 ← 이번달        │
│                                    │
├────────────────────────────────────┤
│ 행동:                              │
│ [정산 상세 보기] [세금계산서]      │
│ [통계 분석] [이의 제기]            │
│                                    │
└────────────────────────────────────┘
```

---

## 8. 정산 보안 및 검증

```
정산 검증 프로세스:

1. 자동 검증 (계산 단계)
   ├── 주문 금액 확인
   ├── 반품/환불 확인
   ├── 수수료 계산 검증
   ├── 세금 계산 검증
   └── 이중 계산 방지

2. 판매자 이의 제기 (Under Review 단계)
   ├── 24시간 이의 제기 기간
   ├── 각 항목별 이의 가능
   ├── 근거 자료 제출 필수
   └── 관리자 검토 후 반영

3. 관리자 최종 검수
   ├── 랜덤 샘플링 검증
   ├── 이상치 탐지 (ML)
   ├── 정산액 조정
   └── 승인 또는 거절

4. 정산 실행 전 확인
   ├── 은행 정보 재확인
   ├── 금액 최종 확인
   └── 거래 기록 생성
```

---

## 9. 정산 사이클 스케줄

```
월별 정산 일정 (예: 3월):

1-28일: 정산 기간 (주문 발생)
┌──────────────────────────────────┐
│ └─ 매일 주문 처리, 배송, 반품    │
└──────────────────────────────────┘

28-29일: 마감 & 계산 (자동)
┌──────────────────────────────────┐
│ └─ 모든 판매자 정산액 자동 계산  │
└──────────────────────────────────┘

3월 1일: 검수 기간 시작
┌──────────────────────────────────┐
│ ├─ 판매자 이의 제기 24시간       │
│ ├─ 관리자 최종 검수              │
│ └─ 정산액 확정                   │
└──────────────────────────────────┘

3월 5일: 정산금 이체
┌──────────────────────────────────┐
│ ├─ 일괄 은행 이체 (자동)         │
│ ├─ 판매자 입금 확인              │
│ └─ 세금계산서 발행               │
└──────────────────────────────────┘

3월 10일: 세금 신고
┌──────────────────────────────────┐
│ ├─ 국세청 세금계산서 전송        │
│ └─ 거래처 세금계산서 제공        │
└──────────────────────────────────┘

3월 15일: 정산 완료
┌──────────────────────────────────┐
│ └─ 정산 자료 아카이빙            │
└──────────────────────────────────┘
```

---

## 10. 특수 상황 처리

### 환불 및 반품

```
정산에 미치는 영향:

시나리오 1: 배송 전 취소
├── 정산 대상에서 제외
├── 고객: 전액 환불
└── 판매자: 수수료 없음

시나리오 2: 배송 후 반품 (7일 이내)
├── 정산에서 차감
├── 반품비용:
│   ├── 고객 부담 (정상 반품): 배송료 제외 환불
│   └── 판매자 부담 (상품 하자): 전액 환불
└── 정산액 조정

시나리오 3: 분쟁 및 클레임
├── 정산 유보 (해결 시까지)
├── 분쟁 해결 후:
│   ├── 판매자 과실: 전액 공제
│   └── 고객 과실: 정산 진행
└── 기록 유지

시나리오 4: 환불 불가 (상품 폐기)
├── 판매자 부담
├── 보증금에서 차감
└── 정산액 조정
```

---

## 11. 모니터링 & 감시

```
정산 관련 이상 거래 탐지:

1. 비정상 패턴
   ├── 갑작스런 판매량 증가 (> 300%)
   ├── 환불율 급증 (> 30%)
   ├── 부정 거래 의심
   └── 알림 발송

2. 정산액 이상
   ├── 통상적 범위 초과 거래
   ├── 반복적인 고액 반품
   ├── 부정한 정산 시도
   └── 조사 및 보류

3. 계정 감시
   ├── 갑작스런 은행 정보 변경
   ├── 다중 계정 운영 의심
   ├── IP 주소 급변
   └── 계정 잠금 및 검증

4. 기록 및 보고
   ├── 모든 이상 거래 기록
   ├── 월간 감시 리포트
   ├── 정기 감사
   └── 부정 행위 신고
```

---

**작성일**: 2026-03-12
**상태**: 초안
**버전**: 1.0
