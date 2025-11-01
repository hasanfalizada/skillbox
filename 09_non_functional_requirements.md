# Нефункциональные требования (НФТ)

## Цель документа
Определить детальные нефункциональные требования системы, которые описывают **КАК** система должна себя вести для достижения бизнес-целей.

## Структура НФТ
Согласно курсу архитектуры, НФТ разделяются на 8 категорий:
1. **Требования конечных пользователей**
2. **Бизнес-правила** 
3. **Атрибуты качества**
4. **Аспекты поведения**
5. **Требования к API и коммуникации**
6. **Ограничения**
7. **Требования к данным**
8. **Идеи решений**

**Принципы формулирования НФТ:**
- **Проверяемость** - каждое требование можно измерить
- **Полнота** - покрытие всех аспектов системы
- **Однозначность** - четкие, не интерпретируемые формулировки
- **Необходимость** - каждое НФТ обосновано бизнес-потребностями

---

## 1. ТРЕБОВАНИЯ КОНЕЧНЫХ ПОЛЬЗОВАТЕЛЕЙ

### 1.1 Удобство использования (Usability)

#### NFR-U-001: Интуитивность интерфейса
- **Требование:** Новый пользователь должен завершить первую тренировку без помощи документации за ≤ 5 минут
- **Метрика:** Time to First Value (TTFV) ≤ 5 мин для 90% новых пользователей
- **Обоснование:** Критично для user adoption и снижения bounce rate

