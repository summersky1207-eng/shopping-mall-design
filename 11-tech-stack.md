# 기술 스택 선정 및 이유

## 1. 전체 기술 스택 요약

```mermaid
graph TB
    subgraph Frontend["프론트엔드"]
        WEB["Next.js 14<br/>React 18<br/>TypeScript"]
        MOBILE["React Native<br/>Expo"]
        ADMIN["React 18<br/>TypeScript"]
    end

    subgraph Backend["백엔드"]
        API["Node.js<br/>NestJS<br/>TypeScript"]
        AUTH["JWT<br/>OAuth 2.0"]
        CACHE["Redis 7"]
    end

    subgraph Database["데이터베이스"]
        PG["PostgreSQL 14<br/>PostGIS"]
        MONGO["MongoDB"]
        ES["Elasticsearch"]
    end

    subgraph Queue["메시지 큐"]
        KAFKA["Kafka 3"]
        RABBIT["RabbitMQ<br/>선택"]
    end

    subgraph Search["검색 & 분석"]
        SEARCH["Elasticsearch"]
        ANALYTICS["Datadog"]
    end

    subgraph Infrastructure["인프라"]
        K8S["Kubernetes"]
        DOCKER["Docker"]
        AWS["AWS"]
    end

    subgraph Monitoring["모니터링"]
        PROM["Prometheus"]
        GRAFANA["Grafana"]
        JAEGER["Jaeger"]
    end

    subgraph External["외부 서비스"]
        PG_NICE["NICE Pay"]
        PG_KCP["KCP"]
        CDN["CloudFront"]
        STORAGE["S3"]
    end

    WEB --> API
    MOBILE --> API
    ADMIN --> API

    API --> CACHE
    API --> PG
    API --> MONGO
    API --> ES

    CACHE --> KAFKA
    PG --> KAFKA
    MONGO --> KAFKA

    SEARCH --> ANALYTICS
    K8S --> DOCKER
    AWS --> CDN
    AWS --> STORAGE

    API --> PROM
    API --> GRAFANA
    API --> JAEGER
```

---

## 2. 프론트엔드 기술 스택

### 2.1 웹 (Web)

| 기술 | 버전 | 이유 |
|------|------|------|
| **Next.js** | 14.x | App Router, SSR/SSG, 빠른 성능, 커뮤니티 |
| **React** | 18.x | 상태 관리, 컴포넌트 재사용성 |
| **TypeScript** | 5.x | 타입 안정성, 개발 생산성 |
| **Tailwind CSS** | 3.x | Utility-first, 빠른 스타일링 |
| **Zustand** | 4.x | 경량 상태 관리, Redux보다 간단 |
| **TanStack Query** | 5.x | 서버 상태 관리, 캐싱 |
| **Axios** | 1.x | HTTP 클라이언트 |
| **React Hook Form** | 7.x | 폼 상태 관리, 검증 |

### 2.2 모바일 (Mobile)

| 기술 | 버전 | 이유 |
|------|------|------|
| **React Native** | 0.73.x | iOS/Android 동시 개발 |
| **Expo** | 50.x | 개발 속도, OTA 업데이트 |
| **TypeScript** | 5.x | 타입 안정성 |
| **Zustand** | 4.x | 경량 상태 관리 |
| **React Navigation** | 6.x | 라우팅 관리 |
| **Axios** | 1.x | HTTP 클라이언트 |
| **Formik** | 2.x | 폼 관리 |

### 2.3 관리자 포털 (Admin)

| 기술 | 버전 | 이유 |
|------|------|------|
| **React** | 18.x | UI 렌더링 |
| **Vite** | 5.x | 빠른 개발 서버, 빌드 |
| **React Router** | 6.x | 라우팅 |
| **Ant Design** | 5.x | 관리자용 UI 컴포넌트 |
| **Echarts** | 5.x | 차트 & 대시보드 |

### 2.4 공유 라이브러리

