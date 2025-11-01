# Основные представления архитектуры

## Цель документа
Представить архитектуру системы через 5 ключевых представлений согласно методологии курса: функциональное, информационное, многозадачности, инфраструктурное и безопасности.

## Методология
Используется подход **4+1 Architecture View Model** с адаптацией под специфику проекта и добавлением представления безопасности как критически важного аспекта.

---

## 1. ФУНКЦИОНАЛЬНОЕ ПРЕДСТАВЛЕНИЕ (Functional View)

### Цель представления
Показать функциональную декомпозицию системы на компоненты и их взаимодействие для выполнения бизнес-функций.

### Высокоуровневая функциональная архитектура
![Functional view](functional.png)

### Ключевые функциональные компоненты:

**Core Business Components:**
- **User Management:** Registration, authentication, profile management
- **Fitness Tracking:** Workout recording, GPS tracking, metrics calculation
- **Social Interaction:** Friend connections, feeds, group management
- **Gamification:** Achievements, leaderboards, challenges

**Supporting Components:**
- **Notification Engine:** Multi-channel notifications (push, email, SMS)
- **Analytics Engine:** Event collection, data processing, insights
- **ML/AI Component:** Recommendations, personalization, predictions

**Generic Components:**
- **Content Management:** CMS, media storage, localization
- **Geolocation:** GPS processing, location-based features
- **Integration:** External APIs, webhooks, data sync

---

## 2. ИНФОРМАЦИОННОЕ ПРЕДСТАВЛЕНИЕ (Information View)

### Цель представления
Показать организацию данных в системе, потоки информации между компонентами и стратегии управления данными.

### Концептуальная модель данных

#### Core Domain Entities:
![Entities](entities.png)

### Физическое размещение данных

#### Database per Service Strategy:

**PostgreSQL Databases:**
```
User Service:
├─ users, profiles, preferences
├─ sessions, audit_logs
└─ ACID transactions for critical user data

Fitness Service:
├─ workouts, exercises, goals
├─ achievements, device_data
└─ Strong consistency for workout records

Gamification Service:
├─ achievements, user_achievements
├─ challenges, leaderboards
└─ Transactional integrity for points
```

**MongoDB Collections:**
```
Social Service:
├─ friendships, groups, posts
├─ activity_feed, comments
└─ Flexible schema for social data

Content Service:
├─ articles, media_files
├─ localized_content
└─ Document-oriented content storage
```

**Specialized Storage:**
```
Analytics (ClickHouse):
├─ events, user_sessions
├─ aggregated_metrics
└─ Time-series analytics data

Cache Layer (Redis):
├─ session_cache, user_cache
├─ leaderboards, trending_content
└─ High-performance temporary data

Search (Elasticsearch):
├─ user_search, content_search
├─ workout_search, group_search
└─ Full-text search indices
```

### Data Flow Patterns

#### Real-time Data Flow:
```
User Action → API Gateway → Service → Event Stream → 
├─ Analytics Service (metrics)
├─ Notification Service (alerts)
├─ Gamification Service (achievements)
└─ Social Service (feed updates)
```

#### Batch Data Processing:
```
Operational DB → ETL Pipeline → Data Warehouse →
├─ Business Intelligence
├─ ML Model Training
├─ Report Generation
└─ Data Science Analysis
```

#### Data Consistency Strategies:
- **Strong Consistency:** User profiles, payments, achievements
- **Eventual Consistency:** Social feeds, analytics, recommendations
- **Saga Pattern:** Cross-service transactions

---

## 3. ПРЕДСТАВЛЕНИЕ МНОГОЗАДАЧНОСТИ (Concurrency View)

### Цель представления
Показать как система обрабатывает параллельные запросы, управляет ресурсами и обеспечивает thread safety.

### Thread и Process Architecture

#### Service-Level Concurrency:
![Concurrency](concurrency.png)

#### Connection Pool Management:
```
Database Connection Pools:

PostgreSQL Pools:
├─ User Service: 10-20 connections per pod
├─ Fitness Service: 15-30 connections per pod
├─ Gamification: 10-15 connections per pod
└─ Connection timeout: 30s, idle timeout: 10min

MongoDB Pools:
├─ Social Service: 20-40 connections per pod
├─ Content Service: 10-20 connections per pod
└─ Connection timeout: 30s, max pool size: 50

Redis Connection Pools:
├─ Shared pool across services
├─ Connection pool size: 10-20 per service
└─ Pipeline commands for bulk operations
```

