# 추천 알고리즘 설계

## 1. 추천 엔진 아키텍처

```mermaid
graph LR
    subgraph DataCollection["데이터 수집"]
        EVENTS["사용자 이벤트<br/>조회, 클릭, 구매"]
        BEHAVIOR["사용자 행동<br/>시간, 위치, 디바이스"]
        PRODUCT["상품 속성<br/>카테고리, 가격, 평점"]
    end

    subgraph Processing["데이터 처리"]
        NORMALIZATION["정규화"]
        AGGREGATION["집계"]
        FEATURE["특성 추출"]
    end

    subgraph Algorithms["추천 알고리즘"]
        CF["협력필터링<br/>Collaborative Filtering"]
        CBF["콘텐츠기반<br/>Content-Based"]
        HYBRID["하이브리드<br/>Hybrid"]
        ML["머신러닝<br/>ML Models"]
    end

    subgraph Storage["저장소"]
        CACHE["Redis<br/>실시간 추천"]
        DB["PostgreSQL<br/>이력 저장"]
        ES["Elasticsearch<br/>검색 색인"]
    end

    subgraph Ranking["순위 결정"]
        SCORE["스코어링"]
        FILTER["필터링"]
        DIVERSITY["다양성"]
        PERSONALIZATION["개인화"]
    end

    subgraph Serving["서빙"]
        API["추천 API"]
        FRONTEND["프론트엔드"]
    end

    EVENTS --> NORMALIZATION
    BEHAVIOR --> NORMALIZATION
    PRODUCT --> NORMALIZATION

    NORMALIZATION --> AGGREGATION
    AGGREGATION --> FEATURE

    FEATURE --> CF
    FEATURE --> CBF
    FEATURE --> ML

    CF --> SCORE
    CBF --> SCORE
    ML --> SCORE

    SCORE --> FILTER
    FILTER --> DIVERSITY
    DIVERSITY --> PERSONALIZATION

    PERSONALIZATION --> CACHE
    PERSONALIZATION --> DB

    CACHE --> API
    DB --> API
    API --> FRONTEND
```

---

## 2. 추천 알고리즘

### 2.1 협력필터링 (Collaborative Filtering)

```
원리:
- 유사한 구매 패턴을 가진 사용자를 찾음
- 유사 사용자가 구매한 상품을 추천

예시:
User A: 책 A, 책 C, 책 E 구매
User B: 책 A, 책 C, 책 D 구매
User C: 책 B, 책 D, 책 E 구매

User A와 User B가 유사 → User B의 책 D를 User A에 추천

장점: 새로운 상품도 추천 가능
단점: Cold Start 문제 (신규 사용자/상품)

구현:
├── User-User CF: 사용자 간 유사도 계산
├── Item-Item CF: 상품 간 유사도 계산
└── Matrix Factorization: 행렬 분해 (SVD)
```

### 2.2 콘텐츠 기반 필터링 (Content-Based)

```
원리:
- 사용자가 좋아한 상품의 속성 분석
- 유사한 속성의 상품 추천

예시:
User 선호도:
├── 카테고리: 전자제품 (가중치 0.4)
├── 가격대: 50,000~200,000원 (0.3)
├── 평점: 4.0 이상 (0.2)
└── 브랜드: 삼성, LG (0.1)

유사 상품 스코어 계산 후 추천

장점: Cold Start 문제 해결
단점: 세렴된 추천 어려움

구현:
├── TF-IDF: 상품 설명 분석
├── 코사인 유사도: 상품 간 유사도
└── 정보 검색: 벡터 공간 모델
```

### 2.3 하이브리드 추천

```
협력필터링 + 콘텐츠 기반 결합:

최종 스코어 = α * CF_스코어 + (1-α) * CBF_스코어

α = 0.6 (협력필터링 가중치)

예시:
상품 A:
├── CF 스코어: 0.8 (유사 사용자가 선호)
├── CBF 스코어: 0.7 (사용자 선호 속성 일치)
└── 최종 스코어: 0.6 * 0.8 + 0.4 * 0.7 = 0.76
```

### 2.4 머신러닝 기반 추천 (Phase 2)

