# Skeleton Loaders - Quick Reference

## Basic Usage

### Product Card Skeleton
```html
<article class="card h-100">
  <div class="skeleton-card-image"></div>
  <div class="skeleton-card-body">
    <div class="skeleton-card-title"></div>
    <div class="skeleton-card-subtitle"></div>
    <div class="skeleton-card-price"></div>
    <div class="skeleton-card-button"></div>
  </div>
</article>
```

### Loading Spinner
```html
<div class="spinner-primary"></div>
<!-- OR with text -->
<div style="text-align: center;">
  <div class="spinner-primary"></div>
  <p class="loading-text">Loading<span class="loading-dots"></span></p>
</div>
```

### Form Skeleton
```html
<div class="skeleton-form-group">
  <div class="skeleton-form-label"></div>
  <div class="skeleton-form-input"></div>
</div>
```

---

## CSS Classes Quick Lookup

### Skeleton Types
```
.skeleton              Shimmer animation (default)
.skeleton-pulse       Subtle opacity pulse
.skeleton-wave        Gradient wave effect
.skeleton-fade        Gentle fade animation
```

### Spinners
```
.spinner-primary      Purple spinner (default)
.spinner-lg           Large (60px)
.spinner-sm           Small (24px)
.spinner-success      Green
.spinner-danger       Red
.spinner-secondary    Gray
```

### Shapes
```
.skeleton-card        Full card container
.skeleton-text        Single text line
.skeleton-image       Wide image (16:9)
.skeleton-image-small Square image (1:1)
.skeleton-avatar      Circular (48px)
.skeleton-avatar-lg   Large circular (80px)
.skeleton-avatar-sm   Small circular (32px)
.skeleton-badge       Rounded rectangle
.skeleton-button      Button-sized box
```

---

## Animation Duration Reference

| Element | Animation | Duration | Easing |
|---------|-----------|----------|--------|
| Image | shimmer | 2.0s | N/A |
| Text | pulse | 1.5s | ease-in-out |
| Card | fade | 1.5s | ease-in-out |
| Wave | gradient-wave | 1.8s | ease-in-out |
| Spinner | spin | 0.8s | linear |

---

## Copy-Paste Snippets

### Snippet 1: Product Grid Skeleton (6 items)
```html
<div class="row g-4">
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
</div>
```

### Snippet 2: Full Page Loading Overlay
```html
<div class="loading-overlay">
  <div class="loading-content">
    <div class="spinner-primary" style="width: 60px; height: 60px;"></div>
    <div class="loading-text">Loading Content</div>
    <div class="loading-subtext">Please wait while we fetch the latest items</div>
  </div>
</div>
```

### Snippet 3: Loading Button
```html
<button class="btn btn-primary is-loading">
  Processing<span class="loading-dots"></span>
</button>
```

### Snippet 4: Text Content Skeleton
```html
<div class="skeleton-text"></div>
<div class="skeleton-text"></div>
<div class="skeleton-text" style="width: 80%;"></div>
```

### Snippet 5: User Avatar with Name
```html
<div style="display: flex; gap: 1rem;">
  <div class="skeleton-avatar-lg"></div>
  <div style="flex: 1;">
    <div class="skeleton-card-title" style="width: 60%;"></div>
    <div class="skeleton-text" style="width: 40%;"></div>
  </div>
</div>
```

### Snippet 6: Form Loading
```html
<form>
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
```

### Snippet 7: Image Grid
```html
<div class="row g-4">
  {% for i in "1234" %}
    <div class="col-md-6 col-lg-3">
      <div class="skeleton-image"></div>
    </div>
  {% endfor %}
</div>
```

### Snippet 8: Cart Item Loading
```html
<div style="display: flex; gap: 1rem; padding: 1rem 0; border-bottom: 1px solid var(--border);">
  <div class="skeleton-image-small"></div>
  <div style="flex: 1;">
    <div class="skeleton-text"></div>
    <div class="skeleton-text" style="width: 50%;"></div>
  </div>
  <div class="skeleton-card-price"></div>
</div>
```

### Snippet 9: Progress Bar
```html
<div class="progress-bar-indeterminate"></div>
```

### Snippet 10: Inline Spinner with Text
```html
<p>
  Searching for products
  <span class="spinner-sm" style="display: inline-block; vertical-align: middle;"></span>
</p>
```

---

## JavaScript Helpers

### Show/Hide Pattern
```javascript
function showLoaders() {
  document.querySelectorAll('[data-skeleton]').forEach(el => {
    el.style.display = 'block';
  });
  document.querySelectorAll('[data-content]').forEach(el => {
    el.style.display = 'none';
  });
}

function showContent() {
  document.querySelectorAll('[data-skeleton]').forEach(el => {
    el.classList.add('skeleton-fade-out');
    setTimeout(() => el.style.display = 'none', 300);
  });
  document.querySelectorAll('[data-content]').forEach(el => {
    el.style.display = 'block';
    el.classList.add('content-fade-in');
  });
}
```

