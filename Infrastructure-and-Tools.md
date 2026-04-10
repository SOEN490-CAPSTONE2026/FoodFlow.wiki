# Infrastructure and Tools

### Scope of This Documentation

This section documents the tools and infrastructure **actively implemented and used in Release 3** of FoodFlow.  
Tools or services that were evaluated but not implemented are explicitly listed in the *Alternatives Considered* section.

Future releases may introduce additional components (example: caching layers or message queues), but they are intentionally excluded from the current documentation to maintain accuracy and traceability.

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
| React Confetti | 6.4.0 | Celebration animations for achievements |
| Google Maps API | 2.20.7 | Location services and map visualization |
| Firebase | 12.7.0 | Phone authentication (SMS OTP) and frontend analytics |
| SockJS Client | 1.6.1 | WebSocket fallback for real-time communication |
| STOMP.js | 7.2.1 | WebSocket messaging protocol |
| **@stripe/react-stripe-js** | **5.6.1** | **Stripe payment integration for React** |
| **@stripe/stripe-js** | **8.11.0** | **Stripe.js library for payment processing** |
| **@tanstack/react-query** | **5.90.20** | **Server state management and data fetching** |
| **i18next** | **23.16.8** | **Internationalization framework** |
| **react-i18next** | **13.5.0** | **React bindings for i18next** |
| **i18next-browser-languagedetector** | **8.2.0** | **Automatic language detection** |
| **react-helmet-async** | **3.0.0** | **SEO and meta tag management** |
| **react-toastify** | **10.0.5** | **Toast notifications** |
| **react-country-flag** | **3.1.0** | **Country flag display** |
| **recharts** | **3.7.0** | **Data visualization and charts for Impact Dashboard** |
| **use-places-autocomplete** | **4.0.1** | **Google Places autocomplete hook** |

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
| Flyway | – | Database migration management (64 migrations) |
| Lombok | 1.18.42 | Boilerplate code reduction |
| Spring Validation | – | Input validation |
| Brevo (Sendinblue) | 1.1.0 | Transactional email delivery |
| **Stripe Java SDK** | **24.18.0** | **Stripe payment API integration** |
| **iText7 Core** | **8.0.3** | **PDF invoice generation** |
| **Twilio SDK** | **10.0.0** | **SMS notifications** |
| **OkHttp** | **4.12.0** | **HTTP client for OpenAI API calls** |
| **Google Auth Library OAuth2** | **1.23.0** | **Google Calendar OAuth integration** |
| **Google HTTP Client Jackson2** | **1.44.2** | **Google API HTTP client** |
| **Spring DotEnv** | **3.0.0** | **Environment variable management** |
| **ModelMapper** | **3.2.0** | **DTO to entity mapping** |
| **Guava** | **32.1.3-jre** | **Rate limiting utilities (Token bucket algorithm)** |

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
| **Micrometer Tracing Bridge Brave** | **–** | **Distributed tracing (traceId/spanId in logs)** |
| **Micrometer Jakarta9** | **1.15.0** | **Enhanced metrics for Jakarta EE** |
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
- **Payment processing failures**
- **Webhook processing errors**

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
| JaCoCo | **0.8.13** | Backend code coverage (updated from 0.8.8) |
| **Maven Surefire** | **3.2.5** | **Parallel test execution (4 threads)** |
| **Maven Failsafe** | **3.2.5** | **Integration test execution** |
| GitHub Actions | – | CI/CD automation |

**Test Coverage Requirements**: 80% minimum (both frontend and backend)

---

## Technology Selection Rationale

### Why React?
- Team expertise from previous projects
- Component-based reusability
- Mature ecosystem and tooling
- Modern hook-based development
- **Strong i18n library support**

### Why Spring Boot?
- Enterprise-ready architecture
- Built-in security and validation
- Seamless PostgreSQL integration
- Scalable and modular structure
- **Excellent third-party SDK support (Stripe, Twilio, Google)**

### Why PostgreSQL?
- ACID compliance
- Strong relational guarantees
- JSON support
- Open-source with PostGIS extensibility
- **Handles 64+ migrations reliably with Flyway**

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

