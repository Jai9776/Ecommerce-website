# Animations Quick Reference

## Keyframe Animations at a Glance

| Animation | Duration | Use Case | Easing |
|-----------|----------|----------|--------|
| `fadeIn` | 0.6s | Page load, body entrance | ease-out |
| `slideUp` | 0.4-0.5s | Badges, tooltips, components | ease-out |
| `slideUpStagger` | 0.5s | Product grids (with delay) | ease-out |
| `gentleBounce` | 1.5s | Discount badges, CTAs | ease-in-out |
| `glow` | 0.6s | Checkbox/radio focus | ease-out |
| `focusRing` | 0.4s | Input focus animation | ease-out |
| `scaleIn` | 0.3-0.4s | Validation checkmarks | ease-out |
| `spin` | 0.6-0.8s | Loading spinners | linear |
| `scaleHover` | 0.35s | Image hover zoom | ease-out |
| `slideInRight` | 0.4s | Toast notifications | ease-out |
| `slideOutRight` | 0.3s | Alert dismissal | ease-in |
| `dropdownSlide` | 0.25s | Dropdown menus | ease-out |
| `shimmer` | 2s | Skeleton loaders | linear |
| `modalZoom` | 0.35s | Modal entrance | cubic-bezier(0.34, 1.56, 0.64, 1) |
| `backdropFade` | 0.3s | Modal overlay | ease-out |

---

## Component Animation Guide

### Buttons
- ✅ **Hover**: `translateY(-2px)` + shadow increase
- ✅ **Active**: Ripple effect + letter-spacing change
- ✅ **Focus**: 3px outline, offset 2px
- ✅ **Disabled**: No animation, grayed out

**CSS**:
```css
.btn {
  transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
}

.btn:active::before {
  animation: ripple 0.6s ease-out;
}
```

---

### Form Inputs
- ✅ **Focus**: `focusRing` animation + color change
- ✅ **Valid**: Green border + `scaleIn` animation
- ✅ **Invalid**: Red border + `scaleIn` animation
- ✅ **Placeholder**: Fade out on focus

**CSS**:
```css
.form-control:focus {
  animation: focusRing 0.4s ease-out forwards;
  border-color: var(--primary);
  background-color: #fafbff;
}

.form-control.is-valid {
  animation: scaleIn 0.3s ease-out;
}
```

---

### Cards
- ✅ **Load**: `slideUpStagger` (with CSS var delay)
- ✅ **Hover**: `translateY(-6px)` + shadow lift
- ✅ **Image**: `scale(1.02)` on hover
- ✅ **Title**: Color → primary on hover
- ✅ **Badge**: `slideUp` entrance (staggered)

**CSS**:
```css
.card {
  animation: slideUpStagger 0.5s ease-out;
}

.row > [class*="col"] > .card {
  animation-delay: calc(var(--index, 0) * 0.05s);
}

.card:hover {
  transform: translateY(-6px);
}
```

**HTML**:
```html
<div class="col-sm-6 col-lg-4" style="--index: 0;">
  <article class="card">...</article>
</div>
```

---

### Links
- ✅ **Color**: Transition on hover
- ✅ **Underline**: Expanding animation

**CSS**:
```css
a {
  transition: color 0.3s ease;
}

a:hover {
  color: var(--primary-dark);
}

a::after {
  content: '';
  transition: width 0.3s ease;
}

a:hover::after {
  width: 100%;
}
```

---

### Notifications
- ✅ **Enter**: `slideInRight` 0.4s
- ✅ **Close**: `slideOutRight` 0.3s
- ✅ **Close Button**: Rotate on hover

**HTML**:
```html
<div class="alert alert-success alert-dismissible">
  ✓ Success message
  <button class="btn-close" data-bs-dismiss="alert"></button>
</div>
```

---

### Modals
- ✅ **Backdrop**: `backdropFade` 0.3s
- ✅ **Content**: `modalZoom` 0.35s with bounce
- ✅ **Smooth entrance**: Both fade and scale

---

### Dropdowns
- ✅ **Menu**: `dropdownSlide` 0.25s

---

### Loading States
- ✅ **Spinner**: `spin` 0.8s linear infinite
- ✅ **Skeleton**: `shimmer` 2s linear infinite

---

## Usage Examples

### 1. Staggered Card Grid
```html
<div class="row g-4">
  {% for item in items %}
    <div class="col-sm-6 col-lg-4" style="--index: {{ forloop.counter0 }};">
      <article class="card">
        <div class="card-img-container">
          <img src="..." class="card-img-top">
          <div class="card-badges">
            <span class="badge bg-success">✨ NEW</span>
          </div>
        </div>
        <div class="card-body">
          <h3 class="card-title">Title</h3>
          <p class="card-text">Description</p>
          <div class="mt-auto">
            <button class="btn btn-primary">Action</button>
          </div>
        </div>
      </article>
    </div>
  {% endfor %}
</div>
```

**Result**: Cards fade in with staggered timing (50ms between each)

