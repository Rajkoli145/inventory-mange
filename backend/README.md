# Inventory Forecasting - Backend

This directory contains the backend configuration and rules for the Inventory Forecasting application using Firebase services.

## Services Used

- **Firebase Authentication**: User authentication and authorization
- **Cloud Firestore**: NoSQL database for storing inventory and sales data
- **Firebase Hosting**: Static web hosting (optional)

## File Structure

```
backend/
├── firebase.json          # Firebase project configuration
├── firestore.rules       # Firestore security rules
├── package.json          # Backend dependencies and scripts
└── README.md             # This file
```

## Database Structure

The application uses a user-isolated data structure:

```
users/
  {userId}/
    products/
      {productId}
        - name: string
        - category: string
        - price: number (in INR)
        - stock: number
        - reorderLevel: number
        - description: string
        - createdAt: timestamp
        - updatedAt: timestamp
    
    sales/
      {saleId}
        - productId: string
        - productName: string
        - quantity: number
        - unitPrice: number (in INR)
        - totalAmount: number (in INR)
        - date: timestamp
        - createdAt: timestamp
    
    profile/
      - email: string
      - displayName: string
      - createdAt: timestamp
      - lastLogin: timestamp
```

## Security Rules

The Firestore security rules ensure:

- **User Isolation**: Users can only access their own data
- **Authentication Required**: All operations require valid authentication
- **Data Validation**: Proper data types and required fields
- **Read/Write Permissions**: Appropriate permissions for different operations

## Firebase Configuration

### Prerequisites

1. Firebase CLI installed globally:
   ```bash
   npm install -g firebase-tools
   ```

2. Firebase project created in Firebase Console

### Setup

1. Login to Firebase:
   ```bash
   firebase login
   ```

2. Initialize Firebase in the project:
   ```bash
   firebase init
   ```

3. Select the following services:
   - Firestore
   - Authentication
   - Hosting (optional)

### Deployment

1. Deploy Firestore rules:
   ```bash
   firebase deploy --only firestore:rules
   ```

2. Deploy all services:
   ```bash
   firebase deploy
   ```

### Local Development

1. Start Firebase emulators:
   ```bash
   firebase emulators:start
   ```

2. This will start:
   - Firestore Emulator (port 8080)
   - Authentication Emulator (port 9099)
   - Firebase UI (port 4000)

## Environment Variables

For production deployment, ensure the following are configured in Firebase Console:

- **Authentication Providers**: Email/Password, Google (optional)
- **Firestore Database**: Production mode with security rules
- **Project Settings**: Web app configuration

## Security Considerations

- All database operations require user authentication
- Data is isolated per user account
- Input validation on both client and server side
- Proper error handling and logging
- Regular security rule audits

## Monitoring

Firebase provides built-in monitoring for:
- Authentication usage
- Firestore read/write operations
- Performance metrics
- Error tracking

Access these through the Firebase Console under your project.

## Backup and Recovery

- Firestore automatically handles backups
- Export data using Firebase CLI for additional backups
- Implement proper error handling in the frontend

## Scripts

- `npm run deploy`: Deploy to Firebase
- `npm run serve`: Serve locally with Firebase
- `npm run emulators`: Start Firebase emulators
- `npm run init`: Initialize Firebase project
