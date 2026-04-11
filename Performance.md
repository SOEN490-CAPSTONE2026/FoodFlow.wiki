# Performance

## Our Performance Optimization Strategy

FoodFlow addresses performance through comprehensive optimizations across the entire stack:

### 1. Database Optimization

#### Indexing Strategy

**Flyway-Managed Indexes** (via migrations):

| Table | Indexed Columns | Purpose |
|-------|-----------------|---------|
| `users` | `email` (unique) | Fast user lookup during authentication |
| `users` | `role` | Filter queries by user type |
| `organizations` | `user_id` | Foreign key lookups |
| `organizations` | `verification_status` | Status-based filtering |
| `surplus_posts` | `donor_id`, `status` | Post filtering and donor queries |
| `claims` | `surplus_post_id`, `receiver_id`, `status` | Claim lookups and status queries |

#### Query Optimization

- **JPA Specification Executor**: `SurplusPostRepository` extends `JpaSpecificationExecutor` for dynamic, composable queries
- **JOIN FETCH Queries**: Prevent N+1 problems in claim queries:
  ```
  @Query("SELECT c FROM Claim c " +
         "JOIN FETCH c.surplusPost sp " +
         "JOIN FETCH sp.donor " +
         "WHERE c.receiver.id = :receiverId")
  ```
- **Geo-Proximity Queries**: Native SQL Haversine formula for efficient distance-based post filtering without loading all records:
  ```
  -- SurplusPostRepository: findByLocationWithinDistance
  -- Uses PostgreSQL native math to compute great-circle distance
  -- Avoids full table scan by combining with status filters
  ```
- __Spring Data JPA__: Repository methods generate optimized parameterized queries
- __No Raw SQL__: All queries use JPA's prepared statement mechanism

#### Concurrency Control

- __Pessimistic Locking__: Applied only where necessary (claim creation) to prevent race conditions
- __Unique Constraints__: Database-level constraints prevent duplicate claims on posts
- __Transaction Isolation__: Proper isolation levels to balance consistency and performance

---

### 2. Real-Time Communication Efficiency

#### WebSocket Architecture

Configured in `WebSocketConfig`:

| Feature | Implementation | Benefit |
|---------|---------------|---------| 
| __Protocol__ | STOMP over WebSocket | Standardized messaging protocol | 
| __Broker__ | In-memory simple broker | Low latency for `/topic` and `/queue` destinations | 
| __Fallback__ | SockJS enabled | Browser compatibility when WebSocket unavailable | 
| __Authentication__ | JWT Handshake Interceptor | Secure connection establishment |

#### Messaging Destinations

- `/topic/*` - Broadcast messages (e.g., new surplus posts)
- `/queue/*` - Point-to-point messaging
- `/user/*` - Private user-specific messages

#### Benefits Over Polling

- Instant message delivery without constant API calls
- Bidirectional communication reduces server load
- Reduced network traffic and battery consumption on mobile

---

### 3. Efficient Data Transfer

#### DTO Pattern

- __Separation of Concerns__: Internal JPA entities never exposed directly to API
- __Payload Optimization__: DTOs contain only necessary fields for each endpoint
- __Response Objects__: `SurplusResponse`, `ClaimResponse`, `MessageResponse` etc.

#### Example DTO Structure

```javascript
Entity (User) → DTO (UserResponse)
  - id, email, role, timestamps → id, email, role (excludes password, internal fields)
```

---

### 4. Transaction Management

#### Optimized Transactions

- __`@Transactional` Scope__: Applied only at service methods requiring atomicity
- __Read-Only Transactions__: `@Transactional(readOnly = true)` for query-only operations
- __Short Duration__: Business logic structured to minimize lock holding time

#### Transaction Monitoring

`TransactionTimingAspect` provides AOP-based monitoring:

```java
@Around("@annotation(org.springframework.transaction.annotation.Transactional)")
public Object measureTransactionDuration(ProceedingJoinPoint joinPoint)
```

- Automatic timing of all `@Transactional` methods
- Method-level tags for granular performance analysis

---

### 5. Observability & Metrics

#### Micrometer + Prometheus Integration

__API Metrics__ (via `MetricsConfig`):

| Metric | Type | Description |
|--------|------|-------------| 
| `api.response.time` | Timer | API endpoint response time | 
| `api.requests.total` | Counter | Total API requests |

__API Metrics__ (via `ApiMetricsInterceptor`):

| Metric | Type | Description | 
|--------|------|-------------| 
| `http.server.requests.duration` | Timer | Per-endpoint latency | 
| `http.server.requests.count` | Counter | Request count tagged by method, URI, status | 
| `http.server.requests.health` | Counter | Success/Failure ratio per endpoint | 
| `foodflow.http.error.rate` | Gauge | Live ratio of responses to total requests

__Business Metrics__:

| Metric | Description | 
|--------|-------------| 
| `surplus.posts.created` | Posts created counter | 
| `surplus.posts.claimed` | Posts claimed counter | 
| `surplus.posts.completed` | Posts completed counter | 
| `claims.created` | Claims created counter | 
| `claims.cancelled` | Claims cancelled counter | 
| `claims.completed` | Claims completed counter | 
| `messages.sent` | Messages sent counter | 
| `messages.received` | Messages received counter |

__Security Metrics__:

| Metric | Description | 
|--------|-------------| 
| `auth.failures` | Failed authentication attempts | 
| `auth.successes` | Successful authentication events | 
| `security.events` | General security event counter |

__Database Metrics__:

