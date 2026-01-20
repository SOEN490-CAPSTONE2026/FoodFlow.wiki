# Infrastructure and Tools

### Scope of This Documentation

This section documents the tools and infrastructure **actively implemented and used in Release 2** of FoodFlow.  
Tools or services that were evaluated but not implemented are explicitly listed in the *Alternatives Considered* section.

Future releases may introduce additional components (exemple : caching layers or message queues), but they are intentionally excluded from the current documentation to maintain accuracy and traceability.

---

## Tools & Technologies Overview

### Frontend Stack

| Technology | Version | Purpose |
|----------|---------|---------|
| React | 19.1.1 | UI framework for building component-based user interfaces |
| React Router | 6.30.1 | Client-side routing and navigation |
| Axios | 1.12.2 | HTTP client for API communication |
| React Icons | 5.5.0 | Icon library for UI elements |
| Lucide React | 0.545.0 | Modern icon system |
| React DatePicker | 8.7.0 | Date selection component |
| React Select | 5.10.2 | Enhanced select inputs |
| React Confetti | 6.4.0 | Celebration animations |
| Google Maps API | 2.20.7 | Location services and map visualization |
| Firebase | 12.7.0 | Phone authentication (SMS OTP) and frontend analytics |
| SockJS Client | 1.6.1 | WebSocket fallback for real-time communication |
| STOMP.js | 7.2.1 | WebSocket messaging protocol |

---

### Backend Stack

| Technology | Version | Purpose |
|----------|---------|---------|
| Spring Boot | 3.5.6 | Java application framework |
| Spring Data JPA | – | Database ORM and data access |
| Spring Security | – | Authentication and authorization |
| Spring WebSocket | – | Real-time bidirectional communication |
| PostgreSQL | 15 | Relational database |
| JWT (jjwt) | 0.11.5 | Token-based authentication |
| Flyway | – | Database migration management |
| Lombok | 1.18.42 | Boilerplate code reduction |
| Spring Validation | – | Input validation |
| Brevo (Sendinblue) | 1.1.0 | Transactional email delivery (password reset, notifications) |

---

### DevOps & Infrastructure

| Technology | Version | Purpose |
|----------|---------|---------|
| Docker | Latest | Containerization |
| Docker Compose | 3.8 | Multi-container orchestration |
| Maven | 3.8+ | Java dependency management and build tool |
| npm | – | Frontend package management |
| Nginx | Latest | Frontend web server and reverse proxy |
| Node.js | 20.x | Frontend build and CI runtime |
| Java | 17 | Backend runtime |

---

### Monitoring & Observability

| Technology | Version | Purpose |
|----------|---------|---------|
| Prometheus | Latest | Metrics collection and storage |
| Grafana | Latest | Metrics visualization and dashboards |
| Spring Actuator | – | Application health and metrics endpoints |
| Micrometer | – | Application metrics instrumentation |
| Logback | – | Structured logging |
| Logstash Logback Encoder | 7.4 | JSON-formatted log output |

Monitored endpoints include:
- `/actuator/health`
- `/actuator/metrics`
- `/actuator/prometheus`

Alert rules implemented:
- High HTTP 5xx error rate
- Slow response time (P95 latency)
- Database connection pool exhaustion
- High authentication failure rate

---

### Testing & Quality

| Technology | Version | Purpose |
|----------|---------|---------|
| JUnit | 5 (Jupiter) | Backend unit testing |
| Mockito | – | Mocking framework for tests |
| Testcontainers | – | Integration testing with real PostgreSQL |
| H2 Database | – | In-memory testing database |
| Jest | 27.5.1 | Frontend unit testing |
| React Testing Library | 16.3.0 | Component testing |
| JaCoCo | 0.8.8 | Backend code coverage |
| GitHub Actions | – | CI/CD automation |

---

## Technology Selection Rationale

### Why React?
- Team expertise from previous projects
- Component-based reusability
- Mature ecosystem and tooling
- Modern hook-based development

### Why Spring Boot?
- Enterprise-ready architecture
- Built-in security and validation
- Seamless PostgreSQL integration
- Scalable and modular structure

### Why PostgreSQL?
- ACID compliance
- Strong relational guarantees
- JSON support
- Open-source with PostGIS extensibility

### Why Docker?
- Environment consistency
- Easy onboarding
- Production parity
- Service isolation

### Why Prometheus & Grafana?
- Real-time system monitoring
- Custom metrics support
- Alerting capabilities
- No licensing costs

### Why WebSockets (SockJS/STOMP)?
- Real-time notifications and messaging
- Bidirectional communication
- Fallback support
- Standard messaging protocol

---

## Alternatives Considered

### Frontend Framework
| Technology | Why Not Chosen |
|----------|---------------|
| Vue.js | Less team experience |
| Next.js | SSR not required; added complexity |