### Why Stripe?
- **Industry-leading payment security**
- **PCI DSS compliance out-of-the-box**
- **Comprehensive API (payments, refunds, webhooks)**
- **No merchant account required**
- **Multi-currency support**

### Why TanStack Query?
- **Automatic caching and invalidation**
- **Background refetching**
- **Optimistic updates**
- **DevTools for debugging**

### Why i18next?
- **Industry standard for React i18n**
- **Plugin ecosystem**
- **SSR support**
- **RTL language support**
- **Browser language detection**

### Why Twilio?
- **Reliable SMS delivery**
- **Global coverage**
- **Programmable messaging**
- **Delivery tracking**

### Why OpenAI GPT-4o Vision?
- **State-of-the-art image analysis**
- **High accuracy for food labels**
- **Structured JSON responses**
- **Multi-modal capabilities**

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

### Payment Processing
| Technology | Why Not Chosen |
|----------|---------------|
| PayPal | Higher fees, less developer-friendly API |
| Square | Limited international support |
| Braintree | More complex integration |

### AI Services
| Technology | Why Not Chosen |
|----------|---------------|
| Google Cloud Vision | Less accurate for text extraction |
| AWS Rekognition | Higher cost for our use case |
| Azure Computer Vision | Vendor lock-in concerns |

### SMS Provider
| Technology | Why Not Chosen |
|----------|---------------|
| AWS SNS | More complex setup |
| MessageBird | Higher pricing |
| Vonage | Limited feature set |

---

## Tool Contribution Log

### Core Application Features

| Tool | Contribution | Files |
|----|-------------|-------|
| React | UI framework | `src/components/*` |
| React Router | Navigation | `App.js`, `PrivateRoutes.js` |
| React Context | State management | `AuthContext.js`, `NotificationContext.js`, `OnboardingContext.js`, `TimezoneContext.js` |
| Axios | API communication | `services/api.js` |
| React DatePicker | Scheduling | Donation creation, claim scheduling |
| Google Maps API | Location services | `useGoogleMaps.js`, donor/receiver location |
| Firebase | Phone auth & analytics | `services/firebase.js`, `services/ga4Service.js` |
| **TanStack Query** | **Server state caching** | **Data fetching hooks** |

---

### Payment Processing (NEW)

| Tool | Contribution | Files |
|----|-------------|-------|
| **Stripe React SDK** | **Payment forms** | **`StripePaymentForm.js`, `PaymentMethodForm.js`** |
| **Stripe Java SDK** | **Backend payment processing** | **`PaymentService.java`, `RefundService.java`** |
| **iText7** | **Invoice PDF generation** | **`InvoiceService.java`** |

---

### Internationalization (NEW)

| Tool | Contribution | Files |
|----|-------------|-------|
| **i18next** | **Translation management** | **`src/locales/*.json`** |
| **react-i18next** | **React i18n integration** | **All components with `useTranslation()`** |
| **Language Detector** | **Auto language detection** | **`i18n.js` configuration** |

**Supported Languages**: English, French, Spanish, Portuguese, Arabic, Chinese (6 languages)

---

### AI & Intelligence (NEW)

| Tool | Contribution | Files |
|----|-------------|-------|
| **OpenAI GPT-4o Vision** | **Food label extraction** | **`AIExtractionService.java`, `AIDonationForm.js`** |
| **OkHttp** | **OpenAI API client** | **`AIExtractionService.java`** |

---

### Communication & Notifications

| Tool | Contribution | Components |
|----|-------------|-----------|
| Spring WebSocket | Real-time messaging | `websocket/`, `MessageController` |
| SockJS/STOMP | WebSocket protocol | `socket.js`, WebSocket config |
| **Brevo** | **Email delivery** | **`EmailService.java`** |
| **Twilio** | **SMS notifications** | **`SmsService.java`** |

---

### Calendar Integration (NEW)

| Tool | Contribution | Files |
|----|-------------|-------|
| **Google Calendar API** | **Pickup event sync** | **`CalendarSyncService.java`, `CalendarController.java`** |
| **Google OAuth2** | **OAuth authentication** | **`CalendarIntegration` entity** |
| **Google HTTP Client** | **API communication** | **Calendar services** |

