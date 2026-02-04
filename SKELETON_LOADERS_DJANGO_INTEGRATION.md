# Skeleton Loaders - Django Integration Guide

## Overview

This guide shows how to integrate skeleton loaders into your Django templates and views for a professional loading experience.

---

## 1. Basic Django Template Integration

### Product Grid with Skeleton Loaders

**Template: `store/templates/store/home.html`**

```html
{% extends 'base.html' %}

{% block content %}
<div class="container mt-5">
    <h2 class="mb-4">Featured Products</h2>
    
    <!-- Skeleton Loaders Container (Initially Visible) -->
    <div id="skeleton-loader" class="row g-4">
        {% for item in "x|add:6"|slice:":item" %}
        <div class="col-md-6 col-lg-4">
            <div class="skeleton-card">
                <div class="skeleton-image mb-3" style="height: 280px;"></div>
                <div class="skeleton-card-body">
                    <div class="skeleton-text mb-2" style="width: 80%;"></div>
                    <div class="skeleton-text mb-3" style="width: 60%;"></div>
                    <div class="skeleton-text mb-4" style="width: 40%;"></div>
                    <div class="skeleton-button"></div>
                </div>
            </div>
        </div>
        {% endfor %}
    </div>
    
    <!-- Actual Content Container (Hidden Initially) -->
    <div id="products-container" class="row g-4" style="display: none;">
        {% for product in products %}
        <div class="col-md-6 col-lg-4">
            <div class="card product-card">
                <img src="{{ product.image.url }}" alt="{{ product.name }}" class="card-img-top">
                <div class="card-body">
                    <h5 class="card-title">{{ product.name }}</h5>
                    <p class="card-text text-muted">{{ product.description|truncatewords:15 }}</p>
                    <div class="d-flex justify-content-between align-items-center">
                        <span class="h5 mb-0">${{ product.price }}</span>
                        <button class="btn btn-primary btn-sm" onclick="addToCart({{ product.id }})">
                            Add to Cart
                        </button>
                    </div>
                </div>
            </div>
        </div>
        {% endfor %}
    </div>
</div>

<script>
// Show skeleton loaders on page load
function showProductsWithLoader() {
    // Simulate API call or data fetch
    setTimeout(() => {
        // Hide skeletons, show content
        document.getElementById('skeleton-loader').style.display = 'none';
        document.getElementById('products-container').style.display = 'flex';
    }, 1500);
}

// Call on page load
document.addEventListener('DOMContentLoaded', showProductsWithLoader);
</script>
{% endblock %}
```

---

## 2. AJAX/Fetch Integration

### Load Products via AJAX

**View: `store/views.py`**

```python
from django.http import JsonResponse
from django.views.decorators.http import require_http_methods
import json

@require_http_methods(["GET"])
def get_products_ajax(request):
    """Return products as JSON for AJAX loading"""
    products = Product.objects.all()
    
    data = {
        'products': [
            {
                'id': p.id,
                'name': p.name,
                'price': str(p.price),
                'image': p.image.url,
                'description': p.description[:50] + '...'
            }
            for p in products
        ]
    }
    
    return JsonResponse(data)
```

**Template with AJAX:**

```html
<div id="skeleton-loader">
    <!-- Skeleton cards here -->
</div>

<div id="products-container" style="display: none;">
    <!-- Will be populated by AJAX -->
</div>

<script>
async function loadProductsAjax() {
    try {
        // Show skeleton loaders
        document.getElementById('skeleton-loader').style.display = 'flex';
        document.getElementById('products-container').style.display = 'none';
        
        // Fetch data
        const response = await fetch('/api/products/');
        const data = await response.json();
        
        // Build HTML
        let html = '';
        data.products.forEach(product => {
            html += `
                <div class="col-md-6 col-lg-4">
                    <div class="card product-card">
                        <img src="${product.image}" alt="${product.name}">
                        <div class="card-body">
                            <h5>${product.name}</h5>
                            <p>${product.description}</p>
                            <div class="d-flex justify-content-between">
                                <span>$${product.price}</span>
                                <button class="btn btn-primary btn-sm">
                                    Add to Cart
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            `;
        });
        
        // Hide skeleton, show content
        document.getElementById('skeleton-loader').style.display = 'none';
        document.getElementById('products-container').innerHTML = html;
        document.getElementById('products-container').style.display = 'flex';
        
    } catch (error) {
        console.error('Error loading products:', error);
        document.getElementById('skeleton-loader').innerHTML = 
            '<p class="text-danger">Failed to load products. Please refresh.</p>';
    }
}

document.addEventListener('DOMContentLoaded', loadProductsAjax);
</script>
```

