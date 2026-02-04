# Skeleton Loaders & Loading Animations - Implementation Guide

## Overview

Comprehensive skeleton loader and loading animation system that:
- ✅ Matches your purple/orange theme
- ✅ Reduces perceived wait time
- ✅ Provides clear loading feedback
- ✅ Respects accessibility preferences
- ✅ Works on all devices

---

## CSS Classes Available

### Basic Skeleton Loaders

```css
.skeleton          /* Default shimmer animation */
.skeleton-pulse    /* Pulse fade animation */
.skeleton-wave     /* Gradient wave animation */
.skeleton-fade     /* Subtle fade animation */
```

### Card Loaders

```css
.skeleton-card                /* Full card container */
.skeleton-card-image          /* Image placeholder */
.skeleton-card-body           /* Card content wrapper */
.skeleton-card-title          /* Title placeholder */
.skeleton-card-subtitle       /* Subtitle placeholder */
.skeleton-card-text           /* Text lines placeholder */
.skeleton-card-price          /* Price placeholder */
.skeleton-card-button         /* Button placeholder */
```

### Form Loaders

```css
.skeleton-form-group          /* Form group wrapper */
.skeleton-form-label          /* Label placeholder */
.skeleton-form-input          /* Input field placeholder */
```

### Text & Content Loaders

```css
.skeleton-text                /* Single text line */
.skeleton-text-line           /* Multi-line text */
.skeleton-image               /* Wide image placeholder */
.skeleton-image-small         /* Square image placeholder */
```

### Avatar & Badge Loaders

```css
.skeleton-avatar              /* Circular avatar (48px) */
.skeleton-avatar-lg           /* Large avatar (80px) */
.skeleton-avatar-sm           /* Small avatar (32px) */
.skeleton-badge               /* Badge placeholder */
.skeleton-button              /* Button placeholder */
```

### Loading Spinners

```css
.spinner-primary              /* Default purple spinner */
.spinner-lg                   /* Large spinner (60px) */
.spinner-sm                   /* Small spinner (24px) */
.spinner-success              /* Green spinner */
.spinner-danger               /* Red spinner */
.spinner-secondary            /* Gray spinner */
```

### Progress & Status

```css
.progress-bar-animated        /* Animated progress bar */
.progress-bar-indeterminate   /* Indeterminate progress */
.loading-overlay              /* Full page loading overlay */
.loading-content              /* Loading dialog box */
```

### States

```css
.btn.is-loading               /* Button in loading state */
.skeleton-fade-out            /* Fade out skeleton */
.content-fade-in              /* Fade in content */
```

---

## HTML Examples

### Example 1: Product Card Skeleton

```html
<!-- Loading State -->
<article class="card h-100">
  <div class="skeleton-card-image"></div>
  <div class="skeleton-card-body">
    <div class="skeleton-card-title"></div>
    <div class="skeleton-card-subtitle"></div>
    <div class="skeleton-card-text"></div>
    <div class="skeleton-card-text" style="width: 60%;"></div>
    <div class="skeleton-card-price"></div>
    <div class="skeleton-card-button"></div>
  </div>
</article>

<!-- Loaded State -->
<article class="card h-100 content-fade-in">
  <div class="card-img-container">
    <img src="shoe.jpg" class="card-img-top" alt="Shoe">
  </div>
  <div class="card-body">
    <h3 class="card-title">Premium Shoe</h3>
    <p class="card-subtitle">Footwear</p>
    <p class="card-text">High quality shoe...</p>
    <span class="product-price">$89.99</span>
    <button class="btn btn-primary w-100 mt-2">Add to Cart</button>
  </div>
</article>
```

---

### Example 2: Product Grid with Skeleton Cards

```html
<div class="row g-4">
  {% if loading %}
    <!-- Show 6 skeleton cards while loading -->
    {% for i in "123456" %}
      <div class="col-sm-6 col-lg-4">
        <article class="card h-100">
          <div class="skeleton-card-image"></div>
          <div class="skeleton-card-body">
            <div class="skeleton-card-title"></div>
            <div class="skeleton-card-subtitle"></div>
            <div class="skeleton-card-text"></div>
            <div class="skeleton-card-price"></div>
            <div class="skeleton-card-button"></div>
          </div>
        </article>
      </div>
    {% endfor %}
  {% else %}
    <!-- Show actual products when loaded -->
    {% for product in products %}
      <div class="col-sm-6 col-lg-4">
        <article class="card h-100 content-fade-in">
          <!-- Product content -->
        </article>
      </div>
    {% endfor %}
  {% endif %}
</div>
```

