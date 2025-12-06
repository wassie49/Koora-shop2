# Quick Deploy Guide (5 Minutes)

The fastest way to get your app online.

## 🚀 Deploy to Render (Free)

### 1. Setup MongoDB Atlas (2 minutes)
```
1. Go to mongodb.com/cloud/atlas
2. Sign up/Login
3. Create FREE cluster
4. Click "Connect" → "Connect your application"
5. Copy connection string
6. Replace <password> and add /ecommerce at end
   Example: mongodb+srv://user:pass123@cluster.mongodb.net/ecommerce
```

### 2. Push to GitHub (1 minute)
```bash
git init
git add .
git commit -m "Ready for deployment"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### 3. Deploy Backend (1 minute)
```
1. Go to render.com → Sign up/Login
2. Click "New +" → "Web Service"
3. Connect GitHub repo
4. Settings:
   - Name: my-ecommerce-api
   - Root Directory: backend
   - Build: npm install
   - Start: node server.js
   - Free plan
5. Environment Variables:
   NODE_ENV=production
   MONGO_URI=<your_mongodb_atlas_url>
   JWT_SECRET=mysecretkey123456
   PORT=5000
6. Click "Create Web Service"
7. COPY YOUR BACKEND URL (e.g., https://my-ecommerce-api.onrender.com)
```

### 4. Deploy Frontend (1 minute)
```
1. Render Dashboard → "New +" → "Static Site"
2. Connect same GitHub repo
3. Settings:
   - Name: my-ecommerce-app
   - Root Directory: frontend
   - Build: npm install && npm run build
   - Publish: dist
4. Environment Variable:
   VITE_API_URL=<YOUR_BACKEND_URL>/api
   (Example: https://my-ecommerce-api.onrender.com/api)
5. Click "Create Static Site"
```

### 5. Done! 🎉
Your app is live! Visit your frontend URL.

**First-time load may take 30-60 seconds (free tier).**

---

## 🔧 Post-Deployment

### Seed Database
```bash
curl -X POST https://your-backend-url.onrender.com/api/products/seed
```

### Test Login
- Email: admin@example.com
- Password: admin123

---

## ⚡ Alternative: One-Click Deploy

### Deploy to Railway
[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/new)

1. Click button above
2. Connect GitHub
3. Add MongoDB plugin
4. Set environment variables
5. Deploy!

---

## 🐛 Common Issues

**Backend won't start?**
- Check MongoDB URI is correct
- Verify all environment variables are set

**Frontend can't connect?**
- Make sure VITE_API_URL includes /api at the end
- Check backend is running (visit /api/health)

**Images not loading?**
- Normal for free tier - uploads reset on restart
- Use Cloudinary for production (see DEPLOYMENT.md)

---

## 💰 Cost
**FREE** with limitations:
- Services sleep after 15 min inactivity
- 512MB MongoDB storage
- Slower cold starts

Upgrade to paid plans for production use.

---

## 📚 Need More Details?
See full DEPLOYMENT.md for:
- Docker deployment
- Custom domains
- Production optimizations
- Multiple hosting options