---

## 3. Search Results with Skeleton Loaders

### Skeleton Loaders in Search

**Template: `store/templates/store/search.html`**

```html
{% extends 'base.html' %}

{% block content %}
<div class="container mt-4">
    <h2>Search Results for "{{ query }}"</h2>
    
    <!-- Loading State -->
    <div id="search-skeleton" class="row g-4 mt-4">
        {% for item in "x|add:6"|slice:":item" %}
        <div class="col-md-6 col-lg-4">
            <div class="skeleton-card">
                <div class="skeleton-image mb-3" style="height: 250px;"></div>
                <div class="skeleton-card-body">
                    <div class="skeleton-text mb-2" style="width: 75%;"></div>
                    <div class="skeleton-text mb-3" style="width: 55%;"></div>
                    <div class="skeleton-button"></div>
                </div>
            </div>
        </div>
        {% endfor %}
    </div>
    
    <!-- Results Container -->
    <div id="search-results" class="row g-4 mt-4" style="display: none;">
        {% if results %}
            {% for product in results %}
            <div class="col-md-6 col-lg-4">
                <div class="card product-card">
                    <img src="{{ product.image.url }}" alt="{{ product.name }}">
                    <div class="card-body">
                        <h5>{{ product.name }}</h5>
                        <p class="text-muted">{{ product.description|truncatewords:10 }}</p>
                        <div class="d-flex justify-content-between">
                            <strong>${{ product.price }}</strong>
                            <button class="btn btn-sm btn-primary">Add to Cart</button>
                        </div>
                    </div>
                </div>
            </div>
            {% endfor %}
        {% else %}
            <div class="alert alert-info">No products found matching "{{ query }}"</div>
        {% endif %}
    </div>
</div>

<script>
function initSearchResults() {
    // Simulate search processing time
    setTimeout(() => {
        document.getElementById('search-skeleton').style.display = 'none';
        document.getElementById('search-results').style.display = 'flex';
    }, 1200);
}

document.addEventListener('DOMContentLoaded', initSearchResults);
</script>
{% endblock %}
```

---

## 4. Form Submission with Button Loading State

### Checkout Form with Loading

**Template: `store/templates/store/checkout.html`**

```html
{% extends 'base.html' %}

{% block content %}
<div class="container mt-5">
    <h2>Checkout</h2>
    
    <form id="checkout-form" method="post" action="{% url 'process_checkout' %}">
        {% csrf_token %}
        
        <!-- Shipping Info Form -->
        <div class="card mb-4">
            <div class="card-body">
                <h5 class="card-title">Shipping Information</h5>
                
                <div class="mb-3">
                    <label for="name">Full Name</label>
                    <input type="text" class="form-control" id="name" name="name" required>
                </div>
                
                <div class="mb-3">
                    <label for="email">Email</label>
                    <input type="email" class="form-control" id="email" name="email" required>
                </div>
                
                <div class="mb-3">
                    <label for="address">Address</label>
                    <input type="text" class="form-control" id="address" name="address" required>
                </div>
            </div>
        </div>
        
        <!-- Submit Button with Loading State -->
        <div class="d-flex gap-2">
            <button type="submit" id="submit-btn" class="btn btn-primary btn-lg">
                <span id="btn-text">Complete Purchase</span>
                <span id="btn-spinner" style="display: none;" class="spinner-border spinner-border-sm ms-2" role="status">
                    <span class="visually-hidden">Loading...</span>
                </span>
            </button>
            
            <button type="button" class="btn btn-outline-secondary btn-lg">
                Continue Shopping
            </button>
        </div>
    </form>
</div>

<script>
document.getElementById('checkout-form').addEventListener('submit', function(e) {
    e.preventDefault();
    
    // Get button and hide text, show spinner
    const btn = document.getElementById('submit-btn');
    const btnText = document.getElementById('btn-text');
    const btnSpinner = document.getElementById('btn-spinner');
    
    btn.disabled = true;
    btnText.style.display = 'none';
    btnSpinner.style.display = 'inline-block';
    
    // Simulate processing
    setTimeout(() => {
        // Actually submit the form
        this.submit();
    }, 2000);
});
</script>
{% endblock %}
```

