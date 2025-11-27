# Data Models & ER Diagrams

## Database Schema

CarJai uses **PostgreSQL 15** as the primary database. The schema is managed through SQL migration files in `backend/migrations/`.

---

## ER Diagrams

### Latest Version

**v3 (Current)**: [View on Mermaid Chart](https://www.mermaidchart.com/app/projects/ab91f498-71f7-41c3-addf-5af656f2b2a6/diagrams/8a02b56f-36b8-4e56-93a4-739837f93791/share/invite/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkb2N1bWVudElEIjoiOGEwMmI1NmYtMzZiOC00ZTU2LTkzYTQtNzM5ODM3ZjkzNzkxIiwiYWNjZXNzIjoiVmlldyIsImlhdCI6MTc1OTY0Njk2N30.aKKJoBhwsHYp2YmT9Edoe1-ID9GQmi8aDtedE4pP5ds)

---

## Core Entities & Relationships

### User Model Design

**Why Separate Buyer/Seller Profiles?**
- **Flexibility**: Users can be both buyers and sellers
- **Data Isolation**: Buyer preferences don't clutter seller profiles
- **Performance**: Only load relevant profile data
- **Security**: Separate access controls per role

**Relationship Pattern**: One `user` can have one `buyer` profile AND one `seller` profile (1:1 relationships)

### Car Listing Model

**Why Status-Based Workflow?**
- **Draft**: Seller can work on listing without publishing
- **Active**: Live listings visible to buyers
- **Sold**: Historical record, prevents duplicate listings
- **Deleted**: Soft delete for audit trail

**Why Separate Images Table?**
- **Flexibility**: Multiple images per car
- **Ordering**: Control image display order
- **Storage**: Efficient binary storage (BYTEA)
- **Metadata**: Track upload dates, sizes, types

**Why Store Documents in Cars Table?**
- **Simplicity**: Registration book data is car-specific
- **Performance**: No joins needed for car details
- **Consistency**: All car data in one place

### Reference Data Design

**Why Code-Based Primary Keys?**
- **Readability**: Codes are human-readable (e.g., "SEDAN", "AT")
- **Consistency**: Same code used across system
- **Performance**: String keys are fine for reference data
- **Internationalization**: Codes stay same, labels change

**Why Multilingual Labels?**
- **User Experience**: Display in user's language
- **Flexibility**: Easy to add more languages
- **Maintenance**: Update labels without changing codes

### Interaction Models

**Why Many-to-Many for Favorites?**
- **Flexibility**: Buyers can favorite multiple cars
- **Scalability**: Cars can be favorited by many buyers
- **Performance**: Junction table enables efficient queries

**Why Track Recent Views?**
- **User Experience**: Show browsing history
- **Recommendations**: Potential for recommendation engine
- **Analytics**: Understand user behavior

### Moderation System

**Why Separate Reports Table?**
- **Audit Trail**: Track all reports over time
- **Flexibility**: Support multiple report types (car, seller)
- **Workflow**: Status-based moderation process
- **Accountability**: Link reports to admins who reviewed them

---

## Relationships

### User Relationships
```
users (1) ──< (1) buyers
users (1) ──< (1) sellers
```

### Car Relationships
```
sellers (1) ──< (N) cars
cars (1) ──< (N) car_images
cars (1) ──< (1) car_documents
cars (1) ──< (1) car_inspections
```

### Reference Relationships
```
brands (1) ──< (N) models
models (1) ──< (N) submodels
```

### Interaction Relationships
```
buyers (N) ──< (N) cars [via favourites]
buyers (N) ──< (N) cars [via recent_views]
users (N) ──< (N) reports
cars (N) ──< (N) reports
sellers (N) ──< (N) reports
```

---

## Database Design Principles

### Why PostgreSQL?

- **Reliability**: ACID compliance ensures data integrity
- **Features**: JSONB support, full-text search, advanced indexing
- **Performance**: Excellent for read-heavy workloads
- **Ecosystem**: Rich tooling and community support

### Why Migration-Based Schema?

- **Version Control**: Schema changes tracked in Git
- **Reproducibility**: Same schema on all environments
- **Rollback**: Can revert schema changes if needed
- **Team Collaboration**: Clear history of schema evolution

### Why Soft Deletes?

- **Audit Trail**: Keep historical data for analysis
- **Recovery**: Can restore accidentally deleted records
- **Compliance**: May need to retain data for legal reasons
- **Analytics**: Historical data for reporting

---

## Design Patterns Used

### Status-Based State Machine

**Cars**: `draft` → `active` → `sold` / `deleted`

**Why?** Clear workflow ensures listings go through proper review before going live.

### Junction Tables for Many-to-Many

**Examples**: `favourites`, `car_colors`, `car_fuel`

**Why?** Enables flexible relationships while maintaining data integrity.

### Separate Admin System

**Why?** Security isolation - admin operations completely separate from user operations.

---

## Technical Schema Details

For detailed technical information including:
- Complete table structures
- Column definitions and types
- Indexes and constraints
- Migration files
- Data validation rules

See the **[Database Schema](https://github.com/uzimpp/CarJai/blob/main/backend/docs/schema.md)** in the repository.

---

*For ER diagrams, see links above*  
*For technical schema details, see [schema.md](https://github.com/uzimpp/CarJai/blob/main/backend/docs/schema.md) in repository*

