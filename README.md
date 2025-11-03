# OTP Input Component

A lightweight, customizable OTP (One-Time Password) input component built as a native Web Component. Perfect for implementing verification codes, PINs, and secure authentication flows.

Check this YouTube Video - https://youtu.be/zSZg6x9mS_o

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Web Components](https://img.shields.io/badge/web-components-orange.svg)
![Vanilla JS](https://img.shields.io/badge/vanilla-js-yellow.svg)

## ✨ Features

- 🎯 **Native Web Component** - Framework agnostic, works with any library or plain HTML
- ⌨️ **Keyboard Navigation** - Full support for arrow keys, backspace, and auto-focus
- 📋 **Paste Support** - Automatically fills all fields from clipboard
- ✅ **Input Validation** - Type-specific validation with visual error feedback
- 🎨 **Customizable** - Configurable length and input types
- 🔒 **Secure** - Password type support for PIN entries
- ♿ **Accessible** - ARIA labels and proper autocomplete attributes
- 📱 **Mobile Friendly** - Optimized input modes for mobile keyboards
- 🎭 **Animated Errors** - Shake animation for invalid inputs
- 🔔 **Event-Driven** - Custom events for completion and errors

## 🚀 Quick Start

### Installation

Simply include the script in your HTML:

```html
<script src="otp-input.js"></script>
```

### Basic Usage

```html
<!-- 6-digit numeric OTP -->
<otp-input id="my-otp" length="6" type="number"></otp-input>

<script>
  const otp = document.getElementById('my-otp');
  
  otp.addEventListener('complete', (e) => {
    console.log('OTP entered:', e.detail); // e.g., "123456"
  });
</script>
```

## 📖 API Reference

### Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `length` | Number | `6` | Number of OTP input boxes |
| `type` | String | `text` | Input type: `number`, `text`, or `password` |

### Properties

#### `value` (getter/setter)

Get or set the current OTP value as a string.

```javascript
const otp = document.getElementById('my-otp');

// Get value
console.log(otp.value); // "123456"

// Set value
otp.value = "999888";
```

### Methods

#### `clear()`

Clears all input boxes and removes error states. Focuses the first input.

```javascript
otp.clear();
```

#### `compare(expectedOtp)`

Compares the entered OTP with an expected value. Returns `true` if they match, `false` otherwise. Visually highlights errors if they don't match.

```javascript
const isValid = otp.compare('123456');
if (isValid) {
  console.log('OTP verified!');
} else {
  console.log('Invalid OTP');
}
```

### Events

#### `complete`

Fired when all OTP boxes are filled.

```javascript
otp.addEventListener('complete', (event) => {
  console.log('OTP:', event.detail); // Full OTP string
});
```

#### `otp-error`

Fired when invalid input is detected (e.g., letter in number-only field).

```javascript
otp.addEventListener('otp-error', (event) => {
  console.log('Error at index:', event.detail.index);
  console.log('Invalid value:', event.detail.value);
});
```

## 💡 Usage Examples

### SMS Verification (6-digit numeric)

```html
<otp-input id="sms-otp" length="6" type="number"></otp-input>

<script>
  const smsOtp = document.getElementById('sms-otp');
  
  smsOtp.addEventListener('complete', async (e) => {
    const code = e.detail;
    const response = await fetch('/verify-sms', {
      method: 'POST',
      body: JSON.stringify({ code })
    });
    
    if (response.ok) {
      alert('Verified!');
    } else {
      smsOtp.clear();
      alert('Invalid code');
    }
  });
</script>
```

### Alphanumeric Code (4 characters)

```html
<otp-input id="promo-code" length="4" type="text"></otp-input>

<script>
  const promoCode = document.getElementById('promo-code');
  
  promoCode.addEventListener('complete', (e) => {
    if (promoCode.compare('SAVE20')) {
      applyDiscount();
    } else {
      alert('Invalid promo code');
    }
  });
</script>
```

### Secure PIN Entry (6 digits)

```html
<otp-input id="pin" length="6" type="password"></otp-input>

<script>
  const pin = document.getElementById('pin');
  
  pin.addEventListener('complete', async (e) => {
    const pinValue = e.detail;
    const isValid = await verifyPIN(pinValue);
    
    if (!isValid) {
      pin.clear();
      showError('Incorrect PIN');
    }
  });
</script>
```

### Bank Authentication (8 digits)

```html
<otp-input id="bank-otp" length="8" type="number"></otp-input>

<script>
  const bankOtp = document.getElementById('bank-otp');
  
  bankOtp.addEventListener('complete', (e) => {
    document.getElementById('submit-btn').disabled = false;
  });
  
  bankOtp.addEventListener('otp-error', () => {
    showToast('Please enter numbers only');
  });
</script>
```

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| **Numbers/Letters** | Enter character and move to next box |
| **Backspace** | Delete current character or move to previous box |
| **Arrow Left** | Move to previous box |
| **Arrow Right** | Move to next box |
| **Ctrl/Cmd + V** | Paste full OTP code |

## 🎨 Styling

The component includes default styles but can be easily customized:

```css
/* Override default styles */
.otp-input-box {
  width: 4rem !important;
  height: 4rem !important;
  font-size: 2rem !important;
  border: 3px solid #000 !important;
  border-radius: 0.75rem !important;
}

/* Custom focus style */
.otp-input-box:focus {
  border-color: #ff0000 !important;
  box-shadow: 0 0 0 3px rgba(255, 0, 0, 0.2) !important;
}

/* Custom error style */
.otp-error {
  border-color: #ff0000 !important;
  background-color: #ffe0e0 !important;
}
```

### DaisyUI Integration

The component works seamlessly with DaisyUI themes:

```html
<link href="https://cdn.jsdelivr.net/npm/daisyui@5.0.0/dist/full.min.css" rel="stylesheet" />
<script src="https://cdn.tailwindcss.com"></script>

<otp-input class="input-primary" length="6" type="number"></otp-input>
```

## 🔧 Input Types

### `type="number"`

- Only accepts numeric digits (0-9)
- Mobile keyboard shows numeric keypad
- Best for: SMS codes, verification codes, numeric PINs
- Input mode: `numeric`

### `type="text"`

- Accepts alphanumeric characters
- Mobile keyboard shows full keyboard
- Best for: Promo codes, alphanumeric codes
- Input mode: `text`

### `type="password"`

- Masks input characters (shows dots/asterisks)
- Accepts any characters
- Best for: Secure PINs, passwords
- Input mode: `text`

## 🌐 Browser Support

- ✅ Chrome 54+
- ✅ Firefox 63+
- ✅ Safari 10.1+
- ✅ Edge 79+
- ✅ Opera 41+
- ✅ All modern mobile browsers

## 📱 Mobile Optimization

The component automatically optimizes for mobile devices:

- **Numeric type**: Opens numeric keyboard
- **Autocomplete**: Supports `one-time-code` for iOS/Android autofill
- **Touch-friendly**: Large input boxes for easy tapping
- **Paste support**: Works with SMS code auto-detection

## 🎯 Use Cases

- ✅ SMS/Email verification
- ✅ Two-factor authentication (2FA)
- ✅ Phone number verification
- ✅ Bank transaction authorization
- ✅ Secure PIN entry
- ✅ Promo code entry
- ✅ Account recovery
- ✅ Payment verification

## 🔒 Security Best Practices

1. **Always validate server-side** - Never trust client-side validation alone
2. **Use HTTPS** - Protect OTP transmission
3. **Implement rate limiting** - Prevent brute force attacks
4. **Set expiration times** - OTPs should expire after a few minutes
5. **Use password type** - For sensitive PINs and passwords
6. **Clear on error** - Use `clear()` after failed attempts
7. **Disable autocomplete** - For sensitive codes (optional)

## 🧪 Testing

```javascript
// Example test cases
describe('OTP Input Component', () => {
  it('should accept numeric input', () => {
    const otp = document.createElement('otp-input');
    otp.setAttribute('type', 'number');
    otp.setAttribute('length', '6');
    document.body.appendChild(otp);
    
    otp.value = '123456';
    expect(otp.value).toBe('123456');
  });
  
  it('should fire complete event', (done) => {
    const otp = document.createElement('otp-input');
    document.body.appendChild(otp);
    
    otp.addEventListener('complete', (e) => {
      expect(e.detail).toBe('123456');
      done();
    });
    
    otp.value = '123456';
  });
  
  it('should validate OTP comparison', () => {
    const otp = document.createElement('otp-input');
    document.body.appendChild(otp);
    
    otp.value = '123456';
    expect(otp.compare('123456')).toBe(true);
    expect(otp.compare('654321')).toBe(false);
  });
});
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

MIT License - feel free to use this component in your projects!

## 🔗 Demo

Check out the live demo: [demo.html](demo.html)

## 📞 Support

If you encounter any issues or have questions, please open an issue on GitHub.

---

Made with ❤️ using Web Components
