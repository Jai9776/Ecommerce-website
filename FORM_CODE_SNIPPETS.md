# Form Code Snippets & Patterns

## Quick Reference Code Examples

---

## 1. Basic Text Input

```html
<div class="form-group">
  <label for="fullname" class="form-label form-required">Full Name</label>
  <input 
    type="text" 
    id="fullname" 
    name="fullname" 
    class="form-control"
    placeholder="John Doe"
    required
  >
  <div class="form-text">Your full legal name</div>
</div>
```

---

## 2. Email Input with Validation

```html
<div class="form-group">
  <label for="email" class="form-label form-required">Email Address</label>
  <input 
    type="email" 
    id="email" 
    name="email" 
    class="form-control is-valid"
    placeholder="you@example.com"
    value="user@example.com"
    required
  >
  <div class="valid-feedback">
    Email looks good!
  </div>
</div>
```

---

## 3. Password Input with Error

```html
<div class="form-group">
  <label for="password" class="form-label form-required">Password</label>
  <input 
    type="password" 
    id="password" 
    name="password" 
    class="form-control is-invalid"
    placeholder="••••••••"
    required
  >
  <div class="invalid-feedback">
    Password must be at least 8 characters
  </div>
  <div class="form-text">
    Use uppercase, lowercase, numbers, and symbols
  </div>
</div>
```

---

## 4. Textarea with Character Counter

```html
<div class="form-group">
  <label for="message" class="form-label">Message</label>
  <textarea 
    id="message" 
    name="message" 
    class="form-control"
    rows="4"
    placeholder="Tell us what you think..."
    maxlength="500"
  ></textarea>
  <div class="form-text">
    <span id="char-count">0</span>/500 characters
  </div>
</div>

<script>
  const textarea = document.getElementById('message');
  const charCount = document.getElementById('char-count');
  
  textarea.addEventListener('input', function() {
    charCount.textContent = this.value.length;
  });
</script>
```

---

## 5. Select Dropdown

```html
<div class="form-group">
  <label for="country" class="form-label form-required">Country</label>
  <select id="country" name="country" class="form-select" required>
    <option value="">-- Select Country --</option>
    <option value="us">United States</option>
    <option value="ca">Canada</option>
    <option value="uk">United Kingdom</option>
    <option value="au">Australia</option>
  </select>
  <div class="form-text">Where are you located?</div>
</div>
```

---

## 6. Checkbox Group

```html
<div class="form-group">
  <label class="form-label form-required">Preferences</label>
  
  <div class="form-check">
    <input 
      type="checkbox" 
      id="newsletter" 
      name="newsletter" 
      class="form-check-input"
      value="true"
    >
    <label for="newsletter" class="form-check-label">
      Subscribe to our newsletter
    </label>
  </div>
  
  <div class="form-check">
    <input 
      type="checkbox" 
      id="terms" 
      name="terms" 
      class="form-check-input"
      value="true"
      required
    >
    <label for="terms" class="form-check-label">
      I agree to the <a href="/terms">terms and conditions</a>
    </label>
  </div>
</div>
```

---

## 7. Radio Button Group

```html
<div class="form-group">
  <label class="form-label form-required">Shipping Method</label>
  
  <div class="form-check">
    <input 
      type="radio" 
      id="standard" 
      name="shipping" 
      class="form-check-input"
      value="standard"
      checked
    >
    <label for="standard" class="form-check-label">
      Standard (5-7 days) - FREE
    </label>
  </div>
  
  <div class="form-check">
    <input 
      type="radio" 
      id="express" 
      name="shipping" 
      class="form-check-input"
      value="express"
    >
    <label for="express" class="form-check-label">
      Express (1-2 days) - $9.99
    </label>
  </div>
  
  <div class="form-check">
    <input 
      type="radio" 
      id="overnight" 
      name="shipping" 
      class="form-check-input"
      value="overnight"
    >
    <label for="overnight" class="form-check-label">
      Overnight - $24.99
    </label>
  </div>
</div>
```

---

## 8. Two-Column Form

```html
<form method="post" class="was-validated">
  <div class="row g-3">
    
    <div class="col-md-6">
      <div class="form-group">
        <label for="first-name" class="form-label form-required">First Name</label>
        <input 
          type="text" 
          id="first-name" 
          class="form-control"
          required
        >
      </div>
    </div>
    
    <div class="col-md-6">
      <div class="form-group">
        <label for="last-name" class="form-label form-required">Last Name</label>
        <input 
          type="text" 
          id="last-name" 
          class="form-control"
          required
        >
      </div>
    </div>
    
  </div>
  
  <button type="submit" class="btn btn-primary">Continue</button>
</form>
```

---

## 9. Complex Address Form

