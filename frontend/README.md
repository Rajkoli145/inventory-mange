# Inventory Forecasting - Frontend

This is the frontend application for the Inventory Forecasting system built with vanilla HTML, CSS, and JavaScript.

## Features

- **Dashboard**: Real-time inventory statistics and charts
- **Products Management**: Add, edit, and manage product inventory
- **Sales Tracking**: Record and monitor sales transactions
- **Reports**: Generate comprehensive inventory and sales reports
- **Forecasting**: Predict future inventory needs
- **Multi-user Support**: User-specific data isolation

## Technology Stack

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with Grid and Flexbox
- **JavaScript (ES6+)**: Interactive functionality
- **Firebase**: Authentication and Firestore database
- **Chart.js**: Data visualization
- **Font Awesome**: Icons
- **Inter Font**: Typography

## Getting Started

### Prerequisites

- Python 3.x (for local development server)
- Modern web browser
- Firebase project configured

### Installation

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Start the development server:
   ```bash
   npm start
   # or
   python3 -m http.server 3000
   ```

3. Open your browser and navigate to:
   ```
   http://localhost:3000
   ```

## File Structure

```
frontend/
├── index.html              # Login/Landing page
├── dashboard.html          # Main dashboard
├── products.html           # Product management
├── sales.html             # Sales tracking
├── reports.html           # Reports and analytics
├── forecast.html          # Inventory forecasting
├── register.html          # User registration
├── js/                    # JavaScript modules
│   ├── firebase-config.js # Firebase configuration
│   ├── user-context.js    # User authentication
│   ├── dashboard.js       # Dashboard functionality
│   ├── products.js        # Product management
│   ├── sales.js          # Sales tracking
│   ├── reports.js        # Reports generation
│   └── forecast.js       # Forecasting algorithms
├── styles/
│   └── main.css          # Main stylesheet
└── package.json          # Project configuration
```

## Configuration

1. Update Firebase configuration in `js/firebase-config.js`
2. Ensure Firestore security rules are properly configured
3. Set up authentication providers in Firebase Console

## Currency

The application uses Indian Rupees (₹) as the primary currency. All prices and calculations are in INR.

## Browser Support

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## Development

For development, you can use any static file server. The included npm scripts provide convenient options:

- `npm start`: Start server on port 3000
- `npm run dev`: Start server on port 8080
- `npm run serve`: Start server on default port (8000)
