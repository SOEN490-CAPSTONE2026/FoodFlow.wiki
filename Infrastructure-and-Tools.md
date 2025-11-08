
##  Tools & Technologies Overview

### Frontend Stack

| Technology           | Version | Purpose                                                   |
| -------------------- | ------- | --------------------------------------------------------- |
| **React**            | 19.1.1  | UI framework for building component-based user interfaces |
| **React Router**     | 6.30.1  | Client-side routing and navigation                        |
| **Axios**            | 1.12.2  | HTTP client for API communication                         |
| **React Icons**      | 5.5.0   | Icon library for UI elements                              |
| **Lucide React**     | 0.545.0 | Modern icon system                                        |
| **React DatePicker** | 8.7.0   | Date selection component                                  |
| **React Select**     | 5.10.2  | Enhanced select inputs                                    |
| **React Confetti**   | 6.4.0   | Celebration animations                                    |
| **Google Maps API**  | 2.20.7  | Location services and map visualization                   |
| **SockJS Client**    | 1.6.1   | WebSocket fallback for real-time communication            |
| **STOMP.js**         | 7.2.1   | WebSocket messaging protocol                              |

### Backend Stack

| Technology            | Version | Purpose                               |
| --------------------- | ------- | ------------------------------------- |
| **Spring Boot**       | 3.5.6   | Java application framework            |
| **Spring Data JPA**   | -       | Database ORM and data access          |
| **Spring Security**   | -       | Authentication and authorization      |
| **Spring WebSocket**  | -       | Real-time bidirectional communication |
| **PostgreSQL**        | 15      | Relational database                   |
| **JWT (jjwt)**        | 0.11.5  | Token-based authentication            |
| **Flyway**            | -       | Database migration management         |
| **Lombok**            | 1.18.42 | Boilerplate code reduction            |
| **Spring Validation** | -       | Input validation                      |

### DevOps & Infrastructure

| Technology         | Version | Purpose                                   |
| ------------------ | ------- | ----------------------------------------- |
| **Docker**         | Latest  | Containerization                          |
| **Docker Compose** | 3.8     | Multi-container orchestration             |
| **Maven**          | 3.8+    | Java dependency management and build tool |
| **npm**            | -       | Frontend package management               |
| **Nginx**          | Latest  | Frontend web server                       |

### Monitoring & Observability

| Technology           | Version | Purpose                                  |
| -------------------- | ------- | ---------------------------------------- |
| **Prometheus**       | Latest  | Metrics collection and storage           |
| **Grafana**          | Latest  | Metrics visualization and dashboards     |
| **Spring Actuator**  | -       | Application health and metrics endpoints |
| **Micrometer**       | -       | Application metrics instrumentation      |
| **Logback**          | -       | Structured logging                       |
| **Logstash Encoder** | 7.4     | JSON-formatted log output                |

### Testing & Quality

| Technology                | Version     | Purpose                                |
| ------------------------- | ----------- | -------------------------------------- |
| **JUnit**                 | 5 (Jupiter) | Backend unit testing                   |
| **Mockito**               | -           | Mocking framework for tests            |
| **Testcontainers**        | -           | Integration testing with real database |
| **H2 Database**           | -           | In-memory testing database             |
| **Jest**                  | 27.5.1      | Frontend unit testing                  |
| **React Testing Library** | 16.3.0      | Component testing                      |
| **JaCoCo**                | 0.8.8       | Backend code coverage                  |
| **GitHub Actions**        | -           | CI/CD automation                       |

---

## Technology Selection Rationale

### Why React?

- **Team Expertise**: Core team members have extensive React experience from previous projects
- **Component Reusability**: Modular architecture allows for reusable UI components (NavigationBar, Footer, Dashboard components)
- **Ecosystem Maturity**: Vast library of third-party packages and community support
- **Modern Development**: Hooks and functional components align with current best practices

### Why Spring Boot?

- **Enterprise Ready**: Proven framework for production-grade applications
- **Team Familiarity**: Java expertise within the team
- **Built-in Security**: Spring Security provides robust authentication/authorization
- **Database Integration**: Seamless JPA/Hibernate integration with PostgreSQL
- **Microservices Ready**: Easily scalable architecture for future growth
- **Auto-configuration**: Reduces boilerplate and speeds up development

### Why PostgreSQL?

- **ACID Compliance**: Critical for handling food donation transactions
- **Reliability**: Industry-proven stability and data integrity
- **JSON Support**: Flexible data storage for dynamic food metadata
- **Open Source**: No licensing costs, active community
- **Geospatial Support**: PostGIS extension for location-based matching (future enhancement)

### Why Docker?