### Concurrency Control Patterns

#### Optimistic Locking:
```javascript
// User Profile Updates
UPDATE profiles 
SET first_name = ?, last_name = ?, version = version + 1
WHERE user_id = ? AND version = ?
// If affected_rows = 0, retry with fresh version
```

#### Pessimistic Locking:
```sql
-- Achievement Unlock (prevent double-unlock)
BEGIN TRANSACTION;
SELECT * FROM user_achievements 
WHERE user_id = ? AND achievement_id = ? FOR UPDATE;
-- Check if already exists
INSERT INTO user_achievements (user_id, achievement_id, earned_at);
COMMIT;
```

#### Event-Driven Concurrency:
![Event-driven](event-driven.png)

### Resource Management

#### CPU & Memory Allocation:
```yaml
# Kubernetes Resource Definitions
User Service:
  resources:
    requests:
      cpu: 100m      # 0.1 CPU core
      memory: 256Mi
    limits:
      cpu: 500m      # 0.5 CPU core  
      memory: 512Mi

Fitness Service (CPU-intensive):
  resources:
    requests:
      cpu: 500m      # 0.5 CPU core
      memory: 512Mi
    limits:
      cpu: 1000m     # 1.0 CPU core
      memory: 1Gi

Social Service (Memory-intensive):
  resources:
    requests:
      cpu: 200m
      memory: 512Mi
    limits:
      cpu: 800m
      memory: 1Gi
```

#### Auto-scaling Configuration:
```yaml
Horizontal Pod Autoscaler (HPA):
  User Service:
    minReplicas: 2
    maxReplicas: 10
    targetCPUUtilization: 70%
  
  Fitness Service:
    minReplicas: 3
    maxReplicas: 15
    targetCPUUtilization: 80%
    
  Social Service:
    minReplicas: 4
    maxReplicas: 20
    targetCPUUtilization: 75%
```

### Performance Optimization

#### Caching Strategy:
```
Multi-Level Caching:

Application Level:
├─ In-memory cache (TTL: 5-60 seconds)
├─ Used for: User sessions, config data
└─ Implementation: Go-cache, Node-cache

Distributed Level:
├─ Redis cluster (TTL: 1-60 minutes)  
├─ Used for: User profiles, leaderboards
└─ Clustering for high availability

Database Level:
├─ Query result cache (TTL: 1-24 hours)
├─ Used for: Aggregated data, reports
└─ Built-in database caching
```

#### Async Processing:
```
Background Job Processing:

Go Services (User, Fitness):
├─ Worker goroutines for heavy tasks
├─ Channel-based task distribution
└─ Graceful shutdown with context

Node.js Services (Social):
├─ Bull queue with Redis backend
├─ Cluster mode for job distribution
└─ Job retry and failure handling

Shared Message Queue:
├─ Kafka for cross-service async tasks
├─ Partitioning for load distribution
└─ Consumer groups for parallel processing
```

---

## 4. ИНФРАСТРУКТУРНОЕ ПРЕДСТАВЛЕНИЕ (Infrastructure View)

### Цель представления
Показать физическую архитектуру системы, размещение компонентов, сетевую топологию и инфраструктурные сервисы.

### Облачная инфраструктура

#### Multi-Cloud Strategy:
![Multi-cloud](multi-cloud.png)

#### Kubernetes Cluster Architecture:
![K8s](k8s.png)

### Network Architecture

#### Service Mesh (Istio):
![Network](network.png)

#### External Connectivity:
```
Internet Traffic Flow:

External Users
       │
   ┌───▼───┐
   │  CDN  │ (Global Edge Locations)
   └───┬───┘
       │
┌──────▼──────┐
│Load Balancer│ (AWS ALB/GCP Load Balancer)
└──────┬──────┘
       │
 ┌─────▼─────┐
 │API Gateway│ (Kong/Ambassador)
 └─────┬─────┘
       │
┌──────▼──────┐
│Service Mesh │ (Istio Ingress Gateway)
└──────┬──────┘
       │
  ┌────▼────┐
  │Services │ (Microservices in K8s)
  └─────────┘
```

