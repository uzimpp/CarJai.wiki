# Code Quality & Standards

To ensure consistency, maintainability, and smooth collaboration, our team follows these coding standards.

---

## Git Branching Strategy

### Main Branches

- **`main`** → Production-ready, stable code only.
- **`develop`** → Integration branch for tested features before merging into main.

### Supporting Branches

- **`feature/<name>`** → New features (e.g., `feature/login-page`).
- **`bugfix/<name>`** → Fixes for non-critical issues.
- **`hotfix/<name>`** → Urgent fixes to main.

**Rules:**
- Always branch from `develop` (except hotfixes → branch from `main`).
- Delete branches after merging.

### Branch Naming Templates

```
feature/frontend-<thing>
feature/backend-<thing>
feature/fullstack-<thing>

bugfix/frontend-<thing>
bugfix/backend-<thing>

hotfix/backend-<thing>

chore/infra-<thing>
chore/ci-<thing>
```

**Examples:**
- `feature/frontend-car-search`
- `feature/backend-admin-dashboard`
- `bugfix/frontend-auth-redirect`
- `hotfix/backend-security-patch`
- `chore/ci-docker-optimization`

---

## Commit Message Conventions

We follow the **Conventional Commits** standard:

```
<type>(<scope>): <short summary>

[optional body]

[optional footer]
```

### Types

- **`feat`** → New feature
- **`fix`** → Bug fix
- **`docs`** → Documentation changes
- **`style`** → Formatting, no code changes
- **`refactor`** → Code restructuring, no feature changes
- **`test`** → Adding/updating tests
- **`chore`** → Maintenance, dependencies, configs
- **`perf`** → Performance improvements
- **`ci`** → CI/CD changes

### Scope

- `frontend` - Frontend changes
- `backend` - Backend changes
- `api` - API changes
- `database` - Database/migration changes
- `auth` - Authentication changes
- `admin` - Admin features
- `ui` - UI components
- `config` - Configuration changes

### Examples

```
feat(frontend): add car search filters
fix(backend): resolve JWT token expiration issue
docs(api): update Swagger documentation
refactor(backend): extract ID parsing to utility function
test(frontend): add unit tests for car card component
chore(ci): update GitHub Actions workflow
```

### Commit Message Best Practices

- Use imperative mood ("add" not "added" or "adds")
- Keep summary under 50 characters
- Capitalize first letter
- No period at the end
- Reference issues: `fix(backend): resolve auth bug (#123)`

---

## Pull Request (PR) Guidelines

### PR Requirements

- At least **1 approval** required before merging
- All CI checks must pass
- No merge conflicts
- Branch must be up to date with target branch

### PR Review Checklist

Reviewers should check:

- ✅ **Code Readability & Maintainability**
  - Clear variable/function names
  - Proper comments where needed
  - No code duplication
  - Follows project patterns

- ✅ **Correctness & Functionality**
  - Logic is correct
  - Edge cases handled
  - No obvious bugs

- ✅ **Security & Error Handling**
  - Input validation
  - SQL injection prevention
  - Proper error handling
  - Authentication/authorization checks

- ✅ **Test Coverage** (if applicable)
  - Unit tests added/updated
  - Integration tests pass
  - Manual testing completed

### PR Template

```markdown
## 📌 Description

<!-- Short summary of what this PR does -->

**Summary:** Brief description of changes

## 📂 Changes

<!-- Check and describe what was modified -->

- [ ] Change 1
- [ ] Change 2

## 👀 Testing & Review

<!-- Any special context reviewers should know -->

- How to test:
  - Step 1
  - Step 2

- Edge cases:
  - Case 1
  - Case 2

- Notes for reviewers:
  - Any specific areas to focus on

## ✅ Checklist

- [ ] Conventional commit title (e.g., `feat(frontend): add login`)
- [ ] Proper branch name (`feature/`, `bugfix/`, etc.)
- [ ] Code style & linting passed
- [ ] No debug/temp code
- [ ] Focused, well-described PR
- [ ] Tests added/updated (if applicable)
- [ ] Documentation updated (if applicable)
```

### PR Feedback

