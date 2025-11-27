# 🚗 CarJai Wiki

Welcome to the **CarJai** project wiki! This wiki serves as the central documentation hub for the CarJai second-hand car marketplace platform.

## 📚 Wiki Contents

### [Architecture & Design](Architecture-Design)
- System architecture overview
- Component diagrams
- Tech stack details
- Deployment information

### [API Documentation](API-Documentation)
- Swagger API reference
- Integration guides
- Endpoint specifications

### [Data Models](Data-Models)
- ER diagrams
- Database schema
- Entity relationships

### [Code Quality & Standards](Code-Quality-Standards)
- Git branching strategy
- Commit conventions
- Pull request guidelines
- Code review process

### [Ethical Guidelines](Ethical-Guidelines)
- Data privacy policies
- Fraud prevention measures
- Transparency requirements

### [Price Estimation](Price-Estimation)
- DLT price data usage
- Calculation formulas
- Adjustment factors

### [User Flow & Sequence Diagrams](User-Flow)
- User journey diagrams
- Sequence diagrams
- Figma design references

### [Documentation Strategy](Documentation-Strategy)
- Wiki vs Repository documentation guide
- What goes where
- Documentation best practices

---

## 🚀 Quick Links

- **GitHub Repository**: [uzimpp/CarJai](https://github.com/uzimpp/CarJai)
- **API Swagger UI**: [SwaggerHub](https://app.swaggerhub.com/apis-docs/noneno/carjai-api/1.0.0)
- **API Swagger YAML**: [GitHub](https://github.com/uzimpp/CarJai/blob/main/backend/docs/swagger.yaml)
- **Figma Design**: [User Flow & Sequence Diagrams](https://www.figma.com/board/stfn4Tn4hzJMxnZnrpvyYd/Carjai?node-id=0-1&t=vwNFDQstgyryw5vF-1)
- **Project Documents**: [Google Docs](https://docs.google.com/document/d/15Ksrd8lXSW8dDfHjVC6TK3z7pqHnQmcZk4V8KA8bbrE/edit?usp=sharing)

---

## 📖 Project Overview

**CarJai** is a second-hand car marketplace platform for Thailand, built by Jaiyoo Group 8. It connects **sellers** (car owners, dealers, resellers) with **buyers** through a trusted, easy-to-use system.

### Key Features
- 🔍 **Browse & Search**: Advanced filtering by brand, model, year, price, province
- 📝 **Listings Management**: Sellers can create detailed car listings with photos and documents
- 🛡️ **Fraud Prevention**: Document verification and admin approval system
- 🔐 **Secure Authentication**: JWT-based authentication with Google OAuth support
- 👥 **Role-Based Access**: Separate interfaces for buyers, sellers, and admins
- 📊 **Admin Dashboard**: Comprehensive admin tools for marketplace management

---

## 🎯 Target Vehicle Classes

CarJai focuses on the following vehicle classes:
- **รย.1** (รถยนต์นั่งส่วนบุคคล)
- **รย.2** (รถยนต์รับจ้าง)
- **รย.3** (รถยนต์บรรทุก)

---

## 📺 Sprint Presentations

- **Sprint 1**: [YouTube Presentation](https://www.youtube.com/watch?v=ZsRAbaXxTDc)
- **Sprint 2**: [YouTube Presentation](https://youtu.be/fSvIIXvaqLI)

---

## 🔧 Getting Started

For setup and installation instructions, see the main [README.md](https://github.com/uzimpp/CarJai/blob/main/README.md) in the repository.

### Quick Start
```bash
# Clone the repository
git clone https://github.com/uzimpp/CarJai.git
cd CarJai

# Setup environment
cp env.example .env
# Edit .env with your configuration

# Run with Docker
docker compose up -d
```

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8080
- **API Docs**: http://localhost:8080/swagger (if configured)

---

## 📝 Contributing

Please refer to the [Code Quality & Standards](Code-Quality-Standards) page for:
- Git branching strategy
- Commit message conventions
- Pull request guidelines
- Code review process

---

## 📞 Support

For questions or issues, please:
1. Check the relevant wiki pages
2. Review the API documentation
3. Open an issue on GitHub
4. Contact the development team

---