### Storage Architecture

#### Persistent Storage:
![DB](db.png)

### Deployment Infrastructure

#### CI/CD Pipeline:
![DevOps](devops.png)

### Monitoring Infrastructure

#### Observability Stack:
![Monitoring](monitoring.png)

---

## 5. ПРЕДСТАВЛЕНИЕ БЕЗОПАСНОСТИ (Security View)

### Цель представления
Показать меры безопасности, модель угроз, механизмы защиты данных и соответствие требованиям compliance.

### Security Architecture Overview

#### Defense in Depth Strategy:
![Security](Security.png)

### Authentication & Authorization Architecture

#### Identity Management Flow:
![Authentication](auth.png)

#### RBAC (Role-Based Access Control):
```
Permission Matrix:

┌─────────────────┬─────────┬─────────┬─────────┬─────────┬──────────┐
│   Resource      │  Guest  │  User   │Premium  │ Admin   │SuperAdmin│
├─────────────────┼─────────┼─────────┼─────────┼─────────┼──────────┤
│ Public Content  │    R    │    R    │    R    │   R     │    R     │
│ User Profile    │    -    │   RU    │   RU    │   R     │   RUD    │
│ Own Workouts    │    -    │  CRUD   │  CRUD   │   R     │   RUD    │
│ Friends Workouts│    -    │    R    │    R    │   R     │    R     │
│ Premium Content │    -    │    -    │    R    │   R     │   RUD    │
│ User Management │    -    │    -    │    -    │  CRUD   │  CRUD    │
│ System Config   │    -    │    -    │    -    │    -    │  CRUD    │
└─────────────────┴─────────┴─────────┴─────────┴─────────┴──────────┘
Legend: R=Read, U=Update, C=Create, D=Delete
```

### Network Security

#### Service Mesh Security (Istio):
```
┌─────────────────────────────────────────────────────────────────┐
│                    ISTIO SECURITY MODEL                         │
├─────────────────────────────────────────────────────────────────┤
│                      IDENTITY                                   │
│  Each service has unique SPIFFE identity in X.509 certificate   │
├─────────────────────────────────────────────────────────────────┤
│                   AUTHENTICATION                                │
│              Mutual TLS (mTLS) by default                       │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   Service A     │   Service B     │       Service C             │
│                 │                 │                             │
│ Certificate:    │ Certificate:    │ Certificate:                │
│ CN=user.svc     │ CN=fitness.svc  │ CN=social.svc               │
│ Issuer=istiod   │ Issuer=istiod   │ Issuer=istiod               │
│ TTL=24h         │ TTL=24h         │ TTL=24h                     │
│                 │                 │                             │
│     mTLS ◄─────►│     mTLS ◄─────►│        mTLS                 │
│ Verification    │ Verification    │    Verification             │
└─────────────────┴─────────────────┴─────────────────────────────┘

Authorization Policies:
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: fitness-authz
spec:
  selector:
    matchLabels:
      app: fitness-service
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/default/sa/user-service"]
    to:
    - operation:
        methods: ["GET", "POST"]
        paths: ["/api/v1/workouts/*"]
```

#### Network Policies:
```yaml
# Kubernetes Network Policy Example
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: fitness-service-netpol
spec:
  podSelector:
    matchLabels:
      app: fitness-service
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: api-gateway
    - podSelector:
        matchLabels:
          app: user-service
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: postgresql
    ports:
    - protocol: TCP
      port: 5432
  - to: []  # Allow DNS
    ports:
    - protocol: UDP
      port: 53
```

### Data Protection

