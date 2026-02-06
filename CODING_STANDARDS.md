# CoolPortals Coding Standards

## Table of Contents

1. [General Principles](#general-principles)
2. [JavaScript/TypeScript Standards](#javascripttypescript-standards)
3. [HTML Standards](#html-standards)
4. [CSS/SCSS Standards](#cssscss-standards)
5. [Code Organization](#code-organization)
6. [Naming Conventions](#naming-conventions)
7. [Comments and Documentation](#comments-and-documentation)
8. [Error Handling](#error-handling)
9. [Testing Standards](#testing-standards)
10. [Security Best Practices](#security-best-practices)

## General Principles

### Code Quality
- Write clean, readable, and maintainable code
- Follow DRY (Don't Repeat Yourself) principle
- Keep functions small and focused on a single responsibility
- Use meaningful variable and function names
- Favor composition over inheritance

### Code Reviews
- All code must be reviewed before merging
- Use pull requests for all changes
- Address all review comments before merging

## JavaScript/TypeScript Standards

### Language Version
- Use ES6+ features for modern JavaScript
- TypeScript is preferred for new projects
- Target ES2020+ for compilation

### Variable Declarations
```javascript
// Use const by default
const MAX_USERS = 100;
const apiEndpoint = '/api/v1/users';

// Use let when reassignment is needed
let currentUser = null;

// Never use var
// ❌ var count = 0;
```

### Function Declarations
```javascript
// Prefer arrow functions for callbacks
const processData = (data) => {
  return data.map(item => item.value);
};

// Use async/await for asynchronous operations
async function fetchUserData(userId) {
  try {
    const response = await fetch(`/api/users/${userId}`);
    return await response.json();
  } catch (error) {
    console.error('Error fetching user data:', error);
    throw error;
  }
}
```

### Object and Array Handling
```javascript
// Use destructuring
const { id, name, email } = user;
const [first, second, ...rest] = items;

// Use spread operator
const newUser = { ...defaultUser, ...customSettings };
const allItems = [...oldItems, ...newItems];

// Use template literals
const greeting = `Hello, ${user.name}!`;
```

### TypeScript Specific
```typescript
// Define interfaces for data structures
interface User {
  id: number;
  name: string;
  email: string;
  role: 'admin' | 'user' | 'guest';
}

// Use type annotations
function getUserById(id: number): Promise<User> {
  return fetch(`/api/users/${id}`).then(res => res.json());
}

// Use enums for constants
enum UserRole {
  Admin = 'admin',
  User = 'user',
  Guest = 'guest'
}
```

## HTML Standards

### Document Structure
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CoolPortals - Page Title</title>
</head>
<body>
  <!-- Content -->
</body>
</html>
```

### Semantic HTML
- Use semantic elements: `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<footer>`
- Use appropriate heading hierarchy (h1-h6)
- Use lists (`<ul>`, `<ol>`) for collections of items
- Use `<button>` for clickable actions, `<a>` for navigation

### Accessibility
- Always include `alt` attributes for images
- Use ARIA labels when necessary
- Ensure proper color contrast
- Support keyboard navigation

```html
<button aria-label="Close dialog" class="close-btn">
  <span aria-hidden="true">&times;</span>
</button>

<img src="logo.png" alt="CoolPortals Logo">
```

## CSS/SCSS Standards

### Naming Conventions
- Use BEM (Block Element Modifier) methodology
- Use kebab-case for class names

```css
/* Block */
.user-card { }

/* Element */
.user-card__title { }
.user-card__description { }

/* Modifier */
.user-card--featured { }
.user-card--compact { }
```

### CSS Organization
```scss
// 1. Variables
$primary-color: #007bff;
$secondary-color: #6c757d;
$spacing-unit: 8px;

// 2. Mixins
@mixin flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

// 3. Base styles
.component {
  // Positioning
  position: relative;
  
  // Display & Box Model
  display: flex;
  width: 100%;
  padding: $spacing-unit * 2;
  margin: $spacing-unit;
  
  // Typography
  font-size: 16px;
  line-height: 1.5;
  
  // Visual
  background-color: $primary-color;
  border: 1px solid transparent;
  
  // Misc
  cursor: pointer;
}
```

### Responsive Design
```css
/* Mobile first approach */
.container {
  width: 100%;
  padding: 16px;
}

@media (min-width: 768px) {
  .container {
    width: 750px;
    padding: 24px;
  }
}

@media (min-width: 1200px) {
  .container {
    width: 1140px;
  }
}
```

## Code Organization

### Project Structure
```
coolportals-app/
├── src/
│   ├── assets/
│   │   ├── images/
│   │   ├── fonts/
│   │   └── styles/
│   ├── components/
│   │   ├── common/
│   │   └── features/
│   ├── services/
│   ├── utils/
│   ├── types/
│   ├── constants/
│   └── index.js
├── tests/
├── docs/
└── package.json
```

### Component Organization
```javascript
// ComponentName.js
import React from 'react';
import './ComponentName.scss';

// Constants
const DEFAULT_LIMIT = 10;

// Helper functions
const formatData = (data) => { /* ... */ };

// Component
export const ComponentName = ({ prop1, prop2 }) => {
  // Hooks
  const [state, setState] = useState(null);
  
  // Effects
  useEffect(() => {
    // Effect logic
  }, []);
  
  // Handlers
  const handleClick = () => {
    // Handler logic
  };
  
  // Render
  return (
    <div className="component-name">
      {/* JSX */}
    </div>
  );
};

export default ComponentName;
```

## Naming Conventions

### Files and Directories
- Use PascalCase for component files: `UserProfile.js`, `NavigationBar.js`
- Use camelCase for utility files: `apiHelper.js`, `dateFormatter.js`
- Use lowercase with hyphens for CSS files: `user-profile.css`

### Variables and Functions
```javascript
// Constants: UPPER_SNAKE_CASE
const API_BASE_URL = 'https://api.coolportals.com';
const MAX_RETRY_ATTEMPTS = 3;

// Variables: camelCase
const userName = 'John Doe';
const isAuthenticated = true;

// Functions: camelCase, verb-noun pattern
function getUserData() { }
function validateEmail() { }
function handleSubmit() { }

// Classes: PascalCase
class UserManager { }
class DataService { }

// Boolean variables: is/has/should prefix
const isLoading = false;
const hasPermission = true;
const shouldUpdate = false;
```

## Comments and Documentation

### JSDoc Comments
```javascript
/**
 * Fetches user data from the API
 * @param {number} userId - The unique identifier of the user
 * @param {Object} options - Optional parameters
 * @param {boolean} options.includeProfile - Whether to include profile data
 * @returns {Promise<User>} The user object
 * @throws {Error} When the user is not found
 */
async function fetchUser(userId, options = {}) {
  // Implementation
}
```

### Inline Comments
```javascript
// Good: Explain why, not what
// Using setTimeout to debounce rapid clicks
setTimeout(handleClick, 300);

// Bad: Obvious comment
// Increment counter by 1
counter++;
```

## Error Handling

### Try-Catch Blocks
```javascript
async function saveUserData(userData) {
  try {
    const response = await fetch('/api/users', {
      method: 'POST',
      body: JSON.stringify(userData)
    });
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    
    return await response.json();
  } catch (error) {
    console.error('Failed to save user data:', error);
    // Handle error appropriately
    throw error;
  }
}
```

### Error Messages
- Provide clear, actionable error messages
- Log errors with sufficient context
- Never expose sensitive information in error messages

## Testing Standards

### Unit Tests
```javascript
describe('UserService', () => {
  describe('getUserById', () => {
    it('should return user data when user exists', async () => {
      const userId = 123;
      const expectedUser = { id: 123, name: 'John Doe' };
      
      const result = await getUserById(userId);
      
      expect(result).toEqual(expectedUser);
    });
    
    it('should throw error when user not found', async () => {
      const userId = 999;
      
      await expect(getUserById(userId)).rejects.toThrow('User not found');
    });
  });
});
```

### Test Coverage
- Aim for at least 80% code coverage
- Test critical paths and edge cases
- Mock external dependencies

## Security Best Practices

### Input Validation
```javascript
// Validate and sanitize user input
function sanitizeInput(input) {
  return input.trim().replace(/[<>]/g, '');
}

// Validate email format
function isValidEmail(email) {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
}
```

### Authentication and Authorization
- Never store passwords in plain text
- Use HTTPS for all API communications
- Implement proper session management
- Use JWT tokens with appropriate expiration

### XSS Prevention
```javascript
// Use textContent instead of innerHTML when possible
element.textContent = userInput;

// Sanitize HTML if innerHTML is necessary
import DOMPurify from 'dompurify';
element.innerHTML = DOMPurify.sanitize(userInput);
```

### CSRF Protection
- Use CSRF tokens for state-changing operations
- Validate origin headers
- Use SameSite cookie attribute

## Version Control

### Commit Messages
```
feat: Add user authentication feature
fix: Resolve navigation menu overflow issue
docs: Update API documentation
refactor: Simplify data processing logic
test: Add unit tests for UserService
```

### Branch Naming
- `feature/feature-name` for new features
- `fix/bug-description` for bug fixes
- `hotfix/critical-issue` for production hotfixes
- `refactor/component-name` for refactoring

## Performance Guidelines

- Lazy load components and images
- Minimize bundle size
- Use code splitting
- Implement caching strategies
- Optimize images and assets
- Debounce/throttle expensive operations

## Conclusion

Following these coding standards ensures consistency across all CoolPortals web applications. All developers must adhere to these guidelines and stay updated with any changes to the standards.
