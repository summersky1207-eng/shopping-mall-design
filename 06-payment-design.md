# 결제 시스템 설계

## 1. 결제 흐름도

```mermaid
graph LR
    subgraph Customer["고객"]
        USER["사용자<br/>고객"]
    end

    subgraph Frontend["프론트엔드"]
        UI["결제 UI"]
    end

    subgraph Backend["백엔드<br/>Payment MS"]
        PAYMENT_SERVICE["결제 서비스"]
        PAYMENT_DB["결제 DB"]
    end

    subgraph PG["결제 게이트웨이<br/>PG"]
        NICE["NICE Pay"]
        KCP["KCP"]
        PAYPAL["PayPal"]
    end

    subgraph Bank["은행"]
        ISSUER["발급사"]
    end

    subgraph External["외부"]
        SETTLEMENT["정산 시스템"]
    end

    USER -->|1. 결제 요청| UI
    UI -->|2. 주문/상품 정보| PAYMENT_SERVICE
    PAYMENT_SERVICE -->|3. 결제 생성| PAYMENT_DB
    PAYMENT_SERVICE -->|4. PG 결제 요청| NICE
    NICE -->|5. 결제 진행| ISSUER
    ISSUER -->|6. 승인| NICE
    NICE -->|7. 결과 응답| PAYMENT_SERVICE
    PAYMENT_SERVICE -->|8. 결제 저장| PAYMENT_DB
    PAYMENT_SERVICE -->|9. 주문 확정| UI
    PAYMENT_SERVICE -->|10. 정산 이벤트| SETTLEMENT
```

---

## 2. 지원 결제 수단

| 수단 | PG | 특징 | 수수료 |
|------|-----|------|--------|
| **신용카드** | NICE, KCP | 일반적인 결제 | 2.5% |
| **체크카드** | NICE, KCP | 신용카드와 동일 | 2.5% |
| **전자지갑** | Apple Pay, Google Pay | 모바일 빠른 결제 | 2.8% |
| **가상계좌** | NICE, KCP | 기업/대금 결제 | 0% |
| **계좌이체** | NICE, KCP | 직접 송금 | 0% |
| **휴대폰 결제** | NICE, KCP | 이동통신사 결제 | 1.5% |
| **무통장입금** | 내부 관리 | 사전 확인 필요 | 0% |
| **포인트/쿠폰** | 내부 관리 | 복합 결제 시 사용 | 0% |

---

## 3. 결제 상태 흐름

```mermaid
graph TD
    INIT["초기화<br/>pending"]
    PROCESSING["처리 중<br/>processing"]
    COMPLETED["완료<br/>completed"]
    FAILED["실패<br/>failed"]
    REFUNDING["환불 중<br/>refunding"]
    REFUNDED["환불 완료<br/>refunded"]
    CANCELLED["취소<br/>cancelled"]

    INIT -->|결제 요청| PROCESSING
    PROCESSING -->|성공| COMPLETED
    PROCESSING -->|실패| FAILED
    PROCESSING -->|실패 후 재시도| PROCESSING
    COMPLETED -->|환불 요청| REFUNDING
    REFUNDING -->|성공| REFUNDED
    REFUNDING -->|실패| COMPLETED
    COMPLETED -->|취소 요청| CANCELLED
    FAILED -->|초기화| INIT

    style COMPLETED fill:#90EE90
    style REFUNDED fill:#87CEEB
    style FAILED fill:#FFB6C6
    style CANCELLED fill:#D3D3D3
```

---

## 4. 복합결제 설계

```
복합결제 예시:
총액: 50,000원

결제 구성:
├── 신용카드: 30,000원 (60%)
├── 포인트: 10,000원 (20%)
├── 쿠폰 할인: 5,000원 (10%)
└── 현금영수증: 5,000원 (10%)
```

| 시나리오 | 결제 방법 | 사용 기술 |
|---------|---------|---------|
| **카드 + 포인트** | 순차 결제 | PG + 내부 포인트 |
| **카드 + 쿠폰** | 쿠폰 선차 적용 | PG + 쿠폰 DB |
| **포인트 + 결제** | 포인트 선 차감 | 내부 관리 + PG |
| **계좌 + 무통장** | 분할 금액 | 은행 + 내부 관리 |