#### Encryption Strategy:
```
┌─────────────────────────────────────────────────────────────────┐
│                    ENCRYPTION AT REST                           │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   Databases     │   File Storage  │      Application            │
├─────────────────┼─────────────────┼─────────────────────────────┤
│                 │                 │                             │
│ PostgreSQL:     │ AWS S3:         │ Secrets Management:         │
│ ├─AES-256       │ ├─SSE-S3        │ ├─Kubernetes Secrets        │
│ ├─Transparent   │ ├─SSE-KMS       │ ├─HashiCorp Vault           │
│ │ Data Encrypt  │ ├─Client-side   │ ├─AWS Secrets Manager       │
│ └─Key Rotation  │ │ encryption    │ └─Automatic rotation        │
│   (90 days)     │ └─Bucket        │                             │
│                 │   encryption    │ Environment Variables:      │
│ MongoDB:        │                 │ ├─No sensitive data         │
│ ├─WiredTiger    │ GCS:            │ ├─References to secrets     │
│ │ encryption    │ ├─Google-managed│ └─Runtime injection         │
│ ├─AES-256       │ │ encryption    │                             │
│ └─Master key in │ └─CMEK option   │                             │
│   Key Mgmt Svc  │                 │                             │
└─────────────────┴─────────────────┴─────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                  ENCRYPTION IN TRANSIT                          │
├─────────────────┬─────────────────┬─────────────────────────────┤
│  External APIs  │ Internal Comms  │    Database Connections     │
├─────────────────┼─────────────────┼─────────────────────────────┤
│                 │                 │                             │
│ Client to LB:   │ Service-to-Svc: │ App to Database:            │
│ ├─TLS 1.3       │ ├─mTLS (Istio)  │ ├─SSL/TLS connections       │
│ ├─Certificate   │ ├─Certificate   │ ├─Certificate validation    │
│ │ from Let's    │ │ auto-rotation │ ├─Connection encryption     │
│ │ Encrypt       │ ├─Strong cipher │ └─Credential encryption     │
│ ├─HSTS header   │ │ suites        │                             │
│ └─Perfect       │ └─Zero-trust    │ Message Queue:              │
│   Forward Secrecy│   network      │ ├─Kafka SSL/SASL            │
│                 │                 │ ├─TLS encryption            │
│ API Gateway:    │ Load Balancer:  │ └─Authentication            │
│ ├─SSL           │ ├─SSL           │                             │
│ │ termination   │ │ passthrough   │                             │
│ ├─Certificate   │ └─Backend       │                             │
│ │ management    │   re-encryption │                             │
│ └─CORS policies │                 │                             │
└─────────────────┴─────────────────┴─────────────────────────────┘
```

#### PII Data Handling:
```
Data Classification & Protection:

┌─────────────────┬─────────────────┬─────────────────────────────┐
│  PUBLIC DATA    │      PII        │    SENSITIVE PII            │
├─────────────────┼─────────────────┼─────────────────────────────┤
│• Workout stats  │• Name           │• Payment information        │
│  (anonymized)   │• Email          │• Health conditions          │
│• Leaderboards   │• Phone number   │• Precise location data      │
│• Public posts   │• Profile photos │• Biometric data             │
│                 │• Fitness goals  │• Authentication tokens      │
│                 │                 │                             │
│ Protection:     │ Protection:     │ Protection:                 │
│ ├─Standard      │ ├─Encryption    │ ├─Field-level encryption    │
│ │ access        │ │ at rest       │ ├─Tokenization              │
│ │ controls      │ ├─Access        │ ├─Strict access controls    │
│ └─Rate limiting │ │ logging       │ ├─Audit trails              │
│                 │ ├─Data masking  │ ├─Data minimization         │
│                 │ │ in non-prod   │ └─Right to be forgotten     │
│                 │ └─Retention     │   implementation            │
│                 │   policies      │                             │
└─────────────────┴─────────────────┴─────────────────────────────┘
```

### Compliance & Governance

