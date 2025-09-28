# Inventory Forecasting Web Application

A comprehensive inventory management and demand forecasting system built with HTML, CSS, JavaScript, and Firebase.

## Features

### 🔐 Authentication
- Admin login with Firebase Authentication
- Demo credentials provided for testing
- Secure session management

### 📊 Dashboard
- Real-time inventory statistics
- Sales overview and trends
- Low stock alerts
- Interactive charts and visualizations

### 📦 Product Management
- Add, edit, and delete products
- Category-based organization
- Stock level monitoring
- Reorder level management

### 💰 Sales Management
- Record daily/weekly sales
- Automatic inventory updates
- Sales history and filtering
- Revenue tracking

### 🔮 Demand Forecasting
- Moving Average algorithm
- Linear Regression forecasting
- Customizable forecast periods (7, 14, 30 days)
- Restock recommendations
- Stock-out risk analysis

### 📈 Reports & Analytics
- Sales performance reports
- Inventory status reports
- Export to CSV functionality
- Print-friendly reports
- Date range filtering

## Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Backend**: Firebase (Firestore Database + Authentication)
- **Charts**: Chart.js
- **Icons**: Font Awesome
- **Hosting**: Can be deployed to Firebase Hosting

## Demo Mode

The application runs in demo mode by default, using localStorage for data persistence. This allows you to test all features without setting up Firebase.

### Demo Credentials
- **Email**: admin@inventory.com
- **Password**: admin123

## Setup Instructions

### Option 1: Demo Mode (Recommended for Testing)
1. Clone or download the project files
2. Open `index.html` in a web browser
3. Use the demo credentials to login
4. Explore all features with sample data

### Option 2: Firebase Setup (Production)
1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com/)
2. Enable Authentication and Firestore Database
3. Update `js/firebase-config.js` with your Firebase configuration:
   ```javascript
   const firebaseConfig = {
       apiKey: "your-api-key",
       authDomain: "your-project.firebaseapp.com",
       projectId: "your-project-id",
       storageBucket: "your-project.appspot.com",
       messagingSenderId: "your-sender-id",
       appId: "your-app-id"
   };
   ```
4. Set `DEMO_MODE = false` in `firebase-config.js`
5. Deploy to Firebase Hosting or any web server

## File Structure

```
inventory-forecasting/
├── index.html              # Login page
├── dashboard.html          # Main dashboard
├── products.html           # Product management
├── sales.html             # Sales management
├── forecast.html          # Demand forecasting
├── reports.html           # Reports and analytics
├── styles/
│   └── main.css           # Main stylesheet
├── js/
│   ├── firebase-config.js  # Firebase configuration
│   ├── auth.js            # Authentication logic
│   ├── auth-check.js      # Auth state management
│   ├── dashboard.js       # Dashboard functionality
│   ├── products.js        # Product management
│   ├── sales.js           # Sales management
│   ├── forecasting.js     # Forecasting algorithms
│   ├── forecast.js        # Forecast page logic
│   └── reports.js         # Reports functionality
└── README.md              # This file
```

## Forecasting Algorithms

### Moving Average
Calculates the average of recent sales data to predict future demand.
```javascript
function movingAverage(sales, windowSize) {
    // Implementation in forecasting.js
}
```

### Linear Regression
Uses historical trends to predict future sales patterns.
```javascript
function linearRegression(salesData, forecastPeriod) {
    // Implementation in forecasting.js
}
```

## Key Features Explained

### Product Management
- **CRUD Operations**: Create, read, update, delete products
- **Stock Monitoring**: Real-time stock level tracking
- **Category Management**: Organize products by categories
- **Reorder Alerts**: Automatic low stock notifications

### Sales Tracking
- **Inventory Integration**: Sales automatically reduce stock levels
- **Historical Data**: Complete sales history with filtering
- **Revenue Tracking**: Real-time revenue calculations
- **Data Validation**: Prevents overselling and invalid entries

### Forecasting Engine
- **Multiple Algorithms**: Choose between moving average and linear regression
- **Flexible Periods**: Forecast for 7, 14, or 30 days
- **Restock Recommendations**: Intelligent suggestions based on demand
- **Risk Analysis**: Identify products at risk of stock-out

### Reporting System
- **Comprehensive Reports**: Sales, inventory, and forecast reports
- **Export Functionality**: Download reports as CSV files
- **Visual Analytics**: Charts and graphs for better insights
- **Print Support**: Print-friendly report layouts

## Browser Compatibility

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## Performance Considerations

- Lazy loading of charts and heavy components
- Efficient data filtering and pagination
- Optimized CSS for fast rendering
- Minimal external dependencies

## Security Features

- Firebase Authentication integration
- Input validation and sanitization
- XSS protection
- Secure data transmission

## Customization

### Adding New Categories
Update the category options in HTML files:
```html
<option value="YourCategory">Your Category</option>
```

### Modifying Forecasting Algorithms
Extend the `ForecastingEngine` class in `forecasting.js`:
```javascript
class ForecastingEngine {
    yourCustomAlgorithm(salesData) {
        // Your implementation
    }
}
```

### Styling Customization
Modify `styles/main.css` to change the appearance:
```css
:root {
    --primary-color: #your-color;
    --secondary-color: #your-color;
}
```

## Troubleshooting

### Common Issues

1. **Charts not displaying**: Ensure Chart.js is loaded properly
2. **Data not persisting**: Check localStorage in browser dev tools
3. **Authentication issues**: Verify Firebase configuration
4. **Responsive issues**: Test on different screen sizes

### Debug Mode
Enable console logging by adding to any JS file:
```javascript
console.log('Debug info:', data);
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the MIT License.

## Support

For issues and questions:
1. Check the troubleshooting section
2. Review browser console for errors
3. Ensure all files are properly loaded
4. Test with demo credentials first

## Future Enhancements

- Mobile app version
- Advanced forecasting models
- Multi-user support
- Barcode scanning
- Supplier management
- Purchase order automation
- Advanced analytics and ML integration

---

**Note**: This application is designed for educational and demonstration purposes. For production use, implement additional security measures and data validation.