```html
<form method="post" class="was-validated">
  
  <!-- Full Width -->
  <div class="form-group">
    <label for="street" class="form-label form-required">Street Address</label>
    <input 
      type="text" 
      id="street" 
      class="form-control"
      placeholder="123 Main Street"
      required
    >
  </div>
  
  <!-- Two Columns -->
  <div class="row g-3">
    <div class="col-md-8">
      <div class="form-group">
        <label for="city" class="form-label form-required">City</label>
        <input type="text" id="city" class="form-control" required>
      </div>
    </div>
    <div class="col-md-4">
      <div class="form-group">
        <label for="state" class="form-label form-required">State</label>
        <input type="text" id="state" class="form-control" maxlength="2" required>
      </div>
    </div>
  </div>
  
  <!-- Two Columns -->
  <div class="row g-3">
    <div class="col-md-6">
      <div class="form-group">
        <label for="zip" class="form-label form-required">ZIP Code</label>
        <input type="text" id="zip" class="form-control" pattern="[0-9]{5}" required>
      </div>
    </div>
    <div class="col-md-6">
      <div class="form-group">
        <label for="country" class="form-label form-required">Country</label>
        <select id="country" class="form-select" required>
          <option>United States</option>
        </select>
      </div>
    </div>
  </div>
  
  <button type="submit" class="btn btn-primary">Save Address</button>
</form>
```

---

## 10. Search Form

```html
<form method="get" class="mb-4" aria-label="Product search">
  <div class="input-group">
    <input 
      type="search" 
      id="search-input" 
      name="q" 
      class="form-control" 
      placeholder="Search products..."
      aria-label="Search for products"
    >
    <button type="submit" class="btn btn-primary">
      Search
    </button>
  </div>
</form>
```

---

## 11. Form with Info Box

```html
<form method="post">
  
  <!-- Info Message -->
  <div class="form-info">
    <strong>Secure Checkout:</strong> Your payment information is encrypted and secure. We never store your credit card details.
  </div>
  
  <div class="form-group">
    <label for="card-number" class="form-label form-required">Card Number</label>
    <input 
      type="text" 
      id="card-number" 
      class="form-control"
      placeholder="1234 5678 9012 3456"
      required
    >
    <div class="form-text">16-digit number on the front</div>
  </div>
  
  <button type="submit" class="btn btn-primary">Pay Now</button>
</form>
```

---

## 12. Disabled Input

```html
<div class="form-group">
  <label for="account-id" class="form-label">Account ID</label>
  <input 
    type="text" 
    id="account-id" 
    class="form-control"
    value="ACC-123456"
    disabled
    aria-disabled="true"
  >
  <div class="form-text">This field cannot be changed</div>
</div>
```

---

## 13. Real-Time Validation

```html
<div class="form-group">
  <label for="username" class="form-label form-required">Username</label>
  <input 
    type="text" 
    id="username" 
    class="form-control"
    placeholder="johndoe"
    required
  >
  <div id="username-feedback"></div>
</div>

<script>
  const usernameInput = document.getElementById('username');
  const usernameFeedback = document.getElementById('username-feedback');
  
  usernameInput.addEventListener('blur', async function() {
    const username = this.value.trim();
    
    // Reset if empty
    if (!username) {
      this.classList.remove('is-valid', 'is-invalid');
      usernameFeedback.textContent = '';
      return;
    }
    
    // Check availability
    try {
      const response = await fetch(`/api/check-username/${username}`);
      const data = await response.json();
      
      if (data.available) {
        this.classList.remove('is-invalid');
        this.classList.add('is-valid');
        usernameFeedback.className = 'valid-feedback';
        usernameFeedback.style.display = 'block';
        usernameFeedback.textContent = 'Username is available!';
      } else {
        this.classList.remove('is-valid');
        this.classList.add('is-invalid');
        usernameFeedback.className = 'invalid-feedback';
        usernameFeedback.style.display = 'block';
        usernameFeedback.textContent = 'Username already taken';
      }
    } catch (error) {
      console.error('Error checking username:', error);
    }
  });
</script>
```

---

## 14. Form Submit Handler

```html
<form id="checkout-form" method="post" novalidate class="was-validated">
  {% csrf_token %}
  
  <div class="form-group">
    <label for="email" class="form-label form-required">Email</label>
    <input type="email" id="email" class="form-control" required>
  </div>
  
  <button type="submit" class="btn btn-primary">Submit</button>
</form>

<script>
  const form = document.getElementById('checkout-form');
  
  form.addEventListener('submit', function(e) {
    // Prevent default submission if invalid
    if (!this.checkValidity()) {
      e.preventDefault();
      e.stopPropagation();
    }
    
    // Mark form as validated (shows error messages)
    this.classList.add('was-validated');
  });
</script>
```

---

## 15. Dynamic Field Addition