---

### Backend Services

| Tool | Contribution | Components |
|----|-------------|-----------|
| Spring Boot | Core framework | Entire backend |
| Spring Security | Auth | `security/`, JWT filters |
| Spring Data JPA | Persistence | Repositories (40+ repositories) |
| Spring WebSocket | Messaging | `websocket/`, controllers |
| PostgreSQL | Data storage | Schema & relations (64 Flyway migrations) |
| Flyway | DB migrations | `db/migrations/*.sql` |
| JWT | Auth tokens | `JwtUtils.java` |
| Lombok | Boilerplate reduction | Models & DTOs |
| **ModelMapper** | **DTO mapping** | **Service layer** |
| **Guava** | **Rate limiting** | **`RateLimitingService.java`** |
| **Spring DotEnv** | **Environment config** | **`.env` file support** |

---

### Monitoring & Observability

| Tool | Contribution | Configuration |
|----|-------------|---------------|
| Prometheus | Metrics collection | `monitoring/prometheus.yml` |
| Grafana | Dashboards & visualization | `monitoring/grafana/` |
| Spring Actuator | Health checks & metrics | `/actuator/*` endpoints |
| Micrometer | Metrics instrumentation | Backend services |
| **Micrometer Tracing Brave** | **Distributed tracing** | **Log correlation with traceId/spanId** |
| **Micrometer Jakarta9** | **Enhanced Jakarta metrics** | **Performance monitoring** |
| Logback | Structured logging | `logback-spring.xml` |
| Logstash Encoder | JSON log formatting | `logback-spring.xml` |

**Business Metrics Tracked**:
- Surplus posts created/claimed/completed
- Claims created/cancelled/completed
- **Payments created/succeeded/failed**
- **Refunds requested/processed**
- User registrations
- Achievement unlocks
- Food category distribution

---

### Data Visualization & Analytics (NEW)

| Technology | Version | Purpose |
|----------|---------|---------|
| **Recharts** | **3.7.0** | **Charts and graphs for Impact Dashboard** |

**Dashboards Implemented**:
- Donor Impact Dashboard (CO2 saved, water saved, meals provided)
- Receiver Impact Dashboard
- Admin Analytics Dashboard
- **Payment Revenue Dashboard**

---

### SEO & Performance (NEW)

| Technology | Version | Purpose |
|----------|---------|---------|
| **react-helmet-async** | **3.0.0** | **Dynamic meta tags, Open Graph, and SEO optimization** |

**SEO Features**:
- Dynamic page titles
- Meta descriptions
- Open Graph tags for social sharing
- Canonical URLs
- Robots meta tags
- Sitemap generation

---

### UI/UX Enhancements (NEW)

| Technology | Version | Purpose |
|----------|---------|---------|
| **react-toastify** | **10.0.5** | **Toast notifications** |
| **react-country-flag** | **3.1.0** | **Country flag components** |
| **use-places-autocomplete** | **4.0.1** | **Google Places autocomplete integration** |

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
| JaCoCo | **0.8.13** | Backend code coverage (**updated from 0.8.8**) |
| **Maven Surefire** | **3.2.5** | **Parallel test execution (4 threads)** |
| **Maven Failsafe** | **3.2.5** | **Integration test execution** |
| GitHub Actions | – | CI/CD automation |

**Test Coverage**: 80% minimum enforced for both frontend and backend

**Test Suites**:
- 40+ backend test classes
- 30+ frontend test files
- Integration tests with Testcontainers
- Parallel test execution for faster CI/CD

---

## Technology Selection Rationale

### Why React?
- Team expertise from previous projects
- Component-based reusability
- Mature ecosystem and tooling
- Modern hook-based development
- **Strong i18n and payment SDK support**

### Why Spring Boot?
- Enterprise-ready architecture
- Built-in security and validation
- Seamless PostgreSQL integration
- Scalable and modular structure
- **Excellent third-party SDK integration (Stripe, Twilio, Google, OpenAI)**

### Why PostgreSQL?
- ACID compliance
- Strong relational guarantees
- JSON support for metadata
- Open-source with PostGIS extensibility
- **Handles 64+ migrations reliably with Flyway**

