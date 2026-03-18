# TUMA - Fast Grocery Delivery Platform

## 🛒 About TUMA

**TUMA** is a fast, reliable grocery delivery service in **Windhoek, Namibia**. We deliver fresh groceries to your door in **45 minutes or less**, with no hidden fees and competitive pricing.

### Project License & IP Rights

**© 2026 TUMA** — All Rights Reserved  
**License ID:** TUMA-2026-PRO-001  
**Developer License:** TUMA-LICENSE-UNIQUE-IDENTIFIER  
_Unauthorized copying, modification, or distribution is strictly prohibited._

---

## ✨ Key Features

### 🛍️ Customer Platform (`index.html`)

- **Fast Shopping**: Browse products by category or search
- **Smart Cart**: Real-time cart management with live totals
- **Multiple Categories**:
  - 🥤 Drinks
  - 🍞 Bakery
  - 🥛 Dairy
  - 🍎 Fruit
  - 🥩 Meat
  - 🥦 Vegetables
  - 🍫 Snacks
  - 🧴 Household items
- **Flexible Delivery**: Choose from multiple zones with transparent delivery fees
- **Order Tracking**: Look up past orders using phone number
- **Responsive Design**: Works seamlessly on mobile, tablet, and desktop

### 🔐 Admin Panel (`tuma-admin.html`)

- **Product Management**: Add, edit, and manage inventory
- **Real-time Stats**: Order counts, revenue, and delivery metrics
- **Order Fulfillment**: Track and manage all customer orders
- **Secure Authentication**: PIN-protected admin access
- **Category Management**: Organize and manage product categories

---

## 🏗️ Project Structure

```
app.tuma/
├── index.html          # Customer-facing shop & ordering platform
├── tuma-admin.html     # Admin dashboard for product & order management
└── README.md           # This file
```

---

## 🔧 Technical Stack

- **Frontend**: Vanilla HTML5 + CSS3 + JavaScript (ES5+)
- **Styling**: Custom CSS with CSS Variables for theming
- **Backend**: Google Apps Script (for order processing)
- **Storage**: Browser LocalStorage + Google Sheets
- **Icons**: Font Awesome 6.4.0
- **Fonts**: Plus Jakarta Sans (Google Fonts)

### Color Scheme

- **Primary Green**: `#00b14f` (Brand color)
- **Dark**: `#1a1a2e` (Text)
- **Light**: `#f3f4f6` (Backgrounds)
- **Accents**: Orange, Red, Yellow for categories

---

## 🚀 Getting Started

### For Customers

1. Open `index.html` in a web browser
2. Browse products by category or search
3. Add items to your cart
4. Proceed to checkout
5. Enter delivery details and select your zone
6. Place order and track delivery

### For Admin

1. Open `tuma-admin.html` in a web browser
2. Enter the admin PIN to login
3. Manage products, inventory, and orders
4. View real-time statistics and metrics

---

## 📦 Product Categories & Pricing

Products are organized by category with dynamic pricing. Sample categories:

- **Drinks**: Beverages, juices, sodas
- **Bakery**: Bread, pastries, baked goods
- **Dairy**: Milk, cheese, yogurt, butter
- **Fruit**: Fresh seasonal fruits
- **Meat**: Fresh meat & protein options
- **Vegetables**: Fresh produce
- **Snacks**: Chips, nuts, chocolates
- **Household**: Cleaning supplies, essentials

---

## 🚚 Delivery Zones & Fees

The platform supports multiple delivery zones with varying fees:

| Zone          | Fee    | Area                      |
| ------------- | ------ | ------------------------- |
| Windhoek West | NAD 10 | Windhoek West             |
| Khomasdal     | NAD 15 | Khomasdal area            |
| CBD           | NAD 20 | Central Business District |

_Note: Delivery fees are added to subtotal during checkout_

---

## 💾 Data Storage

- **Orders**: Submitted via Google Apps Script to Google Sheets
- **Products**: Managed in LocalStorage (admin panel)
- **Cart**: Stored in browser session (customer-side)
- **Order History**: Retrieved from Google Sheets backend

### Google Apps Script Integration

