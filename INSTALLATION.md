# Installation Guide - E-Commerce MERN Application

## Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v16 or higher) - [Download](https://nodejs.org/)
- **MongoDB** - Local installation or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) account
- **npm** or **yarn** package manager
- **Git** (optional, for cloning)

## Step-by-Step Installation

### 1. Download/Clone the Project

If you have the project files, navigate to the project directory. Otherwise:
```bash
git clone <repository-url>
cd ecommerce-app
```

### 2. Backend Setup

#### 2.1 Navigate to Backend Directory
```bash
cd backend
```

#### 2.2 Install Dependencies
```bash
npm install
```

This will install all required packages:
- express
- mongoose
- bcryptjs
- jsonwebtoken
- dotenv
- cors
- helmet
- express-rate-limit
- express-validator
- multer
- cookie-parser

#### 2.3 Configure Environment Variables

Create a `.env` file in the backend directory:
```bash
cp .env.example .env
```

Or create manually with the following content:
```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/ecommerce
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRE=7d
FRONTEND_URL=http://localhost:5173
```

**Important:** 
- If using MongoDB Atlas, replace `MONGODB_URI` with your Atlas connection string
- Change `JWT_SECRET` to a strong, random string in production

#### 2.4 Start MongoDB

If using local MongoDB:
```bash
# On Windows
net start MongoDB

# On macOS (with Homebrew)
brew services start mongodb-community

# On Linux
sudo systemctl start mongod
```

#### 2.5 Seed Database with Demo Data
```bash
npm run seed
```

This creates:
- 2 demo users (admin and customer)
- 6 sample products
- Categories and initial data

#### 2.6 Start Backend Server
```bash
# Development mode with auto-reload
npm run dev

# Production mode
npm start
```

Backend will run on: **http://localhost:5000**

You should see:
```
✅ MongoDB Connected: localhost
🚀 Server running in development mode on port 5000
```

### 3. Frontend Setup

Open a **new terminal window** (keep backend running).

#### 3.1 Navigate to Frontend Directory
```bash
cd frontend
```

#### 3.2 Install Dependencies
```bash
npm install
```

This will install:
- react
- react-dom
- react-router-dom
- @reduxjs/toolkit
- react-redux
- axios
- react-icons
- react-toastify
- tailwindcss
- vite

#### 3.3 Start Development Server
```bash
npm run dev
```

Frontend will run on: **http://localhost:5173**

You should see:
```
  VITE v5.0.8  ready in 500 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

### 4. Access the Application

Open your browser and navigate to:
```
http://localhost:5173
```

## Demo Accounts

After seeding, use these credentials:

### Admin Account
- **Email:** admin@example.com
- **Password:** admin123
- **Access:** Full admin dashboard, product/user/order management

### Customer Account
- **Email:** john@example.com
- **Password:** john123
- **Access:** Shopping, cart, checkout, order history

## Verify Installation

### Backend Health Check
```bash
curl http://localhost:5000/api/health
```

Expected response:
```json
{"success":true,"message":"Server is running"}
```

### Test API Endpoints

**Get Products:**
```bash
curl http://localhost:5000/api/products
```

**Login:**
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"admin123"}'
```

## Common Issues & Solutions

### Issue 1: MongoDB Connection Error
**Error:** `MongooseServerSelectionError: connect ECONNREFUSED`

**Solution:**
- Ensure MongoDB is running
- Check `MONGODB_URI` in `.env`
- For Atlas, verify connection string and whitelist your IP

### Issue 2: Port Already in Use
**Error:** `EADDRINUSE: address already in use :::5000`

**Solution:**
```bash
# Find process using port 5000
# Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# macOS/Linux
lsof -ti:5000 | xargs kill -9
```

Or change `PORT` in `.env`

### Issue 3: Module Not Found
**Error:** `Cannot find module 'express'`

**Solution:**
```bash
# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Issue 4: CORS Error
**Error:** `Access to XMLHttpRequest blocked by CORS policy`

**Solution:**
- Verify `FRONTEND_URL` in backend `.env` matches frontend URL
- Restart backend server after changing `.env`

### Issue 5: JWT Token Invalid
**Error:** `Not authorized, token failed`

**Solution:**
- Clear browser localStorage
- Login again
- Verify `JWT_SECRET` is set in `.env`

## Building for Production

### Frontend Build
```bash
cd frontend
npm run build
```

Output will be in `frontend/dist/`

### Backend Production
```bash
cd backend
NODE_ENV=production npm start
```

## Environment-Specific Configuration

### Development
- Hot reload enabled
- Detailed error messages
- CORS allows localhost

### Production
- Set `NODE_ENV=production`
- Use strong `JWT_SECRET`
- Configure proper CORS origins
- Use MongoDB Atlas or production database
- Enable HTTPS
- Set up proper logging

## Database Management

### Reset Database
```bash
cd backend
npm run seed -- -d  # Destroy data
npm run seed        # Import fresh data
```

### Backup Database
```bash
# MongoDB local backup
mongodump --db ecommerce --out ./backup

# Restore
mongorestore --db ecommerce ./backup/ecommerce
```

## Additional Commands

### Backend
```bash
npm start          # Start production server
npm run dev        # Start development server with nodemon
npm run seed       # Seed database
npm run seed -- -d # Clear database
```

### Frontend
```bash
npm run dev        # Start development server
npm run build      # Build for production
npm run preview    # Preview production build
```

## Next Steps

1. **Customize the application** - Modify colors, branding, features
2. **Add payment integration** - Implement Stripe/PayPal
3. **Deploy to production** - Use Heroku, Railway, Vercel, Netlify
4. **Set up CI/CD** - Automate testing and deployment
5. **Add more features** - Wishlist, product comparison, etc.

## Support

If you encounter issues:
1. Check this guide thoroughly
2. Review error messages carefully
3. Verify all environment variables
4. Ensure all dependencies are installed
5. Check MongoDB connection

## Security Checklist

Before deploying to production:
- [ ] Change `JWT_SECRET` to a strong random string
- [ ] Use environment variables for all secrets
- [ ] Enable HTTPS
- [ ] Configure proper CORS origins
- [ ] Set up rate limiting
- [ ] Use MongoDB Atlas with authentication
- [ ] Review and update security headers
- [ ] Implement proper logging
- [ ] Set up monitoring

---

**Congratulations!** Your e-commerce application is now running. Happy coding! 🚀
