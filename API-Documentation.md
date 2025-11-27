# API Documentation

## Overview

CarJai provides a **RESTful API** for all platform operations. 

---

## API Design Philosophy

### Unified Response Format

All API responses follow a consistent structure:
- **Success responses**: Include `success: true`, `code`, `data`, and optional `message`
- **Error responses**: Include `success: false`, `code`, and `message` (no `data` field)

**Why?** This provides predictable response handling across all endpoints, making it easier for frontend developers to handle responses consistently.

### Authentication Strategy

- **JWT Tokens**: Stored in HTTP-only cookies for security
- **Separate Admin Auth**: Admin endpoints use separate JWT system with IP whitelisting
- **Google OAuth**: Optional social authentication for user convenience

**Why?** HTTP-only cookies prevent XSS attacks, while separate admin authentication provides additional security layers for sensitive operations.

### Role-Based Access Control

- **Buyers**: Can browse, favorite, report
- **Sellers**: Can create and manage listings
- **Admins**: Full system access with IP restrictions

**Why?** Clear role separation ensures users only access features relevant to their use case, improving security and user experience.

---

## API Resources

### Interactive Documentation

**Swagger UI**: [View on SwaggerHub](https://app.swaggerhub.com/apis-docs/noneno/carjai-api/1.0.0)

The Swagger documentation provides:
- Complete endpoint specifications
- Request/response schemas
- Interactive API testing
- Authentication examples

### Source Files

- **Swagger YAML**: [GitHub Repository](https://github.com/uzimpp/CarJai/blob/main/backend/docs/swagger.yaml)
---

## API Categories

### Public Endpoints
- Car search and browsing
- Reference data (brands, models, provinces)
- Health checks

### User Endpoints
- Authentication (signup, signin, OAuth)
- Profile management
- Car listings (for sellers)
- Favorites and recent views (for buyers)
- Reporting

### Admin Endpoints
- Dashboard statistics
- User and car management
- Report moderation
- Market price data management
- IP whitelist management

---

## Key Design Decisions

### Why Cookie-Based Authentication?

- **Security**: HTTP-only cookies prevent JavaScript access, reducing XSS risk
- **Simplicity**: No need to manually manage tokens in frontend
- **Automatic**: Browsers handle cookie management

### Why Unified Response Format?

- **Consistency**: Frontend can handle all responses the same way
- **Error Handling**: Predictable error structure simplifies error handling
- **Debugging**: Clear success/error distinction

### Why Separate Admin API?

- **Security**: Additional IP whitelist layer
- **Isolation**: Admin operations separated from user operations
- **Audit**: Easier to track and log admin actions

---

## Integration Guide

For detailed technical documentation including:
- Complete endpoint listings
- Request/response schemas
- Authentication details
- Status codes
- Error handling
- Code examples

See the **[Swagger Documentation](https://app.swaggerhub.com/apis-docs/noneno/carjai-api/1.0.0)** or the **[Swagger YAML file](https://github.com/uzimpp/CarJai/blob/main/backend/docs/swagger.yaml)** in the repository.

---

## API Versioning

Currently, the API is at **version 1.0.0**. 

**Future Plans**: Versioning may be introduced in the URL path (e.g., `/api/v2/...`) when breaking changes are needed.

---

*For technical API specifications, see the [Swagger Documentation](https://app.swaggerhub.com/apis-docs/noneno/carjai-api/1.0.0)*

