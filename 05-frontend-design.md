# 프론트엔드 설계

## 1. 프론트엔드 개요

| 항목 | 설명 |
|------|------|
| **웹** | Next.js 14 (React 18) |
| **모바일 앱** | React Native + Expo |
| **관리자** | React 18 + TypeScript |
| **패키지 관리** | monorepo (pnpm workspaces) |
| **상태 관리** | Zustand / Redux |
| **스타일링** | Tailwind CSS |
| **UI 컴포넌트** | shadcn/ui 또는 MUI |

---

## 2. 프로젝트 구조

```
shopping-mall-frontend/
├── packages/
│   ├── web/                    # Next.js 웹 애플리케이션
│   │   ├── src/
│   │   │   ├── app/            # 페이지 라우팅
│   │   │   ├── components/     # React 컴포넌트
│   │   │   ├── hooks/          # 커스텀 훅
│   │   │   ├── services/       # API 호출
│   │   │   ├── store/          # 상태 관리
│   │   │   └── styles/         # 글로벌 스타일
│   │   └── public/             # 정적 자산
│   │
│   ├── mobile/                 # React Native 모바일 앱
│   │   ├── src/
│   │   │   ├── screens/        # 화면 컴포넌트
│   │   │   ├── components/     # 재사용 컴포넌트
│   │   │   ├── hooks/          # 커스텀 훅
│   │   │   ├── services/       # API 호출
│   │   │   └── store/          # 상태 관리
│   │   └── app.json            # Expo 설정
│   │
│   ├── admin/                  # 관리자 포털 (React)
│   │   ├── src/
│   │   │   ├── pages/          # 페이지 컴포넌트
│   │   │   ├── components/     # 컴포넌트
│   │   │   └── services/       # API 호출
│   │   └── public/
│   │
│   └── shared/                 # 공유 라이브러리
│       ├── types/              # TypeScript 타입
│       ├── utils/              # 유틸 함수
│       ├── hooks/              # 공용 훅
│       └── constants/          # 상수
│
├── pnpm-workspace.yaml
└── package.json
```

---

## 3. 웹 애플리케이션 페이지 구조

```mermaid
graph TB
    subgraph Public["공개 페이지"]
        HOME["/ - 홈"]
        PRODUCTS["상품 목록<br/>/products"]
        PRODUCT_DETAIL["/products/:id<br/>상품 상세"]
        SEARCH["/search<br/>검색"]
        CATEGORY["/category/:id<br/>카테고리"]
    end

    subgraph Auth["인증"]
        LOGIN["/auth/login<br/>로그인"]
        SIGNUP["/auth/signup<br/>회원가입"]
        FORGOT["/auth/forgot-password<br/>비밀번호 재설정"]
    end

    subgraph UserZone["사용자 영역"]
        ACCOUNT["/account<br/>계정 설정"]
        ORDERS["/orders<br/>주문 목록"]
        ORDER_DETAIL["/orders/:id<br/>주문 상세"]
        WISHLIST["/wishlist<br/>찜하기"]
        REVIEWS["/reviews<br/>리뷰 관리"]
    end

    subgraph Shopping["쇼핑"]
        CART["/cart<br/>장바구니"]
        CHECKOUT["/checkout<br/>결제"]
        PAYMENT["/payment<br/>결제 진행"]
    end

    subgraph Seller["판매자"]
        DASHBOARD["/seller/dashboard<br/>판매자 대시보드"]
        PRODUCTS_MNG["/seller/products<br/>상품 관리"]
        ORDERS_MNG["/seller/orders<br/>주문 관리"]
        SETTLEMENTS["/seller/settlements<br/>정산"]
    end

    subgraph Admin["관리자"]
        ADMIN_DASH["/admin/dashboard<br/>관리 대시보드"]
        ADMIN_USERS["/admin/users<br/>사용자 관리"]
        ADMIN_SELLERS["/admin/sellers<br/>판매자 관리"]
        ADMIN_ORDERS["/admin/orders<br/>주문 관리"]
    end

    HOME --> PRODUCTS
    PRODUCTS --> PRODUCT_DETAIL
    HOME --> SEARCH
    HOME --> CATEGORY
    PRODUCTS --> LOGIN
    PRODUCT_DETAIL --> CART
    CART --> CHECKOUT
    CHECKOUT --> PAYMENT
    LOGIN --> ACCOUNT
    ACCOUNT --> ORDERS
    ORDERS --> ORDER_DETAIL
    ACCOUNT --> WISHLIST
    ACCOUNT --> REVIEWS
```

---

## 4. 모바일 앱 화면 구조

```
tab-based navigation:
├── 홈 (Home)
│   ├── 배너 슬라이더
│   ├── 카테고리
│   ├── 추천 상품
│   ├── 인기 상품
│   └── 라이브커머스 (Phase 2)
│
├── 카테고리 (Category)
│   ├── 카테고리 목록
│   ├── 상품 필터
│   ├── 정렬 옵션
│   └── 상품 그리드
│
├── 검색 (Search)
│   ├── 검색어 입력
│   ├── 검색 결과
│   ├── 최근 검색어
│   └── 추천 검색어
│
├── 장바구니 (Cart)
│   ├── 장바구니 목록
│   ├── 수량 조정
│   ├── 주문 요약
│   └── 결제하기
│
└── 내 정보 (My Page)
    ├── 프로필
    ├── 주문 목록
    ├── 찜하기
    ├── 리뷰
    ├── 설정
    └── 로그아웃
```