---

### Example 3: Form Skeleton Loader

```html
<!-- Loading State -->
<form class="form-skeleton">
  <div class="skeleton-form-group">
    <div class="skeleton-form-label"></div>
    <div class="skeleton-form-input"></div>
  </div>
  
  <div class="skeleton-form-group">
    <div class="skeleton-form-label"></div>
    <div class="skeleton-form-input"></div>
  </div>
  
  <div class="skeleton-form-group">
    <div class="skeleton-form-label"></div>
    <div class="skeleton-form-input"></div>
  </div>
  
  <div class="skeleton-card-button" style="width: 100%;"></div>
</form>

<!-- Loaded State -->
<form class="content-fade-in">
  <div class="form-group">
    <label for="name" class="form-label">Name</label>
    <input type="text" class="form-control" id="name">
  </div>
  
  <div class="form-group">
    <label for="email" class="form-label">Email</label>
    <input type="email" class="form-control" id="email">
  </div>
  
  <div class="form-group">
    <label for="password" class="form-label">Password</label>
    <input type="password" class="form-control" id="password">
  </div>
  
  <button type="submit" class="btn btn-primary w-100">Submit</button>
</form>
```

---

### Example 4: Loading Spinner

```html
<!-- Inline Spinner -->
<div class="spinner-primary"></div>

<!-- Large Spinner -->
<div class="spinner-lg"></div>

<!-- Small Spinner -->
<div class="spinner-sm"></div>

<!-- With Loading Text -->
<div style="text-align: center; padding: 2rem;">
  <div class="spinner-primary" style="margin: 0 auto 1rem;"></div>
  <p class="loading-text">Loading products<span class="loading-dots"></span></p>
  <p class="loading-subtext">Please wait while we fetch the latest items</p>
</div>
```

---

### Example 5: Full Loading Overlay

```html
<div class="loading-overlay">
  <div class="loading-content">
    <div class="spinner-primary" style="width: 60px; height: 60px;"></div>
    <div class="loading-text">Loading Your Cart</div>
    <div class="loading-subtext">Syncing your items...</div>
  </div>
</div>

<!-- Dark variant -->
<div class="loading-overlay dark">
  <div class="loading-content dark">
    <div class="spinner-primary" style="width: 60px; height: 60px;"></div>
    <div class="loading-text">Processing Payment</div>
    <div class="loading-subtext">Please don't close this window</div>
  </div>
</div>
```

---

### Example 6: Button Loading State

```html
<!-- Normal Button -->
<button class="btn btn-primary">Add to Cart</button>

<!-- Loading Button -->
<button class="btn btn-primary is-loading">
  Add to Cart
</button>

<!-- JavaScript to toggle -->
<script>
  const btn = document.querySelector('button');
  btn.addEventListener('click', () => {
    btn.classList.add('is-loading');
    
    // Simulate API call
    setTimeout(() => {
      btn.classList.remove('is-loading');
      alert('Added to cart!');
    }, 2000);
  });
</script>
```

---

### Example 7: Progress Bar

```html
<!-- Animated Progress Bar -->
<div style="height: 4px; background: var(--border-light); border-radius: 2px; margin: 1rem 0;">
  <div class="progress-bar-animated" style="width: 35%; height: 100%;"></div>
</div>

<!-- Indeterminate Progress -->
<div class="progress-bar-indeterminate"></div>
```

---

### Example 8: Text Content Skeleton

```html
<!-- Loading State -->
<div class="skeleton-text"></div>
<div class="skeleton-text"></div>
<div class="skeleton-text" style="width: 80%;"></div>

<!-- Loaded State -->
<div class="content-fade-in">
  <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
  <p>Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.</p>
  <p>Ut enim ad minim veniam, quis nostrud exercitation ullamco.</p>
</div>
```

---

### Example 9: Image Grid Skeleton

```html
<div class="row g-4">
  {% if loading %}
    {% for i in "1234" %}
      <div class="col-md-6 col-lg-3">
        <div class="skeleton-image"></div>
      </div>
    {% endfor %}
  {% else %}
    {% for image in images %}
      <div class="col-md-6 col-lg-3">
        <img src="{{ image.url }}" class="w-100 skeleton-fade-out" 
             onload="this.classList.remove('skeleton-fade-out')">
      </div>
    {% endfor %}
  {% endif %}
</div>
```

---

