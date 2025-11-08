# Security

## Our Security Implementation

FoodFlow implements multiple security layers to protect user data and prevent unauthorized access:

### 1. Authentication & Authorization

- JWT Token-Based Authentication: Implemented using `JwtAuthenticationFilter` and `JwtTokenProvider`

  - Tokens expire after a set period
  - All protected routes require valid JWT tokens

- Role-Based Access Control (RBAC): Three user roles with different permissions:

  - `DONOR` - Can create surplus posts, manage donations
  - `RECEIVER` - Can claim posts, view available donations
  - `ADMIN` - Full system access

### 2. Password Security

- BCrypt Hashing: All passwords hashed with BCrypt (10 rounds) before storage

  - Never stored in plain text
  - One-way hashing prevents password recovery

### 3. Input Validation & Sanitization

- Server-Side Validation: All API endpoints validate inputs

  - Email format validation
  - Required field checks
  - Quantity and date validation

- SQL Injection Prevention: Using JPA/Hibernate with parameterized queries

  - No raw SQL string concatenation
  - All database queries use prepared statements

### 4. Secrets Management

- Environment Variables: Sensitive data stored in `.env` file

  - Database credentials
  - JWT secret keys
  - API keys
  - `.env` file excluded from version control via `.gitignore`

### 5. API Security

- CORS Configuration: Controlled cross-origin requests
- Route Protection: Public routes (login/register) vs protected routes
- Transaction Locking: Pessimistic locking prevents race conditions in claims

---
(Claude sonnet helped generated the markdown)