---

## 5. PG 연동 구조

### 5.1 NICE Pay

```javascript
// NICE 결제 요청
const nicepay = {
  clientId: "TESTPAY", // PG 제공 ID
  payMethod: "CARD",
  amount: 50000,
  orderId: "ORD20260312001",
  orderName: "상품명",
  buyerName: "구매자명",
  buyerEmail: "buyer@example.com",
  buyerTel: "01012345678",
  returnUrl: "https://api.shopping-mall.com/payments/callback/nicepay",
  // ... 추가 파라미터
};

// NICE 결과 처리
const nicepayResult = {
  resultCode: "0000", // 성공
  resultMsg: "거래승인이 정상적으로 처리되었습니다.",
  paymentId: "nicepay_12345678",
  merchantId: "testpay",
  orderId: "ORD20260312001",
  amount: 50000,
  approvalNo: "12345678", // 승인번호
  issuer: "HYUNDAI", // 발급사
  acquirer: "HYUNDAI", // 매입사
  approvalAt: "20260312101530",
  // ... 추가 필드
};
```

### 5.2 KCP

```javascript
// KCP 결제 요청
const kcp = {
  site_code: "TEST", // PG 제공 코드
  pay_method: "Card",
  currency: "WON",
  amount: "50000",
  order_id: "ORD20260312001",
  good_name: "상품명",
  buyr_name: "구매자명",
  buyr_mail: "buyer@example.com",
  buyr_tel1: "01012345678",
  // ... 추가 파라미터
};

// KCP 결과 처리
const kcpResult = {
  res_code: "0000", // 성공
  res_msg: "성공",
  tran_id: "KCP_20260312_001",
  good_mny: "50000",
  approval_no: "12345678",
  card_code: "04",
  issuer_name: "현대카드",
  // ... 추가 필드
};
```

---

## 6. 결제 보안

```mermaid
graph TB
    subgraph Security["보안 계층"]
        TLS["TLS 1.3<br/>전송 암호화"]
        PCI_DSS["PCI-DSS Level 1<br/>결제 정보 보호"]
        TOKENIZATION["토큰화<br/>민감 데이터 숨김"]
        3DS["3D Secure<br/>추가 인증"]
    end

    subgraph Validation["검증"]
        VERIFY["결제 검증<br/>PG 확인"]
        DUPLICATE["중복 결제 방지"]
        FRAUD["사기 탐지<br/>ML 모델"]
    end

    subgraph Logging["로깅"]
        AUDIT["감시 로그"]
        ALERT["이상 감지 알림"]
    end

    TLS --> TOKENIZATION
    TOKENIZATION --> 3DS
    3DS --> VERIFY
    VERIFY --> DUPLICATE
    DUPLICATE --> FRAUD
    FRAUD --> AUDIT
    AUDIT --> ALERT
```

---

## 7. 환불 처리

```
환불 프로세스:

1. 환불 요청
   - 구매자 또는 판매자 요청
   - 환불 사유 입력

2. 환불 검증
   - 주문 상태 확인 (배송 전, 배송 중, 배송 완료)
   - 환불 정책 확인
   - 환불 기한 확인

3. 환불 처리
   - PG에 환불 요청
   - 원래 결제 수단으로 복구
   - 매입사 처리 (1-3일)

4. 완료
   - 고객 통지
   - 정산 시스템 업데이트
```

| 경우 | 처리 기한 | 비용 부담 |
|------|---------|---------|
| **배송 전 취소** | 즉시 | 무료 |
| **배송 중 반품** | 수령 후 7일 | 왕복 배송료 |
| **배송 후 반품** | 14일 이내 | 구매자 부담 |
| **상품 하자** | 30일 이내 | 판매자 부담 |

---

## 8. 정기결제 (Subscription)

```javascript
// 정기결제 등록
const subscription = {
  billingKey: "billing_key_12345", // PG 빌링키
  amount: 29900,
  frequency: "monthly", // monthly, quarterly, yearly
  startDate: "2026-04-12",
  endDate: "2027-04-11",
  autoPayment: true,
  notificationDay: 3, // 결제 3일 전 알림
};

// 정기결제 자동 처리
// - 매월 12일 자동 결제
// - 실패 시 3회 재시도
// - 재시도 실패 시 구독 취소
```