### Backend Framework
| Technology | Why Not Chosen |
|----------|---------------|
| Flask | Java expertise stronger |
| Django | Monolithic structure |

### Database
| Technology | Why Not Chosen |
|----------|---------------|
| MySQL | Weaker JSON support |
| MongoDB | Relational integrity required |
| Firebase Firestore | Vendor lock-in |

---

## Tool Contribution Log

### Core Application Features

| Tool | Contribution | Files |
|----|-------------|-------|
| React | UI framework | `src/components/*` |
| React Router | Navigation | `App.js`, `PrivateRoutes.js` |
| React Context | State management | `AuthContext.js`, `NotificationContext.js` |
| Axios | API communication | `services/api.js` |
| React DatePicker | Scheduling | `CreateDonation.js` |
| Google Maps API | Location services | `useGoogleMaps.js` |
| Firebase | Phone auth & analytics | `services/firebase.js` |

---

### Backend Services

| Tool | Contribution | Components |
|----|-------------|-----------|
| Spring Boot | Core framework | Entire backend |
| Spring Security | Auth | `security/`, JWT filters |
| Spring Data JPA | Persistence | Repositories |
| Spring WebSocket | Messaging | `websocket/`, controllers |
| PostgreSQL | Data storage | Schema & relations |
| Flyway | DB migrations | `db/migrations/*.sql` |
| JWT | Auth tokens | `JwtUtils.java` |
| Lombok | Boilerplate reduction | Models & DTOs |
| Brevo | Email delivery | `EmailService.java` |

---

### Monitoring & Observability

| Tool | Contribution | Configuration |
|----|-------------|---------------|
| Prometheus | Metrics | `monitoring/prometheus.yml` |
| Grafana | Dashboards | `monitoring/grafana/` |
| Spring Actuator | Health checks | `/actuator/*` |
| Micrometer | Metrics | Backend services |
| Logback | Logging | `logback-spring.xml` |

---

## CI/CD Pipeline

GitHub Actions is used for continuous integration.

Workflows:
- `ci-cd.yml`  
  - Frontend Jest tests  
  - Backend JUnit tests  
  - JaCoCo coverage  
  - Prometheus/Grafana startup validation  

- `weekly-coverage.yml`  
  - Scheduled weekly coverage reporting  
  - Manual trigger support  

### GitHub Actions Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                    GitHub Push/PR                            │
│                  (main or cicd branch)                       │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                   SETUP JOB                                  │
│  • Checkout code                                            │
│  • Setup Node.js 20.x                                       │
│  • Cache npm dependencies                                   │
│  • Install frontend dependencies                            │
└────────────────────┬────────────────────────────────────────┘
                     │
         ┌───────────┴───────────┬─────────────────────┐
         │                       │                     │
         ▼                       ▼                     ▼
┌─────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│  FRONTEND JOB   │  │   BACKEND JOB    │  │ MONITORING JOB   │
│                 │  │                  │  │                  │
│ • Run Jest tests│  │ • Setup Java 17  │  │ • Start Docker   │
│ • Test coverage │  │ • Setup Maven    │  │ • Run Prometheus │
│                 │  │ • Run JUnit tests│  │ • Run Grafana    │
│                 │  │ • JaCoCo coverage│  │ • Health checks  │
│                 │  │                  │  │                  │
└────────┬────────┘  └────────┬─────────┘  └────────┬─────────┘
         │                    │                     │
         └────────────────────┴─────────────────────┘
                              │
                              ▼
                  ┌───────────────────────┐
                  │   All tests pass?     │
                  └───────┬───────────────┘
                          │
                    Yes   │   No
                  ┌───────┴────────┐
                  ▼                ▼
          ┌──────────────┐  ┌──────────┐
          │   SUCCESS    │  │  FAILURE │
          │   ✅ Build   │  │  ❌ Stop  │
          │   passes     │  │  CI/CD   │
          └──────────────┘  └──────────┘
```

## Team Learning & Expertise

### Existing Expertise
- React development
- Java / Spring Boot
- PostgreSQL
- Docker
- Git/GitHub
- GitHub Actions

### Technologies Learned During Project
- Prometheus & Grafana
- Flyway
- Testcontainers
- Structured logging


## Release 2 Changes Summary

During Release 2, FoodFlow expanded its engineering infrastructure.

Additions include:
- Monitoring and alerting (Prometheus, Grafana, Actuator, Micrometer)
- CI/CD enhancements with automated coverage
- Flyway-based database migration management
- Structured JSON logging
- Integration testing with Testcontainers
- Firebase authentication
- Brevo transactional email service

The documentation now reflects the actual deployed architecture and tooling used in Release 2.