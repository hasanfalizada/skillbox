# Architecture Decision Records (ADR)

## Цель документа
Документировать ключевые архитектурные решения проекта с обоснованием выбора, рассмотренными альтернативами и последствиями принятых решений.

## Структура ADR
Используется lightweight ADR формат согласно курсу:
- **Date** - дата принятия решения
- **Status** - Proposed | Accepted | Rejected | Superseded
- **Context** - контекст и проблема, требующая решения
- **Options** - рассмотренные альтернативы
- **Decision** - принятое решение
- **Consequences** - положительные и отрицательные последствия

---

# ADR-0001: Общий архитектурный стиль

**Date:** 2025-09-14  
**Status:** Accepted

## Context
Необходимо выбрать общий архитектурный подход для спортивного социального приложения транснациональной компании. Система должна поддерживать:
- Rapid scaling от 1K до 5M пользователей
- International expansion в 20+ стран
- Independent development множественными командами
- High availability (99.95%) и performance требования
- Integration с существующими e-commerce системами

## Options
1. **Monolithic Architecture** - единое приложение со слоями
2. **Modular Monolith** - монолит с четкими module boundaries
3. **Service-Oriented Architecture (SOA)** - крупные сервисы с ESB
4. **Microservices Architecture** - множество small, focused сервисов
5. **Event-Driven Architecture** - асинхронная архитектура на событиях

## Decision
**Выбираем Microservices Architecture** с event-driven communication паттернами.

### Обоснование:
- **Scalability:** Независимое масштабирование критических компонентов
- **Team autonomy:** Full-stack команды по доменам
- **Technology diversity:** Best tool for each service
- **Fault isolation:** Отказ одного сервиса не влияет на систему
- **Evolutionary:** Возможность изменения архитектуры сервисов

## Consequences

### Positive:
- ✅ Excellent horizontal scalability
- ✅ Independent deployment cycles
- ✅ Technology flexibility per service
- ✅ Strong fault isolation
- ✅ Team productivity и autonomy

### Negative:
- ❌ Increased operational complexity
- ❌ Network latency между сервисами
- ❌ Distributed system challenges (CAP theorem)
- ❌ Data consistency complexity
- ❌ Testing challenges (integration tests)

### Risks:
- High learning curve for team
- Potential over-engineering в ранних фазах
- Dependency management complexity

### Mitigation:
- Начинаем с modular monolith для MVP
- Extensive training и best practices adoption
- Service mesh для управления complexity

---

# ADR-0002: Inter-Service Communication

**Date:** 2025-09-14  
**Status:** Accepted

## Context
Микросервисы должны взаимодействовать для выполнения business operations. Нужно выбрать communication patterns и protocols.

## Options
1. **Synchronous REST** - HTTP/REST для всех взаимодействий
2. **GraphQL Federation** - федеративный GraphQL gateway
3. **gRPC** - high-performance RPC для internal communication
4. **Event-Driven Async** - Apache Kafka для асинхронных операций
5. **Hybrid Approach** - комбинация sync и async patterns

## Decision
**Hybrid подход:**
- **REST API** для external clients и простых sync operations
- **gRPC** для internal service-to-service communication
- **Apache Kafka** для event-driven асинхронных операций
- **WebSockets** для real-time user notifications

### Обоснование:
- REST обеспечивает простоту integration с внешними системами
- gRPC предоставляет performance и type safety для internal calls
- Event streaming позволяет loose coupling и real-time capabilities
- WebSockets нужны для real-time user experience

## Consequences

### Positive:
- ✅ Best performance для каждого типа communication
- ✅ Loose coupling через events
- ✅ Real-time capabilities для user experience
- ✅ Type safety в internal communication

### Negative:
- ❌ Multiple protocols увеличивают complexity
- ❌ Different tooling requirements
- ❌ Team должна знать multiple technologies

### Implementation:
- API Gateway для external REST endpoints
- Service mesh (Istio) для gRPC management
- Kafka cluster для event streaming
- Redis для WebSocket session management

---

# ADR-0003: Database Strategy

**Date:** 2025-09-14  
**Status:** Accepted

## Context
Microservices architecture требует решения по data management. Нужен подход, который обеспечит data isolation, scalability и consistency.

## Options
1. **Shared Database** - все сервисы используют общую БД
2. **Database per Service** - каждый сервис владеет своими данными
3. **Event Sourcing** - хранение событий как source of truth
4. **CQRS + Event Store** - разделение command/query с event store
5. **Polyglot Persistence** - разные типы БД для разных сервисов

## Decision
**Database per Service** с **Polyglot Persistence** подходом.

