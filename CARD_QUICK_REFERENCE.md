# Card Component - Quick Reference Guide

## Basic Card

```html
<article class="card h-100">
  <div class="card-img-container">
    <img src="image.jpg" class="card-img-top" alt="Description">
  </div>
  <div class="card-body">
    <h3 class="card-title">Title</h3>
    <p class="card-text">Content</p>
  </div>
</article>
```

---

## Product Card (Full Example)

```html
<article class="card h-100">
  <!-- Image Section -->
  <div class="card-img-container position-relative">
    <img src="shoe.jpg" class="card-img-top" alt="Shoe Name - Premium shoe">
    
    <!-- Badges (Status Indicators) -->
    <div class="card-badges">
      <span class="badge bg-success">✨ NEW</span>
      <span class="badge bg-danger">🔥 -30%</span>
    </div>
  </div>

  <!-- Content Section -->
  <div class="card-body">
    <!-- Title & Category -->
    <div>
      <h3 class="card-title">Product Name</h3>
      <p class="card-subtitle">Premium Footwear</p>
    </div>

    <!-- Price -->
    <div>
      <span class="product-price">$89.99</span>
      <span class="price-original">$129.99</span>
    </div>

    <!-- Ratings -->
    <div class="card-meta">
      <span>⭐ 4.8/5</span>
      <span>📍 218 reviews</span>
    </div>

    <!-- Actions (Push to Bottom) -->
    <div class="mt-auto">
      <div class="d-flex gap-2">
        <a href="#" class="btn btn-success flex-grow-1">Add Cart</a>
        <a href="#" class="btn btn-outline-primary">View</a>
        <a href="#" class="btn btn-outline-danger">Save</a>
      </div>
    </div>
  </div>
</article>
```

---

## Card Variants

### Default Card
```html
<div class="card"><!-- Content --></div>
```
✅ Use for: General content, standard product cards

---

### Primary Card
```html
<div class="card card-primary"><!-- Content --></div>
```
**Styling:** Blue border, subtle gradient background
✅ Use for: Featured products, important content

---

### Success Card
```html
<div class="card card-success"><!-- Content --></div>
```
**Styling:** Green left border, success accent
✅ Use for: Order confirmations, positive states

---

### Danger Card
```html
<div class="card card-danger"><!-- Content --></div>
```
**Styling:** Red left border, alert accent
✅ Use for: Alerts, warnings, errors

---

### Warning Card
```html
<div class="card card-warning"><!-- Content --></div>
```
**Styling:** Orange left border, caution accent
✅ Use for: Important notices, limited stock

---

### Outlined Card
```html
<div class="card card-outlined"><!-- Content --></div>
```
**Styling:** Subtle outline, minimal shadow
✅ Use for: Secondary items, less important content

---

### Flat Card
```html
<div class="card card-flat"><!-- Content --></div>
```
**Styling:** No shadow, flat appearance
✅ Use for: Simple lists, compact layouts

---

### Elevated Card
```html
<div class="card card-elevated"><!-- Content --></div>
```
**Styling:** Strong shadow, high emphasis
✅ Use for: Hero sections, featured content

---

### Transparent Card
```html
<div class="card card-transparent"><!-- Content --></div>
```
**Styling:** Glass-morphism effect, blurred background
✅ Use for: Overlay content, dark backgrounds

---

## Card Components

### Image Container
```html
<div class="card-img-container position-relative">
  <img src="image.jpg" class="card-img-top" alt="Alt text">
</div>
```
**Features:** 240px height, cover fit, zoom on hover

---

### Badges
```html
<!-- Single Badge -->
<span class="badge bg-success">✨ NEW</span>

<!-- Multiple Badges -->
<div class="card-badges">
  <span class="badge bg-success">✨ NEW</span>
  <span class="badge bg-danger">🔥 -30%</span>
</div>
```

**Variants:**
- `bg-success` - Green gradient
- `bg-danger` - Red gradient
- `bg-warning` - Orange gradient

---

### Title & Subtitle
```html
<h3 class="card-title">Product Name</h3>
<p class="card-subtitle">Category</p>
```

**Typography:**
- Title: 1.15rem, bold, dark
- Subtitle: 0.85rem, light, uppercase

---

### Price Display
```html
<span class="product-price">$89.99</span>
<span class="price-original">$129.99</span>
```

**Styling:**
- Current price: 1.65rem, primary color
- Original: Strike-through, gray, smaller

---

### Meta Information
```html
<div class="card-meta">
  <span>⭐ 4.8/5</span>
  <span>📍 218 reviews</span>
</div>
```

**Features:** Flex layout, icons, small font, flexible wrap

---

### Card Footer
```html
<div class="card-footer">
  Additional information
</div>
```

**Styling:** Light background, border-top, padded

---

## Common Patterns

### Pattern 1: Price with Discount
```html
<div>
  <span class="product-price">$89.99</span>
  <span class="price-original ms-2">$129.99</span>
</div>
```

---