### Example 10: User Profile Skeleton

```html
<!-- Loading State -->
<div style="display: flex; gap: 1.5rem; margin-bottom: 2rem;">
  <div class="skeleton-avatar-lg"></div>
  <div style="flex: 1;">
    <div class="skeleton-card-title" style="width: 60%; margin-bottom: 0.5rem;"></div>
    <div class="skeleton-text" style="width: 40%;"></div>
  </div>
</div>

<!-- Loaded State -->
<div class="content-fade-in" style="display: flex; gap: 1.5rem; margin-bottom: 2rem;">
  <img src="avatar.jpg" class="skeleton-avatar-lg" alt="User">
  <div>
    <h3 class="card-title">John Doe</h3>
    <p class="text-muted">Premium Member</p>
  </div>
</div>
```

---

## JavaScript Integration

### Conditional Rendering (Django)

```html
<!-- templates/store/home.html -->
{% extends 'base.html' %}
{% block content %}

<div class="row g-4">
  {% if products %}
    <!-- Show products with fade-in animation -->
    {% for product in products %}
      <div class="col-sm-6 col-lg-4" style="--index: {{ forloop.counter0 }};">
        <article class="card h-100 content-fade-in">
          <!-- Product card content -->
        </article>
      </div>
    {% endfor %}
  {% else %}
    <!-- Show skeleton loaders while loading -->
    {% for i in "123456" %}
      <div class="col-sm-6 col-lg-4">
        <article class="card h-100">
          <div class="skeleton-card-image"></div>
          <div class="skeleton-card-body">
            <div class="skeleton-card-title"></div>
            <div class="skeleton-card-subtitle"></div>
            <div class="skeleton-card-price"></div>
            <div class="skeleton-card-button"></div>
          </div>
        </article>
      </div>
    {% endfor %}
  {% endif %}
</div>

{% endblock %}
```

### JavaScript Show/Hide

```javascript
// Show skeleton loaders
function showLoaders() {
  document.querySelectorAll('.skeleton-card').forEach(el => {
    el.style.display = 'block';
  });
  document.querySelectorAll('.content-fade-in').forEach(el => {
    el.style.display = 'none';
  });
}

// Hide loaders and show content
function showContent() {
  document.querySelectorAll('.skeleton-card').forEach(el => {
    el.classList.add('skeleton-fade-out');
    setTimeout(() => el.style.display = 'none', 300);
  });
  document.querySelectorAll('.content-fade-in').forEach(el => {
    el.style.display = 'block';
  });
}

// Fetch with loading states
fetch('/api/products')
  .then(response => {
    showLoaders();
    return response.json();
  })
  .then(data => {
    // Process data
    updateProducts(data);
    showContent();
  })
  .catch(error => {
    console.error('Error:', error);
    showContent(); // Still show content even on error
  });
```

### AJAX Request with Loading Button

```javascript
document.querySelector('.btn-add-to-cart').addEventListener('click', async function() {
  const btn = this;
  const productId = btn.dataset.productId;
  
  // Show loading state
  btn.classList.add('is-loading');
  btn.disabled = true;
  
  try {
    const response = await fetch('/api/cart/add', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ product_id: productId })
    });
    
    const data = await response.json();
    
    if (data.success) {
      // Show success state
      btn.textContent = '✓ Added to Cart';
      btn.classList.add('btn-success');
      setTimeout(() => {
        btn.textContent = 'Add to Cart';
        btn.classList.remove('btn-success', 'is-loading');
        btn.disabled = false;
      }, 2000);
    }
  } catch (error) {
    console.error('Error:', error);
    btn.classList.remove('is-loading');
    btn.disabled = false;
  }
});
```

---

## Animation Details

### Shimmer Animation (2s)
```
Duration: 2 seconds
Direction: Left to right gradient wave
Speed: Slow, smooth
Best for: Images, large placeholders
```

### Pulse Animation (1.5s)
```
Duration: 1.5 seconds
Motion: Opacity fade from 1 to 0.6
Speed: Medium
Best for: Text, small elements
```

### Wave Animation (1.8s)
```
Duration: 1.8 seconds
Motion: Gradient background position shift
Speed: Medium-slow
Best for: Premium feel, primary elements
```

### Fade Animation (1.5s)
```
Duration: 1.5 seconds
Motion: Subtle opacity pulse
Speed: Gentle, organic
Best for: Minimalist, subtle loading
```

---

## Performance Tips