---

## 5. 컴포넌트 라이브러리

| 컴포넌트 | 설명 | 우선순위 |
|---------|------|---------|
| **Header** | 상단 네비게이션, 검색 | P0 |
| **Footer** | 하단 푸터 | P0 |
| **ProductCard** | 상품 카드 | P0 |
| **ProductGrid** | 상품 그리드 | P0 |
| **Filter** | 상품 필터링 | P0 |
| **Cart** | 장바구니 컴포넌트 | P0 |
| **Payment** | 결제 폼 | P0 |
| **Modal** | 모달 다이얼로그 | P0 |
| **Button** | 버튼 | P0 |
| **Input** | 입력 필드 | P0 |
| **Select** | 드롭다운 | P0 |
| **Pagination** | 페이지네이션 | P0 |
| **Toast** | 알림 | P0 |
| **Breadcrumb** | 경로 표시 | P1 |
| **Rating** | 평점 | P1 |
| **Review** | 리뷰 | P1 |

---

## 6. 상태 관리 (Zustand)

```
store/
├── authStore.ts          # 인증 상태
├── cartStore.ts          # 장바구니
├── productStore.ts       # 상품 목록
├── uiStore.ts            # UI 상태
├── userStore.ts          # 사용자 정보
└── notificationStore.ts  # 알림
```

---

## 7. API 호출 전략

```
services/
├── api.ts                # Axios 인스턴스
├── auth.ts               # 인증 API
├── products.ts           # 상품 API
├── orders.ts             # 주문 API
├── payments.ts           # 결제 API
├── users.ts              # 사용자 API
└── recommendations.ts    # 추천 API

Hook 기반:
├── useProducts()         # 상품 목록 조회
├── useProduct(id)        # 상품 상세 조회
├── useCart()             # 장바구니 관리
├── useOrders()           # 주문 조회
└── useAuth()             # 인증 관리
```

---

## 8. 성능 최적화

| 최적화 | 방법 | 효과 |
|--------|------|------|
| **코드 분할** | dynamic import | 초기 로드 시간 감소 |
| **이미지 최적화** | next/image | 파일 크기 50% 감소 |
| **캐싱** | React Query + Redis | 재요청 방지 |
| **가상 스크롤** | react-window | 메모리 사용 감소 |
| **메모이제이션** | React.memo, useMemo | 불필요한 렌더링 방지 |
| **번들 분석** | webpack-bundle-analyzer | 크기 모니터링 |

---

## 9. 접근성 (A11y)

```
준수 항목:
- WCAG 2.1 AA 준수
- Keyboard Navigation 지원
- Screen Reader 지원
- Color Contrast 비율 4.5:1 이상
- ARIA 라벨 사용
- Semantic HTML
- Focus 표시 명확
```

---

## 10. 반응형 디자인 (Mobile-First)

```
Breakpoints:
- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

Tailwind CSS:
sm: 640px
md: 768px
lg: 1024px
xl: 1280px
2xl: 1536px

예시:
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4">
  {/* 모바일: 1열, 태블릿: 2열, 데스크톱: 4열 */}
</div>
```

---

## 11. 보안 고려사항

| 항목 | 구현 |
|------|------|
| **XSS 방지** | DOMPurify, CSP |
| **CSRF 방지** | CSRF 토큰 |
| **인증** | HTTP-Only 쿠키, JWT |
| **API 호출** | HTTPS, TLS 1.3 |
| **민감 데이터** | 메모리에만 임시 저장 |
| **로깅** | 민감한 정보 제외 |

---

## 12. SEO 최적화 (웹만)

```javascript
// next/head 사용
<Head>
  <title>상품명 | 쇼핑몰</title>
  <meta name="description" content="..." />
  <meta property="og:title" content="..." />
  <meta property="og:image" content="..." />
  <meta property="og:url" content="..." />
  <link rel="canonical" href="..." />
</Head>

// Sitemap
/public/sitemap.xml

// robots.txt
/public/robots.txt

// Structured Data (JSON-LD)
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "상품명",
  "price": "29900"
}
</script>
```

---

## 13. 테스트 전략

```
Unit Tests:
- Jest + React Testing Library
- 컴포넌트 테스트
- 유틸 함수 테스트

Integration Tests:
- API 통합 테스트
- 상태 관리 테스트

E2E Tests:
- Playwright 또는 Cypress
- 사용자 시나리오 테스트

Coverage Target: 80%
```

---

## 14. 개발 환경 설정

```bash
# Node.js 버전
node: 18.x 또상위

# 패키지 관리자
pnpm 8.x+

# 개발 명령어
pnpm dev          # 개발 서버 시작
pnpm build        # 프로덕션 빌드
pnpm test         # 테스트 실행
pnpm lint         # 린트 검사
pnpm type-check   # TypeScript 검사

# IDE
VS Code + ESLint + Prettier
```

---

## 15. 배포 & 호스팅

| 환경 | 호스팅 | 자동화 |
|------|--------|--------|
| **웹** | Vercel / AWS CloudFront | GitHub Actions |
| **모바일** | App Store / Play Store | EAS Build |
| **관리자** | AWS S3 + CloudFront | GitHub Actions |

---

**작성일**: 2026-03-12
**상태**: 초안
**버전**: 1.0
