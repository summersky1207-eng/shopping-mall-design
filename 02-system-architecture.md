# 시스템 아키텍처 설계

## 1. 전체 시스템 아키텍처

```mermaid
graph TB
    subgraph Client["클라이언트 계층"]
        WEB["웹 브라우저<br/>Next.js"]
        APP["모바일 앱<br/>React Native"]
        ADMIN["관리자 포털<br/>React"]
    end

    subgraph CDN["CDN & 정적 자산"]
        STATIC["정적 자산<br/>이미지, JS, CSS"]
    end

    subgraph LB["로드 밸런싱"]
        ALB["Application Load Balancer<br/>AWS ALB"]
    end

    subgraph Gateway["API Gateway & 인증"]
        APIGATEWAY["API Gateway<br/>Kong/AWS API Gateway"]
        AUTH["인증 서비스<br/>JWT, OAuth 2.0"]
    end

    subgraph Microservices["마이크로서비스"]
        PRODUCT["상품 서비스<br/>Product MS"]
        ORDER["주문 서비스<br/>Order MS"]
        PAYMENT["결제 서비스<br/>Payment MS"]
        USER["사용자 서비스<br/>User MS"]
        RECOMMEND["추천 서비스<br/>Recommendation MS"]
        LIVE["라이브커머스<br/>Live Commerce MS"]
        SETTLEMENT["정산 서비스<br/>Settlement MS"]
        CMS["CMS 서비스<br/>CMS MS"]
    end

    subgraph Cache["캐시 계층"]
        REDIS["Redis Cluster<br/>세션, 캐시"]
    end

    subgraph DB["데이터 계층"]
        PG["PostgreSQL<br/>메인 DB"]
        SEARCH["Elasticsearch<br/>검색 엔진"]
        MONGO["MongoDB<br/>로그, 분석"]
    end

    subgraph Queue["메시지 큐"]
        KAFKA["Kafka Cluster<br/>주문, 이벤트"]
    end

    subgraph External["외부 서비스 연동"]
        PG_API["결제 PG API<br/>NICE, KCP"]
        SHIPPING["배송사 API<br/>택배"]
        EMAIL["이메일/SMS<br/>SES, SNS"]
        S3["파일 스토리지<br/>AWS S3"]
    end

    subgraph Monitoring["모니터링 & 로깅"]
        LOGS["로그 수집<br/>ELK Stack"]
        METRICS["메트릭<br/>Prometheus"]
        TRACE["분산 추적<br/>Jaeger"]
    end

    CLIENT --> CDN
    CLIENT --> ALB
    ALB --> APIGATEWAY
    APIGATEWAY --> AUTH
    AUTH --> PRODUCT
    AUTH --> ORDER
    AUTH --> PAYMENT
    AUTH --> USER
    AUTH --> RECOMMEND
    AUTH --> LIVE
    AUTH --> SETTLEMENT
    AUTH --> CMS

    PRODUCT --> REDIS
    ORDER --> REDIS
    PAYMENT --> REDIS
    USER --> REDIS

    PRODUCT --> PG
    ORDER --> PG
    PAYMENT --> PG
    USER --> PG
    SETTLEMENT --> PG

    PRODUCT --> SEARCH
    ORDER --> KAFKA
    PAYMENT --> KAFKA
    SETTLEMENT --> KAFKA

    PAYMENT --> PG_API
    ORDER --> SHIPPING
    ORDER --> EMAIL
    PRODUCT --> S3

    PRODUCT --> LOGS
    ORDER --> LOGS
    PAYMENT --> LOGS
    LOGS --> METRICS
    LOGS --> TRACE
```

---

## 2. 마이크로서비스 아키텍처 상세

| 서비스 | 책임 | 사용 기술 |
|--------|------|---------|
| **Product MS** | 상품 카탈로그, 검색, 필터링 | Node.js, PostgreSQL, Elasticsearch |
| **Order MS** | 주문 생성, 관리, 상태 추적 | Node.js, PostgreSQL, Kafka |
| **Payment MS** | 결제 처리, 결제 이력 | Node.js, PostgreSQL, 결제 PG |
| **User MS** | 사용자 인증, 프로필, 주소 관리 | Node.js, PostgreSQL, Redis |
| **Recommendation MS** | 추천 알고리즘, 개인화 | Python/Node.js, ML 모델 |
| **Live Commerce MS** | 라이브 스트리밍, 채팅 | Node.js, WebRTC, Redis |
| **Settlement MS** | 판매자 정산, 세금계산서 | Node.js, PostgreSQL |
| **CMS MS** | 콘텐츠 관리, 관리자 기능 | Node.js, PostgreSQL |