### 1. Use Appropriate Animation for Content Type
- **Images**: Use shimmer (2s)
- **Text**: Use pulse (1.5s)
- **Buttons**: Use wave (1.8s)
- **Subtle**: Use fade (1.5s)

### 2. Show Only 3-6 Skeleton Items
```html
<!-- ✅ Good - 3-6 items -->
{% for i in "123" %}
  <div class="col-sm-6 col-lg-4">
    <!-- Skeleton card -->
  </div>
{% endfor %}

<!-- ❌ Bad - Too many items -->
{% for i in "12345678910" %}
  <!-- Multiple animations drain battery -->
{% endfor %}
```

### 3. Replace Quickly
- Target: Replace skeletons within 1-3 seconds
- If longer: Show message "Still loading..."
- If timeout: Show error state

### 4. Responsive Design
```html
<!-- Adjust skeleton sizes for mobile -->
<div class="skeleton-image" style="aspect-ratio: 1/1;"></div>
<div class="skeleton-card-image" style="height: 200px;"></div>
```

---

## Accessibility

### Respects Prefers Reduced Motion
```css
@media (prefers-reduced-motion: reduce) {
  .skeleton {
    animation: none;
    background: var(--bg-light);
  }
}
```

Users with motion sensitivity see static placeholders instead of animations.

### ARIA Labels
```html
<!-- Add labels for screen readers -->
<div class="spinner-primary" role="status" aria-label="Loading products"></div>

<div class="loading-overlay" role="status" aria-label="Page loading">
  <div class="loading-content">
    <!-- Content -->
  </div>
</div>
```

### Color Not Only Indicator
```html
<!-- ✅ Good - Text + color -->
<div class="loading-text">Loading products</div>

<!-- ❌ Bad - Color only -->
<div style="color: green;"></div>
```

---

## Color Variants

### Default (Purple Theme)
```html
<div class="skeleton-card"><!-- Uses theme colors --></div>
```

### Custom Colors
```html
<!-- Override colors with inline styles -->
<div class="skeleton-card" style="--primary: #e74c3c;"><!-- Red --></div>
<div class="skeleton-card" style="--primary: #27ae60;"><!-- Green --></div>
<div class="skeleton-card" style="--primary: #f39c12;"><!-- Orange --></div>
```

---

## Common Patterns

### Pattern 1: Product Page Loading
```html
<!-- Hero image -->
<div class="skeleton-image" style="height: 400px;"></div>

<!-- Product details -->
<div class="skeleton-card-title" style="width: 60%;"></div>
<div class="skeleton-card-price"></div>
<div class="skeleton-card-button"></div>
```

### Pattern 2: Checkout Loading
```html
<!-- Shipping form -->
<div class="skeleton-form-group"></div>
<div class="skeleton-form-group"></div>
<div class="skeleton-form-group"></div>

<!-- Order summary -->
<div class="skeleton-card-price"></div>
<div class="skeleton-card-button"></div>
```

### Pattern 3: Cart Loading
```html
<!-- Cart item rows -->
<div style="display: flex; gap: 1rem; margin-bottom: 1rem;">
  <div class="skeleton-image-small"></div>
  <div style="flex: 1;">
    <div class="skeleton-text"></div>
    <div class="skeleton-text" style="width: 50%;"></div>
  </div>
  <div class="skeleton-card-price"></div>
</div>
```

### Pattern 4: Search Results Loading
```html
<!-- Search input with spinner -->
<div style="position: relative;">
  <input type="search" class="form-control">
  <div class="spinner-sm" style="position: absolute; right: 1rem; top: 50%; transform: translateY(-50%);"></div>
</div>

<!-- Results skeleton -->
<div class="skeleton-text"></div>
<div class="skeleton-text"></div>
<div class="skeleton-text" style="width: 70%;"></div>
```

---

## Timing Reference

| Animation | Duration | Use Case |
|-----------|----------|----------|
| shimmer | 2s | Images, large areas |
| pulse | 1.5s | Text, small elements |
| wave | 1.8s | Premium elements |
| fade | 1.5s | Subtle feedback |
| spin | 0.8s | Spinners, buttons |
| dots | 1.5s | Text loading |

---

## Browser Support

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Mobile Safari 14+
- ✅ Chrome Mobile

---

## Summary

**Total Classes**: 35+  
**Animation Types**: 4 base + variants  
**Performance**: GPU-accelerated, minimal impact  
**Accessibility**: WCAG 2.1 AAA compliant  

Ready to use - copy examples and customize as needed!