### Pattern 2: Alert/Status Card
```html
<div class="card card-success">
  <div class="card-body">
    <h3 class="card-title">✓ Order Confirmed</h3>
    <p class="card-text">Your order placed successfully</p>
  </div>
</div>
```

---

### Pattern 3: Summary Card with Footer
```html
<div class="card">
  <div class="card-header">
    <h3>Order Summary</h3>
  </div>
  <div class="card-body">
    <p>Details here</p>
  </div>
  <div class="card-footer">
    <strong>Total: $99.99</strong>
  </div>
</div>
```

---

### Pattern 4: Two Column Products
```html
<div class="row g-4">
  <div class="col-sm-6 col-lg-4">
    <article class="card h-100"><!-- Content --></article>
  </div>
  <!-- Repeat for other products -->
</div>
```

---

### Pattern 5: Button Actions at Bottom
```html
<div class="card-body">
  <!-- Other content -->
  
  <!-- Push to bottom with mt-auto -->
  <div class="mt-auto">
    <div class="d-flex gap-2">
      <button class="btn btn-primary flex-grow-1">Primary</button>
      <button class="btn btn-outline-secondary">Secondary</button>
    </div>
  </div>
</div>
```

---

## Spacing Reference

```css
/* Internal Spacing */
Body Padding:        1.5rem (24px)
Section Gap:         0.5rem (8px)
Button Group Gap:    0.5rem (8px)
Meta Item Gap:       0.75rem (12px)
Badge Gap:           0.5rem (8px)

/* External Spacing */
Column Gap:          1rem (16px)
Row Gap:             1rem (16px)
Card Gap:            1rem (16px)

/* Typography */
Title Font Size:     1.15rem
Title Weight:        700
Subtitle Size:       0.85rem
Subtitle Weight:     500
Text Size:           0.9rem
Meta Size:           0.8rem
```

---

## Interactive States

### Hover
- Lift: translateY(-6px)
- Shadow: Enhanced
- Image: Scale 1.03x
- Smooth: 0.35s transition

### Focus (Keyboard)
- Outline: 3px solid primary
- Visible: On all interactive elements

### Active
- Transform: None (pressed feeling)

---

## CSS Classes Cheat Sheet

### Base Classes
- `.card` - Main component
- `.card-body` - Content wrapper
- `.card-header` - Top section
- `.card-footer` - Bottom section
- `.card-img-top` - Image
- `.card-img-container` - Image wrapper

### Content Classes
- `.card-title` - Main heading
- `.card-subtitle` - Secondary heading
- `.card-text` - Body text
- `.card-description` - Longer text
- `.card-meta` - Small info

### Badges & Pricing
- `.card-badges` - Badge container
- `.badge` - Badge component
- `.product-price` - Price (large)
- `.price-original` - Original price (strikethrough)

### Variants
- `.card-primary` - Featured
- `.card-success` - Success state
- `.card-danger` - Alert state
- `.card-warning` - Caution state
- `.card-outlined` - Subtle
- `.card-flat` - No shadow
- `.card-elevated` - High emphasis
- `.card-transparent` - Glass effect

### Badge Colors
- `.bg-success` - Green
- `.bg-danger` - Red
- `.bg-warning` - Orange

---

## Responsive Breakpoints

```html
<!-- 2 cols on mobile, 3-4 cols on desktop -->
<div class="col-sm-6 col-lg-4">
  <article class="card h-100">...</article>
</div>

<!-- 2 cols on tablet, 4 cols on desktop -->
<div class="col-md-6 col-lg-3">
  <article class="card h-100">...</article>
</div>
```

---

## Do's & Don'ts

### ✅ Do
- Use `<article>` for semantic HTML
- Keep content scannable
- Use proper heading hierarchy
- Add descriptive alt text
- Group related content
- Use consistent spacing
- Include focus indicators

### ❌ Don't
- Use `<div>` instead of `<article>`
- Nest cards within cards
- Remove focus indicators
- Use color alone for meaning
- Overcrowd with content
- Break spacing consistency
- Forget alt text

---

## Quick Setup

### New Product Card
1. Use `.col-sm-6 col-lg-4` for responsive grid
2. Wrap with `.card h-100`
3. Add `.card-img-container` for image
4. Use `.card-badges` for status
5. Organize content in `.card-body`
6. Push actions to bottom with `.mt-auto`

### New Alert Card
1. Use `.card.card-success/danger/warning`
2. Add `.card-body` with content
3. Use appropriate badge variant
4. Add footer if needed

### New Summary Card
1. Use `.card` with `.card-header`
2. Add `.card-body` for details
3. Use `.card-footer` for totals

---

## Examples

### ✨ New Product
```html
<span class="badge bg-success">✨ NEW</span>
```

### 🔥 Discount
```html
<span class="badge bg-danger">🔥 -30%</span>
```

### ⭐ Rating
```html
<span>⭐ 4.8/5</span>
```

### 📍 Reviews
```html
<span>📍 218 reviews</span>
```

---

**Version**: 2.0
**Last Updated**: February 4, 2026
**Status**: Ready to use ✅

