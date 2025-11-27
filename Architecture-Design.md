# Architecture & Design

## System Architecture

CarJai follows a **three-tier architecture** with clear separation of concerns:

```
┌─────────────────┐
│   Frontend      │  Next.js (React)
│   (Port 3000)   │
└────────┬────────┘
         │ HTTP/REST API
         │
┌────────▼────────┐
│    Backend      │  Go (Golang)
│   (Port 8080)   │
└────────┬────────┘
         │ SQL
         │
┌────────▼────────┐
│   Database      │  PostgreSQL 15
│   (Port 5432)   │
└─────────────────┘
```

---

## Tech Stack

### Frontend
- **Framework**: Next.js 14+ (React)
- **Language**: TypeScript
- **Styling**: CSS Modules / Tailwind CSS

### Backend
- **Language**: Go (Golang)
- **HTTP Server**: `net/http` (standard library)
- **Database Driver**: `lib/pq` (PostgreSQL)
- **Authentication**: JWT (JSON Web Tokens)
- **External APIs**:
  - Aigen OCR API (document extraction)
  - Google OAuth 2.0 (authentication)
  - DLT Market Price Data (price estimation)

### Database
- **RDBMS**: PostgreSQL 15 (Alpine)
- **Migration Tool**: SQL files in `backend/migrations/`
- **Connection Pooling**: Built-in Go database/sql

### Infrastructure
- **Containerization**: Docker & Docker Compose
- **CI/CD**: GitHub Actions
- **Version Control**: Git (GitHub)

---

## Component Architecture

### Layered Architecture Pattern

CarJai follows a **layered architecture** pattern with clear separation of concerns:

**Why Layered Architecture?**
- **Separation of Concerns**: Each layer has a specific responsibility
- **Testability**: Each layer can be tested independently
- **Maintainability**: Changes in one layer don't affect others
- **Scalability**: Layers can be scaled independently

### Backend Layer Structure

```
┌─────────────────────────────────┐
│   Handlers (HTTP Layer)         │  ← HTTP request/response handling
├─────────────────────────────────┤
│   Services (Business Logic)     │  ← Core business rules
├─────────────────────────────────┤
│   Models (Data Layer)            │  ← Data structures & DB access
└─────────────────────────────────┘
```

**Why This Structure?**
- **Handlers**: Handle HTTP concerns (parsing, validation, response formatting)
- **Services**: Contain business logic, independent of HTTP
- **Models**: Represent data structures and database interactions

**Benefits:**
- Business logic is reusable (can be called from HTTP, CLI, or other interfaces)
- Easy to test services without HTTP layer
- Clear responsibility boundaries

### Frontend Component Organization

```
┌─────────────────────────────────┐
│   Pages (Route Components)       │  ← Next.js App Router pages
├─────────────────────────────────┤
│   Components (Reusable UI)       │  ← Shared React components
├─────────────────────────────────┤
│   Lib (API & Utilities)          │  ← API clients, helpers
└─────────────────────────────────┘
```

**Why This Organization?**
- **Pages**: Route-specific components, handle page-level logic
- **Components**: Reusable UI pieces, promote code reuse
- **Lib**: Centralized API calls and utilities, single source of truth

**Benefits:**
- Consistent API usage across the app
- Easy to update API calls in one place
- Clear separation between UI and data fetching

### Detailed File Structure

For complete file listings and project structure, see:
- **Backend**: [backend/README.md](https://github.com/uzimpp/CarJai/blob/main/backend/README.md)
- **Frontend**: [frontend/README.md](https://github.com/uzimpp/CarJai/blob/main/frontend/README.md)

---

## Security Architecture

### Authentication & Authorization

- **JWT Tokens**: HTTP-only cookies for session management
- **Role-Based Access Control (RBAC)**:
  - `buyer`: Can browse, favorite, report
  - `seller`: Can create listings, manage cars
  - `admin`: Full system access
- **IP Whitelisting**: Admin routes protected by IP whitelist
- **Rate Limiting**: Prevents abuse on authentication endpoints

### Data Protection

- **Password Hashing**: bcrypt with salt
- **SQL Injection Prevention**: Parameterized queries
- **CORS**: Configured allowed origins
- **Input Validation**: Server-side validation on all inputs
- **XSS Protection**: Content Security Policy headers

---

## Deployment Architecture

### Development Environment

**Why Docker Compose?**
- **Consistency**: Same environment for all developers
- **Isolation**: Services don't interfere with local installations
- **Simplicity**: One command to start everything
- **Reproducibility**: Exact same setup across machines

**Architecture**: Three-container setup (Frontend, Backend, Database) on a Docker network for easy communication.

For detailed Docker configuration, see [docker-compose.yml](https://github.com/uzimpp/CarJai/blob/main/docker-compose.yml) in the repository.

---

## External Service Integration

### Why External Services?

**Aigen OCR API**
- **Why?** OCR is complex and specialized - better to use a proven service than build our own
- **Benefit**: High accuracy, maintained by experts, handles various document formats

**Google OAuth 2.0**
- **Why?** Users prefer social login - reduces friction in signup
- **Benefit**: Leverages Google's security infrastructure, users trust Google

**DLT Market Price Data**
- **Why?** Official government data ensures accuracy and legitimacy
- **Benefit**: Authoritative source for price estimation, builds user trust

---

## Database Architecture

### Why PostgreSQL?

- **ACID Compliance**: Ensures data integrity and consistency
- **JSONB Support**: Flexible schema for inspection data, reports
- **Performance**: Excellent for complex queries and joins
- **Mature Ecosystem**: Well-documented, widely used

### Why Connection Pooling?

- **Performance**: Reuse connections instead of creating new ones
- **Resource Management**: Limit concurrent database connections
- **Scalability**: Handle more requests with fewer connections

For detailed database schema and migration information, see [backend/docs/schema.md](https://github.com/uzimpp/CarJai/blob/main/backend/docs/schema.md) in the repository.

---

## Scalability Considerations

### Why Stateless Design?

- **Horizontal Scaling**: Can add more backend instances easily
- **Load Balancing**: Requests can go to any backend instance
- **No Session Storage**: JWT tokens contain all needed information

### Future Scalability Options

**Why Consider These?**
- **Caching (Redis)**: Reduce database load for frequently accessed data
- **CDN**: Faster static asset delivery globally
- **Read Replicas**: Distribute read queries across multiple databases
- **Microservices**: Split when services have different scaling needs
- **Message Queue**: Handle async tasks without blocking requests

---

## Monitoring & Logging Strategy

### Why Health Checks?

- **Service Discovery**: Know when services are ready
- **Load Balancer Integration**: Remove unhealthy instances
- **Alerting**: Detect issues before users do

### Why Structured Logging?

- **Searchability**: Easy to find specific log entries
- **Analysis**: Can analyze patterns and trends
- **Debugging**: Better context for troubleshooting

For setup and installation instructions, see [README.md](https://github.com/uzimpp/CarJai/blob/main/README.md) in the repository.

---

*For detailed API documentation, see [API Documentation](API-Documentation)*  
*For database schema, see [Data Models](Data-Models)*
