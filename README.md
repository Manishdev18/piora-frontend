# React eCommerce Frontend

A modern, responsive eCommerce frontend built with React, TypeScript, and Tailwind CSS. This application provides a complete shopping experience with product browsing, cart management, user authentication, and payment processing.

## Features

- **Product Catalog**: Browse products with categories and search functionality
- **Shopping Cart**: Add, remove, and manage items in cart
- **User Authentication**: Registration, login, and profile management
- **Order Management**: Place orders and view order history
- **Payment Integration**: Secure checkout with Stripe
- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **Type Safety**: Full TypeScript implementation
- **Modern UI**: Clean, intuitive interface with smooth interactions

## Tech Stack

- **Framework**: React 18
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Routing**: React Router DOM v6
- **State Management**: React Query for server state
- **Forms**: React Hook Form
- **UI Components**: Headless UI, Heroicons
- **HTTP Client**: Axios
- **Notifications**: React Toastify
- **Payment**: Stripe.js

## Installation & Setup

### Prerequisites
- Node.js 16+
- npm or yarn

### Local Development

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd react-ecommerce-frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Environment Setup**
   ```bash
   cp .env.example .env.local
   # Edit .env.local with your configuration
   ```

4. **Start the development server**
   ```bash
   npm start
   # or
   yarn start
   ```

5. **Open your browser**
   Navigate to `http://localhost:3000`

## Environment Variables

Create a `.env.local` file in the root directory:

```env
REACT_APP_API_URL=http://localhost:8000/api
REACT_APP_STRIPE_PUBLISHABLE_KEY=your-stripe-publishable-key
```

## Project Structure

```
react-ecommerce-frontend/
├── public/              # Static assets
├── src/
│   ├── components/      # Reusable UI components
│   ├── contexts/        # React contexts (Auth, Cart)
│   ├── pages/          # Page components
│   ├── services/       # API service functions
│   ├── types/          # TypeScript type definitions
│   ├── utils/          # Utility functions
│   ├── App.tsx         # Main App component
│   └── index.tsx       # Application entry point
├── package.json        # Dependencies and scripts
└── tailwind.config.js  # Tailwind CSS configuration
```

## Available Scripts

- `npm start` - Start development server
- `npm build` - Build for production
- `npm test` - Run tests
- `npm run eject` - Eject from Create React App

## Key Features

### Authentication
- User registration and login
- JWT token management
- Protected routes
- Profile management

### Product Management
- Product grid and list views
- Category filtering
- Product search
- Product detail pages

### Shopping Cart
- Add/remove items
- Quantity management
- Persistent cart state
- Cart summary

### Checkout Process
- Shipping information
- Payment with Stripe
- Order confirmation
- Order history

## API Integration

This frontend connects to the Django eCommerce API backend. Make sure the API server is running and accessible at the URL specified in your environment variables.

## Styling

The application uses Tailwind CSS for styling with a custom design system:
- Responsive breakpoints
- Custom color palette
- Component utilities
- Mobile-first approach

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test your changes
5. Submit a pull request

## License

This project is licensed under the MIT License.