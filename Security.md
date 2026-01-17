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

- **BCrypt Hashing**: All passwords hashed usi