#### GDPR Compliance Architecture:
```
┌─────────────────────────────────────────────────────────────────┐
│                    GDPR COMPLIANCE FRAMEWORK                    │
├─────────────────────────────────────────────────────────────────┤
│                   DATA PROCESSING LAWFULNESS                    │
├─────────────────┬─────────────────┬─────────────────────────────┤
│    CONSENT      │    CONTRACT     │    LEGITIMATE INTEREST      │
├─────────────────┼─────────────────┼─────────────────────────────┤
│• Marketing      │• Service        │• Security monitoring        │
│  communications │  delivery       │• Fraud prevention           │
│• Analytics      │• Account        │• System optimization        │
│• Personalization│  management     │• Business intelligence      │
│                 │• Payment        │                             │
│ Granular        │  processing     │ Balancing test:             │
│ consent mgmt    │                 │ ├─User rights vs            │
│ ├─Opt-in        │ Clear contract  │ │ business needs            │
│ ├─Opt-out       │ terms linking   │ ├─Impact assessment         │
│ ├─Withdraw      │ processing to   │ └─Safeguards                │
│ └─Audit trail   │ service         │                             │
└─────────────────┴─────────────────┴─────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                     DATA SUBJECT RIGHTS                         │
├─────────────────┬─────────────────┬─────────────────────────────┤
│     ACCESS      │   PORTABILITY   │      ERASURE                │
├─────────────────┼─────────────────┼─────────────────────────────┤
│• Self-service   │• Data export    │• Right to be forgotten      │
│  data dashboard │  in machine     │• Automated deletion         │
│• Comprehensive  │  readable format│• Cascade deletion across    │
│  personal data  │• Standard       │  all systems                │
│  export         │  formats (JSON) │• Retention policies         │
│• Response time: │• Include all    │• Legal basis validation     │
│  ≤ 30 days      │  personal data  │• Response time: ≤ 30 days   │
│                 │                 │                             │
│ Implementation: │ Implementation: │ Implementation:             │
│ ├─API endpoints │ ├─Batch export  │ ├─Data identification       │
│ ├─User portal   │ │ jobs          │ ├─Dependency mapping        │
│ ├─Authentication│ ├─Secure        │ ├─Soft delete with TTL      │
│ └─Audit logging │ │ download      │ └─Verification system       │
│                 │ └─Notifications │                             │
└─────────────────┴─────────────────┴─────────────────────────────┘
```

#### Data Residency & Cross-Border Transfer:
```
Regional Data Architecture:

┌─────────────────────────────────────────────────────────────────┐
│                    EU DATA PROCESSING                           │
├─────────────────────────────────────────────────────────────────┤
│  EU Users → EU Load Balancer → EU Kubernetes → EU Database      │
│                                                                 │
│  Data Processing in EU:                                         │
│  ├─Frankfurt/Ireland regions only                               │
│  ├─EU resident data stays in EU                                 │
│  ├─Adequacy decision countries allowed                          │
│  └─No US processing of EU PII                                   │
├─────────────────────────────────────────────────────────────────┤
│                   US DATA PROCESSING                            │
├─────────────────────────────────────────────────────────────────┤
│  US Users → US Load Balancer → US Kubernetes → US Database      │
│                                                                 │
│  Data Processing in US:                                         │
│  ├─Virginia/Oregon regions                                      │
│  ├─US resident data processing                                  │
│  ├─CCPA compliance for California                               │
│  └─Cross-border analytics (anonymized only)                     │
└─────────────────────────────────────────────────────────────────┘

Data Transfer Safeguards:
├─ Standard Contractual Clauses (SCCs)
├─ Data Processing Agreements (DPAs)
├─ Transfer Impact Assessments (TIAs)
└─ Encryption in transit and at rest
```

### Security Monitoring & Incident Response

#### Security Operations Center (SOC):
```
┌─────────────────────────────────────────────────────────────────┐
│                   SECURITY MONITORING STACK                     │
├─────────────────────────────────────────────────────────────────┤
│                    THREAT DETECTION                             │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   SIEM/SOAR     │   Vulnerability │    Application Security     │
│                 │   Management    │                             │
├─────────────────┼─────────────────┼─────────────────────────────┤
│                 │                 │                             │
│ Splunk/ELK:     │ OWASP ZAP:      │ WAF (AWS/Cloudflare):       │
│ ├─Log           │ ├─Dynamic       │ ├─SQL injection protection  │
│ │ aggregation   │ │ scanning      │ ├─XSS filtering             │
│ ├─Correlation   │ ├─Penetration   │ ├─Rate limiting per IP      │
│ │ rules         │ │ testing       │ ├─Geo-blocking              │
│ ├─Alerting      │ └─Scheduled     │ └─DDoS mitigation           │
│ └─Dashboards    │   scans         │                             │
│                 │                 │ SAST/DAST:                  │
│ Falcon/         │ Snyk/Veracode:  │ ├─SonarQube integration     │
│ CrowdStrike:    │ ├─Container     │ ├─GitHub security alerts    │
│ ├─Endpoint      │ │ scanning      │ ├─Dependency scanning       │
│ │ detection     │ ├─Dependencies  │ └─License compliance        │
│ ├─Behavioral    │ │ vulnerability │                             │
│ │ analysis      │ └─Automated     │                             │
│ └─Threat        │   remediation   │                             │
│   intelligence  │                 │                             │
└─────────────────┴─────────────────┴─────────────────────────────┘

Security Incident Response Plan:

Detection (0-15 min):
├─ Automated alerts from monitoring systems
├─ Security team notification via PagerDuty
└─ Initial triage and severity assessment

Containment (15-60 min):
├─ Isolate affected systems/services
├─ Preserve evidence for forensics
├─ Activate incident response team
└─ External communication hold

Eradication (1-24 hours):
├─ Root cause analysis
├─ Threat removal
├─ System hardening
└─ Security patches

Recovery (24-72 hours):
├─ Service restoration
├─ Monitoring enhancement
├─ User communication
└─ Business continuity

Post-Incident (72+ hours):
├─ Forensic analysis report
├─ Lessons learned documentation
├─ Process improvements
└─ Compliance reporting
```