---

## 5. Cart Page with Skeleton Loaders

**Template: `store/templates/store/cart.html`**

```html
{% extends 'base.html' %}

{% block content %}
<div class="container mt-5">
    <h2>Shopping Cart</h2>
    
    <!-- Skeleton Loaders for Cart Items -->
    <div id="cart-skeleton" class="row gap-3">
        {% for item in "x|add:3"|slice:":item" %}
        <div class="col-12">
            <div class="skeleton-card-body" style="height: 120px;">
                <div class="d-flex gap-3">
                    <div class="skeleton-image" style="width: 120px; height: 120px;"></div>
                    <div class="flex-grow-1">
                        <div class="skeleton-text mb-2" style="width: 40%;"></div>
                        <div class="skeleton-text mb-3" style="width: 30%;"></div>
                        <div class="skeleton-text" style="width: 20%;"></div>
                    </div>
                </div>
            </div>
        </div>
        {% endfor %}
    </div>
    
    <!-- Actual Cart Items -->
    <div id="cart-items" style="display: none;">
        {% for item in cart_items %}
        <div class="card mb-3">
            <div class="card-body">
                <div class="row align-items-center">
                    <div class="col-md-2">
                        <img src="{{ item.product.image.url }}" 
                             alt="{{ item.product.name }}" 
                             class="img-fluid rounded">
                    </div>
                    <div class="col-md-4">
                        <h5>{{ item.product.name }}</h5>
                        <p class="text-muted">${{ item.product.price }}</p>
                    </div>
                    <div class="col-md-2">
                        <label>Qty:</label>
                        <input type="number" class="form-control" 
                               value="{{ item.quantity }}" min="1">
                    </div>
                    <div class="col-md-2">
                        <p class="h5">${{ item.total }}</p>
                    </div>
                    <div class="col-md-2">
                        <button class="btn btn-danger btn-sm">Remove</button>
                    </div>
                </div>
            </div>
        </div>
        {% endfor %}
        
        <!-- Cart Summary -->
        <div class="card mt-4">
            <div class="card-body">
                <div class="row">
                    <div class="col-md-8">
                        <h5>Order Summary</h5>
                    </div>
                    <div class="col-md-4">
                        <p>Subtotal: <strong>${{ subtotal }}</strong></p>
                        <p>Shipping: <strong>{{ shipping_cost }}</strong></p>
                        <p class="h5">Total: <strong>${{ total }}</strong></p>
                    </div>
                </div>
                <button class="btn btn-primary btn-lg w-100 mt-3">
                    Proceed to Checkout
                </button>
            </div>
        </div>
    </div>
</div>

<script>
function initCartPage() {
    setTimeout(() => {
        document.getElementById('cart-skeleton').style.display = 'none';
        document.getElementById('cart-items').style.display = 'block';
    }, 1500);
}

document.addEventListener('DOMContentLoaded', initCartPage);
</script>
{% endblock %}
```

---

## 6. User Profile with Skeleton Loaders

**Template: `store/templates/user_profile.html`**

