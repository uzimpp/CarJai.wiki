# Documentation Strategy: Wiki vs Repository Docs

This guide explains what documentation belongs in the **GitHub Wiki** vs what belongs in the **main repository** (`/docs`, README files, etc.).

---

## 📚 Documentation Philosophy

### GitHub Wiki
**Purpose**: Living, collaborative documentation that evolves with the project
- **Audience**: Team members, contributors, stakeholders
- **Update Frequency**: Frequently updated
- **Access**: Easy to edit, version-controlled separately
- **Format**: Markdown, cross-referenced pages

### Repository Documentation
**Purpose**: Technical reference, code-level documentation, setup guides
- **Audience**: Developers setting up the project
- **Update Frequency**: Updated with code changes
- **Access**: Part of codebase, versioned with code
- **Format**: Markdown, code comments, Swagger YAML

---

## 🗂️ What Goes in Wiki

### ✅ Project Overview & Context
- **Project vision and goals**
- **Architecture decisions** (why we chose certain patterns)
- **Design philosophy** (ethical guidelines, user safety)
- **Business logic explanations** (price estimation formulas)
- **User flows and journey maps**

### ✅ Process & Standards
- **Code quality standards** (branching, commits, PRs)
- **Development workflow**
- **Team conventions**
- **Review processes**

### ✅ High-Level Architecture
- **System architecture diagrams**
- **Component relationships**
- **Deployment architecture**
- **External service integrations**

### ✅ Cross-Referenced Documentation
- **Links between related topics**
- **Navigation structure**
- **Table of contents**

### ✅ Living Documentation
- **Project status updates**
- **Sprint presentations**
- **Lessons learned**
- **Future plans**

---

## 📁 What Goes in Repository (`/docs`, README, etc.)

### ✅ Setup & Installation
- **Quick start guides** (README.md)
- **Installation instructions**
- **Environment variable setup**
- **Docker setup**
- **Development environment setup**

### ✅ Technical API Documentation
- **Swagger/OpenAPI specs** (`backend/docs/swagger.yaml`)
- **API endpoint details**
- **Request/response schemas**
- **Authentication details**

### ✅ Code-Level Documentation
- **Code comments** (in source files)
- **Function documentation** (Go doc comments)
- **Type definitions** (TypeScript interfaces)
- **Module documentation**

### ✅ Database Documentation
- **Schema files** (`backend/docs/schema.md`)
- **Migration files** (`backend/migrations/`)
- **ER diagrams** (if stored as files)

### ✅ Testing Documentation
- **Testing guides** (`backend/docs/TESTING.md`)
- **Test examples**
- **How to run tests**

### ✅ Deployment Documentation
- **Docker configurations**
- **CI/CD configurations**
- **Environment-specific configs**

### ✅ Project Structure
- **Directory structure explanations**
- **File organization**
- **Module descriptions**

---

## 📋 Current Documentation Map

### Wiki Pages (✅ Keep in Wiki)

| Page | Content Type | Why Wiki? |
|------|--------------|-----------|
| **Home** | Project overview, quick links | Living document, frequently updated |
| **Architecture-Design** | System architecture, tech stack | High-level, cross-referenced |
| **API-Documentation** | API overview, endpoints summary | Links to Swagger, high-level |
| **Data-Models** | ER diagrams, entity relationships | Conceptual, links to schema files |
| **Code-Quality-Standards** | Git workflow, commit conventions | Process documentation |
| **Ethical-Guidelines** | Privacy, fraud prevention | Policy documentation |
| **Price-Estimation** | Calculation formulas, business logic | Business logic explanation |
| **User-Flow** | User journeys, sequence diagrams | Design documentation |

### Repository Files (✅ Keep in Repo)

| File | Content Type | Why Repo? |
|------|--------------|-----------|
| **README.md** (root) | Quick start, setup | First thing developers see |
| **backend/README.md** | Backend setup, structure | Code-level reference |
| **frontend/README.md** | Frontend setup, structure | Code-level reference |
| **backend/docs/swagger.yaml** | Complete API spec | Technical reference, code |
| **backend/docs/schema.md** | Database schema details | Technical reference |
| **backend/docs/TESTING.md** | Testing instructions | Technical guide |
| **env.example** | Environment variables | Setup reference |
| **docker-compose.yml** | Docker config | Infrastructure as code |

---

## 🔄 Documentation Flow