```
@shopping-mall/types       - TypeScript 타입
@shopping-mall/utils       - 유틸 함수
@shopping-mall/hooks       - 공용 React 훅
@shopping-mall/constants   - 상수 정의
```

---

## 3. 백엔드 기술 스택

### 3.1 프레임워크 & 런타임

| 기술 | 버전 | 이유 |
|------|------|------|
| **Node.js** | 18.x LTS | JavaScript, 비동기 I/O, 성능 |
| **NestJS** | 10.x | 엔터프라이즈 아키텍처, 타입 안정성 |
| **TypeScript** | 5.x | 타입 안정성 |
| **Express** | 4.x | HTTP 서버 (NestJS 기반) |

### 3.2 데이터베이스

| 기술 | 버전 | 목적 |
|------|------|------|
| **PostgreSQL** | 14.x | 트랜잭션, ACID, 메인 DB |
| **Redis** | 7.x | 캐시, 세션, 실시간 데이터 |
| **MongoDB** | 6.x | 로그, 이벤트, 비정형 데이터 |
| **Elasticsearch** | 8.x | 전문 검색, 로그 분석 |

### 3.3 API & 통신

| 기술 | 버전 | 용도 |
|------|------|------|
| **REST API** | HTTP/1.1 | 대부분 엔드포인트 |
| **GraphQL** | Apollo 4 | 향후 확장 (Phase 2) |
| **WebSocket** | ws 8.x | 실시간 통신 (라이브 채팅) |
| **gRPC** | 1.x | 서비스 간 통신 (추후) |

### 3.4 인증 & 보안

| 기술 | 버전 | 용도 |
|------|------|------|
| **JWT** | jsonwebtoken | 토큰 기반 인증 |
| **bcrypt** | 5.x | 비밀번호 해싱 |
| **Passport** | 0.7.x | 인증 전략 |
| **Rate Limiting** | express-rate-limit | API 보호 |
| **Helmet** | 7.x | 보안 헤더 |
| **CORS** | cors 2.x | 크로스 오리진 |

### 3.5 메시지 큐

| 기술 | 버전 | 목적 |
|------|------|------|
| **Kafka** | 3.x | 주문, 결제, 정산 이벤트 |
| **RabbitMQ** | 3.x | 선택 대안 (추후) |

### 3.6 ORM & 쿼리 빌더

| 기술 | 버전 | 이유 |
|------|------|------|
| **Prisma** | 5.x | 타입 안전, 마이그레이션 |
| **TypeORM** | 0.3.x | NestJS 표준 (Prisma 대안) |

### 3.7 테스트

| 기술 | 버전 | 목적 |
|------|------|------|
| **Jest** | 29.x | 유닛 테스트 |
| **Supertest** | 6.x | HTTP 테스트 |
| **Testcontainers** | 9.x | DB 테스트 |

---

## 4. 인프라 & 운영

### 4.1 컨테이너 & 오케스트레이션

| 기술 | 버전 | 이유 |
|------|------|------|
| **Docker** | 24.x | 컨테이너화 |
| **Kubernetes** | 1.28.x | 컨테이너 오케스트레이션 |
| **Docker Compose** | 2.x | 로컬 개발 |
| **Helm** | 3.x | K8s 패키지 관리 |

### 4.2 클라우드 인프라

| 서비스 | 용도 |
|--------|------|
| **AWS EC2** | 컴퓨팅 인스턴스 |
| **AWS RDS** | 관리형 PostgreSQL |
| **AWS ElastiCache** | 관리형 Redis |
| **AWS S3** | 파일 스토리지 |
| **AWS CloudFront** | CDN |
| **AWS Route 53** | DNS |
| **AWS ALB** | 로드 밸런싱 |
| **AWS IAM** | 접근 제어 |
| **AWS VPC** | 네트워크 |

### 4.3 CI/CD

