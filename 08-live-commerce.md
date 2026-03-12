# 라이브커머스 시스템 설계 (Phase 2)

## 1. 라이브커머스 개요

| 항목 | 설명 |
|------|------|
| **정의** | 판매자의 실시간 스트리밍을 통해 상품 판매 |
| **목표** | 쇼핑 경험 향상, 판매 증대 (기대 30-50% 증가) |
| **대상** | 패션, 뷰티, 전자제품, 식품 등 |
| **예상 마진** | 라이브 판매 수수료 3-5% |
| **개발 기간** | 3개월 (Phase 2) |

---

## 2. 라이브커머스 아키텍처

```mermaid
graph TB
    subgraph Broadcaster["방송자<br/>판매자"]
        STREAMER["스트리머<br/>PC/모바일"]
        ENCODER["인코더<br/>OBS/RTMP"]
        CONTROL["제어 시스템<br/>상품 변경"]
    end

    subgraph MediaServer["미디어 서버"]
        INGEST["Ingest<br/>RTMP 수신"]
        TRANSCODE["트랜스코딩<br/>다중 비트레이트"]
        PACKAGER["패키저<br/>HLS, DASH"]
    end

    subgraph Delivery["콘텐츠 전달"]
        CDN["CDN<br/>글로벌 분배"]
        EDGE["엣지 서버<br/>지연 최소화"]
    end

    subgraph Frontend["사용자 클라이언트"]
        WEB["웹<br/>HLS 플레이어"]
        MOBILE["모바일 앱<br/>RTMP 플레이어"]
    end

    subgraph Interaction["상호작용"]
        CHAT["실시간 채팅"]
        REACTION["이모지 반응"]
        PURCHASE["상품 구매"]
    end

    subgraph Backend["백엔드"]
        LIVE_MS["Live MS"]
        PRODUCT_MS["Product MS"]
        ORDER_MS["Order MS"]
        PAYMENT_MS["Payment MS"]
    end

    subgraph RealTime["실시간 통신"]
        WEBSOCKET["WebSocket"]
        KAFKA["Kafka<br/>이벤트"]
    end

    STREAMER --> ENCODER
    ENCODER --> INGEST
    INGEST --> TRANSCODE
    TRANSCODE --> PACKAGER
    PACKAGER --> CDN
    CDN --> EDGE
    EDGE --> WEB
    EDGE --> MOBILE

    WEB --> CHAT
    MOBILE --> CHAT
    CHAT --> WEBSOCKET
    WEBSOCKET --> LIVE_MS

    WEB --> PURCHASE
    MOBILE --> PURCHASE
    PURCHASE --> ORDER_MS
    ORDER_MS --> PAYMENT_MS

    CONTROL --> PRODUCT_MS
    PRODUCT_MS --> KAFKA
    KAFKA --> WEB
    KAFKA --> MOBILE
```

---

## 3. 라이브 방송 생명주기

```mermaid
graph TD
    PLANNING["계획 단계"]
    SETUP["셋업"]
    LIVE["라이브 방송 중"]
    INTERACTION["상호작용"]
    STREAM_END["방송 종료"]
    POST["사후 처리"]
    ARCHIVE["보관"]

    PLANNING -->|준비| SETUP
    SETUP -->|시작| LIVE
    LIVE -->|진행| INTERACTION
    INTERACTION -->|판매| INTERACTION
    INTERACTION -->|종료| STREAM_END
    STREAM_END -->|처리| POST
    POST -->|저장| ARCHIVE

    style LIVE fill:#90EE90
    style INTERACTION fill:#87CEEB
    style STREAM_END fill:#FFD700
```

---

## 4. 실시간 스트리밍 기술

### 4.1 프로토콜

| 프로토콜 | 용도 | 지연시간 | 사용처 |
|---------|------|---------|--------|
| **RTMP** | 인코더 → 서버 | 2-3초 | 수신 (방송자) |
| **HLS** | 서버 → 시청자 | 10-15초 | 웹/모바일 |
| **DASH** | 서버 → 시청자 | 5-10초 | 고급 플레이어 |
| **WebRTC** | P2P 실시간 | < 1초 | 양방향 통신 (향후) |

### 4.2 인코더 설정 (OBS)

```
출력 설정:
├── 프로토콜: RTMP
├── 서버: rtmp://live.shopping-mall.com/live
├── 스트림 키: {broadcaster_id}_{session_id}
├── 비트레이트: 2500-5000 kbps (연응형)
├── 해상도: 1920x1080 (1080p)
├── FPS: 30
└── 코덱: H.264 (비디오), AAC (오디오)
```

