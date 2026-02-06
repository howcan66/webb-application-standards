# CoolPortals Design Style Guide

## Table of Contents

1. [Brand Identity](#brand-identity)
2. [Color Palette](#color-palette)
3. [Typography](#typography)
4. [Layout and Grid System](#layout-and-grid-system)
5. [Components](#components)
6. [Icons and Imagery](#icons-and-imagery)
7. [Spacing and Sizing](#spacing-and-sizing)
8. [Responsive Design](#responsive-design)
9. [Animation and Transitions](#animation-and-transitions)
10. [Accessibility](#accessibility)

## Brand Identity

### Logo Usage
- Always maintain clear space around the logo (minimum 20px)
- Never distort, rotate, or modify the logo
- Use the primary logo on light backgrounds
- Use the inverted logo on dark backgrounds
- Minimum size: 120px width for digital, 1 inch for print

### Brand Voice
- Professional yet approachable
- Clear and concise
- User-focused
- Innovative and forward-thinking

## Color Palette

### Primary Colors

```css
/* Primary Blue - Main brand color */
--color-primary: #007bff;
--color-primary-light: #4da3ff;
--color-primary-dark: #0056b3;

/* Secondary Gray - Supporting color */
--color-secondary: #6c757d;
--color-secondary-light: #adb5bd;
--color-secondary-dark: #495057;
```

### Semantic Colors

```css
/* Success - Positive actions and confirmations */
--color-success: #28a745;
--color-success-light: #5cb85c;
--color-success-dark: #1e7e34;

/* Warning - Cautions and alerts */
--color-warning: #ffc107;
--color-warning-light: #ffcd39;
--color-warning-dark: #e0a800;

/* Danger - Errors and destructive actions */
--color-danger: #dc3545;
--color-danger-light: #e4606d;
--color-danger-dark: #bd2130;

/* Info - Informational messages */
--color-info: #17a2b8;
--color-info-light: #58c4d4;
--color-info-dark: #117a8b;
```

### Neutral Colors

```css
/* Grayscale */
--color-black: #000000;
--color-gray-900: #212529;
--color-gray-800: #343a40;
--color-gray-700: #495057;
--color-gray-600: #6c757d;
--color-gray-500: #adb5bd;
--color-gray-400: #ced4da;
--color-gray-300: #dee2e6;
--color-gray-200: #e9ecef;
--color-gray-100: #f8f9fa;
--color-white: #ffffff;
```

### Color Usage Guidelines

- **Primary Blue**: Main actions, links, primary buttons
- **Secondary Gray**: Secondary actions, disabled states
- **Success Green**: Confirmations, success messages, completed states
- **Warning Yellow**: Warnings, pending states
- **Danger Red**: Errors, delete actions, critical alerts
- **Info Cyan**: Tips, informational messages

## Typography

### Font Families

```css
/* Primary Font - For headings and body text */
--font-primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', 
                'Roboto', 'Oxygen', 'Ubuntu', 'Cantarell', sans-serif;

/* Monospace Font - For code and technical content */
--font-mono: 'Fira Code', 'Consolas', 'Monaco', 'Courier New', monospace;
```

### Font Sizes

```css
/* Heading Sizes */
--font-size-h1: 2.5rem;    /* 40px */
--font-size-h2: 2rem;      /* 32px */
--font-size-h3: 1.75rem;   /* 28px */
--font-size-h4: 1.5rem;    /* 24px */
--font-size-h5: 1.25rem;   /* 20px */
--font-size-h6: 1rem;      /* 16px */

/* Body Sizes */
--font-size-base: 1rem;       /* 16px - Default */
--font-size-lg: 1.125rem;     /* 18px */
--font-size-sm: 0.875rem;     /* 14px */
--font-size-xs: 0.75rem;      /* 12px */
```

### Font Weights

```css
--font-weight-light: 300;
--font-weight-normal: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
```

### Line Heights

```css
--line-height-tight: 1.2;
--line-height-normal: 1.5;
--line-height-relaxed: 1.75;
--line-height-loose: 2;
```

### Typography Examples

```html
<h1 class="heading-1">Main Heading</h1>
<h2 class="heading-2">Section Heading</h2>
<p class="text-body">Regular body text for content.</p>
<p class="text-small">Small text for captions and notes.</p>
<code class="text-code">Code snippet</code>
```

## Layout and Grid System

### Container Widths

```css
/* Fluid container - Full width with padding */
.container-fluid {
  width: 100%;
  padding-left: 15px;
  padding-right: 15px;
}

/* Fixed width containers */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 15px;
}

.container-sm { max-width: 540px; }
.container-md { max-width: 720px; }
.container-lg { max-width: 960px; }
.container-xl { max-width: 1140px; }
```

### Grid System

12-column flexible grid system based on flexbox:

```html
<div class="row">
  <div class="col-12 col-md-6 col-lg-4">Column 1</div>
  <div class="col-12 col-md-6 col-lg-4">Column 2</div>
  <div class="col-12 col-md-12 col-lg-4">Column 3</div>
</div>
```

### Breakpoints

```css
/* Mobile First Breakpoints */
--breakpoint-xs: 0;
--breakpoint-sm: 576px;   /* Small devices (landscape phones) */
--breakpoint-md: 768px;   /* Medium devices (tablets) */
--breakpoint-lg: 992px;   /* Large devices (desktops) */
--breakpoint-xl: 1200px;  /* Extra large devices (large desktops) */
--breakpoint-xxl: 1400px; /* Extra extra large devices */
```

## Components

### Buttons

```html
<!-- Primary Button -->
<button class="btn btn-primary">Primary Action</button>

<!-- Secondary Button -->
<button class="btn btn-secondary">Secondary Action</button>

<!-- Outline Button -->
<button class="btn btn-outline-primary">Outline</button>

<!-- Button Sizes -->
<button class="btn btn-primary btn-sm">Small</button>
<button class="btn btn-primary">Regular</button>
<button class="btn btn-primary btn-lg">Large</button>
```

**Button Styles:**
```css
.btn {
  padding: 10px 20px;
  font-size: 16px;
  font-weight: 500;
  border-radius: 4px;
  border: none;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-primary {
  background-color: var(--color-primary);
  color: white;
}

.btn-primary:hover {
  background-color: var(--color-primary-dark);
  transform: translateY(-1px);
  box-shadow: 0 4px 8px rgba(0, 123, 255, 0.3);
}
```

### Forms

```html
<form class="form">
  <div class="form-group">
    <label for="email" class="form-label">Email Address</label>
    <input type="email" id="email" class="form-input" placeholder="Enter email">
    <span class="form-help">We'll never share your email.</span>
  </div>
  
  <div class="form-group">
    <label for="password" class="form-label">Password</label>
    <input type="password" id="password" class="form-input">
  </div>
  
  <button type="submit" class="btn btn-primary">Submit</button>
</form>
```

### Cards

```html
<div class="card">
  <div class="card-header">
    <h3 class="card-title">Card Title</h3>
  </div>
  <div class="card-body">
    <p class="card-text">Card content goes here.</p>
  </div>
  <div class="card-footer">
    <button class="btn btn-primary">Action</button>
  </div>
</div>
```

**Card Styles:**
```css
.card {
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

.card-header {
  padding: 16px 20px;
  border-bottom: 1px solid var(--color-gray-300);
}

.card-body {
  padding: 20px;
}

.card-footer {
  padding: 16px 20px;
  background-color: var(--color-gray-100);
}
```

### Navigation

```html
<nav class="navbar">
  <div class="navbar-brand">
    <img src="logo.png" alt="CoolPortals" class="navbar-logo">
  </div>
  <ul class="navbar-nav">
    <li class="nav-item"><a href="#" class="nav-link active">Home</a></li>
    <li class="nav-item"><a href="#" class="nav-link">Features</a></li>
    <li class="nav-item"><a href="#" class="nav-link">About</a></li>
  </ul>
</nav>
```

### Modals

```html
<div class="modal">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h3 class="modal-title">Modal Title</h3>
        <button class="modal-close">&times;</button>
      </div>
      <div class="modal-body">
        <p>Modal content goes here.</p>
      </div>
      <div class="modal-footer">
        <button class="btn btn-secondary">Cancel</button>
        <button class="btn btn-primary">Confirm</button>
      </div>
    </div>
  </div>
</div>
```

### Alerts

```html
<div class="alert alert-success">
  <strong>Success!</strong> Your action was completed.
</div>

<div class="alert alert-warning">
  <strong>Warning!</strong> Please review this information.
</div>

<div class="alert alert-danger">
  <strong>Error!</strong> Something went wrong.
</div>
```

## Icons and Imagery

### Icon Guidelines
- Use consistent icon library (Font Awesome, Material Icons, or custom set)
- Icon sizes: 16px, 20px, 24px, 32px, 48px
- Maintain consistent line weights
- Use outlined icons for inactive states, filled for active states

### Image Guidelines
- Use WebP format when possible, with fallbacks
- Optimize images for web (compress without quality loss)
- Use appropriate image dimensions (no larger than needed)
- Provide alt text for all images
- Use lazy loading for images below the fold

### Image Ratios
- Thumbnail: 1:1 (square)
- Card image: 16:9 (landscape)
- Hero image: 21:9 (ultra-wide)
- Portrait: 3:4

## Spacing and Sizing

### Spacing Scale

```css
/* Based on 8px base unit */
--spacing-xs: 4px;    /* 0.5 unit */
--spacing-sm: 8px;    /* 1 unit */
--spacing-md: 16px;   /* 2 units */
--spacing-lg: 24px;   /* 3 units */
--spacing-xl: 32px;   /* 4 units */
--spacing-xxl: 48px;  /* 6 units */
--spacing-xxxl: 64px; /* 8 units */
```

### Utility Classes

```css
/* Margin utilities */
.m-0 { margin: 0; }
.m-1 { margin: 8px; }
.m-2 { margin: 16px; }
.m-3 { margin: 24px; }
.m-4 { margin: 32px; }

/* Padding utilities */
.p-0 { padding: 0; }
.p-1 { padding: 8px; }
.p-2 { padding: 16px; }
.p-3 { padding: 24px; }
.p-4 { padding: 32px; }
```

### Border Radius

```css
--radius-sm: 2px;
--radius-md: 4px;
--radius-lg: 8px;
--radius-xl: 12px;
--radius-full: 9999px; /* Fully rounded */
```

## Responsive Design

### Mobile-First Approach
Design for mobile first, then enhance for larger screens.

### Touch Targets
- Minimum touch target size: 44x44px
- Adequate spacing between interactive elements (8px minimum)

### Responsive Typography

```css
/* Fluid typography */
h1 {
  font-size: clamp(2rem, 5vw, 2.5rem);
}

h2 {
  font-size: clamp(1.5rem, 4vw, 2rem);
}

body {
  font-size: clamp(0.875rem, 2vw, 1rem);
}
```

## Animation and Transitions

### Timing Functions

```css
--ease-in: cubic-bezier(0.4, 0, 1, 1);
--ease-out: cubic-bezier(0, 0, 0.2, 1);
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
```

### Transition Durations

```css
--duration-fast: 150ms;
--duration-normal: 300ms;
--duration-slow: 500ms;
```

### Common Transitions

```css
/* Button hover */
.btn {
  transition: all 300ms ease-in-out;
}

/* Fade in */
.fade-in {
  animation: fadeIn 300ms ease-in;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

/* Slide down */
.slide-down {
  animation: slideDown 300ms ease-out;
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

### Animation Guidelines
- Keep animations subtle and purposeful
- Duration should be 300ms or less for most UI animations
- Use `prefers-reduced-motion` media query for accessibility
- Avoid animating layout properties (use transform instead)

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

## Accessibility

### WCAG 2.1 Compliance
All designs must meet WCAG 2.1 Level AA standards minimum.

### Color Contrast
- Normal text (< 18pt): Minimum 4.5:1 contrast ratio
- Large text (≥ 18pt): Minimum 3:1 contrast ratio
- UI components: Minimum 3:1 contrast ratio

### Focus States
```css
/* Visible focus indicator */
:focus {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

/* Custom focus styles */
.btn:focus {
  box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.25);
}
```

### Accessible Forms
- Label all form inputs
- Provide clear error messages
- Use appropriate input types
- Include helpful placeholder text

### Screen Reader Support
- Use semantic HTML
- Provide ARIA labels when needed
- Hide decorative elements from screen readers
- Ensure logical tab order

## Design Tokens

All design values should be stored as CSS custom properties (variables):

```css
:root {
  /* Colors */
  --color-primary: #007bff;
  
  /* Typography */
  --font-primary: 'Inter', sans-serif;
  --font-size-base: 1rem;
  
  /* Spacing */
  --spacing-md: 16px;
  
  /* Borders */
  --radius-md: 4px;
  
  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
}
```

## Conclusion

This design style guide ensures visual consistency across all CoolPortals web applications. All designers and developers must follow these guidelines to maintain a cohesive user experience. Regular updates will be made to keep the guide current with design trends and user needs.