- Use **comments** for feedback
- Mark threads as **"Resolved"** when addressed
- Be constructive and respectful
- Request changes if significant issues found

---

## Code Style Guidelines

### Backend (Go)

- Follow [Effective Go](https://go.dev/doc/effective_go) guidelines
- Use `gofmt` for formatting
- Run `golint` or `golangci-lint` before committing
- Use meaningful variable names
- Keep functions focused and small
- Document exported functions

**Example:**
```go
// GetCarByID retrieves a car by its ID
func (s *CarService) GetCarByID(id int) (*models.Car, error) {
    // Implementation
}
```

### Frontend (TypeScript/React)

- Follow [React Best Practices](https://react.dev/learn)
- Use TypeScript for type safety
- Use functional components with hooks
- Follow ESLint rules
- Use meaningful component names
- Keep components focused and reusable

**Example:**
```typescript
// CarCard.tsx
interface CarCardProps {
  car: Car;
  onFavorite?: (carId: number) => void;
}

export function CarCard({ car, onFavorite }: CarCardProps) {
  // Implementation
}
```

---

## Testing Standards

### Unit Tests

- Write tests for business logic
- Aim for >80% code coverage (where feasible)
- Test edge cases and error scenarios
- Use descriptive test names

**Example:**
```go
func TestGetCarByID_NotFound(t *testing.T) {
    // Test implementation
}
```

### Integration Tests

- Test API endpoints
- Test database interactions
- Use test fixtures where appropriate

### Manual Testing

- Test on multiple browsers (if frontend)
- Test on different screen sizes
- Verify error handling
- Test authentication flows

---

## Documentation Standards

### Code Comments

- Comment complex logic
- Document exported functions/types
- Explain "why" not "what"
- Keep comments up to date

### API Documentation

- Keep Swagger documentation updated
- Document request/response examples
- Document error codes
- Document authentication requirements

### README Files

- Keep project README updated
- Document setup instructions
- Document environment variables
- Include examples

---

## Security Guidelines

### Authentication

- Never commit secrets or API keys
- Use environment variables for sensitive data
- Validate all user inputs
- Use parameterized queries (prevent SQL injection)

### Authorization

- Check permissions at API level
- Use role-based access control (RBAC)
- Validate user ownership before operations

### Data Protection

- Hash passwords (bcrypt)
- Use HTTPS in production
- Sanitize user inputs
- Protect against XSS attacks

---

## Performance Guidelines

### Backend

- Use database indexes appropriately
- Avoid N+1 query problems
- Use connection pooling
- Cache frequently accessed data (when implemented)

### Frontend

- Optimize images
- Lazy load components
- Minimize bundle size
- Use efficient state management

---

## Dependency Management

### Backend (Go)

- Use `go mod` for dependency management
- Pin dependency versions
- Review dependencies for security
- Update dependencies regularly

### Frontend (Node.js)

- Use `package-lock.json`
- Review dependencies for security
- Update dependencies regularly
- Remove unused dependencies

---

## Code Review Process

1. **Author** creates PR with description
2. **Reviewer** reviews code and provides feedback
3. **Author** addresses feedback
4. **Reviewer** approves when satisfied
5. **Author** merges PR (or maintainer merges)

### Review Focus Areas

- Functionality correctness
- Code quality and maintainability
- Security considerations
- Performance implications
- Test coverage
- Documentation updates

---

## Continuous Integration

### CI Checks

- Linting (ESLint, golangci-lint)
- Type checking (TypeScript, Go)
- Unit tests
- Build verification
- Security scanning (if configured)

### CI Workflow

See `.github/workflows/` for CI/CD configuration.

---

## Best Practices Summary

✅ **Do:**
- Write clear, self-documenting code
- Follow naming conventions
- Write tests for new features
- Update documentation
- Review code before requesting review
- Keep PRs focused and small

❌ **Don't:**
- Commit secrets or API keys
- Skip code reviews
- Merge without approval
- Leave debug code in PRs
- Write overly complex code
- Ignore linting errors

---

*For architecture details, see [Architecture & Design](Architecture-Design)*  
*For API standards, see [API Documentation](API-Documentation)*