### 4.3 트랜스코딩 프로필

```
자동 트랜스코딩 (Adaptive Bitrate):

1080p (5000 kbps):
├── 720p (3000 kbps)
├── 480p (1500 kbps)
└── 360p (800 kbps)

HLS Manifest:
#EXT-X-STREAM-INF:BANDWIDTH=5000000
1080p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=3000000
720p.m3u8
...

자동 선택:
├── 네트워크 우수: 1080p
├── 네트워크 보통: 720p
├── 네트워크 약함: 480p
└── 네트워크 불안정: 360p
```

---

## 5. 실시간 채팅 시스템

```javascript
// 채팅 메시지 구조
const chatMessage = {
  id: "msg_12345",
  live_id: "live_67890",
  user_id: 12345,
  username: "사용자명",
  avatar_url: "https://...",
  message: "이 상품 샀어요!",
  message_type: "text", // text, emoji, system, notification
  created_at: "2026-03-12T10:00:00Z",
  like_count: 5,
  is_admin_message: false,
  is_seller_message: true,
  tags: ["verified_buyer", "vip"]
};

// WebSocket 연결
const ws = new WebSocket("wss://live.shopping-mall.com/chat");

ws.onmessage = (event) => {
  const message = JSON.parse(event.data);
  displayMessage(message);
};

// 채팅 전송
function sendMessage(text) {
  ws.send(JSON.stringify({
    type: "message",
    live_id: "live_67890",
    text: text,
    timestamp: Date.now()
  }));
}

// 채팅 필터링
const bannedUsers = new Set();
const muteList = new Map(); // user_id -> mute_until

if (bannedUsers.has(message.user_id)) {
  return; // 표시하지 않음
}
```

---

## 6. 라이브 상품 관리

```javascript
// 라이브 상품 구조
const liveProduct = {
  id: "live_prod_12345",
  live_id: "live_67890",
  product_id: 123456,
  product_name: "상품명",
  price: 29900,
  discount_price: 24900,
  discount_rate: 17,
  stock: 50,
  sold_count: 5,
  sold_percentage: 10,
  display_order: 1,
  start_time: "2026-03-12T10:00:00Z",
  end_time: "2026-03-12T10:05:00Z",
  image_urls: ["https://..."],
  description: "실시간 제시된 상품",
  buying_comments: [
    "정말 저렴해요!",
    "이미 3개 구매했어요"
  ]
};

// 상품 교체 이벤트 (WebSocket)
ws.send(JSON.stringify({
  type: "product_change",
  live_id: "live_67890",
  current_product: liveProduct,
  next_product: nextProduct,
  duration: 300 // 5분
}));
```

---

## 7. 라이브 대시보드 (판매자용)

```
판매자 모니터링:
├── 실시간 통계
│   ├── 시청자 수: 1,234
│   ├── 누적 시청자: 5,678
│   ├── 판매량: 28개
│   ├── 판매액: 896,000원
│   └── 평균 시청 시간: 8분 45초
│
├── 채팅 관리
│   ├── 총 메시지: 456개
│   ├── 차단된 메시지: 5개
│   ├── 차단된 사용자: 2명
│   └── 신고된 메시지: 3개
│
├── 상품 관리
│   ├── 현재 상품: 상품명 (5분 남음)
│   ├── 다음 상품: 상품명2
│   └── 예비 상품: 3개
│
└── 성과
    ├── 시간대별 판매량
    ├── 상품별 판매량
    ├── 평균 체류 시간
    └── 추천 지수
```

---

## 8. 시청자 경험 (UX)

### 8.1 라이브 페이지 구조

```
┌─────────────────────────────────────┐
│  라이브 방송 (70%)                   │
│                                     │
│  ┌───────────────────────────────┐ │
│  │  비디오 플레이어               │ │
│  │  시청자: 1,234명 | 💬 456    │ │
│  │                              │ │
│  └───────────────────────────────┘ │
│                                     │
├─────────────────────────────────────┤
│  현재 상품 (20%)                     │
│  ┌──────────┐ 상품명                │
│  │ 이미지   │ 가격: 24,900원        │
│  │          │ ⭐ 평점 4.5           │
│  │ [구매]   │ 판매량: 28개         │
│  └──────────┘ 남은 시간: 5분        │
├─────────────────────────────────────┤
│  실시간 채팅 (10%)                   │
│  ┌─────────────────────────────────┐│
│  │ 판매자: 이 상품 정말 강력 추천!  ││
│  │ User1: 신기해요!                ││
│  │ User2: 색상은 몇 가지?          ││
│  │ 🔔 User3가 구매했습니다         ││
│  │                                 ││
│  │ [메시지 입력란..................] ││
│  └─────────────────────────────────┘│
└─────────────────────────────────────┘
```