### Specific choices:
- **PostgreSQL** - для transactional data (User, Commerce сервисы)
- **MongoDB** - для document-based data (Content, Social сервисы)  
- **Redis** - для caching и session management
- **ClickHouse** - для analytics и time-series data
- **Elasticsearch** - для search functionality

### Обоснование:
- Data isolation предотвращает coupling между сервисами
- Technology choice оптимизирован под use case каждого сервиса
- Independent scaling возможностей для different data patterns

## Consequences

### Positive:
- ✅ Strong service isolation
- ✅ Optimal technology per use case  
- ✅ Independent scaling и optimization
- ✅ No single point of failure

### Negative:
- ❌ No ACID transactions across services
- ❌ Data consistency challenges
- ❌ Multiple database technologies to manage
- ❌ Cross-service queries complexity

### Data Consistency Strategy:
- **Saga Pattern** для distributed transactions
- **Event-driven consistency** через domain events
- **Eventual consistency** для non-critical data
- **Strong consistency** внутри service boundaries

---

# ADR-0004: Technology Stack

**Date:** 2025-09-14  
**Status:** Accepted

## Context
Нужно выбрать technology stack для implementation микросервисов, обеспечивающий performance, developer productivity и operational efficiency.

## Options Considered

### Backend Languages:
1. **Java/Kotlin + Spring Boot** - enterprise-ready, extensive ecosystem
2. **Go** - high performance, simple deployment, good for microservices
3. **Node.js** - JavaScript everywhere, good for I/O intensive operations
4. **Python** - great for ML/AI services, extensive libraries

### Container Platform:
1. **Docker + Kubernetes** - industry standard
2. **Docker Swarm** - simpler orchestration
3. **Serverless** (AWS Lambda) - no infrastructure management

### Service Mesh:
1. **Istio** - feature-rich, observability
2. **Linkerd** - lighter weight, easier setup
3. **Consul Connect** - HashiCorp ecosystem

## Decision

### Backend Services:
- **Go** для performance-critical сервисов (User, Fitness)
- **Node.js** для I/O intensive сервисов (Social, Notifications)
- **Python** для ML/Analytics сервисов
- **Java** для integration-heavy сервисов (Commerce, Payment)

### Infrastructure:
- **Kubernetes** для container orchestration
- **Istio** для service mesh
- **Prometheus + Grafana** для monitoring
- **ArgoCD** для GitOps deployments

### Обоснование:
- Polyglot approach позволяет выбрать best tool for each job
- Kubernetes обеспечивает scalability и operational consistency
- Istio предоставляет observability и security из коробки

## Consequences

### Positive:
- ✅ Optimal performance для каждого сервиса
- ✅ Rich ecosystem и community support
- ✅ Strong operational tooling
- ✅ Clear migration path от monolith

### Negative:
- ❌ Multiple языков требуют diverse expertise
- ❌ Complex operational environment
- ❌ Higher infrastructure costs
- ❌ Longer onboarding для developers

### Mitigation:
- Standardized templates и scaffolding tools
- Comprehensive documentation и training
- Gradual adoption с focus на team strengths

---

# ADR-0005: Authentication & Authorization

**Date:** 2025-09-14  
**Status:** Accepted

## Context
Distributed microservices architecture требует secure и scalable authentication/authorization решения. Система должна поддерживать:
- Single Sign-On (SSO) для всех сервисов
- Role-based access control (RBAC)
- Integration с social providers (Google, Apple, Facebook)
- GDPR compliance для EU пользователей

## Options
1. **Session-based auth** с shared session store
2. **JWT tokens** с stateless authentication
3. **OAuth 2.0 / OpenID Connect** с external provider
4. **Custom auth service** с proprietary tokens
5. **Hybrid approach** с multiple auth methods

## Decision
**OAuth 2.0 / OpenID Connect** с **JWT tokens** и **dedicated Auth Service**.

### Architecture:
- **Auth Service** как central identity provider
- **JWT access tokens** для service-to-service communication
- **Refresh tokens** для long-term sessions
- **API Gateway** для token validation
- **Social login integration** через Auth Service

### Обоснование:
- Industry standard protocols обеспечивают interoperability
- Stateless tokens подходят для distributed architecture
- Central auth service обеспечивает consistency
- Social integration упрощает user onboarding

## Consequences

### Positive:
- ✅ Stateless и scalable solution
- ✅ Industry standard protocols
- ✅ Easy social provider integration
- ✅ Fine-grained access control
- ✅ GDPR compliance capabilities

### Negative:
- ❌ Token management complexity
- ❌ Token revocation challenges
- ❌ Potential security risks если tokens compromised
- ❌ Additional service to maintain

### Security Measures:
- Short-lived access tokens (15 minutes)
- Secure refresh token rotation
- Token encryption в transit и at rest
- Rate limiting на auth endpoints
- Comprehensive audit logging

