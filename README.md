# Restaurant Management System

A complete restaurant website with menu management, cart functionality, billing, and sales reporting built with HTML, CSS, and JavaScript.

## Features

### 1. Menu Management (CRUD Operations)
- **View Menu**: Display all menu items in a beautiful grid layout with images
- **Add Items**: Create new menu items with name, price, and image URL
- **Edit Items**: Update existing menu items
- **Delete Items**: Remove menu items with confirmation
- **Default Items**: Pre-loaded with idly, poori, coffee, dosai, vada, pazhampori

### 2. Menu Display & Cart
- **Interactive Menu**: Click any menu item to add it to the cart
- **Cart Management**: 
  - View all cart items with quantities
  - Increase/decrease item quantities
  - Remove items from cart
  - Clear entire cart
- **Real-time Updates**: Cart totals update automatically

### 3. Billing & Payment
- **Order Summary**: View complete order details with total
- **Pay Now**: 
  - Opens payment modal with QR code
  - Static QR code for payment (UPI format)
  - Confirms payment and saves order to history
- **Print Bill**: Print-friendly bill format with order details

### 4. Monthly Sales Report
- **Date Selection**: Choose any month/year to view sales
- **Comprehensive Reports**:
  - Total sales for selected month
  - Total number of orders
  - Average order value
  - Item-wise sales breakdown
  - Daily sales summary

## Technology Stack

- **HTML5**: Structure and semantic markup
- **CSS3**: Modern, responsive styling with gradients and animations
- **JavaScript (Vanilla)**: All functionality without frameworks
- **localStorage**: Client-side data persistence
- **QRCode.js**: CDN library for QR code generation

## File Structure

```
restaurant-website/
├── index.html          # Main HTML file
├── styles/
│   └── style.css      # All styling
├── scripts/
│   ├── main.js        # App initialization and navigation
│   ├── menu.js        # Menu CRUD operations
│   ├── cart.js        # Cart and billing logic
│   └── sales.js       # Monthly sales report
├── images/            # Menu item images directory (optional)
└── README.md          # Project documentation
```

## How to Use

1. **Open the Website**: Simply open `index.html` in a modern web browser
2. **View Menu**: Click on "Menu" tab to see all available items
3. **Add to Cart**: Click any menu item to add it to your cart
4. **Manage Cart**: Go to "Cart & Billing" to view, modify, or clear your cart
5. **Pay**: Click "Pay Now" to see QR code and confirm payment
6. **Manage Menu**: Go to "Manage Menu" to add, edit, or delete menu items
7. **View Reports**: Go to "Sales Report" to view monthly sales data

## Data Storage

All data is stored in browser localStorage:
- **restaurant_menu**: Menu items
- **restaurant_cart**: Current cart items
- **restaurant_orders**: Completed orders history

Note: Data will be cleared if browser cache/localStorage is cleared.

## Browser Compatibility

Works on all modern browsers:
- Chrome
- Firefox
- Safari
- Edge

## Features in Detail

### Image Handling
- Supports image URLs for menu items
- Automatic placeholder images if URL is not provided or invalid
- Images are displayed in menu grid and admin panel

### QR Code Payment
- Generates UPI payment QR code
- Amount is included in QR code data
- Static payment method (same QR structure for all payments)

### Print Bill
- Print-friendly bill format
- Includes order date, order ID, itemized list, and total
- Browser's native print functionality

## Future Enhancements

Potential improvements:
- Image upload functionality (currently uses URLs)
- Multiple payment methods
- Customer management
- Table reservation system
- Email/SMS notifications
- Backend integration for data persistence

## License

This project is open source and available for educational purposes.