---

## 3. 데이터 흐름도

```mermaid
graph LR
    subgraph Request["요청 처리"]
        REQ["사용자 요청"]
    end

    subgraph Authentication["인증 & 인가"]
        AUTH["JWT 토큰 검증"]
    end

    subgraph Processing["비즈니스 로직"]
        LOGIC["마이크로서비스<br/>처리"]
    end

    subgraph Caching["캐싱"]
        CACHE["Redis 확인/<br/>저장"]
    end

    subgraph DataAccess["데이터 접근"]
        DB["DB 조회/<br/>저장"]
    end

    subgraph Events["이벤트 발행"]
        EVENT["Kafka<br/>이벤트"]
    end

    subgraph AsyncProcessing["비동기 처리"]
        ASYNC["이벤트 구독<br/>비동기 작업"]
    end

    subgraph Response["응답"]
        RESP["JSON 응답"]
    end

    REQ --> AUTH
    AUTH --> LOGIC
    LOGIC --> CACHE
    CACHE --> DB
    LOGIC --> EVENT
    EVENT --> ASYNC
    ASYNC --> RESP
    DB --> RESP
```

---

## 4. 배포 아키텍처

```mermaid
graph TB
    subgraph Development["개발 환경"]
        DEV["개발자<br/>Local"]
    end

    subgraph CI_CD["CI/CD 파이프라인"]
        GIT["GitHub<br/>Push"]
        BUILD["Docker Build<br/>ECR"]
        TEST["자동 테스트<br/>Jest, E2E"]
        SCAN["보안 스캔<br/>SonarQube"]
    end

    subgraph Staging["스테이징"]
        STAGE_K8S["Kubernetes<br/>Staging"]
        STAGE_RDS["RDS<br/>Staging"]
    end

    subgraph Production["프로덕션"]
        PROD_K8S["Kubernetes<br/>Production"]
        PROD_RDS["RDS<br/>Production"]
        BACKUP["자동 백업<br/>Daily"]
    end

    subgraph Monitoring["모니터링"]
        ALERT["알림<br/>PagerDuty"]
        DASHBOARD["대시보드<br/>Grafana"]
    end

    DEV --> GIT
    GIT --> BUILD
    BUILD --> TEST
    TEST --> SCAN
    SCAN --> STAGE_K8S
    STAGE_K8S --> STAGE_RDS
    STAGE_K8S --> PROD_K8S
    PROD_K8S --> PROD_RDS
    PROD_K8S --> BACKUP
    PROD_K8S --> ALERT
    PROD_K8S --> DASHBOARD
```

---

## 5. 서버 구성도

| 컴포넌트 | 구성 | 이유 |
|---------|------|------|
| **Kubernetes** | 3 Master + 15+ Worker | 고가용성, 자동 스케일링 |
| **RDS** | Primary + Replica (Multi-AZ) | 이중화, 자동 페일오버 |
| **Redis** | 3 Master + 3 Replica (Cluster Mode) | 고가용성, 메모리 최적화 |
| **Elasticsearch** | 3 Master + 3+ Data | 검색 성능, 로그 저장 |
| **Kafka** | 3 Broker + Zookeeper | 메시지 안정성, 확장성 |

---

## 6. 네트워크 다이어그램