### Why Docker?
- Environment consistency
- Easy onboarding
- Production parity
- Service isolation

### Why Prometheus & Grafana?
- Real-time system monitoring
- Custom business metrics support
- Alerting capabilities
- No licensing costs
- **Integration with Spring Boot Actuator**

### Why WebSockets (SockJS/STOMP)?
- Real-time notifications and messaging
- Bidirectional communication
- Fallback support for older browsers
- Standard messaging protocol

### Why Stripe?
- **Industry-leading payment security**
- **PCI DSS compliance out-of-the-box**
- **Comprehensive API (payment intents, customers, webhooks, refunds)**
- **No merchant account required**
- **Multi-currency support**
- **Excellent developer experience**
- **Stripe Elements for secure card input**

### Why TanStack Query?
- **Automatic caching and invalidation**
- **Background refetching**
- **Optimistic updates**
- **DevTools for debugging**
- **Better than Redux for server state**

### Why i18next?
- **Industry standard for React i18n**
- **Plugin ecosystem**
- **SSR support (future-proof)**
- **RTL language support (Arabic)**
- **Browser language detection**
- **Namespace organization**

### Why Twilio?
- **Reliable SMS delivery (99.95% uptime SLA)**
- **Global coverage**
- **Programmable messaging**
- **Delivery tracking**
- **Competitive pricing**

### Why OpenAI GPT-4o Vision?
- **State-of-the-art image analysis**
- **High accuracy for food label OCR**
- **Structured JSON responses**
- **Multi-modal capabilities (text + image)**
- **Continuous model improvements**

### Why Recharts?
- **Native React components**
- **Responsive design**
- **Extensive chart types**
- **Customizable styling**
- **Good TypeScript support**

### Why Google Calendar API?
- **Most widely used calendar platform**
- **OAuth 2.0 standard**
- **Reliable sync**
- **Free tier sufficient for our needs**

---

## Alternatives Considered

### Frontend Framework
| Technology | Why Not Chosen |
|----------|---------------|
| Vue.js | Less team experience |
| Next.js | SSR not required; added complexity |
| Svelte | Smaller ecosystem |

### Backend Framework
| Technology | Why Not Chosen |
|----------|---------------|
| Flask | Java expertise stronger |
| Django | Monolithic structure |
| Node.js/Express | Type safety concerns, team expertise in Java |

### Database
| Technology | Why Not Chosen |
|----------|---------------|
| MySQL | Weaker JSON support |
| MongoDB | Relational integrity required |
| Firebase Firestore | Vendor lock-in, cost at scale |

### Payment Processing
| Technology | Why Not Chosen |
|----------|---------------|
| PayPal | Higher fees, less developer-friendly API |
| Square | Limited international support |
| Braintree | More complex integration |
| Adyen | Overkill for current scale |

### AI Services
| Technology | Why Not Chosen |
|----------|---------------|
| Google Cloud Vision | Less accurate for text extraction |
| AWS Rekognition | Higher cost for our use case |
| Azure Computer Vision | Vendor lock-in concerns |
| Tesseract OCR | Lower accuracy, requires more preprocessing |

### SMS Provider
| Technology | Why Not Chosen |
|----------|---------------|
| AWS SNS | More complex setup |
| MessageBird | Higher pricing |
| Vonage | Limited feature set |
| Plivo | Less mature documentation |

### State Management
| Technology | Why Not Chosen |
|----------|---------------|
| Redux | Overkill for our use case, more boilerplate |
| MobX | Less community support |
| Zustand | TanStack Query better for server state |

### Charting Libraries
| Technology | Why Not Chosen |
|----------|---------------|
| Chart.js | Not React-native, requires wrappers |
| Victory | Heavier bundle size |
| Nivo | Steeper learning curve |

---

## Tool Contribution Log

### Core Application Features

