# Security

## Our Security Implementation

FoodFlow implements a comprehensive multi-layered security architecture to protect user data and prevent unauthorized access:

### 1. Authentication & Authorization

#### JWT Token-Based Authentication
Implemented using `JwtAuthenticationFilter` and `JwtTokenProvider`:

- **Token Generation**: Uses HS256 signing algorithm with configurable secret key
- **Token Expiration**: Configurable expiration period via `JwtConfig`
- **Token Claims**: Embeds user email and role in token payload
- **Token Validation**: Validates signature and expiration on every protected request
- **Stateless Sessions**: `SessionCreationPolicy.STATELESS` ensures no server-side session storage

#### Role-Based Access Control (RBAC)
Three user roles with granular permissions:

| Role | Permissions |
|------|-------------|
| **DONOR** | Create surplus posts, manage donations, view claims on their posts, messaging |
| **RECEIVER** | Browse/claim posts, manage claims, set preferences, messaging |
| **ADMIN** | Full system access, user management, donations oversight, analytics |

#### Endpoint Protection Matrix
- **Public Endpoints**: `/api/auth/**`, `/api/public/**`, `/actuator/**`
- **Donor Only**: `POST /api/surplus`, `GET /api/surplus/my-posts`, `DELETE /api/surplus/**`
- **Receiver Only**: `GET /api/surplus`, `/api/claims/**`, `/api/receiver/preferences/**`, `/api/feed/**`
- **Both Donor & Receiver**: `/api/conversations/**`, `/api/messages/**`, `GET /api/claims/post/**`
- **Admin Only**: `/api/admin/**`
- **Authenticated Users**: `/api/profile/**`

### 2. Password Security

- **BCrypt Hashing**: All passwords hashed using BCrypt via Spring Security's `BCryptPasswordEncoder`
- **One-Way Hashing**: Passwords cannot be recovered, only verified
- **Never Stored Plain**: Raw passwords are never persisted to the database

### 3. Input Validation & Sanitization

#### Server-Side Validation
All API endpoints validate inputs:
- Email format validation
- Required field checks
- Quantity and date validation
- DTO-level validation annotations

#### SQL Injection Prevention
- **JPA/Hibernate**: All database queries use parameterized queries
- **No Raw SQL**: String concatenation never used for query construction
- **Prepared Statements**: All repository methods use Spring Data JPA's prepared statements

### 4. Secrets Management

#### Environment Variables
Sensitive data stored securely:
- Database credentials
- JWT secret keys
- API keys (Google Maps, email service)
- WebSocket configuration

#### Security Measures
- `.env` file excluded from version control via `.gitignore`
- Separate configuration files for different environments (`application-local.properties`, `application-test.properties`)

### 5. API Security

#### CORS Configuration
- Configurable allowed origins
- Supports all standard HTTP methods: `GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`, `PATCH`
- Credentials support enabled

#### Route Protection
- Public routes (login/register) accessible without authentication
- Protected routes require valid JWT token
- Method-level security via `@EnableMethodSecurity`

#### WebSocket Security
- JWT authentication for WebSocket connections via `JwtHandshakeInterceptor`
- Dedicated principal handling via `PrincipalHandshakeHandler`
- STOMP protocol support for real-time messaging

### 6. Audit Logging

#### Database & File Dual Logging
Implemented via `AuditLoggerImpl`:
- **Audit Log Entity**: Persisted to database with user, action, entity type, entity ID
- **File Logging**: Parallel logging to files for backup
- **Configurable**: Can be enabled/disabled via `AUDIT_LOG_ENABLED` environment variable
- **Tracked Events**: User actions, entity changes, security events

### 7. Request Tracking & Traceability

#### Correlation ID System
Implemented via `RequestCorrelationFilter`:
- **Unique Request IDs**: UUID generated for each request (or uses client-provided `X-Correlation-ID`)
- **MDC Context**: Correlation ID, User ID, IP Address, Request Path, Method stored in MDC
- **Response Headers**: Correlation ID returned to client for debugging
- **Proxy-Aware**: Handles `X-Forwarded-For` and `X-Real-IP` for accurate IP extraction

(Cline helped with the generation of this markdown)
