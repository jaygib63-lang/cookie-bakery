# 🍪 Sweet Haven - Cookie Bakery Website

A modern, soft, and aesthetic cookie bakery website with cozy baking vibes.

## ✨ Features

- **Modern Homepage** - Beautiful hero section with welcoming vibes
- **Featured Collections** - Showcase of premium handmade cookies
- **Ratings & Reviews** - Customer testimonials and product ratings
- **Shopping Cart** - Easy add-to-cart and checkout functionality
- **Customer Favorites** - Highlighted best-selling items
- **Responsive Design** - Works perfectly on desktop, tablet, and mobile
- **Soft Pink Aesthetic** - Playful baking-style designs with clean fonts
- **Interactive Elements** - Smooth animations and transitions

## 🎨 Design Features

### Color Palette
- **Primary Pink**: #FFB6C1
- **Light Pink**: #FFC0CB
- **Soft Pink**: #FFE4E1
- **Cream**: #FFF8F3
- **Warm Beige**: #F5E6D3
- **Dark Text**: #2D1B3D

### Typography
- **Headings**: Playfair Display (elegant serif)
- **Body**: Poppins (modern sans-serif)

## 📁 File Structure

```
cookie-bakery/
├── index.html          # Main homepage
├── cart.html           # Shopping cart page
├── styles.css          # Main stylesheet
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/jaygib63-lang/cookie-bakery.git
   ```

2. **Open in your browser**
   - Simply open `index.html` in your web browser
   - No build process or dependencies needed!

## 🛒 How to Use

### Browsing
- Navigate to different sections using the navigation bar
- Explore featured cookies, customer favorites, and reviews
- Scroll through the beautiful animations

### Shopping
1. Click "Add to Cart" on any cookie
2. View your cart count in the navbar
3. Click the cart icon to view your shopping cart
4. Adjust quantities or remove items
5. Click "Proceed to Checkout" to complete your order

## 💾 Local Storage

The cart is stored in your browser's local storage, so your items persist even if you refresh the page!

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px to 1199px
- **Mobile**: Below 768px

## 🍰 Featured Sections

### 1. Featured Collections
- Chocolate Chip Dream
- Strawberry Bliss
- Lavender Dream
- Caramel Crunch

### 2. Customer Favorites
- Triple Chocolate Delight
- Lemon Sunshine
- Berry Meadow
- Espresso Elegance

### 3. Customer Reviews
- Real testimonials with ratings
- Product recommendations
- Customer satisfaction showcase

## 🔧 Customization

### Adding New Cookies
Edit the `featured-grid` section in `index.html` and add new `cookie-card` elements:

```html
<div class="cookie-card" data-id="5" data-name="New Cookie" data-price="5.99">
    <div class="cookie-image">🍪</div>
    <div class="cookie-info">
        <h3>New Cookie Name</h3>
        <!-- Add details here -->
    </div>
</div>
```

### Changing Colors
Edit the CSS variables in `styles.css`:

```css
:root {
    --primary-pink: #FFB6C1;
    /* Change these values */
}
```

## 📦 Dependencies

- **Font Awesome** - For icons (CDN)
- **Google Fonts** - For typography (CDN)
- **Vanilla JavaScript** - No frameworks needed!

## 🌐 Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## 📝 Notes

- All product data is stored in localStorage
- Checkout is simulated (displays a thank you message)
- Fully functional without a backend
- Ready to integrate with a real backend/payment system

## 🎨 Fonts & Icons

- **Icons**: Font Awesome 6.4.0
- **Headings**: Playfair Display from Google Fonts
- **Body**: Poppins from Google Fonts

## 📄 License

Free to use and modify for personal or commercial projects.

## 👩‍💻 Made with Love

Crafted with attention to detail and a passion for beautiful web design. Enjoy your cozy cookie bakery website! 🍪✨

---

**Sweet Haven** - Where every cookie tells a story. Baked fresh, delivered with love. 💕