| 기술 | 버전 | 목적 |
|------|------|------|
| **GitHub Actions** | - | 자동화된 빌드/배포 |
| **Docker Registry** | ECR | 이미지 저장소 |
| **Terraform** | 1.x | IaC (Infrastructure as Code) |

### 4.4 모니터링 & 로깅

| 기술 | 버전 | 목적 |
|------|------|------|
| **Prometheus** | 2.x | 메트릭 수집 |
| **Grafana** | 10.x | 시각화 대시보드 |
| **Jaeger** | 1.x | 분산 추적 |
| **ELK Stack** | 8.x | 로그 수집/분석 |
| **Datadog** | - | 통합 모니터링 (선택) |

---

## 5. 기술 스택 비교 분석

### 5.1 프레임워크 선택

```
NestJS vs Django vs FastAPI:

NestJS:
✅ TypeScript 기본
✅ Node.js 생태계
✅ 타입 안정성
❌ 초기 학습 곡선
└─ 선택: NestJS

Django:
✅ 성숙한 생태계
✅ ORM 강함
❌ 타입 안정성 약함
❌ 성능 (Node.js보다 느림)

FastAPI:
✅ 빠른 성능
✅ 현대적 문법
❌ 생태계 작음
```

### 5.2 데이터베이스 선택

```
PostgreSQL vs MySQL vs MongoDB:

PostgreSQL (선택):
✅ ACID 준수
✅ 복잡한 쿼리
✅ JSON 지원
✅ PostGIS (지리정보)
└─ 트랜잭션 필요한 메인 데이터

MongoDB:
✅ 유연한 스키마
✅ 수평 확장 용이
✅ 빠른 쓰기
└─ 로그, 이벤트 저장

Redis:
✅ 초고속 성능
✅ 다양한 자료구조
✅ 실시간 기능
└─ 캐시, 세션, 실시간 데이터
```

### 5.3 메시지 큐 선택

```
Kafka vs RabbitMQ vs Redis:

Kafka (선택):
✅ 대용량 처리
✅ 이벤트 저장
✅ 병렬 처리 용이
✅ 파티셔닝
└─ 주문, 결제, 정산

RabbitMQ:
✅ 복잡한 라우팅
✅ 신뢰성
❌ 대용량 처리 약함
└─ 선택: 추후 보조 사용

Redis:
✅ 빠른 성능
❌ 메시지 지속성 약함
└─ 실시간 공지, 캐시
```

---

## 6. 의존성 트리 (주요)

### 6.1 프로덕션 의존성

```
@nestjs/common
@nestjs/core
@nestjs/passport
@nestjs/jwt
@nestjs/config
@nestjs/database
typeorm
prisma
pg
redis
ioredis
mongoose
elasticsearch
kafka-node
axios
class-validator
class-transformer
dotenv
helmet
cors
bcrypt
jsonwebtoken
stripe (결제)
aws-sdk
```

### 6.2 개발 의존성

```
@types/node
@types/express
typescript
jest
@types/jest
supertest
@types/supertest
eslint
prettier
nodemon
ts-node
ts-loader
tsconfig-paths
```

---

## 7. 버전 관리 전략

### 7.1 Node.js 버전

```
현재: 18.x LTS (안정성)
지원 기간: 2025년 10월까지
업그레이드: 20.x LTS (2024년 내)

마이너 버전: 자동 업데이트
패치 버전: 보안 업데이트 즉시
```

### 7.2 라이브러리 버전

```
주요 라이브러리 (NestJS, React, Next.js):
└─ 마이너 업데이트: 월 1회 검토
└─ 패치 업데이트: 자동 적용

직접 관리 라이브러리:
└─ 보안 패치: 즉시
└─ 마이너/메이저: 분기별 검토

보안 패치 자동화:
└─ Dependabot 또는 Renovate
```

---

## 8. 개발 환경 설정

### 8.1 로컬 개발 환경