```
모델: Deep Learning (Neural Network)

입력 특성 (Features):
├── 사용자 특성 (age, gender, location)
├── 상품 특성 (category, price, brand)
├── 행동 특성 (view_count, click_count, rating)
└── 컨텍스트 특성 (time_of_day, day_of_week)

모델 아키텍처:
입력층 → 임베딩층 → 은닉층 → 출력층 → 확률 (0~1)

학습 데이터:
├── 긍정: 구매/높은 평점 (label: 1)
├── 부정: 클릭 안 함/낮은 평점 (label: 0)
└── 중립: 조회만 함 (수가중치 적용)

평가 지표:
├── Precision@10: 상위 10개 중 정확도
├── Recall@10: 관련 상품 중 얼마나 포함
├── NDCG: 순위 고려한 평가
└── Coverage: 추천 다양성
```

---

## 3. 추천 유형

| 유형 | 설명 | 트리거 | 우선순위 |
|------|------|--------|---------|
| **개인화 추천** | 사용자 맞춤 상품 | 로그인 후 홈 | P0 |
| **인기상품** | 판매량 기반 | 항상 노출 | P0 |
| **트렌딩** | 최근 조회/검색 | 실시간 업데이트 | P0 |
| **유사상품** | 현재 상품과 유사 | 상품 상세 페이지 | P0 |
| **자주 함께 구매** | 세트 상품 | 장바구니 | P0 |
| **신상품** | 최근 등록 | 신상품 섹션 | P1 |
| **할인상품** | 할인율 높은 상품 | 할인 섹션 | P1 |
| **계절상품** | 계절 맞춤 | 계절별 | P1 |
| **리커미전드** | 리뷰 높은 상품 | 리뷰 섹션 | P1 |

---

## 4. 데이터 수집

```javascript
// 사용자 이벤트 추적
const events = [
  {
    event_type: "view",
    user_id: 12345,
    product_id: 67890,
    timestamp: "2026-03-12T10:00:00Z",
    session_id: "sess_abc123",
    device: "mobile",
    referrer: "/category/electronics"
  },
  {
    event_type: "click",
    user_id: 12345,
    product_id: 67890,
    timestamp: "2026-03-12T10:05:00Z",
    session_id: "sess_abc123"
  },
  {
    event_type: "purchase",
    user_id: 12345,
    product_id: 67890,
    order_id: 11111,
    amount: 29900,
    timestamp: "2026-03-12T10:30:00Z"
  },
  {
    event_type: "rating",
    user_id: 12345,
    product_id: 67890,
    rating: 5,
    timestamp: "2026-03-12T15:00:00Z"
  }
];

// Kafka로 실시간 전송
kafka.producer.send({
  topic: "user-events",
  messages: [{ value: JSON.stringify(events) }]
});
```

---

## 5. 특성 추출 (Feature Engineering)

```
사용자 특성 (User Features):
├── 인구통계: 나이, 성별, 지역
├── 구매 이력: 총 구매액, 구매 횟수
├── 선호도: 선호 카테고리, 가격대
└── 행동: 평균 세션 길이, 방문 빈도

상품 특성 (Item Features):
├── 속성: 카테고리, 브랜드, 가격
├── 메타데이터: 설명, 태그, 색상
├── 통계: 조회수, 판매량, 평점
└── 시계열: 등록일, 할인 시작일

맥락 특성 (Context Features):
├── 시간: 요일, 시간대, 계절
├── 위치: 지역, 도시
└── 디바이스: 모바일, 웹, OS
```

---

## 6. 모델 학습 및 평가

```
학습 프로세스:

1. 데이터 수집 (과거 30일)
   └── 1M+ 이벤트 수집

2. 데이터 전처리
   ├── 결측값 처리
   ├── 이상치 제거
   ├── 정규화
   └── 특성 엔지니어링

3. 모델 학습
   ├── 학습 데이터: 80%
   ├── 검증 데이터: 10%
   └── 테스트 데이터: 10%

4. 하이퍼파라미터 튜닝
   ├── 그리드 탐색
   ├── 베이지안 최적화
   └── 교차 검증

5. 모델 평가
   ├── Precision@K
   ├── Recall@K
   ├── NDCG@K
   └── A/B 테스트

6. 모델 배포
   └── 온라인 서빙 (실시간)
```

---

## 7. 추천 API

