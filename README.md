# E-Commerce Application - MERN Stack

A complete, production-ready e-commerce application built with React, Node.js, Express, MongoDB, and Redux Toolkit.

## 🚀 Features

### User Features
- User authentication (JWT-based login/register)
- Browse products with filters (category, price, rating)
- Search functionality
- Product details with reviews and ratings
- Shopping cart with quantity management
- Checkout process with shipping address
- Order history
- User profile management

### Admin Features
- Admin dashboard
- Product management (CRUD operations)
- Order management
- User management
- Role-based access control

### Technical Features
- Redux Toolkit for state management
- JWT authentication with bcrypt password hashing
- Image upload with Multer
- Input validation
- Error handling middleware
- Rate limiting
- CORS and Helmet security
- Responsive design with Tailwind CSS
- Toast notifications

## 📁 Project Structure

```
ecommerce-app/
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── productController.js
│   │   ├── orderController.js
│   │   └── adminController.js
│   ├── middleware/
│   │   ├── auth.js
│   │   ├── errorHandler.js
│   │   ├── validation.js
│   │   └── upload.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Product.js
│   │   └── Order.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── productRoutes.js
│   │   ├── orderRoutes.js
│   │   └── adminRoutes.js
│   ├── utils/
│   │   ├── generateToken.js
│   │   └── seedData.js
│   ├── uploads/
│   ├── .env.example
│   ├── server.js
│   └── package.json
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── Navbar.jsx
    │   │   ├── Footer.jsx
    │   │   ├── ProductCard.jsx
    │   │   ├── Loader.jsx
    │   │   ├── Modal.jsx
    │   │   └── PrivateRoute.jsx
    │   ├── pages/
    │   │   ├── HomePage.jsx
    │   │   ├── ProductsPage.jsx
    │   │   ├── ProductDetailPage.jsx
    │   │   ├── CartPage.jsx
    │   │   ├── CheckoutPage.jsx
    │   │   ├── LoginPage.jsx
    │   │   ├── RegisterPage.jsx
    │   │   ├── ProfilePage.jsx
    │   │   ├── AdminDashboard.jsx
    │   │   └── admin/
    │   │       ├── AdminProducts.jsx
    │   │       ├── AdminOrders.jsx
    │   │       └── AdminUsers.jsx
    │   ├── redux/
    │   │   ├── store.js
    │   │   └── slices/
    │   │       ├── authSlice.js
    │   │       ├── productSlice.js
    │   │       ├── cartSlice.js
    │   │       └── orderSlice.js
    │   ├── utils/
    │   │   └── axios.js
    │   ├── App.jsx
    │   ├── main.jsx
    │   └── index.css
    ├── index.html
    ├── vite.config.js
    ├── tailwind.config.js
    └── package.json
```

## 🛠 Installation & Setup

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or Atlas)
- npm or yarn

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file:
```bash
cp .env.example .env
```

4. Update `.env` with your values:
```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/ecommerce
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRE=7d
FRONTEND_URL=http://localhost:5173
```

5. Seed database with demo data:
```bash
npm run seed
```

6. Start backend server:
```bash
npm run dev
```

Backend will run on http://localhost:5000

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start development server:
```bash
npm run dev
```

Frontend will run on http://localhost:5173

## 👤 Demo Accounts

After seeding the database, you can use these accounts:

**Admin Account:**
- Email: admin@example.com
- Password: admin123

**Customer Account:**
- Email: john@example.com
- Password: john123

## 🔌 API Endpoints

### Authentication
- POST `/api/auth/register` - Register new user
- POST `/api/auth/login` - Login user
- GET `/api/auth/me` - Get current user
- PUT `/api/auth/profile` - Update profile

### Products
- GET `/api/products` - Get all products (with filters)
- GET `/api/products/featured` - Get featured products
- GET `/api/products/:id` - Get single product
- POST `/api/products` - Create product (Admin)
- PUT `/api/products/:id` - Update product (Admin)
- DELETE `/api/products/:id` - Delete product (Admin)
- POST `/api/products/:id/reviews` - Add review

### Orders
- POST `/api/orders` - Create order
- GET `/api/orders/myorders` - Get user orders
- GET `/api/orders/:id` - Get order by ID
- GET `/api/orders` - Get all orders (Admin)
- PUT `/api/orders/:id/pay` - Update order to paid
- PUT `/api/orders/:id/deliver` - Update order to delivered (Admin)

### Admin
- GET `/api/admin/users` - Get all users
- DELETE `/api/admin/users/:id` - Delete user
- PUT `/api/admin/users/:id/role` - Update user role

## 🎨 Tech Stack

### Frontend
- React 18
- Vite
- Redux Toolkit
- React Router v6
- Tailwind CSS
- Axios
- React Icons
- React Toastify

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT for authentication
- Bcrypt for password hashing
- Multer for file uploads
- Express Validator
- Helmet for security
- CORS
- Rate limiting

## 🔒 Security Features

- JWT authentication
- Password hashing with bcrypt
- Input validation
- Rate limiting
- Helmet security headers
- CORS configuration
- Protected routes
- Role-based access control

## 📝 Environment Variables

### Backend (.env)
```
NODE_ENV=development
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRE=7d
FRONTEND_URL=http://localhost:5173
```

## 🚀 Deployment

### Quick Deploy (5 minutes)
See **[QUICK-DEPLOY.md](QUICK-DEPLOY.md)** for the fastest way to get your app online.

### Full Deployment Guide
See **[DEPLOYMENT.md](DEPLOYMENT.md)** for comprehensive deployment instructions including:
- Render (Free tier available)
- Railway
- Vercel + Render
- Docker deployment
- Production optimizations

### Pre-Deployment Check
```bash
node scripts/deploy-check.js
```

### Deployment Options
1. **Render** - Easiest, free tier available
2. **Railway** - Simple, great developer experience
3. **Vercel (Frontend) + Render (Backend)** - Best performance
4. **Docker** - Full control, any platform
5. **DigitalOcean/AWS** - Production-grade

All deployment files are included:
- `render.yaml` - Render configuration
- `railway.json` - Railway configuration
- `vercel.json` - Vercel configuration
- `Dockerfile` - Docker configuration
- `docker-compose.yml` - Local Docker setup

## 📦 Build for Production

### Frontend
```bash
cd frontend
npm run build
```

### Backend
```bash
cd backend
npm start
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

Built with ❤️ by a Senior Full-Stack MERN Engineer

## 🙏 Acknowledgments

- React documentation
- Express.js documentation
- MongoDB documentation
- Tailwind CSS
- Redux Toolkit

---

For any questions or issues, please open an issue on GitHub.