#### NFR-U-002: Многоязыковая поддержка  
- **Требование:** Система должна поддерживать 10+ языков с автоматическим определением locale
- **Метрика:** 95% UI элементов переведены для каждого поддерживаемого языка
- **Обоснование:** Международная экспансия (бизнес-цель #4)

#### NFR-U-003: Доступность для людей с ограниченными возможностями
- **Требование:** Соответствие WCAG 2.1 AA стандартам доступности
- **Метрика:** Автоматизированные тесты accessibility проходят на 100%
- **Обоснование:** Инклюзивность и соответствие регуляциям

### 1.2 Производительность с точки зрения пользователя

#### NFR-U-004: Скорость загрузки приложения
- **Требование:** Холодный старт мобильного приложения ≤ 3 секунд
- **Метрика:** App launch time P95 ≤ 3s на devices со средними характеристиками
- **Обоснование:** First impression критичен для retention

#### NFR-U-005: Отзывчивость интерфейса
- **Требование:** Любое пользовательское действие должно получать visual feedback ≤ 200ms
- **Метрика:** UI response time P99 ≤ 200ms
- **Обоснование:** Perceived performance влияет на user experience

---

## 2. БИЗНЕС-ПРАВИЛА

### 2.1 Монетизация и e-commerce

#### NFR-B-001: Отслеживание конверсии
- **Требование:** Система должна точно отслеживать путь пользователя от рекомендации до покупки
- **Метрика:** 99.9% accuracy attribution данных для revenue tracking
- **Обоснование:** Критично для ROI измерения (бизнес-цель #1)

#### NFR-B-002: Персонализация рекомендаций
- **Требование:** Рекомендации должны быть уникальными для каждого пользователя на основе его активности
- **Метрика:** <5% дублирования рекомендаций между пользователями с похожими профилями
- **Обоснование:** Повышение conversion rate и user engagement

### 2.2 Социальные взаимодействия

#### NFR-B-003: Модерация контента
- **Требование:** Пользовательский контент должен проходить автоматическую проверку на неприемлемый материал
- **Метрика:** 95% неприемлемого контента блокируется автоматически, human review ≤ 2 часа
- **Обоснование:** Brand safety и community guidelines

#### NFR-B-004: Приватность социальных данных
- **Требование:** Пользователи должны иметь granular контроль над видимостью своих тренировок
- **Метрика:** 100% соответствие настройкам приватности пользователей
- **Обоснование:** Trust и соответствие GDPR

---

## 3. АТРИБУТЫ КАЧЕСТВА

### 3.1 Производительность (Performance)

#### NFR-Q-001: API Response Time
- **Требование:** 95% API запросов обрабатываются ≤ 2 секунд
- **Метрика:** API response time P95 ≤ 2s, P99 ≤ 5s
- **Обоснование:** Связано с основным атрибутом качества #1

#### NFR-Q-002: Database Query Performance  
- **Требование:** 99% database queries выполняются ≤ 500ms
- **Метрика:** DB query time P99 ≤ 500ms
- **Обоснование:** Backbone всех пользовательских операций

#### NFR-Q-003: Real-time Data Processing
- **Требование:** Fitness данные должны обновляться в real-time с задержкой ≤ 5 секунд
- **Метрика:** Event processing latency P95 ≤ 5s
- **Обоснование:** Core functionality для фитнес-трекинга

### 3.2 Надежность (Reliability)

#### NFR-Q-004: System Availability
- **Требование:** Система должна быть доступна 99.95% времени
- **Метрика:** Monthly uptime ≥ 99.95% (≤ 22 минуты downtime в месяц)
- **Обоснование:** Связано с основным атрибутом качества #2

#### NFR-Q-005: Data Consistency
- **Требование:** Критические данные (user profiles, purchases) должны быть strongly consistent
- **Метрика:** 0% data corruption, inconsistency detection ≤ 1 минута
- **Обоснование:** User trust и business integrity

#### NFR-Q-006: Fault Tolerance
- **Требование:** Система должна продолжать работу при отказе 1-2 компонентов
- **Метрика:** Graceful degradation для 90% functionality при single component failure
- **Обоснование:** Business continuity

### 3.3 Наблюдаемость (Observability)

#### NFR-Q-007: Monitoring Coverage
- **Требование:** 100% критических компонентов должны иметь health checks и metrics
- **Метрика:** Monitoring coverage = 100% для critical services
- **Обоснование:** Связано с основным атрибутом качества #3

#### NFR-Q-008: Incident Detection Time
- **Требование:** Критические инциденты должны обнаруживаться ≤ 2 минут
- **Метрика:** Mean Time To Detection (MTTD) ≤ 2 минуты
- **Обоснование:** Проактивное решение проблем

---

## 4. АСПЕКТЫ ПОВЕДЕНИЯ

### 4.1 Масштабируемость

#### NFR-B-001: User Load Capacity
- **Требование:** Система должна поддерживать 100,000 одновременных пользователей без деградации производительности
- **Метрика:** Performance metrics остаются в SLA при 100K concurrent users
- **Обоснование:** Сценарии роста (CBS-005, CBS-006)

#### NFR-B-002: Data Volume Growth
- **Требование:** Система должна обрабатывать 10x рост data volume в течение 2 лет
- **Метрика:** Linear performance degradation при exponential data growth
- **Обоснование:** Долгосрочное масштабирование бизнеса

### 4.2 Эластичность

#### NFR-B-003: Auto-scaling Response
- **Требование:** Система должна автоматически масштабироваться при увеличении нагрузки на 50%
- **Метрика:** Scaling response time ≤ 3 минуты, target utilization 70-80%
- **Обоснование:** Handling traffic spikes during challenges

#### NFR-B-004: Resource Optimization
- **Требование:** Неиспользуемые ресурсы должны автоматически освобождаться в течение 15 минут
- **Метрика:** Resource utilization efficiency ≥ 80%
- **Обоснование:** Cost optimization

---

## 5. ТРЕБОВАНИЯ К API И КОММУНИКАЦИИ

### 5.1 API Design

#### NFR-API-001: RESTful API Standards
- **Требование:** Все внешние APIs должны следовать REST principles и OpenAPI 3.0 specification
- **Метрика:** 100% API endpoints documented в OpenAPI format
- **Обоснование:** Интеграция с партнерами и third-party разработчиками

#### NFR-API-002: API Versioning
- **Требование:** API должны поддерживать backward compatibility на ≥ 2 major versions
- **Метрика:** 0 breaking changes в рамках major version
- **Обоснование:** Smooth updates для mobile apps и integrations

#### NFR-API-003: Rate Limiting
- **Требование:** API должны защищаться от abuse через configurable rate limiting
- **Метрика:** 99.9% legitimate requests проходят, абusive блокируются
- **Обоснование:** System protection и fair usage

### 5.2 Inter-service Communication

#### NFR-API-004: Service-to-Service Latency
- **Требование:** Inter-service communication latency ≤ 100ms для 95% запросов
- **Метрика:** Service mesh latency P95 ≤ 100ms
- **Обоснование:** Microservices architecture performance

#### NFR-API-005: Circuit Breaker Pattern
- **Требование:** Все inter-service calls должны реализовывать circuit breaker pattern
- **Метрика:** 100% downstream service failures handled gracefully
- **Обоснование:** Fault isolation в distributed system

---

## 6. ОГРАНИЧЕНИЯ

### 6.1 Технологические ограничения

#### NFR-C-001: Cloud Provider Independence
- **Требование:** Система должна разворачиваться на ≥2 облачных провайдерах без architectural changes
- **Метрика:** Deployment time difference ≤20% между cloud providers
- **Обоснование:** Avoid vendor lock-in, risk mitigation

#### NFR-C-002: Container-based Deployment
- **Требование:** Все компоненты должны разворачиваться в Docker containers
- **Метрика:** 100% services containerized, Kubernetes-ready
- **Обоснование:** Portability, scaling, DevOps efficiency

### 6.2 Compliance ограничения

#### NFR-C-003: GDPR Compliance
- **Требование:** Полное соответствие GDPR требованиям для EU пользователей
- **Метрика:** 100% data processing operations GDPR-compliant
- **Обоснование:** Legal requirement для European expansion

#### NFR-C-004: Data Residency
- **Требование:** Персональные данные должны храниться в соответствии с local regulations
- **Метрика:** 100% compliance с data residency laws по регионам
- **Обоснование:** Regional compliance requirements

---

## 7. ТРЕБОВАНИЯ К ДАННЫМ

### 7.1 Безопасность данных

#### NFR-D-001: Data Encryption
- **Требование:** Все sensitive данные должны шифроваться at rest и in transit
- **Метрика:** 100% PII encrypted with AES-256, TLS 1.3 для transit
- **Обоснование:** Data protection, compliance requirements

#### NFR-D-002: Data Backup и Recovery
- **Требование:** Critical данные должны резервироваться ежедневно с возможностью восстановления ≤ 4 часа
- **Метрика:** RTO ≤ 4 hours, RPO ≤ 1 hour, backup success rate 99.9%
- **Обоснование:** Business continuity, disaster recovery

### 7.2 Качество данных

#### NFR-D-003: Data Accuracy
- **Требование:** Fitness tracking данные должны иметь accuracy ≥95% по сравнению с reference devices
- **Метрика:** Measurement accuracy ≥95% для distance, calories, heart rate
- **Обоснование:** User trust в core functionality

#### NFR-D-004: Data Retention
- **Требование:** User данные хранятся согласно retention policies: активные 7 лет, deleted по запросу ≤30 дней
- **Метрика:** 100% соответствие retention policies, deletion requests ≤30 дней
- **Обоснование:** Privacy compliance, storage optimization

---

## 8. ИДЕИ РЕШЕНИЙ

### 8.1 Архитектурные решения

#### NFR-S-001: Event-Driven Architecture
- **Требование:** Асинхронные операции должны обрабатываться через event streaming
- **Метрика:** ≥80% cross-service interactions через events
- **Обоснование:** Loose coupling, scalability, real-time capabilities

#### NFR-S-002: Caching Strategy
- **Требование:** Frequently accessed данные должны кешироваться с hit rate ≥90%
- **Метрика:** Cache hit rate ≥90%, cache response time ≤10ms
- **Обоснование:** Performance optimization, reduced database load

### 8.2 DevOps и операционные решения

#### NFR-S-003: Continuous Deployment
- **Требование:** Deployment pipeline должен поддерживать zero-downtime deployments
- **Метрика:** 100% deployments без service interruption
- **Обоснование:** Agile delivery, business continuity

#### NFR-S-004: Infrastructure as Code
- **Требование:** Вся инфраструктура должна определяться через код и version control
- **Метрика:** 100% infrastructure components в IaC, 0 manual configurations
- **Обоснование:** Reproducibility, disaster recovery, consistency

---

## Связь НФТ с бизнес-целями и архитектурой

### Mapping НФТ → Бизнес-цели

| Бизнес-цель | Ключевые НФТ |
|-------------|--------------|
| **Увеличение выручки** | NFR-B-001, NFR-B-002, NFR-Q-001, NFR-Q-003 |
| **Формирование сообщества** | NFR-U-001, NFR-B-003, NFR-B-004, NFR-API-003 |
| **Маркетинговый канал** | NFR-Q-007, NFR-Q-008, NFR-D-003, NFR-API-001 |
| **Международная экспансия** | NFR-U-002, NFR-C-003, NFR-C-004, NFR-D-004 |

### Влияние на архитектурные решения

- **Microservices выбор:** NFR-B-001, NFR-B-003, NFR-API-004, NFR-API-005
- **Event-driven pattern:** NFR-Q-003, NFR-S-001, NFR-B-003  
- **Multi-cloud strategy:** NFR-C-001, NFR-C-004, NFR-D-002
- **Caching layers:** NFR-Q-001, NFR-Q-002, NFR-S-002

## Приоритизация НФТ

### Критические (Tier 1) - Must Have
- Performance: NFR-Q-001, NFR-Q-002, NFR-Q-003
- Reliability: NFR-Q-004, NFR-Q-005, NFR-Q-006
- Security: NFR-D-001, NFR-C-003
- Core UX: NFR-U-001, NFR-U-004

### Важные (Tier 2) - Should Have  
- Observability: NFR-Q-007, NFR-Q-008
- Scalability: NFR-B-001, NFR-B-003
- API Quality: NFR-API-001, NFR-API-002
- Compliance: NFR-C-004, NFR-D-004

### Желательные (Tier 3) - Nice to Have
- Advanced UX: NFR-U-002, NFR-U-003
- Optimization: NFR-B-004, NFR-S-002
- DevOps: NFR-S-003, NFR-S-004