### When to Update Wiki
- **New feature added** → Update Architecture-Design, User-Flow
- **Process changed** → Update Code-Quality-Standards
- **Policy updated** → Update Ethical-Guidelines
- **New integration** → Update Architecture-Design
- **Sprint completed** → Update Home with presentation link

### When to Update Repository Docs
- **API changed** → Update swagger.yaml
- **Database changed** → Update migrations, schema.md
- **Setup changed** → Update README files
- **New endpoint** → Update swagger.yaml
- **Code structure changed** → Update README files

---

## 📝 Best Practices

### Wiki Best Practices
1. **Keep it updated** - Wiki should reflect current state
2. **Cross-reference** - Link between wiki pages
3. **Link to repo** - Link to specific files when relevant
4. **Use templates** - Consistent formatting
5. **Version notes** - Note when major changes happen

### Repository Doc Best Practices
1. **Keep it close to code** - Docs should be near relevant code
2. **Version with code** - Docs change with code changes
3. **Be specific** - Technical details, not high-level
4. **Include examples** - Code examples, command examples
5. **Keep README concise** - Quick reference, not full guide

---

## 🔗 Linking Between Wiki and Repo

### From Wiki to Repo
```markdown
- **Swagger YAML**: [GitHub](https://github.com/uzimpp/CarJai/blob/main/backend/docs/swagger.yaml)
- **Database Schema**: See [schema.md](https://github.com/uzimpp/CarJai/blob/main/backend/docs/schema.md)
- **Setup Guide**: See [README.md](https://github.com/uzimpp/CarJai/blob/main/README.md)
```

### From Repo to Wiki
```markdown
## 📚 Documentation

- [Wiki Home](https://github.com/uzimpp/CarJai/wiki/Home)
- [Architecture Overview](https://github.com/uzimpp/CarJai/wiki/Architecture-Design)
- [API Documentation](https://github.com/uzimpp/CarJai/wiki/API-Documentation)
```

---

## 📊 Documentation Checklist

### For New Features

**Wiki Updates:**
- [ ] Update Architecture-Design if system changed
- [ ] Update User-Flow if user journey changed
- [ ] Update API-Documentation if new endpoints
- [ ] Update Data-Models if schema changed

**Repository Updates:**
- [ ] Update swagger.yaml with new endpoints
- [ ] Update README if setup changed
- [ ] Add code comments for new functions
- [ ] Update schema.md if database changed

### For Process Changes

**Wiki Updates:**
- [ ] Update Code-Quality-Standards
- [ ] Update relevant process pages

**Repository Updates:**
- [ ] Update CI/CD configs if needed
- [ ] Update scripts if workflow changed

---

## 🎯 Quick Decision Guide

**Put in Wiki if:**
- ✅ Explains "why" or "what" (conceptual)
- ✅ Changes frequently
- ✅ Needs cross-referencing
- ✅ Is process/policy related
- ✅ Is high-level overview

**Put in Repo if:**
- ✅ Explains "how" (technical)
- ✅ Changes with code
- ✅ Is code-level reference
- ✅ Is setup/installation
- ✅ Is technical specification

---

## 📚 Example: Price Estimation

### Wiki (Price-Estimation.md)
- **What**: Business logic explanation
- **Why**: Formula rationale
- **How it works**: Step-by-step calculation
- **Examples**: Complete calculation examples
- **Links**: Links to DLT data source

### Repo (Code Comments)
```go
// EstimateCarPrice calculates estimated price using DLT market data
// Formula: Final Price = Base Price × Adjustment Factor
// Base Price = (Max Price + Min Price) / 2
// Adjustment Factor = 1 + (Total Points / 100)
func EstimateCarPrice(carID int) (int, error) {
    // Implementation
}
```

---

## 🔄 Maintenance

### Regular Reviews
- **Monthly**: Review wiki for outdated information
- **Per Release**: Update both wiki and repo docs
- **Per Feature**: Update relevant documentation

### Ownership
- **Wiki**: Team responsibility, anyone can edit
- **Repo Docs**: Code owner responsibility, PR required

---

## 📖 Summary

| Aspect | Wiki | Repository |
|--------|------|------------|
| **Purpose** | Living documentation | Technical reference |
| **Audience** | Team, stakeholders | Developers |
| **Update** | Frequently | With code |
| **Format** | Markdown pages | Files in repo |
| **Examples** | Architecture, processes | Setup, API specs |

**Remember**: Wiki explains the "what" and "why", Repository docs explain the "how".

---

*For specific documentation, see:*
- *[Wiki Home](Home)*
- *[Repository README](https://github.com/uzimpp/CarJai/blob/main/README.md)*

