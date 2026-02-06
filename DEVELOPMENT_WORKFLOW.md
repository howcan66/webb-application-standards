# CoolPortals Development Workflow

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Version Control Workflow](#version-control-workflow)
3. [Branch Strategy](#branch-strategy)
4. [Development Process](#development-process)
5. [Code Review Process](#code-review-process)
6. [Testing Workflow](#testing-workflow)
7. [Deployment Process](#deployment-process)
8. [Continuous Integration/Continuous Deployment](#continuous-integrationcontinuous-deployment)
9. [Issue and Task Management](#issue-and-task-management)
10. [Documentation Requirements](#documentation-requirements)

## Development Environment Setup

### Required Tools

```bash
# Node.js and npm (or yarn)
node --version  # v16.x or higher
npm --version   # v8.x or higher

# Git
git --version   # v2.x or higher

# Code Editor (VS Code recommended)
code --version
```

### IDE Setup (VS Code)

**Required Extensions:**
- ESLint
- Prettier - Code formatter
- GitLens
- JavaScript/TypeScript language support
- Debugger for Chrome/Edge

**Recommended Extensions:**
- Auto Import
- Path Intellisense
- CSS Peek
- Better Comments
- Todo Tree

### Project Setup

```bash
# 1. Clone the repository
git clone https://github.com/coolportals/project-name.git
cd project-name

# 2. Install dependencies
npm install

# 3. Copy environment configuration
cp .env.example .env

# 4. Configure environment variables
# Edit .env file with your local settings

# 5. Run development server
npm run dev
```

### Environment Variables

```bash
# .env.example
NODE_ENV=development
API_BASE_URL=http://localhost:3000/api
DATABASE_URL=postgresql://localhost/coolportals_dev
JWT_SECRET=your-secret-key
LOG_LEVEL=debug
```

## Version Control Workflow

### Git Configuration

```bash
# Set up user information
git config --global user.name "Your Name"
git config --global user.email "your.email@coolportals.com"

# Configure line endings
git config --global core.autocrlf input  # For Mac/Linux
git config --global core.autocrlf true   # For Windows

# Set default editor
git config --global core.editor "code --wait"
```

### Commit Message Convention

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, missing semi-colons, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks, dependency updates
- `perf`: Performance improvements
- `ci`: CI/CD changes

**Examples:**
```bash
feat(auth): Add social login functionality

Implement OAuth integration for Google and GitHub login.
Users can now sign in using their social media accounts.

Closes #123

---

fix(dashboard): Resolve data loading race condition

Fixed an issue where dashboard widgets would fail to load
when navigating quickly between pages.

Fixes #456

---

docs(api): Update API documentation for user endpoints

Added examples and improved descriptions for all user-related
endpoints in the API documentation.
```

## Branch Strategy

### Main Branches

- **`main`**: Production-ready code
- **`develop`**: Integration branch for features
- **`staging`**: Pre-production testing

### Supporting Branches

```
feature/    Feature development
├── feature/user-authentication
├── feature/dashboard-redesign
└── feature/api-integration

bugfix/     Bug fixes for develop
├── bugfix/login-validation
└── bugfix/data-export

hotfix/     Urgent fixes for production
├── hotfix/security-patch
└── hotfix/critical-bug

release/    Release preparation
└── release/v1.2.0
```

### Branch Naming Convention

```bash
# Feature branches
feature/short-description
feature/TICKET-123-description

# Bug fix branches
bugfix/short-description
bugfix/TICKET-456-description

# Hotfix branches
hotfix/critical-issue
hotfix/v1.2.1

# Release branches
release/v1.2.0
```

### Branching Workflow

```bash
# Start a new feature
git checkout develop
git pull origin develop
git checkout -b feature/new-feature

# Work on the feature
git add .
git commit -m "feat: Add new feature"

# Keep feature branch updated
git checkout develop
git pull origin develop
git checkout feature/new-feature
git merge develop

# Push feature branch
git push origin feature/new-feature

# Create pull request on GitHub/GitLab
# After approval and merge, delete the branch
git checkout develop
git pull origin develop
git branch -d feature/new-feature
```

## Development Process

### 1. Planning Phase

- Review requirements and acceptance criteria
- Break down tasks into manageable chunks
- Estimate effort and timeline
- Identify dependencies and risks

### 2. Implementation Phase

**Daily Workflow:**

```bash
# Morning: Start of day
git checkout develop
git pull origin develop
git checkout feature/your-feature
git merge develop

# Development: Write code
# - Follow coding standards
# - Write unit tests
# - Update documentation

# Throughout the day: Regular commits
git add .
git commit -m "feat: Implement feature component"

# End of day: Push changes
git push origin feature/your-feature
```

**Development Checklist:**
- [ ] Code follows style guide
- [ ] Tests are written and passing
- [ ] Documentation is updated
- [ ] No console errors or warnings
- [ ] Code is self-documented
- [ ] Error handling is implemented
- [ ] Security best practices followed

### 3. Testing Phase

```bash
# Run linter
npm run lint

# Run unit tests
npm run test

# Run integration tests
npm run test:integration

# Run end-to-end tests
npm run test:e2e

# Check code coverage
npm run test:coverage
```

### 4. Code Review Phase

Create a pull request with:
- Clear title following commit convention
- Detailed description of changes
- Screenshots for UI changes
- Link to related issues/tickets
- Checklist of completed items

### 5. Deployment Phase

After approval:
- Merge to develop
- Deploy to staging environment
- Verify on staging
- Merge to main
- Deploy to production

## Code Review Process

### Creating a Pull Request

**PR Template:**
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Changes Made
- Bullet point list of changes
- Another change
- etc.

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing completed

## Screenshots (if applicable)
[Add screenshots here]

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex code
- [ ] Documentation updated
- [ ] No new warnings
- [ ] Tests passing

## Related Issues
Closes #123
Related to #456
```

### Review Guidelines

**For Reviewers:**
1. Review within 24 hours
2. Check for:
   - Code quality and readability
   - Adherence to standards
   - Test coverage
   - Security vulnerabilities
   - Performance issues
3. Provide constructive feedback
4. Approve only when all concerns are addressed

**For Authors:**
1. Respond to all comments
2. Make requested changes
3. Request re-review after updates
4. Keep PR size manageable (< 400 lines preferred)

### Review Comments

```javascript
// ✅ Good comment
// Consider using a Map instead of an object for better performance
// with large datasets. Example:
const userMap = new Map();
userMap.set(userId, userData);

// ❌ Poor comment
// This is wrong, use a Map
```

## Testing Workflow

### Test Types

#### 1. Unit Tests
```javascript
// userService.test.js
describe('UserService', () => {
  describe('getUserById', () => {
    it('should return user when found', async () => {
      const mockUser = { id: 1, name: 'John' };
      jest.spyOn(api, 'get').mockResolvedValue(mockUser);
      
      const result = await userService.getUserById(1);
      
      expect(result).toEqual(mockUser);
      expect(api.get).toHaveBeenCalledWith('/users/1');
    });
    
    it('should throw error when user not found', async () => {
      jest.spyOn(api, 'get').mockRejectedValue(new Error('Not found'));
      
      await expect(userService.getUserById(999))
        .rejects.toThrow('Not found');
    });
  });
});
```

#### 2. Integration Tests
```javascript
// userFlow.integration.test.js
describe('User Registration Flow', () => {
  it('should register user and redirect to dashboard', async () => {
    // Setup
    const userData = {
      email: 'test@example.com',
      password: 'SecurePass123!'
    };
    
    // Execute registration
    const response = await request(app)
      .post('/api/register')
      .send(userData);
    
    // Verify
    expect(response.status).toBe(201);
    expect(response.body.user.email).toBe(userData.email);
    
    // Verify can login
    const loginResponse = await request(app)
      .post('/api/login')
      .send(userData);
    
    expect(loginResponse.status).toBe(200);
    expect(loginResponse.body.token).toBeDefined();
  });
});
```

#### 3. E2E Tests
```javascript
// login.e2e.test.js
describe('Login Flow', () => {
  it('should login successfully with valid credentials', async () => {
    await page.goto('http://localhost:3000/login');
    
    await page.fill('input[name="email"]', 'user@example.com');
    await page.fill('input[name="password"]', 'password123');
    await page.click('button[type="submit"]');
    
    await page.waitForURL('**/dashboard');
    expect(page.url()).toContain('/dashboard');
  });
});
```

### Test Coverage Requirements

- Minimum 80% code coverage
- 100% coverage for critical paths
- All edge cases tested
- Error scenarios tested

### Running Tests

```bash
# Run all tests
npm test

# Run specific test file
npm test -- userService.test.js

# Run tests in watch mode
npm test -- --watch

# Run tests with coverage
npm test -- --coverage

# Run only integration tests
npm run test:integration

# Run only E2E tests
npm run test:e2e
```

## Deployment Process

### Environments

1. **Development**: Local development environment
2. **Staging**: Pre-production testing environment
3. **Production**: Live production environment

### Deployment Checklist

**Pre-Deployment:**
- [ ] All tests passing
- [ ] Code reviewed and approved
- [ ] Documentation updated
- [ ] Database migrations tested
- [ ] Environment variables configured
- [ ] Security scan completed
- [ ] Performance tested

**Deployment:**
- [ ] Create release branch
- [ ] Update version number
- [ ] Create changelog
- [ ] Tag release in git
- [ ] Deploy to staging
- [ ] Smoke test on staging
- [ ] Deploy to production
- [ ] Verify production deployment
- [ ] Monitor error logs

**Post-Deployment:**
- [ ] Verify critical functionality
- [ ] Monitor performance metrics
- [ ] Check error rates
- [ ] Notify stakeholders
- [ ] Update documentation

### Deployment Commands

```bash
# Staging deployment
npm run deploy:staging

# Production deployment
npm run deploy:production

# Rollback if needed
npm run deploy:rollback

# Database migrations
npm run migrate:up
npm run migrate:down
```

## Continuous Integration/Continuous Deployment

### CI/CD Pipeline

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [develop, main]
  pull_request:
    branches: [develop, main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '16'
      - name: Install dependencies
        run: npm ci
      - name: Run linter
        run: npm run lint
      - name: Run tests
        run: npm test
      - name: Upload coverage
        run: npm run coverage:upload

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Build application
        run: npm run build
      - name: Archive build
        uses: actions/upload-artifact@v2
        with:
          name: build
          path: dist/

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to production
        run: npm run deploy:production
```

### Pipeline Stages

1. **Lint**: Check code style
2. **Test**: Run all tests
3. **Build**: Create production build
4. **Security Scan**: Check for vulnerabilities
5. **Deploy**: Deploy to environment
6. **Verify**: Post-deployment checks

## Issue and Task Management

### Issue Types

- **Bug**: Something isn't working
- **Feature**: New functionality request
- **Enhancement**: Improvement to existing feature
- **Documentation**: Documentation improvements
- **Question**: Questions or discussions

### Issue Template

```markdown
## Description
Clear description of the issue

## Steps to Reproduce (for bugs)
1. Go to '...'
2. Click on '...'
3. See error

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Screenshots
[If applicable]

## Environment
- Browser: [e.g., Chrome 95]
- OS: [e.g., Windows 10]
- Version: [e.g., 1.2.0]

## Additional Context
Any other relevant information
```

### Task Workflow

```
Open → In Progress → In Review → Testing → Done
```

1. **Open**: Task created, ready to be picked up
2. **In Progress**: Developer working on task
3. **In Review**: Code review in progress
4. **Testing**: QA testing in progress
5. **Done**: Task completed and verified

## Documentation Requirements

### Code Documentation

```javascript
/**
 * Fetches user data from the API and caches the result
 * 
 * @param {number} userId - The unique identifier of the user
 * @param {Object} options - Optional configuration
 * @param {boolean} options.forceRefresh - Skip cache and fetch fresh data
 * @param {boolean} options.includeMetadata - Include user metadata in response
 * 
 * @returns {Promise<User>} User object with all requested data
 * 
 * @throws {NotFoundError} When user doesn't exist
 * @throws {UnauthorizedError} When user doesn't have access
 * 
 * @example
 * const user = await getUserData(123, { forceRefresh: true });
 * console.log(user.name);
 */
async function getUserData(userId, options = {}) {
  // Implementation
}
```

### README.md Structure

```markdown
# Project Name

Brief description

## Features
- Feature 1
- Feature 2

## Prerequisites
- Node.js 16+
- npm 8+

## Installation
\`\`\`bash
npm install
\`\`\`

## Usage
\`\`\`bash
npm start
\`\`\`

## Development
\`\`\`bash
npm run dev
\`\`\`

## Testing
\`\`\`bash
npm test
\`\`\`

## Deployment
Instructions for deployment

## Contributing
See CONTRIBUTING.md

## License
License information
```

### API Documentation

Use OpenAPI/Swagger for API documentation:

```yaml
openapi: 3.0.0
info:
  title: CoolPortals API
  version: 1.0.0
paths:
  /users:
    get:
      summary: Get all users
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/User'
```

## Best Practices

### Daily Development
- Start day with `git pull`
- Commit frequently with meaningful messages
- Push changes at end of day
- Keep feature branches up to date

### Communication
- Update task status regularly
- Ask questions early
- Document decisions
- Share knowledge with team

### Code Quality
- Review your own code before PR
- Write self-documenting code
- Add comments for complex logic
- Keep functions small and focused

### Time Management
- Break large tasks into smaller ones
- Set realistic estimates
- Don't hesitate to ask for help
- Take regular breaks

## Conclusion

Following this development workflow ensures consistent, high-quality software delivery across all CoolPortals projects. All team members are expected to follow these processes and contribute to continuous improvement.