```bash
# 필수 도구
node --version           # v18.x 이상
npm --version           # 9.x 이상 (또는 pnpm 8.x)
docker --version        # 24.x 이상
docker-compose --version # 2.x 이상

# IDE
VS Code + Extensions:
├── ESLint
├── Prettier
├── Docker
├── Kubernetes
├── Rest Client
├── GitLens
└── Thunder Client

# 추천 설정
.env.local (로컬 환경 변수)
docker-compose.yml (로컬 DB)
```

### 8.2 Docker Compose 예시

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:14
    environment:
      POSTGRES_DB: shopping_mall
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  mongodb:
    image: mongo:6
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: dev
      MONGO_INITDB_ROOT_PASSWORD: password
    volumes:
      - mongo_data:/data/db

  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.0.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    ports:
      - "9200:9200"
    volumes:
      - elasticsearch_data:/usr/share/elasticsearch/data

volumes:
  postgres_data:
  redis_data:
  mongo_data:
  elasticsearch_data:
```

---

## 9. 성능 최적화 기술

| 영역 | 기술 | 효과 |
|------|------|------|
| **API** | 응답 캐싱, Compression | 응답 시간 50% 감소 |
| **DB** | 인덱싱, 파티셔닝, 샤딩 | 쿼리 시간 10배 개선 |
| **이미지** | 리사이징, 포맷 변환, CDN | 전송 크기 70% 감소 |
| **JS/CSS** | 코드 분할, 미니피케이션 | 번들 크기 40% 감소 |
| **캐싱** | Redis, 브라우저 캐시 | 캐시 히트율 80% |

---

## 10. 보안 기술 스택

```
전송 계층:
├── TLS 1.3 (HTTPS)
├── Helmet (보안 헤더)
└── Rate Limiting

애플리케이션 계층:
├── JWT 토큰
├── bcrypt (비밀번호)
├── CORS (크로스 오리진)
└── SQL Injection 방지 (ORM)

데이터 계층:
├── 암호화 (KMS)
├── 감시 로그
├── 접근 제어 (IAM)
└── 정기 백업

모니터링:
├── 침입 탐지 (IDS)
├── 취약점 스캔 (SonarQube)
├── 의존성 검사 (Dependabot)
└── 보안 감시 (CloudTrail)
```

---

## 11. 확장성 로드맵

```
Phase 1 (6개월):
├── Node.js + NestJS
├── PostgreSQL + Redis
├── Kubernetes (초기)
└── 기본 모니터링

Phase 2 (3개월):
├── GraphQL 추가
├── 마이크로서비스 분리 시작
├── Kafka 도입
└── 고급 모니터링

Phase 3 (1년):
├── 멀티 리전 배포
├── ML 모델 서빙
├── 실시간 분석
└── 엣지 컴퓨팅
```

---

## 12. 라이선스 검토

| 기술 | 라이선스 | 상용화 |
|------|---------|--------|
| **Node.js** | MIT | ✅ 가능 |
| **NestJS** | MIT | ✅ 가능 |
| **PostgreSQL** | PostgreSQL | ✅ 가능 |
| **Redis** | Redis Source | ✅ 가능 |
| **Elasticsearch** | Elastic License | ✅ 가능 |
| **Kafka** | Apache 2.0 | ✅ 가능 |
| **Kubernetes** | Apache 2.0 | ✅ 가능 |
| **Docker** | Docker Community | ✅ 가능 |

---

## 13. 비용 추정 (월간)

| 항목 | 규모 | 비용 |
|------|------|------|
| **EC2** | t3.large x 10 | $1,000 |
| **RDS** | db.m6i.large | $500 |
| **ElastiCache** | cache.t3.medium x 2 | $200 |
| **S3** | 100GB/월 | $200 |
| **CloudFront** | 1TB/월 | $200 |
| **Managed Services** | 기타 | $500 |
| **라이선스** | 상용 도구 | $300 |
| **모니터링** | Datadog 등 | $300 |
| **Total** | - | ~$3,200 |

---

**작성일**: 2026-03-12
**상태**: 초안
**버전**: 1.0
