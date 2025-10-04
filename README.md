# Modern Mini App Shop

A sleek, modern Telegram mini app shop with category-based product browsing and comprehensive order management system.

## Features

### 🎨 Modern Interface
- **Category-based navigation** - Browse products by category
- **Sleek design** - Modern gradient backgrounds and smooth animations
- **Responsive layout** - Works perfectly on mobile devices
- **Visual effects** - Anime.js animations and hover effects

### 🛍️ Shopping Experience
- **6 Product Categories**:
  - Electronics 💻
  - Fashion 👗
  - Home & Living 🏠
  - Beauty 💄
  - Sports & Fitness 🏋️
  - Books & Media 📚
- **Shopping Cart** - Add products and manage cart
- **Product Details** - Each product has name, price, description, and image
- **Smooth Navigation** - Easy category-to-product flow with back navigation

### 📊 Order Management System
- **JSON Storage** - All orders saved in structured JSON files
- **Individual Order Reading** - View specific orders by ID
- **Bulk Order Export** - Export all orders as JSON file
- **User-specific Orders** - Filter orders by user ID
- **Order Statistics** - Revenue, order counts, and status tracking

### 🤖 Bot Commands

#### General Commands
- `/start` - Open the shop interface
- `/help` - Show available commands

#### Owner Commands (Admin Only)
- `/orders list [limit]` - Show recent orders (default: 5)
- `/orders get <order_id>` - Get specific order details
- `/orders user <user_id>` - Get all orders for a specific user
- `/orders export` - Export all orders as JSON file
- `/stats` - Show shop statistics and data overview

## File Structure

```
├── index.html          # Category selection page
├── products.html       # Product listing page
├── main.py            # Telegram bot with JSON storage
├── orders.json        # Order database (auto-created)
├── products.json      # Product database (auto-created)
├── users.json         # User database (auto-created)
└── README.md          # This file
```

## Installation & Setup

1. **Clone or download the files**
2. **Install Python dependencies**:
   ```bash
   pip install python-telegram-bot
   ```
3. **Configure the bot**:
   - Update `BOT_TOKEN` in `main.py` with your Telegram bot token
   - Update `OWNER_ID` with your Telegram user ID
   - Update `WEB_APP_URL` with your deployed web app URL

4. **Deploy the web app**:
   - Upload `index.html` and `products.html` to your web server
   - Ensure both files are accessible via HTTPS

5. **Run the bot**:
   ```bash
   python main.py
   ```

## Usage Examples

### Viewing Orders
```
/orders list 10          # Show last 10 orders
/orders get 1            # Get order #1 details
/orders user 123456      # Get orders for user 123456
/orders export           # Export all orders as JSON
```

### Order Data Structure
```json
{
  "id": 1,
  "order_number": "ORD-000001",
  "user_id": 123456,
  "username": "example_user",
  "items": [
    {
      "name": "Wireless Earbuds",
      "quantity": 2,
      "price": 79.99
    }
  ],
  "total": 159.98,
  "timestamp": "2025-01-15T10:30:00",
  "status": "pending"
}
```

## Technical Details

### Web App Features
- **Anime.js** - Smooth animations and transitions
- **Font Awesome** - Professional icons
- **Telegram Web App API** - Native Telegram integration
- **Local Storage** - Cart persistence
- **Responsive Design** - Mobile-first approach

### Bot Features
- **JSON File Storage** - No database required
- **Error Handling** - Comprehensive logging and error management
- **Data Validation** - Input sanitization and validation
- **Statistics** - Built-in analytics and reporting
- **Export Functionality** - Easy data backup and analysis

## Customization

### Adding New Categories
1. Add category to the `categories` array in `index.html`
2. Add corresponding products to the `products` object
3. Update the category icon and styling

### Modifying Products
1. Edit the `products` object in `index.html` and `products.html`
2. Or modify `products.json` for bot-side product management

### Styling Changes
- Modify CSS variables in both HTML files
- Update gradient colors and animations
- Customize fonts and spacing

## Security Considerations

- Bot token should be kept secure
- Owner commands are restricted by user ID
- Input validation on all web app data
- JSON files should have appropriate permissions

## Troubleshooting

### Common Issues
1. **Web app not loading** - Check HTTPS and CORS settings
2. **Orders not saving** - Verify file permissions for JSON files
3. **Bot commands not working** - Check bot token and permissions
4. **Categories not showing** - Verify JavaScript console for errors

### Debug Commands
- Check browser console for web app errors
- Monitor bot logs for backend issues
- Verify JSON file integrity

## Future Enhancements

- [ ] Payment integration
- [ ] Inventory management
- [ ] User authentication
- [ ] Product search functionality
- [ ] Order tracking system
- [ ] Admin dashboard
- [ ] Multi-language support

## License

This project is open source and available under the MIT License.

---

For support or questions, please contact the developer or create an issue in the repository.