---

# ADR-0006: Deployment Strategy

**Date:** 2025-09-14  
**Status:** Accepted

## Context
Microservices требуют sophisticated deployment strategy для ensuring zero-downtime deployments, easy rollbacks и consistent environments.

## Options
1. **Blue-Green Deployment** - два identical environments
2. **Rolling Deployment** - gradual replacement instances
3. **Canary Deployment** - gradual traffic shifting
4. **A/B Testing Deployment** - feature-based traffic splitting
5. **GitOps approach** - Git as single source of truth

## Decision
**GitOps с Canary Deployments** используя ArgoCD и Istio.

### Implementation:
- **ArgoCD** для GitOps-based deployments
- **Istio** для traffic management и canary routing
- **Helm Charts** для service configuration
- **Git repositories** как single source of truth
- **Automated rollbacks** на failure conditions

### Deployment Process:
1. Code push trigger CI pipeline
2. Automated tests и building container images
3. ArgoCD detects changes и deploys to staging
4. Manual approval для production deployment
5. Canary deployment с 5% → 25% → 50% → 100% traffic
6. Automated rollback если success metrics не достигнуты

## Consequences

### Positive:
- ✅ Zero-downtime deployments
- ✅ Fast и safe rollbacks
- ✅ Consistent environments
- ✅ Audit trail через Git history
- ✅ Reduced manual errors

### Negative:
- ❌ Complex initial setup
- ❌ Additional tooling и learning curve
- ❌ Monitoring requirements для canary success
- ❌ Potential для split-brain scenarios

### Success Criteria для Canary:
- HTTP error rate < 1%
- P95 latency increase < 20%
- Business metrics (conversion) stable
- No critical alerts triggered

---

# ADR-0007: Observability Strategy

**Date:** 2025-09-14  
**Status:** Accepted

## Context
Microservices architecture требует comprehensive observability для monitoring service health, debugging issues и understanding system behavior.

## Options
1. **ELK Stack** (Elasticsearch, Logstash, Kibana) для logging
2. **Prometheus + Grafana** для metrics
3. **Jaeger** для distributed tracing
4. **All-in-one solution** (Datadog, New Relic)
5. **Cloud-native solutions** (AWS CloudWatch, GCP Operations)

## Decision
**Three Pillars Approach:**
- **Metrics:** Prometheus + Grafana
- **Logs:** ELK Stack (Elasticsearch, Logstash, Kibana)
- **Traces:** Jaeger with OpenTelemetry

### Additional Components:
- **AlertManager** для alerting
- **Fluentd** для log aggregation
- **OpenTelemetry** для instrumentation
- **Istio** для automatic service mesh metrics

### Обоснование:
- Open source solutions избегают vendor lock-in
- Best-in-class tools для каждого pillar
- Strong community support и integrations
- Cost-effective для large scale

## Consequences

### Positive:
- ✅ Comprehensive visibility в distributed system
- ✅ No vendor lock-in
- ✅ Rich ecosystem и integrations
- ✅ Cost-effective scaling

### Negative:
- ❌ Multiple tools to manage и maintain
- ❌ Integration complexity между tools
- ❌ High storage requirements
- ❌ Specialized expertise required

### Implementation Plan:
1. **Phase 1:** Basic metrics и logging
2. **Phase 2:** Distributed tracing setup
3. **Phase 3:** Advanced dashboards и alerting
4. **Phase 4:** ML-based anomaly detection

---

# ADR-0008: Caching Strategy

**Date:** 2025-09-14  
**Status:** Accepted

## Context
High-traffic социальное приложение требует multi-level caching strategy для achieving performance targets (API response < 2s, real-time updates < 5s).

## Options
1. **Application-level caching** только
2. **Database query caching** только  
3. **Distributed cache** (Redis) для shared data
4. **CDN** для static content только
5. **Multi-level caching** strategy

## Decision
**Multi-level Caching Strategy:**

### Level 1: CDN (CloudFlare/AWS CloudFront)
- Static assets (images, CSS, JS)
- API responses для public data
- Geographic distribution

### Level 2: API Gateway Cache
- Frequently accessed API responses
- Short TTL (30-60 seconds)
- Request/response caching

### Level 3: Application Cache (Redis Cluster)
- User sessions и profiles
- Social feed data
- Leaderboards и statistics
- Real-time data aggregations

### Level 4: Database Query Cache
- PostgreSQL query result cache
- MongoDB built-in caching
- Read replica для analytics queries

### Обоснование:
- Multi-level approach обеспечивает optimal performance
- Different cache levels для different data patterns
- Redundancy предотвращает cache misses impact

## Consequences

### Positive:
- ✅ Excellent performance для end users
- ✅ Reduced database load
- ✅ Global content delivery
- ✅ Cost optimization через reduced compute