```html
{% extends 'base.html' %}

{% block content %}
<div class="container mt-5">
    <div class="row gap-4">
        <!-- User Info Skeleton -->
        <div class="col-md-4" id="profile-skeleton">
            <div class="skeleton-card">
                <div class="skeleton-avatar mb-3 mx-auto" style="width: 120px; height: 120px;"></div>
                <div class="skeleton-text mb-2 mx-auto" style="width: 70%;"></div>
                <div class="skeleton-text mb-4 mx-auto" style="width: 50%;"></div>
                <div class="skeleton-text mb-2" style="width: 100%;"></div>
                <div class="skeleton-text mb-2" style="width: 100%;"></div>
                <div class="skeleton-text" style="width: 100%;"></div>
            </div>
        </div>
        
        <!-- User Info Content -->
        <div class="col-md-4" id="profile-content" style="display: none;">
            <div class="card">
                <div class="card-body text-center">
                    <img src="{{ user.profile.avatar }}" 
                         alt="{{ user.username }}" 
                         class="rounded-circle mb-3" 
                         style="width: 120px; height: 120px;">
                    <h4>{{ user.first_name }} {{ user.last_name }}</h4>
                    <p class="text-muted">{{ user.email }}</p>
                    
                    <div class="text-start">
                        <p><strong>Member Since:</strong> {{ user.date_joined|date:"F Y" }}</p>
                        <p><strong>Phone:</strong> {{ user.profile.phone }}</p>
                        <p><strong>Address:</strong> {{ user.profile.address }}</p>
                    </div>
                    
                    <button class="btn btn-primary w-100">Edit Profile</button>
                </div>
            </div>
        </div>
    </div>
</div>

<script>
function loadUserProfile() {
    setTimeout(() => {
        document.getElementById('profile-skeleton').style.display = 'none';
        document.getElementById('profile-content').style.display = 'block';
    }, 1000);
}

document.addEventListener('DOMContentLoaded', loadUserProfile);
</script>
{% endblock %}
```

---

## 7. JavaScript Helper Functions

**Create: `store/static/js/loaders.js`**

```javascript
/**
 * Skeleton Loaders Helper Functions
 * Provides reusable utilities for managing loading states
 */

class SkeletonLoader {
    constructor(config = {}) {
        this.skeletonSelector = config.skeletonSelector || '#skeleton-loader';
        this.contentSelector = config.contentSelector || '#content';
        this.delay = config.delay || 1500;
        this.onShow = config.onShow || null;
        this.onHide = config.onHide || null;
    }
    
    /**
     * Show skeleton loaders
     */
    show() {
        const skeleton = document.querySelector(this.skeletonSelector);
        if (skeleton) {
            skeleton.style.display = 'block';
            if (this.onShow) this.onShow();
        }
    }
    
    /**
     * Hide skeleton loaders and show content
     */
    hide() {
        const skeleton = document.querySelector(this.skeletonSelector);
        const content = document.querySelector(this.contentSelector);
        
        if (skeleton) skeleton.style.display = 'none';
        if (content) content.style.display = 'block';
        if (this.onHide) this.onHide();
    }
    
    /**
     * Show for specified time then hide
     */
    showFor(ms = this.delay) {
        this.show();
        setTimeout(() => this.hide(), ms);
    }
    
    /**
     * Toggle between skeleton and content
     */
    toggle() {
        const skeleton = document.querySelector(this.skeletonSelector);
        if (skeleton && skeleton.style.display === 'none') {
            this.show();
        } else {
            this.hide();
        }
    }
}

/**
 * Button Loading State Helper
 */
class ButtonLoader {
    constructor(buttonSelector) {
        this.button = document.querySelector(buttonSelector);
        this.originalText = this.button.textContent;
    }
    
    start() {
        this.button.disabled = true;
        this.button.classList.add('is-loading');
    }
    
    stop() {
        this.button.disabled = false;
        this.button.classList.remove('is-loading');
        this.button.textContent = this.originalText;
    }
}

/**
 * Fetch with Skeleton Loaders
 */
async function fetchWithLoader(url, config = {}) {
    const loader = new SkeletonLoader(config);
    
    try {
        loader.show();
        const response = await fetch(url);
        const data = await response.json();
        
        loader.hide();
        return data;
        
    } catch (error) {
        console.error('Fetch error:', error);
        loader.hide();
        throw error;
    }
}

/**
 * Initialize all loaders on page
 */
function initializeAllLoaders() {
    document.querySelectorAll('[data-loader]').forEach(element => {
        const type = element.dataset.loader;
        const delay = element.dataset.delay || 1500;
        
        if (type === 'fade-in') {
            const loader = new SkeletonLoader({
                skeletonSelector: `#${element.id}-skeleton`,
                contentSelector: `#${element.id}-content`,
                delay: parseInt(delay)
            });
            loader.showFor();
        }
    });
}