```javascript
SCRIPT_URL = "https://script.google.com/macros/s/[SCRIPT_ID]/exec";
```

_The backend script processes orders and stores them in Google Sheets for tracking._

---

## 🔐 Security & Authentication

- **Admin Panel**: PIN-protected login (set in admin HTML)
- **Order Validation**: Client-side and server-side validation
- **Phone Verification**: Orders tracked via phone number lookup
- **No Payment Processing**: Orders confirmed via form submission (payment handled externally)

---

## 📱 Responsive Design

The platform is fully responsive:

- **Mobile** (< 640px): Single column layout, drawer-based cart
- **Tablet** (640px - 1024px): Two-column layout
- **Desktop** (> 1024px): Three-column layout with sidebars

---

## 🎨 Customization

### Changing Brand Colors

Edit the `:root` CSS variables in the `<style>` section:

```css
:root {
  --green: #00b14f; /* Primary brand color */
  --dark: #1a1a2e; /* Text color */
  --light: #f3f4f6; /* Background color */
  /* ... other variables ... */
}
```

### Adding New Categories

1. Add emoji + category filter to mobile pills
2. Add to sidebar category list
3. Update `CAT_COLOURS` object in JavaScript
4. Add products via admin panel

---

## 📊 Key Functions

### Customer Platform Controls

- `addToCart(product, price)` - Add item to cart
- `changeQty(product, delta)` - Increase/decrease quantity
- `openCheckout()` - Open checkout modal
- `submitOrder()` - Validate and submit order
- `runSearch(query)` - Search products by name
- `applyFilter(category)` - Filter products by category
- `fetchOrders()` - Retrieve past orders by phone

### Admin Functions

- `addProduct()` - Add new product
- `editProduct()` - Modify product details
- `deleteProduct()` - Remove product from inventory
- `syncLocalStorage()` - Sync products to browser storage
- `loadStats()` - Display real-time metrics

---

## 🐛 Troubleshooting

### Problem: Cart not updating

**Solution**: Clear browser cache and refresh

### Problem: Orders not saving

**Solution**: Check Google Apps Script URL is correct and accessible

### Problem: Products not showing

**Solution**: Ensure admin has added products via admin panel

### Problem: Admin access denied

**Solution**: Verify PIN is correct (should be set in tuma-admin.html)

---

## 🚀 Future Enhancements

- [ ] Mobile app (React Native / Flutter)
- [ ] Payment gateway integration (OMT, Ozow, PayFast)
- [ ] Real-time driver tracking
- [ ] Promo codes and discounts
- [ ] Customer reviews and ratings
- [ ] Subscription/recurring orders
- [ ] Multi-language support
- [ ] Push notifications

---

## 📞 Support

For issues, feature requests, or support:

- **Phone**: [Your Contact]
- **Email**: [Your Email]
- **WhatsApp**: [Your WhatsApp]

---

## ⚖️ Terms & Conditions

- TUMA reserves the right to modify services and pricing
- All orders subject to availability and delivery zone coverage
- Refunds handled on case-by-case basis
- Customer must provide accurate delivery information
- Orders are final once placed

---

## 🛡️ Intellectual Property Notice

**IMPORTANT**: This code is proprietary and confidential.

```
╔════════════════════════════════════════════════════════════╗
║  TUMA GROCERY DELIVERY PLATFORM                            ║
║  © 2026 TUMA. ALL RIGHTS RESERVED.                         ║
║  License: TUMA-2026-PRO-001                                ║
║  Unique Identifier: TUMA-LICENSE-UNIQUE-IDENTIFIER         ║
║  Developer: [Your Name/Organization]                       ║
║  Issue Date: March 18, 2026                                ║
║                                                            ║
║  Unauthorized copying, modification, or redistribution     ║
║  of this code is strictly prohibited and may result in     ║
║  legal action.                                             ║
║                                                            ║
║  All trademarks and service marks are the property of      ║
║  TUMA. Use only with express written permission.           ║
╚════════════════════════════════════════════════════════════╝
```

---

**Last Updated**: March 18, 2026  
**Version**: 1.0.0 PRO  
**Status**: Production Ready