---

### 2. Validated Form Field
```html
<div class="form-group">
  <label for="email" class="form-label">Email Address</label>
  <input 
    type="email" 
    class="form-control" 
    id="email"
    placeholder="you@example.com"
  >
  <div class="valid-feedback">✓ Email is valid!</div>
  <div class="invalid-feedback">✗ Please provide valid email</div>
</div>
```

**JavaScript**:
```javascript
document.getElementById('email').addEventListener('blur', function() {
  if (this.value.includes('@')) {
    this.classList.add('is-valid');
    this.classList.remove('is-invalid');
  } else {
    this.classList.add('is-invalid');
    this.classList.remove('is-valid');
  }
});
```

---

### 3. Toast Notification
```html
<div class="alert alert-success alert-dismissible fade show" role="alert">
  ✓ Item added to cart successfully!
  <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
</div>
```

**Auto-dismiss JavaScript**:
```javascript
const alert = new bootstrap.Alert(document.querySelector('.alert'));
setTimeout(() => alert.close(), 5000); // Close after 5 seconds
```

---

### 4. Modal with Animation
```html
<div class="modal" tabindex="-1" id="myModal">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title">Modal Title</h5>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
      </div>
      <div class="modal-body">
        Content here...
      </div>
      <div class="modal-footer">
        <button class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
        <button class="btn btn-primary">Save</button>
      </div>
    </div>
  </div>
</div>
```

**JavaScript**:
```javascript
const modal = new bootstrap.Modal(document.getElementById('myModal'));
modal.show(); // Triggers animation automatically
```

---

### 5. Loading State
```html
<!-- Spinner -->
<div class="spinner-border" role="status">
  <span class="visually-hidden">Loading...</span>
</div>

<!-- Skeleton Loader -->
<div class="skeleton" style="width: 100%; height: 240px; margin-bottom: 1rem;"></div>
```

---

## CSS Variable Integration

All animations use global CSS variables:

```css
:root {
  --transition: all 0.35s cubic-bezier(0.4, 0, 0.2, 1);
  --shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.04);
  --shadow-lg: 0 12px 24px 0 rgba(0, 0, 0, 0.08);
  --primary: #5a4a99;
  --success: #059669;
  --danger: #dc2626;
}
```

---

## Performance Checklist

- ✅ Use `transform` and `opacity` only
- ✅ Avoid animating layout properties
- ✅ Use `will-change: transform` sparingly
- ✅ Test on mobile devices
- ✅ Check Chrome DevTools Performance tab
- ✅ Verify `prefers-reduced-motion` works
- ✅ Ensure animations under 60fps

---

## Accessibility Checklist

- ✅ All animations respect `prefers-reduced-motion`
- ✅ Focus indicators visible (3px outline)
- ✅ Animations don't distract from content
- ✅ No auto-playing animations on load (with duration > 5s)
- ✅ Loading states clearly communicated
- ✅ Error states use color + icon + text

---

## Timing Guide

**Fast Interactions** (0.2-0.3s):
- Hover effects
- Input placeholder fade
- Link underline animation
- Checkbox scale

**Medium Transitions** (0.35-0.5s):
- Button lift
- Card hover
- Input focus ring
- Form validation

**Slow Animations** (0.6-1.5s):
- Page load fade
- Badge bounce
- Skeleton shimmer
- Loading spinner

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Choppy animation | Expensive properties | Use `transform` only |
| Animation not playing | Keyframe name mismatch | Check animation name |
| Too fast/slow | Wrong duration | Adjust duration in CSS |
| Focus not visible | Missing outline | Add 3px outline + offset |
| Distracting animation | Too large movement | Reduce transform distance |
| Mobile lag | Too many animations | Reduce stagger count |

---

## Quick Copy-Paste Snippets

### Button with Ripple
```css
.btn::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 0;
  height: 0;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.5);
  transform: translate(-50%, -50%);
  transition: width 0.5s, height 0.5s;
}

.btn:active::before {
  width: 300px;
  height: 300px;
}
```

### Expanding Underline Link
```css
a::after {
  content: '';
  position: absolute;
  width: 0;
  height: 2px;
  bottom: -4px;
  left: 0;
  background: var(--primary);
  transition: width 0.3s ease;
}

a:hover::after {
  width: 100%;
}
```

### Input Focus Glow
```css
.form-control:focus {
  border-color: var(--primary);
  box-shadow: 0 0 0 4px rgba(90, 74, 153, 0.15);
  animation: focusRing 0.4s ease-out forwards;
}
```

### Staggered Grid Animation
```css
.card {
  animation: slideUpStagger 0.5s ease-out;
}

.row > [class*="col"] > .card {
  animation-delay: calc(var(--index, 0) * 0.05s);
}
```

```html
<div class="col-sm-6 col-lg-4" style="--index: 0;">
  <article class="card">...</article>
</div>
```

---

**Version**: 1.0  
**Last Updated**: February 4, 2026  
**Status**: Ready to Use ✅