### API Security

#### API Security Framework:
```
┌─────────────────────────────────────────────────────────────────┐
│                      API SECURITY LAYERS                        │
├─────────────────────────────────────────────────────────────────┤
│  Layer 4: Business Logic Security                               │
│  ├─Input validation & sanitization                              │
│  ├─Business rule enforcement                                    │
│  ├─Data access authorization                                    │
│  └─Output filtering & data masking                              │
├─────────────────────────────────────────────────────────────────┤
│  Layer 3: Application Security                                  │
│  ├─JWT token validation                                         │
│  ├─RBAC/ABAC enforcement                                        │
│  ├─API versioning security                                      │
│  └─Error handling (no info disclosure)                          │
├─────────────────────────────────────────────────────────────────┤
│  Layer 2: Transport Security                                    │
│  ├─HTTPS/TLS 1.3 mandatory                                      │
│  ├─Certificate validation                                       │
│  ├─mTLS for service-to-service                                  │
│  └─Perfect forward secrecy                                      │
├─────────────────────────────────────────────────────────────────┤
│  Layer 1: Infrastructure Security                               │
│  ├─Rate limiting (per user, per IP)                             │
│  ├─DDoS protection                                              │
│  ├─Geographic restrictions                                      │
│  └─IP whitelisting for admin APIs                               │
└─────────────────────────────────────────────────────────────────┘

OWASP API Security Top 10 Mitigation:

1. Broken Object Level Authorization:
   ├─ Every API call validates user ownership
   ├─ Resource-level access control
   └─ Indirect object references

2. Broken User Authentication:  
   ├─ Strong password policies
   ├─ MFA for sensitive operations
   └─ Token expiration and rotation

3. Excessive Data Exposure:
   ├─ Response filtering by user role
   ├─ Minimal data principle
   └─ Field-level permissions

4. Lack of Resources & Rate Limiting:
   ├─ Per-user rate limits
   ├─ Resource quotas
   └─ Throttling mechanisms

5. Broken Function Level Authorization:
   ├─ Function-level permission checks
   ├─ Admin endpoint protection
   └─ Regular access reviews
```

## Связь представлений с архитектурными решениями

### Mapping к ADR и бизнес-целям:

**Функциональное представление** поддерживает:
- ADR-001 (Microservices) через четкую доменную декомпозицию
- Все 4 бизнес-цели через специализированные компоненты

**Информационное представление** реализует:
- ADR-003 (Database per Service) через polyglot persistence
- Атрибут качества Performance через оптимизированные data flows

**Представление многозадачности** обеспечивает:
- Атрибут качества Performance через параллельную обработку
- NFR по concurrent users (100K+) через auto-scaling

**Инфраструктурное представление** адресует:
- ADR-006 (Multi-cloud) через cloud-agnostic deployment
- Атрибут качества Reliability через redundancy и failover

**Представление безопасности** реализует:
- NFR по GDPR compliance через data residency
- Все security НФТ через defense-in-depth strategy

Данные 5 представлений обеспечивают комплексную архитектуру, покрывающую все критические аспекты системы от функциональности до безопасности.