---

## 9. 할부 결제

```
할부 옵션:

월별 무이자 할부:
- 3개월: 2% 수수료
- 6개월: 3% 수수료
- 12개월: 5% 수수료

실제 결제 흐름:
총액: 300,000원
12개월 할부 시:
├── 월 결제액: 25,000원
├── 수수료: 15,000원 (5%)
└── 실제 결제액: 315,000원

카드사 정책:
- 최소 할부금액: 50,000원
- 최대 할부개월: 24개월 (카드사 별 다름)
```

---

## 10. 현금영수증

```
현금영수증 발행 조건:
- 신용카드, 체크카드 제외
- 계좌이체, 가상계좌 포함
- 사업자등록번호 또는 휴대폰 번호 필요

발행 타이밍:
1. 결제 완료 후 즉시
2. PG를 통해 국세청 전송
3. 고객에게 이메일/SMS 발송

소급 발행:
- 구매 후 1년 이내
- 관리자 승인 필요
```

---

## 11. 결제 DB 스키마

```sql
CREATE TABLE payments (
    id BIGSERIAL PRIMARY KEY,
    order_id BIGINT UNIQUE NOT NULL,
    user_id BIGINT NOT NULL,

    -- 결제 정보
    amount DECIMAL(12, 2) NOT NULL,
    discount_amount DECIMAL(12, 2) DEFAULT 0,
    final_amount DECIMAL(12, 2) NOT NULL,

    -- 결제 수단
    payment_method VARCHAR(20) NOT NULL, -- card, wallet, bank_transfer
    payment_gateway VARCHAR(50), -- nice, kcp

    -- 거래 정보
    transaction_id VARCHAR(100) UNIQUE,
    approval_no VARCHAR(50),
    issuer VARCHAR(50),

    -- 상태
    status VARCHAR(20) DEFAULT 'pending', -- pending, completed, failed, refunded

    -- 환불
    refund_amount DECIMAL(12, 2) DEFAULT 0,
    refund_reason TEXT,
    refund_date TIMESTAMP,

    -- 타임스탬프
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP,
    failed_at TIMESTAMP,

    INDEX idx_order_id(order_id),
    INDEX idx_user_id(user_id),
    INDEX idx_status(status),
    INDEX idx_transaction_id(transaction_id)
);

CREATE TABLE billing_keys (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    billing_key VARCHAR(100) UNIQUE NOT NULL,
    card_last_4 VARCHAR(4),
    card_issuer VARCHAR(50),
    card_expiry DATE,
    is_primary BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user_id(user_id)
);
```

---

## 12. 에러 처리

| 에러 코드 | 설명 | 처리 |
|---------|------|------|
| **CARD_DECLINED** | 카드 거절 | 다른 카드 시도 권유 |
| **INSUFFICIENT_FUNDS** | 잔액 부족 | 잔액 충전 후 재시도 |
| **INVALID_CARD** | 카드 정보 오류 | 정보 재입력 |
| **3DS_REQUIRED** | 3DS 인증 필요 | OTP 입력 |
| **EXPIRED_CARD** | 만료된 카드 | 다른 카드 사용 |
| **TIMEOUT** | 시간 초과 | 재시도 |
| **PG_ERROR** | PG 오류 | 고객 지원 연락 |

---

## 13. 모니터링 & 로깅

```
실시간 모니터링:
- 결제 성공률
- 평균 응답 시간
- 에러율
- 환불율

알림 기준:
- 성공률 < 95%: 즉시 알림
- 응답 시간 > 3초: 성능 저하 알림
- 에러율 > 5%: 심각 알림
- 환불율 > 10%: 이상 거래 알림

로깅:
- 모든 결제 요청/응답
- PG 콜백 로그
- 환불 로그
- 에러 스택 트레이스
- 감시 로그 (규정 준수)
```

---

**작성일**: 2026-03-12
**상태**: 초안
**버전**: 1.0
