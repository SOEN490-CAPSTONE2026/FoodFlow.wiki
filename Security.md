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

### 8. Password Policy Enforcement
Beyond BCrypt hashing, `PasswordValidator` enforces configurable rules.
- Minimum length (default: 10)
- Requires uppercase, lowercase, digits, and special characters
- Blocks top-100 common passwords
- Password history: prevents reuse of last N passwords (default: 3)

### 9. Email Verification & Password Reset
Email Verification `EmailVerificationToken`:
- UUID token generated on registration, expires after 24 hours
- Users remain in `PENDING_VERIFICATION` state until verified
- Resend endpoint: `POST /api/auth/resend-verification-email`

Password Reset (SMS-Based):
- Three-step flow: `/forgot-password` -> `/verify-reset-code` -> `/reset-password`
- Reset code expires in 15 minutes
- Stores in memory with `ConcurrentHashMap`; one-time use only

Change Password:
- Requires current password verification before accepting new password
- New password validated against full policy and history

### 10. File Upload Security
- Image format/size validation before any processing
- Base64 encoding
- Fixed prompt template with structured JSON output instructions
- Error responses are sanitized, no internal details exposed to the client

### 11. Google Calendar Integration
- Code-for-token exchange using client credentials
- Refresh tokens stored in the database with expiry tracking
- Token revocation on calendar disconnect

(Cline helped with the generation of this markdown)