### Negative:
- ❌ Cache invalidation complexity
- ❌ Data consistency challenges
- ❌ Additional infrastructure costs
- ❌ Debugging difficulties с stale data

### Cache Policies:
- **TTL-based expiration** для time-sensitive data
- **Event-driven invalidation** для critical updates
- **Write-through caching** для user profiles
- **Lazy loading** для analytics data

---

# ADR-0009: Data Privacy & GDPR Compliance

**Date:** 2025-09-14  
**Status:** Accepted

## Context
International expansion требует compliance с data protection regulations (GDPR, CCPA, etc.). Система должна обеспечить:
- Data residency requirements
- Right to be forgotten (data deletion)
- Data portability
- Consent management
- Audit trails

## Options
1. **Single global database** с encryption
2. **Regional data isolation** по geographical boundaries
3. **Pseudonymization** всех personal data
4. **Third-party compliance service** (OneTrust, etc.)
5. **Hybrid approach** с data classification

## Decision
**Regional Data Isolation** с **Data Classification Framework**.

### Implementation:
- **EU data** хранится только в EU regions
- **Data classification:** Public, Internal, Confidential, Restricted
- **Encryption at rest и in transit** для всех PII
- **Pseudonymization** для analytics data
- **Automated data retention** policies
- **Self-service data deletion** для users

### Regional Architecture:
- **EU:** Frankfurt/Ireland regions
- **US:** Virginia/Oregon regions  
- **APAC:** Singapore/Tokyo regions
- **Cross-region replication** только для non-PII data

## Consequences

### Positive:
- ✅ Full GDPR compliance
- ✅ Reduced regulatory risks
- ✅ User trust through transparency
- ✅ Competitive advantage в regulated markets

### Negative:
- ❌ Increased infrastructure complexity
- ❌ Higher operational costs
- ❌ Cross-region analytics challenges
- ❌ Data synchronization complexity

### Compliance Measures:
- Data Protection Impact Assessments (DPIA)
- Regular compliance audits
- Privacy by design architecture
- Staff training на data protection

---

# ADR-0010: Error Handling & Resilience

**Date:** 2025-09-14  
**Status:** Accepted

## Context
Distributed system требует comprehensive error handling strategy для achieving 99.95% availability target и graceful degradation при failures.

## Options
1. **Fail fast** approach без retry logic
2. **Circuit breaker pattern** только
3. **Retry with exponential backoff** только
4. **Bulkhead pattern** для resource isolation
5. **Comprehensive resilience patterns**

## Decision
**Comprehensive Resilience Strategy** combining multiple patterns:

### Patterns Implementation:
- **Circuit Breaker** для preventing cascade failures
- **Retry with Exponential Backoff** для transient failures
- **Timeout patterns** для preventing hanging requests
- **Bulkhead pattern** для resource isolation
- **Graceful degradation** для non-critical features
- **Health checks** для service status monitoring

### Service-Level Strategies:
- **Critical services** (User, Auth): Multiple fallback mechanisms
- **Important services** (Social, Fitness): Circuit breakers + retries
- **Supporting services** (Analytics): Graceful degradation only

## Consequences

### Positive:
- ✅ High system availability (99.95%+)
- ✅ Graceful handling partial failures
- ✅ Better user experience during issues
- ✅ Faster issue detection и recovery

### Negative:
- ❌ Increased code complexity
- ❌ Difficult testing all failure scenarios
- ❌ Potential для masking underlying issues
- ❌ Additional operational overhead

### Implementation Guidelines:
- Circuit breaker thresholds: 50% error rate, 10 requests minimum
- Retry attempts: 3 with 2^n * 100ms backoff
- Timeout settings: 5s для user requests, 30s для batch operations
- Health check intervals: 10s для critical services

---

## Summary

Эти ADR документируют ключевые архитектурные решения для спортивного социального приложения. Каждое решение принято с учетом бизнес-требований, технических constraints и operational considerations.

### Key Decisions Summary:
1. **Microservices Architecture** с event-driven communication
2. **Hybrid Communication** (REST + gRPC + Kafka + WebSockets)
3. **Database per Service** с polyglot persistence
4. **Polyglot Technology Stack** (Go, Node.js, Python, Java)
5. **OAuth 2.0/OIDC** с JWT tokens
6. **GitOps Canary Deployments** с ArgoCD
7. **Three Pillars Observability** (Prometheus, ELK, Jaeger)
8. **Multi-level Caching** strategy
9. **Regional Data Isolation** для GDPR compliance
10. **Comprehensive Resilience** patterns

Все решения aligned с бизнес-целями и поддерживают основные атрибуты качества (Performance, Reliability, Observability).