| Metric | Type | Description | 
|--------|------|-------------| 
| `database.query.duration` | Timer | SQL query execution time | 
| `database.transaction.duration` | Timer | Transaction duration | 
| `database.query.execution.time` | Timer (histogram) | Per-query timing tagged by query type |

**Percentile Distribution**: P95 and P99 latency histograms are enabled via `management.metrics.distribution.percentiles=0.95,0.99` for both HTTP and database metrics.

#### Hibernate Query Inspection

`HibernateMetricsConfig` + `QueryTimingInspector`:

- Statement-level SQL timing
- Slow query detection capability
- Query count monitoring
- Precise per-query timing with query-type tagging

#### Request Tracking

`RequestCorrelationFilter` provides:

- Request duration logging (ms)
- Correlation ID for distributed tracing
- IP address and endpoint logging
- SLF4J MDC population: `correlationId`, `ipAddress`, `requestPath`, `requestMethod`, `userId`
- Handles `X-Forwarded-For` / `X-Real-IP` headers for proxy-aware IP resolution

---

### 6. Background Processing

#### Scheduled Services

`SurplusPostSchedulerService` runs five background tasks:
| Task | Interval | Description | 
|------|----------|-------------|
| `updatePostsToReadyForPickup` | Every 5 seconds | Transitions CLAIMED posts to READY_FOR_PICKUP when pickup window opens; generates OTP and notifies receiver |
| `updatePostsToNotCompleted` | Every 60 seconds | Marks missed pickups as NOT_COMPLETED after window closes; updates claim status accordingly |
| `markExpiredPosts` | Every 60 seconds | Marks posts as EXPIRED past their effective expiry time |
| `sendExpiringSoonNotifications` | Every 30 minutes | Sends threshold-based alerts at 48h and 24h before expiry; deduped via `ExpiryNotificationLog` |
| `sendPickupReminders` | Every 5 minutes | Sends a one-time SMS reminder 55–65 minutes before pickup; tracked in-memory with `ConcurrentHashMap` to prevent duplicates |

- Background cleanup without blocking user requests
- Configurable scheduling intervals and tolerances:
  - `pickup.tolerance.early-minutes=15`
  - `pickup.tolerance.late-minutes=15`
  - `foodflow.expiry.enable-auto-flagging=true`
  - `foodflow.expiry.notification.threshold-hours=48,24`
- Uses injected `Clock` for testability

---

### 7. Monitoring Infrastructure

#### Prometheus & Grafana

| Component | Configuration | 
|-----------|---------------| 
| __Prometheus__ | `monitoring/prometheus.yml` | 
| __Alerts__ | `monitoring/alerts.yml` | 
| __Grafana__ | Pre-configured dashboards in `monitoring/grafana/` |

#### Alert Rules
`alerts.yml` defines 13 alert rules covering system and business health:
| Alert | Condition |
|-------|-----------|
| `HighErrorRate` | > 5% of requests return 4xx/5xx |
| `SlowResponseTime` | P95 latency > 2 seconds |
| `LowDonationCompletionRate` | < 60% of posts reach COMPLETED |
| `DatabaseConnectionPoolExhaustion` | HikariCP pool > 90% utilised |
| `DiskSpaceLow` | < 10% free disk space |
| `HighMemoryUsage` | JVM heap > 85% |
| `HighAuthFailureRate` | > 10% of login attempts fail |
| `HighDisputeCreationRate` | > 0.5 disputes/sec sustained for 10 min |
| `EmailDeliveryFailureRate` | > 10% of emails fail to deliver |
| `NotificationFailureRate` | > 15% of notifications fail |
| `LowRecommendationQuality` | < 30% of recommendations score high |
| `HighClaimCancellationRate` | > 30% of claims are cancelled |
| `WebSocketConnectionIssues` | > 1 disconnection/sec |

#### Spring Actuator Endpoints

- `/actuator/health` - Application health check
- `/actuator/prometheus` - Prometheus metrics endpoint
- `/actuator/info` - Application info

---

### 8. Stateless Architecture

#### Session Management

- __Stateless Security__: `SessionCreationPolicy.STATELESS` in `SecurityConfig`
- __JWT Tokens__: No server-side session storage required
- __Horizontal Scalability__: Any instance can handle any request

### 9. Rate Limiting

#### Request Throttling

`RateLimitConfig` enforces configurable rate limits to protect backend resources
| Scope | Default Limit | Description |
|-------|---------------|-------------|
| Per-user | 10 requests/minute | Authenticated user request cap |
| Per-IP | 30 requests/minute | Anonymous/IP-level cap |
| OpenAI integration | 100 requests/minute | Upstream API call cap |
| Burst capacity | 5 requests | Allows short bursts above the rolling limit |

- Toggleable globally via `app.ratelimit.enabled`
- Configurable without code changes via `application.properties`
---

## Performance Implementation Files

| Component | File Location | 
|-----------|---------------| 
| WebSocket Config | `config/WebSocketConfig.java` | 
| Metrics Config | `config/MetricsConfig.java` | 
| Hibernate Metrics | `config/HibernateMetricsConfig.java` | 
| Query Timing Inspector | `config/QueryTimingInspector.java` | 
| Transaction Timing | `config/TransactionTimingAspect.java` | 
| Rate Limit Config | `config/RateLimitConfig.java` | 
| API Metrics Interceptor | `config/ApiMetricsInterceptor.java` | 
| Request Correlation | `filter/RequestCorrelationFilter.java` | 
| Post Scheduler | `service/SurplusPostSchedulerService.java` | 
| DB Migrations | `resources/db/migrations/*.sql` |

---

(Cline helped with markdown generation)