```javascript
// 개인화 추천
GET /recommendations?user_id=12345&limit=20

Response:
{
  "success": true,
  "data": {
    "recommendations": [
      {
        "rank": 1,
        "product_id": 67890,
        "name": "상품명",
        "score": 0.95,
        "reason": "당신이 본 상품과 유사합니다",
        "algorithm": "collaborative_filtering"
      },
      {
        "rank": 2,
        "product_id": 67891,
        "name": "상품명2",
        "score": 0.93,
        "reason": "인기 상품입니다",
        "algorithm": "popularity"
      }
    ],
    "metadata": {
      "model_version": "v2.1.0",
      "timestamp": "2026-03-12T10:00:00Z"
    }
  }
}

// 유사 상품
GET /products/{productId}/related?limit=5

Response:
{
  "success": true,
  "data": {
    "related_products": [
      {
        "product_id": 67892,
        "similarity": 0.88,
        "reason": "같은 카테고리"
      }
    ]
  }
}
```

---

## 8. 캐싱 전략

```
Redis 캐싱:

key: recommendation:{user_id}
value: [product_ids]
ttl: 1시간

key: trending:{category}
value: [product_ids]
ttl: 30분

key: similar:{product_id}
value: [product_ids]
ttl: 6시간

캐시 무효화:
- 사용자가 상품 구매 → 해당 사용자 캐시 삭제
- 상품이 품절 → 관련 모든 추천 캐시 삭제
- 매 시간 배치 → 전체 캐시 갱신
```

---

## 9. 콜드 스타트 해결

```
신규 사용자 (New User):
1. 인기 상품 추천 (기본)
2. 카테고리 선택 유도
3. 선택한 카테고리 추천
4. 점진적 개인화 (학습)

신규 상품 (New Item):
1. 콘텐츠 기반 유사도 추천
2. 카테고리별 신상품 노출
3. 판매자 추천
4. 판매 발생 후 협력필터링 적용

구현:
├── 선호도 설문: 5개 상품 선택
├── 카테고리 탐색: 관심 카테고리
├── 콤보 추천: 인기 + 신상품 혼합
└── 점진적 전환: 2주 후 완전 개인화
```

---

## 10. A/B 테스트

```
목표: 추천 알고리즘 개선 검증

그룹 분할:
├── Control 그룹: 기존 알고리즘 (50%)
└── Test 그룹: 새로운 알고리즘 (50%)

측정 지표:
├── CTR (Click-Through Rate): 클릭율
├── CVR (Conversion Rate): 구매율
├── AOV (Average Order Value): 평균 주문액
├── 체류 시간: 평균 세션 시간
└── 추천 클릭 비율: 추천상품 구매율

유의성 검정:
├── 표본 크기: N=10,000 사용자
├── 테스트 기간: 2주
├── 유의 수준: 95% (p < 0.05)
└── 검정력: 80%

성공 조건:
- CVR 3% 이상 개선
- AOV 5% 이상 개선
- 사용자 만족도 유지
```

---

## 11. 모니터링 & 로깅

```
실시간 모니터링:
- 추천 정확도 (Precision@10)
- 추천 다양성 (Catalog Coverage)
- 캐시 히트율
- 모델 응답 시간
- 인스턴스 CPU/메모리

알림:
- 정확도 < 80%: 경고
- 응답 시간 > 200ms: 성능 저하
- 캐시 히트율 < 70%: 캐시 증가

로깅:
- 추천 요청/응답
- 모델 예측
- 캐시 hit/miss
- 에러 스택
```

---

## 12. 기술 스택 (Phase 1 vs Phase 2)

### Phase 1: 규칙 기반
```
├── 협력필터링 (Item-Item CF)
├── 콘텐츠 기반 (Cosine Similarity)
├── Redis 캐싱
├── PostgreSQL
└── Node.js + Python (배치)
```

### Phase 2: ML 기반
```
├── Deep Learning (PyTorch/TensorFlow)
├── MLflow (모델 관리)
├── Kafka (스트리밍)
├── Elasticsearch (벡터 검색)
├── GPU 인스턴스 (학습/추론)
└── Ray (분산 처리)
```

---

**작성일**: 2026-03-12
**상태**: 초안
**버전**: 1.0