```html
<form id="items-form">
  <div id="items-container">
    <div class="form-group item-group">
      <label class="form-label form-required">Item Name</label>
      <input type="text" name="items" class="form-control" required>
    </div>
  </div>
  
  <button type="button" class="btn btn-outline-primary" onclick="addItem()">
    + Add Item
  </button>
  
  <button type="submit" class="btn btn-primary mt-3">Submit</button>
</form>

<script>
  function addItem() {
    const container = document.getElementById('items-container');
    const itemCount = container.querySelectorAll('.item-group').length;
    
    const newItem = document.createElement('div');
    newItem.className = 'form-group item-group';
    newItem.innerHTML = `
      <label class="form-label form-required">Item Name</label>
      <div class="input-group">
        <input type="text" name="items" class="form-control" required>
        <button type="button" class="btn btn-outline-danger" onclick="this.closest('.item-group').remove()">
          Remove
        </button>
      </div>
    `;
    
    container.appendChild(newItem);
  }
</script>
```

---

## 16. Custom Error Message Styling

```html
<!-- In form -->
<div class="form-group">
  <label for="age" class="form-label form-required">Age</label>
  <input 
    type="number" 
    id="age" 
    class="form-control"
    min="18"
    max="120"
    required
  >
  <div class="invalid-feedback" style="display: block;">
    <svg width="16" height="16" style="vertical-align: -2px; margin-right: 4px;">
      <!-- Your error icon -->
    </svg>
    Age must be between 18 and 120
  </div>
</div>
```

---

## 17. Input with Icon

```html
<div class="input-group">
  <span class="input-group-text">$</span>
  <input 
    type="number" 
    class="form-control" 
    placeholder="0.00"
    step="0.01"
    min="0"
    aria-label="Price in dollars"
  >
</div>
```

---

## 18. Floating Label Pattern

```html
<div class="form-group" style="position: relative;">
  <input 
    type="text" 
    id="floating-email" 
    class="form-control"
    placeholder=" "
    required
  >
  <label for="floating-email" class="form-label" style="position: absolute; top: -12px; left: 12px; background: white; padding: 0 4px; font-size: 0.75rem;">
    Email Address
  </label>
</div>
```

---

## 19. Form with Loading State

```html
<form id="submit-form" method="post">
  <div class="form-group">
    <input type="text" id="name" class="form-control" required>
  </div>
  
  <button id="submit-btn" type="submit" class="btn btn-primary">
    Submit
  </button>
</form>

<script>
  document.getElementById('submit-form').addEventListener('submit', function(e) {
    e.preventDefault();
    
    const btn = document.getElementById('submit-btn');
    btn.classList.add('loading');
    btn.disabled = true;
    
    // Simulate submit
    setTimeout(() => {
      btn.classList.remove('loading');
      btn.disabled = false;
    }, 2000);
  });
</script>
```

---

## 20. Accessible Hidden Label

```html
<!-- Label is hidden visually but visible to screen readers -->
<label for="search-products" class="visually-hidden">
  Search for products
</label>

<input 
  type="search" 
  id="search-products" 
  class="form-control" 
  placeholder="What are you looking for?"
>
```

---

## CSS for Custom Styling

### Error Message with Icon
```css
.invalid-feedback {
  display: block;
  margin-top: 0.35rem;
  font-size: 0.85rem;
  color: var(--danger);
}

.invalid-feedback::before {
  content: '⚠ ';
  margin-right: 4px;
}
```

### Loading Spinner on Input
```css
.form-control.loading {
  background-image: url('data:image/svg+xml;...');
  background-repeat: no-repeat;
  background-position: right 12px center;
  background-size: 18px;
  padding-right: 40px;
}
```

### Custom Placeholder Color
```css
.form-control::placeholder {
  color: #999;
  font-style: italic;
}
```

---

## Common Patterns Summary

| Pattern | File | Best For |
|---------|------|----------|
| **Text Input** | Snippet 1 | Basic text entry |
| **Email Validation** | Snippet 2 | Email verification |
| **Password** | Snippet 3 | Secure input |
| **Textarea** | Snippet 4 | Long text, comments |
| **Select** | Snippet 5 | Dropdown choices |
| **Checkbox** | Snippet 6 | Multiple selections |
| **Radio** | Snippet 7 | Single selection |
| **Two Columns** | Snippet 8 | Form fields side-by-side |
| **Address Form** | Snippet 9 | Complex multi-field |
| **Search** | Snippet 10 | Product search |
| **Info Box** | Snippet 11 | Important information |
| **Disabled** | Snippet 12 | Read-only fields |
| **Real-Time** | Snippet 13 | Live validation |
| **Submit Handler** | Snippet 14 | Form processing |
| **Dynamic Fields** | Snippet 15 | Add/remove fields |
| **Custom Errors** | Snippet 16 | Styled messages |
| **Icon Input** | Snippet 17 | Input with prefix/suffix |
| **Floating Label** | Snippet 18 | Modern pattern |
| **Loading State** | Snippet 19 | Submit feedback |
| **Hidden Label** | Snippet 20 | Accessibility |

---

**Last Updated**: February 4, 2026
**Snippets**: 20 complete, copy-paste ready patterns
**Version**: 1.0