// Auto-initialize on page load
document.addEventListener('DOMContentLoaded', initializeAllLoaders);
```

---

## 8. CSS Classes - Quick Reference

### Base Classes
```css
.skeleton              /* Base shimmer animation */
.skeleton-pulse       /* Fade in/out animation */
.skeleton-wave        /* Gradient wave animation */
.skeleton-fade        /* Subtle fade animation */
```

### Card Loaders
```css
.skeleton-card             /* Full card skeleton */
.skeleton-card-image       /* Image placeholder */
.skeleton-card-body        /* Body section */
.skeleton-card-title       /* Title placeholder */
.skeleton-card-subtitle    /* Subtitle placeholder */
.skeleton-card-text        /* Text placeholder */
.skeleton-card-price       /* Price placeholder */
.skeleton-card-button      /* Button placeholder */
.skeleton-card-badge       /* Badge placeholder */
```

### Form Loaders
```css
.skeleton-form-group       /* Form group */
.skeleton-form-label       /* Label skeleton */
.skeleton-form-input       /* Input skeleton */
```

### Text & Image Loaders
```css
.skeleton-text             /* Single line of text */
.skeleton-text-line        /* Full width line */
.skeleton-image            /* Large image (280px) */
.skeleton-image-small      /* Small image (120px) */
```

### Spinners
```css
.spinner-primary           /* Primary color spinner */
.spinner-lg                /* Large spinner */
.spinner-sm                /* Small spinner */
.spinner-success           /* Green spinner */
.spinner-danger            /* Red spinner */
.spinner-secondary         /* Gray spinner */
```

### Special States
```css
.btn.is-loading            /* Button loading state */
.loading-overlay           /* Full page overlay */
.loading-content           /* Loading dialog */
.loading-dots              /* Animated dots */
.skeleton-avatar           /* User avatar placeholder */
.skeleton-badge            /* Badge placeholder */
```

---

## 9. Django View Example

**View with AJAX Response:**

```python
from django.http import JsonResponse
from django.views.decorators.http import require_http_methods
from django.views.decorators.csrf import csrf_exempt
import time

@require_http_methods(["GET"])
def api_products(request):
    """AJAX endpoint for products with simulated delay"""
    
    # Simulate processing time
    time.sleep(1)
    
    products = Product.objects.all()
    
    return JsonResponse({
        'success': True,
        'products': [
            {
                'id': p.id,
                'name': p.name,
                'price': float(p.price),
                'image': p.image.url,
                'description': p.description[:80],
                'in_stock': p.in_stock,
            }
            for p in products
        ]
    })

@require_http_methods(["POST"])
def api_add_to_cart(request):
    """Add product to cart (AJAX)"""
    import json
    
    data = json.loads(request.body)
    product_id = data.get('product_id')
    quantity = data.get('quantity', 1)
    
    # Simulate processing
    time.sleep(0.5)
    
    # Add to cart logic here
    
    return JsonResponse({
        'success': True,
        'message': f'Added {quantity} item(s) to cart',
        'cart_count': request.session.get('cart_count', 0)
    })
```

---

## 10. Best Practices

### ✅ Do's
- Use skeleton loaders for content that takes >500ms to load
- Match skeleton shapes to actual content
- Keep skeleton animations subtle (1.5-2s duration)
- Show loaders for perceived delay, not just actual delay
- Test on slow networks (Chrome DevTools)
- Use loading overlays for critical operations

### ❌ Don'ts
- Don't show skeleton for already-cached content
- Don't use skeleton loaders for instant responses
- Don't animate too rapidly (causes eye strain)
- Don't forget accessibility attributes
- Don't block user interaction during loading
- Don't show multiple conflicting loading states

---

## 11. Testing Checklist

- [ ] Skeleton loaders appear on initial page load
- [ ] Loaders hide and content shows after data loads
- [ ] Loaders work on slow 3G network (DevTools)
- [ ] Mobile responsive (stacked layout)
- [ ] Animations are smooth (60fps)
- [ ] Accessibility: Tab navigation works
- [ ] Accessibility: Screen readers announce content
- [ ] Works across browsers (Chrome, Firefox, Safari, Edge)
- [ ] Button loading state works for forms
- [ ] AJAX requests show loaders correctly

---

## Summary

You now have a complete skeleton loader system integrated with Django templates. Use the provided helper functions and CSS classes to add professional loading states throughout your ecommerce platform. Follow the examples above for different scenarios (products, forms, searches, profiles).

For additional customization, refer to `SKELETON_LOADERS_GUIDE.md` and `SKELETON_LOADERS_QUICK_REFERENCE.md`.