| Tool | Contribution | Files |
|----|-------------|-------|
| React | UI framework | `src/components/*` (100+ components) |
| React Router | Navigation | `App.js`, `PrivateRoutes.js`, dashboard routing |
| React Context | Global state | `AuthContext.js`, `NotificationContext.js`, `OnboardingContext.js`, `TimezoneContext.js`, `ConsentContext.js` |
| Axios | API communication | `services/api.js` (30+ API endpoints) |
| React DatePicker | Date/time selection | Donation creation, claim scheduling |
| Google Maps API | Location services | `useGoogleMaps.js`, location picker |
| Firebase | Phone auth & analytics | `services/firebase.js`, `ga4Service.js` |
| **TanStack Query** | **Server state** | **Data fetching and caching** |

---

### Payment Processing (Release 3)

| Tool | Contribution | Files |
|----|-------------|-------|
| **Stripe React SDK** | **Secure payment forms** | **`StripePaymentForm.js`, `PaymentMethodForm.js`, `PaymentMethodManager.js`** |
| **Stripe Java SDK** | **Payment processing** | **`PaymentService.java`, `PaymentMethodService.java`, `RefundService.java`, `StripeWebhookController.java`** |
| **iText7** | **Invoice PDFs** | **`InvoiceService.java`** |

**Payment Components**: PaymentPage, PaymentHistory, PaymentInvoices, PaymentRefunds, InvoiceViewer, RefundRequestModal, PaymentRetryNotification

---

### Internationalization (Release 3)

| Tool | Contribution | Files |
|----|-------------|-------|
| **i18next** | **Translation engine** | **`src/locales/en.json`, `fr.json`, `es.json`, `pt.json`, `ar.json`, `zh.json`** |
| **react-i18next** | **React integration** | **All components using `useTranslation()` hook** |
| **Language Detector** | **Browser detection** | **`i18n.js` configuration** |

**Languages Supported**: 
- 🇬🇧 English (en)
- 🇫🇷 French (fr)
- 🇪🇸 Spanish (es)
- 🇵🇹 Portuguese (pt)
- 🇸🇦 Arabic (ar) - with RTL support
- 🇨🇳 Chinese (zh)

---

### AI & Intelligence (Release 3)

| Tool | Contribution | Files |
|----|-------------|-------|
| **OpenAI GPT-4o Vision** | **Food label scanning** | **`AIExtractionService.java`, `AIDonationForm.js`** |
| **OkHttp** | **HTTP client for AI** | **`AIExtractionService.java`** |

**AI Features**:
- Automatic food label extraction
- Expiry date prediction
- Food categorization
- Allergen detection
- Confidence scoring
- AI-powered donation recommendations

---

### Communication Services

| Tool | Contribution | Files |
|----|-------------|-------|
| Spring WebSocket | Real-time messaging | `WebSocketConfig`, `MessageController` |
| SockJS/STOMP | WebSocket transport | `socket.js`, frontend connection |
| **Brevo** | **Transactional emails** | **`EmailService.java` (password reset, notifications, invoices)** |
| **Twilio** | **SMS notifications** | **`SmsService.java` (claim alerts, pickup reminders)** |

**Notification Channels**:
- ✅ WebSocket (real-time)
- ✅ Email (Brevo)
- ✅ SMS (Twilio)
- User-configurable per event type

---

### Calendar Integration (Release 3)

| Tool | Contribution | Files |
|----|-------------|-------|
| **Google Calendar API** | **Pickup event sync** | **`calendar/CalendarSyncService.java`, `calendar/CalendarEventService.java`** |
| **Google OAuth2** | **User authorization** | **`CalendarIntegration` entity, `CalendarController`** |

**Features**:
- OAuth 2.0 connection flow
- Automatic event creation on claim
- Two-way sync (create, update, delete)
- User consent management
- Sync preferences per user

---

### Data Visualization (Release 3)

| Tool | Contribution | Files |
|----|-------------|-------|
| **Recharts** | **Impact charts** | **`DonorImpactDashboard.js`, `ReceiverImpactDashboard.js`, `AdminImpactDashboard.js`** |

**Visualizations**:
- CO2 emissions saved (line charts)
- Water conservation trends
- Meals provided over time
- Food category distribution (pie charts)
- **Payment revenue charts**
- **Monthly transaction volumes**

---

### SEO & Performance (Release 3)

| Tool | Contribution | Files |
|----|-------------|-------|
| **react-helmet-async** | **SEO optimization** | **`SEOHead.js` component** |