### HTML Usage
```html
<!-- Skeleton -->
<div data-skeleton>
  <div class="skeleton-card"><!-- Content --></div>
</div>

<!-- Content -->
<div data-content style="display: none;">
  <div class="card"><!-- Real content --></div>
</div>

<!-- Call -->
<script>
  showLoaders(); // Initially show skeletons
  setTimeout(() => showContent(), 2000); // Show content after 2s
</script>
```

### Fetch with Loading States
```javascript
async function loadProducts() {
  showLoaders();
  
  try {
    const response = await fetch('/api/products');
    const products = await response.json();
    updateDOM(products);
    showContent();
  } catch (error) {
    console.error('Error:', error);
    showError();
  }
}
```

---

## Size Variants

### Spinners
```
.spinner-primary  40px (default)
.spinner-lg       60px (large)
.spinner-sm       24px (small)
```

### Avatars
```
.skeleton-avatar     48px (default)
.skeleton-avatar-lg  80px (large)
.skeleton-avatar-sm  32px (small)
```

### Custom Sizes
```html
<!-- Use inline styles -->
<div class="skeleton-card-image" style="height: 300px;"></div>
<div class="skeleton-text" style="width: 50%; height: 2rem;"></div>
<div class="spinner-primary" style="width: 80px; height: 80px;"></div>
```

---

## Animation Types

### 1. Shimmer (2s) - For Images
```html
<div class="skeleton-card-image"></div>
```
**Best for**: Product images, photo grids

### 2. Pulse (1.5s) - For Text
```html
<div class="skeleton-text"></div>
```
**Best for**: Text content, descriptions

### 3. Wave (1.8s) - For Emphasis
```html
<div class="skeleton-wave"></div>
```
**Best for**: Important elements, headers

### 4. Fade (1.5s) - For Subtle
```html
<div class="skeleton-fade"></div>
```
**Best for**: Minimalist design, subtle loading

---

## Common Patterns

### Pattern: Product Card
```html
<article class="card">
  <div class="skeleton-card-image"></div>
  <div class="skeleton-card-body">
    <div class="skeleton-card-title"></div>
    <div class="skeleton-card-subtitle"></div>
    <div class="skeleton-card-price"></div>
    <div class="skeleton-card-button"></div>
  </div>
</article>
```

### Pattern: Text Block
```html
<div class="skeleton-text"></div>
<div class="skeleton-text"></div>
<div class="skeleton-text" style="width: 75%;"></div>
```

### Pattern: List Item
```html
<div style="display: flex; gap: 1rem; margin-bottom: 1rem;">
  <div class="skeleton-avatar"></div>
  <div style="flex: 1;">
    <div class="skeleton-card-title"></div>
    <div class="skeleton-text"></div>
  </div>
</div>
```

### Pattern: Loading State
```html
<div style="text-align: center; padding: 2rem;">
  <div class="spinner-primary" style="margin: 0 auto 1rem;"></div>
  <p class="loading-text">Loading<span class="loading-dots"></span></p>
</div>
```

---

## Performance Tips

### ✅ Do
- Use 3-6 skeleton items max
- Replace within 1-3 seconds
- Fade out skeletons when content loads
- Use appropriate animation type
- Show message if loading > 3s

### ❌ Don't
- Show 20+ skeleton items (drains battery)
- Use same animation for everything
- Leave skeleton visible after 5+ seconds
- Animate everything with shimmer
- Forget accessibility (`prefers-reduced-motion`)

---

## Accessibility

### Respects Motion Preferences
Users with motion sensitivity see static placeholders.

```css
@media (prefers-reduced-motion: reduce) {
  .skeleton { animation: none; }
}
```

### Add ARIA Labels
```html
<div class="spinner-primary" 
     role="status" 
     aria-label="Loading products"></div>
```

### Use Color + Text
```html
<!-- ✅ Good -->
<div class="loading-text">Processing payment</div>

<!-- ❌ Bad - Color only -->
<div style="color: green;"></div>
```

---

## Browser Support

✅ Chrome 90+  
✅ Firefox 88+  
✅ Safari 14+  
✅ Edge 90+  
✅ Mobile browsers (all modern)

---

## Customization

### Change Colors
```html
<!-- Override theme color -->
<div class="skeleton-card" style="--primary: #e74c3c;">
  <!-- This skeleton will use red color -->
</div>
```

### Adjust Size
```html
<!-- Custom dimensions -->
<div class="skeleton-card-image" style="height: 200px;"></div>
<div class="skeleton-text" style="width: 60%;"></div>
```

### Custom Animation
```html
<!-- Use specific animation -->
<div class="skeleton-wave"></div>
<div class="skeleton-pulse"></div>
<div class="skeleton-fade"></div>
```

---

## Summary

**Total Classes**: 35+  
**Animation Types**: 4 (shimmer, pulse, wave, fade)  
**Spinner Variants**: 6 (default, lg, sm, success, danger, secondary)  
**Shape Variants**: 10+ (card, text, image, avatar, badge, button, etc.)  
**Performance**: GPU-accelerated, minimal impact  
**Accessibility**: WCAG 2.1 AAA  

Copy snippets and customize for your needs!

