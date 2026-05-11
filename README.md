# Big Bite - Restaurant Ordering System

A full-stack web application for a dairy restaurant, featuring an online menu, user authentication, and a shopping cart.

## Tech Stack

**Frontend**
- React 19 with React Router v7
- Redux Toolkit for state management
- PrimeReact UI component library
- Axios for HTTP requests

**Backend**
- Node.js with Express 5
- MongoDB with Mongoose ODM
- JWT (JSON Web Tokens) for authentication
- bcrypt for password hashing

## Features

- Browse menu by category (Pizza, Pasta, Salads, Drinks)
- User registration and login with JWT authentication
- Shopping cart with real-time updates via Redux
- Admin panel to add and manage products
- Role-based access control (user / admin)
- Responsive design

## Project Structure

```
projectFinish/
├── client/                 # React frontend
│   └── src/
│       ├── Components/
│       │   ├── Product/    # Product list, single product, add product
│       │   ├── ShopingCart/
│       │   └── Shared/     # Layout, Header, Footer, Home, Admin
│       ├── Store/          # Redux slice
│       └── App.js
│
└── server/                 # Node.js backend
    ├── config/             # DB connection, CORS options
    ├── controller/         # Auth, product, shopping cart controllers
    ├── middleware/         # JWT verification middleware
    ├── models/             # Mongoose schemas (User, Product, ShoppingCart)
    ├── routes/             # API route definitions
    └── server.js
```

## Getting Started

### Prerequisites

- Node.js (v18+)
- MongoDB running locally or a MongoDB Atlas URI

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   cd YOUR_REPO_NAME
   ```

2. Set up the server:
   ```bash
   cd server
   npm install
   cp .env.example .env
   # Edit .env with your MongoDB URI and JWT secret
   ```

3. Set up the client:
   ```bash
   cd ../client
   npm install
   ```

### Running the App

In one terminal, start the server:
```bash
cd server
npm run dev
```

In another terminal, start the client:
```bash
cd client
npm start
```

The app will be available at `http://localhost:3000`.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login and receive JWT |
| GET | `/api/product` | Get all products |
| GET | `/api/product/:category` | Get products by category |
| POST | `/api/product` | Add a product (admin only) |
| GET | `/api/shoppingcart` | Get user's cart |
| POST | `/api/shoppingcart` | Add item to cart |
| DELETE | `/api/shoppingcart/:id` | Remove item from cart |

## Environment Variables

Copy `server/.env.example` to `server/.env` and fill in the values:

```
PORT=1234
DATABASE_URI=your_mongodb_connection_string
ACCESS_TOKEN_SECRET=your_jwt_secret
```