### 8.2 인터랙션 기능

```
채팅:
├── 텍스트 메시지
├── 이모지 반응
├── 스티커
└── 구매 인증 뱃지

알림:
├── 사용자 입장 알림
├── 구매 알림
├── 특별 이벤트 알림
└── 상품 변경 알림

액션:
├── 좋아요/하트
├── 공유
├── 찜하기
└── 알림 설정
```

---

## 9. 라이브 통계 & 분석

```sql
CREATE TABLE live_sessions (
    id BIGSERIAL PRIMARY KEY,
    broadcaster_id BIGINT NOT NULL,
    title VARCHAR(255) NOT NULL,
    description TEXT,

    -- 시간
    started_at TIMESTAMP,
    ended_at TIMESTAMP,
    duration_minutes INT,

    -- 시청자
    peak_viewers INT,
    total_viewers INT,
    average_viewers INT,

    -- 판매
    total_sales DECIMAL(12, 2),
    order_count INT,
    average_order_value DECIMAL(10, 2),

    -- 상호작용
    total_messages INT,
    total_likes INT,
    total_shares INT,

    -- 상태
    status VARCHAR(20), -- scheduled, live, ended, archived
    is_recorded BOOLEAN DEFAULT TRUE,
    video_url TEXT,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_broadcaster_id(broadcaster_id),
    INDEX idx_status(status)
);
```

---

## 10. 라이브커머스 이벤트

```
주요 이벤트:
├── 일일 라이브 방송
│   └── 오후 7시-9시 (골든타임)
│
├── 주간 특가 라이브
│   └── 금요일 저녁 (주간 클로징)
│
├── 판매자 라이브 (순환)
│   └── 상위 판매자 10명 일일 방송
│
├── 셀러브리티 협업
│   └── 유명인과의 특별 방송
│
└── 플래시 세일
    └── 갑작스러운 초저가 상품

마케팅 전략:
├── 사전 예고 (1주일 전)
├── SNS 홍보 (3일 전)
├── 푸시 알림 (1시간 전)
├── 라이브 중 쿠폰 제공
└── 사후 다시보기 링크 공유
```

---

## 11. 라이브커머스 정책

| 항목 | 정책 |
|------|------|
| **방송 시간** | 최소 30분, 최대 4시간 |
| **콘텐츠** | 건전한 판매 목적의 콘텐츠만 |
| **수수료** | 라이브 판매액의 3-5% |
| **환불** | 라이브 구매도 일반 반품 규정 적용 |
| **광고** | 외부 광고 금지 |
| **콘텐츠 심사** | 사전 승인 필요 없음 (사후 심사) |
| **보상** | 월 판매액별 보너스 제공 |

---

## 12. 기술 스택

```
프론트엔드 (시청자):
├── HLS.js (JavaScript HLS 플레이어)
├── React WebSocket
├── Canvas (실시간 통계 표시)
└── PWA (오프라인 지원)

백엔드:
├── Node.js + Express
├── WebSocket (Socket.IO)
├── Redis (세션, 메시지 캐시)
├── Kafka (이벤트 스트림)
└── PostgreSQL

미디어 인프라:
├── Wowza / AWS MediaLive (수신, 트랜스코딩)
├── AWS MediaStore (저장)
├── CloudFront (CDN)
└── Elastic Transcoder (인코딩)

모니터링:
├── Prometheus (메트릭)
├── ELK Stack (로그)
└── Grafana (대시보드)
```

---

## 13. 라이브 확장 계획 (Year 2)

```
단계별 확장:

Phase 2.1 (분기 1):
├── 기본 라이브 기능
├── 채팅 시스템
└── 상품 연동

Phase 2.2 (분기 2):
├── 라이브 다시보기
├── 라이브 분석
└── 판매자 보상

Phase 2.3 (분기 3):
├── 멀티 카메라 지원
├── 양방향 양방향 (게스트 초대)
└── 라이브 투표/퀴즈

Phase 2.4 (분기 4):
├── WebRTC P2P (낮은 지연)
├── AR 필터 (가상 메이크업)
└── VR 쇼룸 지원
```

---

**작성일**: 2026-03-12
**상태**: 초안
**버전**: 1.0