**SEO Implementation**:
- Dynamic page titles per route
- Meta descriptions
- Open Graph tags (Facebook/LinkedIn)
- Twitter Card tags
- Canonical URLs
- Robots directives
- Sitemap (`public/sitemap.xml`)

---

### Gamification System (Release 3)

| Tool | Contribution | Files |
|----|-------------|-------|
| **React Confetti** | **Achievement celebrations** | **`AchievementNotification.js`** |
| **Lucide React** | **Achievement icons** | **`BadgeIcon.js`, `BadgeDisplay.js`** |

**Gamification Features**:
- Points system
- Achievement badges
- Leaderboards (donor & receiver)
- Progress tracking
- Real-time unlock notifications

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

GitHub Actions is used for continuous integration and deployment.

Workflows:
- `ci-cd.yml`  
  - Frontend Jest tests  
  - Backend JUnit tests  
  - JaCoCo coverage validation (80% minimum)
  - **Payment integration tests**
  - **AI service mocking tests**
  - Prometheus/Grafana startup validation  
  - **Parallel test execution (4 threads)**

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
---

## Team Learning & Expertise

### Existing Expertise (from previous releases)
- React development
- Java / Spring Boot
- PostgreSQL
- Docker
- Git/GitHub
- GitHub Actions

### Technologies Learned During Release 2
- Prometheus & Grafana
- Flyway
- Testcontainers
- Structured logging
- Firebase authentication
- Brevo email service

### Technologies Learned During Release 3 (NEW)
- **Stripe payment integration**
- **i18next internationalization**
- **OpenAI Vision API integration**
- **Twilio SMS integration**
- **Google Calendar API & OAuth 2.0**
- **TanStack Query for data fetching**
- **iText7 PDF generation**
- **Distributed tracing with Micrometer**
- **Recharts data visualization**
- **SEO optimization with react-helmet-async**

---

## Release 3 Changes Summary

Release 3 represents a major expansion of FoodFlow's capabilities, adding enterprise-grade features and international support.

### Major Additions:

**Payment Processing Infrastructure**:
- Stripe payment integration (credit/debit cards, ACH)
- Payment method management with tokenization
- Automated invoice generation and PDF download
- Refund processing (full and partial)
- Payment retry logic with exponential backoff
- Multi-currency support (USD, EUR, GBP, CAD)
- PCI DSS compliance

**Internationalization (i18n)**:
- Support for 6 languages (EN, FR, ES, PT, AR, ZH)
- RTL layout support for Arabic
- Browser language detection
- User language preference persistence
- 1000+ translation keys

**AI & Intelligence**:
- OpenAI GPT-4o Vision for food label extraction
- Automatic field population (name, category, expiry, allergens, quantity)
- Confidence scoring for AI predictions
- Expiry date prediction using ML
- AI-powered donation recommendations

**Communication Enhancements**:
- SMS notifications via Twilio
- Multi-channel notification system (WebSocket, Email, SMS)
- User-configurable notification preferences per event type

**Calendar Integration**:
- Google Calendar OAuth 2.0 integration
- Automatic pickup event creation
- Two-way synchronization
- Event updates on claim changes
- User consent management

**Impact Visualization**:
- Recharts-powered dashboards
- CO2 emissions tracking
- Water conservation metrics
- Meals provided calculations
- Revenue analytics

**SEO Optimization**:
- Dynamic meta tags per page
- Open Graph support for social sharing
- Twitter Card integration
- Sitemap generation

**Developer Experience**:
- Parallel test execution (4 threads)
- Distributed tracing with traceId/spanId
- Enhanced error logging
- Better test coverage enforcement

The documentation now reflects the actual deployed architecture and tooling used in **Release 3**.

---

## Version Information

- **Release**: 3.0
- **Last Updated**: April 2026
- **Spring Boot**: 3.5.6
- **React**: 19.1.1
- **Database Migrations**: V1 to V64 (Flyway)
- **Test Coverage**: 80% minimum (enforced)
- **Supported Languages**: 6
- **External Integrations**: 7 (Stripe, OpenAI, Twilio, Brevo, Google Calendar, Google Maps, Firebase)
```

