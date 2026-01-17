````markdown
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
  ```java
  @Query("SELECT c FROM Claim c " +
         "JOIN FETCH c.surplusPost sp " +
         "JOIN FETCH sp.donor " +
         "WHERE c.receiver.id = :receiverId")
````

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

| Feature | Implementation | Benefit | |---------|---------------|---------| | __Protocol__ | STOMP over WebSocket | Standardized messaging protocol | | __Broker__ | In-memory simple broker | Low latency for `/topic` and `/queue` destinations | | __Fallback__ | SockJS enabled | Browser compatibility when WebSocket unavailable | | __Authentication__ | JWT Handshake Interceptor | Secure connection establishment |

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

| Metric | Type | Description | |--------|------|-------------| | `api.response.time` | Timer | API endpoint response time | | `api.requests.total` | Counter | Total API requests |

__Business Metrics__:

| Metric | Description | |--------|-------------| | `surplus.posts.created` | Posts created counter | | `surplus.posts.claimed` | Posts claimed counter | | `surplus.posts.completed` | Posts completed counter | | `claims.created` | Claims created counter | | `claims.cancelled` | Claims cancelled counter | | `claims.completed` | Claims completed counter | | `messages.sent` | Messages sent counter |

__Database Metrics__:

| Metric | Type | Description | |--------|------|-------------| | `database.query.duration` | Timer | SQL query execution time | | `database.transaction.duration` | Timer | Transaction duration |

#### Hibernate Query Inspection

`HibernateMetricsConfig` + `QueryTimingInspector`:

- Statement-level SQL timing
- Slow query detection capability
- Query count monitoring

#### Request Tracking

`RequestCorrelationFilter` provides:

- Request duration logging (ms)
- Correlation ID for distributed tracing
- IP address and endpoint logging

---

### 6. Background Processing

#### Scheduled Services

`SurplusPostSchedulerService`:

- Automatic expiration of outdated posts
- Background cleanup without blocking user requests
- Configurable scheduling intervals

---

### 7. Monitoring Infrastructure

#### Prometheus & Grafana

| Component | Configuration | |-----------|---------------| | __Prometheus__ | `monitoring/prometheus.yml` | | __Alerts__ | `monitoring/alerts.yml` | | __Grafana__ | Pre-configured dashboards in `monitoring/grafana/` |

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

---

## Performance Implementation Files

| Component | File Location | |-----------|---------------| | WebSocket Config | `config/WebSocketConfig.java` | | Metrics Config | `config/MetricsConfig.java` | | Hibernate Metrics | `config/HibernateMetricsConfig.java` | | Transaction Timing | `config/TransactionTimingAspect.java` | | Request Correlation | `filter/RequestCorrelationFilter.java` | | Post Scheduler | `service/SurplusPostSchedulerService.java` | | DB Migrations | `resources/db/migrations/*.sql` |

```

---

(Cline helped with markdown generation)