```mermaid
graph TB
    subgraph Internet["인터넷"]
        USERS["사용자<br/>브라우저/앱"]
    end

    subgraph AWS["AWS 클라우드"]
        subgraph VPC["VPC (10.0.0.0/16)"]
            subgraph PublicSubnet["Public Subnet<br/>(NAT, ALB)"]
                ALB["ALB<br/>포트 80, 443"]
            end

            subgraph PrivateSubnet["Private Subnet<br/>(마이크로서비스)"]
                EKS["EKS Cluster<br/>10.0.1.0/24"]
            end

            subgraph DatabaseSubnet["Database Subnet<br/>(격리)"]
                RDS["RDS<br/>10.0.2.0/24"]
                REDIS["ElastiCache<br/>10.0.3.0/24"]
            end
        end

        S3["S3<br/>파일 스토리지"]
        ROUTE53["Route 53<br/>DNS"]
    end

    subgraph CloudFront["CloudFront<br/>CDN"]
        CACHE["엣지 캐시"]
    end

    USERS --> ROUTE53
    ROUTE53 --> CACHE
    CACHE --> ALB
    ALB --> EKS
    EKS --> RDS
    EKS --> REDIS
    EKS --> S3
```

---

## 7. 통신 프로토콜

| 프로토콜 | 용도 | 포트 | 보안 |
|---------|------|------|------|
| **HTTPS** | 클라이언트 ↔ 서버 | 443 | TLS 1.3 |
| **gRPC** | 서비스 간 통신 | 50051+ | mTLS |
| **Kafka** | 메시지 큐 | 9092 | SASL/SSL |
| **PostgreSQL** | DB 연결 | 5432 | SSL |
| **Redis** | 캐시 연결 | 6379 | 암호화 |
| **WebSocket** | 실시간 통신 (라이브) | 443 | WSS |

---

## 8. 장애 복구 계획 (DR)

```mermaid
graph LR
    subgraph Primary["Primary (서울)"]
        PRI_APP["애플리케이션"]
        PRI_DB["데이터베이스"]
    end

    subgraph Secondary["Secondary (도쿄)"]
        SEC_APP["Standby 앱"]
        SEC_DB["Read Replica<br/>Replication Lag: < 5초"]
    end

    subgraph Failover["Failover 프로세스"]
        DETECT["장애 감지<br/>< 10초"]
        SWITCH["DNS 전환<br/>Route 53"]
        PROMOTE["Replica → Primary<br/>승격"]
    end

    PRI_DB -->|Replication| SEC_DB
    DETECT --> SWITCH
    SWITCH --> PROMOTE
    PROMOTE --> SEC_APP
```

---

## 9. 보안 아키텍처

```mermaid
graph TB
    subgraph Perimeter["경계 보안"]
        WAF["WAF<br/>DDoS, SQL Injection"]
        TLS["TLS 1.3<br/>HTTPS"]
    end

    subgraph Network["네트워크 보안"]
        SG["Security Group<br/>포트 제한"]
        NACL["NACL<br/>IP 화이트리스트"]
    end

    subgraph Application["애플리케이션 보안"]
        OAUTH["OAuth 2.0<br/>인증"]
        RBAC["RBAC<br/>인가"]
        ENCRYPT["데이터 암호화"]
    end

    subgraph Data["데이터 보안"]
        ENC_AT_REST["저장 암호화<br/>KMS"]
        ENC_IN_TRANSIT["전송 암호화<br/>TLS"]
        VAULT["비밀 관리<br/>HashiCorp Vault"]
    end

    subgraph Monitoring["보안 모니터링"]
        LOGS["보안 로그<br/>CloudTrail"]
        DETECT["침입 탐지<br/>IDS/IPS"]
    end

    Perimeter --> Network
    Network --> Application
    Application --> Data
    Data --> Monitoring
```

---

## 10. API 계층 설계

```mermaid
graph TB
    CLIENT["클라이언트<br/>Web/Mobile"]

    subgraph APIGateway["API Gateway<br/>Kong"]
        RATE["Rate Limiting"]
        CACHE["응답 캐시"]
        TRANSFORM["요청 변환"]
    end

    subgraph Services["마이크로서비스"]
        REST["REST API<br/>HTTP/1.1"]
        GRPC["gRPC<br/>HTTP/2"]
    end

    subgraph Protocols["프로토콜"]
        V1["v1: REST"]
        V2["v2: GraphQL<br/>(추후)"]
    end

    CLIENT --> APIGateway
    APIGateway --> RATE
    RATE --> CACHE
    CACHE --> TRANSFORM
    TRANSFORM --> Services
    Services --> REST
    Services --> GRPC
    REST --> V1
    GRPC --> V2
```

---

**작성일**: 2026-03-12
**상태**: 초안
**버전**: 1.0