- **Environment Consistency**: Eliminates "works on my machine" issues
- **Easy Onboarding**: New developers can start with `docker-compose up`
- **Production Parity**: Development environment matches production
- **Isolation**: Each service runs in its own container

### Why Prometheus & Grafana?

- **Real-time Monitoring**: Track application health and performance
- **Custom Metrics**: Monitor donation success rates, response times
- **Alerting**: Proactive issue detection
- **Free & Open Source**: No licensing costs

### Why WebSockets (SockJS/STOMP)?

- **Real-time Updates**: Instant notifications for new donations and messages
- **Bidirectional Communication**: Server can push updates to clients
- **Fallback Support**: SockJS provides polling fallback for older browsers
- **Standard Protocol**: STOMP provides messaging semantics over WebSocket

---

## Alternatives Considered

### Frontend Framework

| Technology  | Why Not Chosen                                            |
| ----------- | --------------------------------------------------------- |
| **Vue.js**  | Less team experience, smaller ecosystem                   |          
| **Next.js** | SSR not required for this application, added complexity   |

### Backend Framework

| Technology          | Why Not Chosen                                       |
| ------------------- | ---------------------------------------------------- |
| **Flask (Python)**  | Considered but Java expertise stronger in team       |
| **Django**          | Monolithic structure less flexible for microservices |


### Database

| Technology             | Why Not Chosen                                           |
| ---------------------- | -------------------------------------------------------- |
| **MySQL**              | PostgreSQL has better JSON support and extensibility     |
| **MongoDB**            | Need for strong relational integrity (donations ↔ users) |
| **Firebase Firestore** | Vendor lock-in, cost concerns at scale                   |

---

## Tool Contribution Log

### Core Application Features

| Tool/Technology      | Contribution           | Files/Components                           |
| -------------------- | ---------------------- | ------------------------------------------ |
| **React**            | UI component framework | All `src/components/*`                     |
| **React Router**     | Page navigation        | `App.js`, `PrivateRoutes.js`               |
| **React Context**    | State management       | `AuthContext.js`, `NotificationContext.js` |
| **Axios**            | API communication      | `services/api.js`                          |
| **React Icons**      | UI iconography         | All dashboard components                   |
| **React DatePicker** | Donation scheduling    | `DonorDashboard/CreateDonation.js`         |
| **Google Maps API**  | Location services      | `useGoogleMaps.js`, map components         |

### Backend Services

| Tool/Technology      | Contribution                 | Components                                 |
| -------------------- | ---------------------------- | ------------------------------------------ |
| **Spring Boot**      | Application framework        | Entire backend structure                   |
| **Spring Security**  | Authentication/Authorization | `security/`, `filter/`, JWT implementation |
| **Spring Data JPA**  | Database access              | `repository/*Repository.java`              |
| **Spring WebSocket** | Real-time messaging          | `websocket/`, `MessageController`          |
| **PostgreSQL**       | Data persistence             | Database schema, relationships             |
| **Flyway**           | Database versioning          | `db/migrations/*.sql`                      |
| **JWT**              | Stateless authentication     | `JwtUtils.java`, token generation          |
| **Lombok**           | Code simplification          | All model classes, DTOs                    |


### Monitoring & Observability

| Tool/Technology     | Contribution            | Configuration                           |
| ------------------- | ----------------------- | --------------------------------------- |
| **Prometheus**      | Metrics collection      | `monitoring/prometheus.yml`             |
| **Grafana**         | Visualization           | `monitoring/grafana/provisioning/`      |
| **Spring Actuator** | Health endpoints        | `/actuator/health`, `/actuator/metrics` |
| **Micrometer**      | Metrics instrumentation | Backend services                        |
| **Logback**         | Structured logging      | `logback-spring.xml`                    |


##  CI/CD Pipeline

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

- **React Development**: 5+ team members with production experience
- **Java/Spring Boot**: Strong backend development skills
- **PostgreSQL**: Database design and optimization
- **Docker**: Containerization and deployment
- **Git/GitHub**: Version control and collaboration
- **GitHub Actions**: CI/CD pipeline automation

### Technologies Learned During Project

- **Prometheus/Grafana**: Production monitoring
- **Flyway**: Database migration management


---

## Summary

FoodFlow's technology stack was carefully selected to balance:

- **Team expertise** and learning opportunities
- **Rapid development** with stable, mature tools
- **Production readiness** with monitoring and testing
- **Scalability** for future growth
- **Open source** to minimize costs

The layered architecture ensures separation of concerns, making the codebase maintainable and testable. The CI/CD pipeline provides confidence in deployments, while monitoring tools give visibility into production health.
