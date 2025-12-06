# Deployment Guide

This guide covers deploying your MERN e-commerce application to production.

## Deployment Options

### Option 1: Render (Recommended - Free Tier Available)
### Option 2: Railway
### Option 3: Vercel (Frontend) + Render/Railway (Backend)
### Option 4: DigitalOcean/AWS/Heroku

---

## Option 1: Deploy to Render (Easiest)

### Prerequisites
- GitHub account
- Render account (sign up at https://render.com)
- MongoDB Atlas account (sign up at https://www.mongodb.com/cloud/atlas)

### Step 1: Setup MongoDB Atlas

1. Go to https://www.mongodb.com/cloud/atlas
2. Create a free cluster
3. Click "Connect" → "Connect your application"
4. Copy the connection string (looks like: `mongodb+srv://username:<password>@cluster.mongodb.net/`)
5. Replace `<password>` with your actual password
6. Add `/ecommerce` at the end: `mongodb+srv://username:password@cluster.mongodb.net/ecommerce`

### Step 2: Push Code to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/your-repo.git
git push -u origin main
```

### Step 3: Deploy Backend to Render

1. Go to https://dashboard.render.com
2. Click "New +" → "Web Service"
3. Connect your GitHub repository
4. Configure:
   - **Name**: `ecommerce-backend`
   - **Root Directory**: `backend`
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
   - **Instance Type**: Free

5. Add Environment Variables:
   ```
   NODE_ENV=production
   MONGO_URI=your_mongodb_atlas_connection_string
   JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
   PORT=5000
   ```

6. Click "Create Web Service"
7. Wait for deployment (5-10 minutes)
8. Copy your backend URL (e.g., `https://ecommerce-backend.onrender.com`)

### Step 4: Deploy Frontend to Render

1. Click "New +" → "Static Site"
2. Connect your GitHub repository
3. Configure:
   - **Name**: `ecommerce-frontend`
   - **Root Directory**: `frontend`
   - **Build Command**: `npm install && npm run build`
   - **Publish Directory**: `dist`

4. Add Environment Variable:
   ```
   VITE_API_URL=https://your-backend-url.onrender.com/api
   ```

5. Click "Create Static Site"
6. Your app will be live at `https://ecommerce-frontend.onrender.com`

### Step 5: Seed Database (Optional)

After backend is deployed, you can seed data by running:
```bash
curl -X POST https://your-backend-url.onrender.com/api/seed
```

---

## Option 2: Deploy to Railway

### Step 1: Setup MongoDB Atlas
(Same as Render - Step 1 above)

### Step 2: Deploy Backend

1. Go to https://railway.app
2. Click "New Project" → "Deploy from GitHub repo"
3. Select your repository
4. Click "Add variables" and add:
   ```
   NODE_ENV=production
   MONGO_URI=your_mongodb_atlas_connection_string
   JWT_SECRET=your_super_secret_jwt_key
   PORT=5000
   ```
5. In Settings:
   - **Root Directory**: `backend`
   - **Start Command**: `node server.js`
6. Deploy and copy the generated URL

### Step 3: Deploy Frontend

1. Create new service in same project
2. Add variable:
   ```
   VITE_API_URL=https://your-backend-url.railway.app/api
   ```
3. In Settings:
   - **Root Directory**: `frontend`
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `npx serve -s dist -l $PORT`

---

## Option 3: Vercel (Frontend) + Render (Backend)

### Backend on Render
Follow "Option 1: Step 3" above

### Frontend on Vercel

1. Go to https://vercel.com
2. Import your GitHub repository
3. Configure:
   - **Framework Preset**: Vite
   - **Root Directory**: `frontend`
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
4. Add Environment Variable:
   ```
   VITE_API_URL=https://your-backend-url.onrender.com/api
   ```
5. Deploy

---

## Important: Update Frontend API Configuration

Before deploying, ensure your frontend is configured to use environment variables:

The `frontend/src/utils/axios.js` file should already be set up correctly to use `import.meta.env.VITE_API_URL`.

---

## Post-Deployment Checklist

- [ ] MongoDB Atlas IP whitelist set to `0.0.0.0/0` (allow all) or add your deployment IPs
- [ ] Environment variables set correctly on hosting platform
- [ ] Backend URL updated in frontend environment variables
- [ ] CORS configured to allow your frontend domain
- [ ] Database seeded with initial data
- [ ] Test user registration and login
- [ ] Test product browsing and cart functionality
- [ ] Test admin dashboard access
- [ ] Check image uploads work correctly

---

## Troubleshooting

### Backend won't start
- Check MongoDB connection string is correct
- Verify all environment variables are set
- Check logs for specific errors

### Frontend can't connect to backend
- Verify VITE_API_URL is set correctly
- Check CORS settings in backend
- Ensure backend is running and accessible

### Images not loading
- Check if upload directory is persistent
- Consider using cloud storage (Cloudinary, AWS S3) for production

### Free tier limitations
- Render free tier: Services sleep after 15 minutes of inactivity
- First request after sleep may take 30-60 seconds
- Consider upgrading for production use

---

## Upgrading to Production

For a production-ready deployment, consider:

1. **Cloud Storage**: Use Cloudinary or AWS S3 for image uploads
2. **CDN**: Use Cloudinary or CloudFront for faster image delivery
3. **Email Service**: Integrate SendGrid or AWS SES for order confirmations
4. **Payment Gateway**: Integrate real payment processors
5. **Monitoring**: Add error tracking (Sentry) and analytics
6. **SSL**: Ensure HTTPS is enabled (automatic on most platforms)
7. **Custom Domain**: Connect your own domain name
8. **Backup**: Set up automated database backups

---

## Cost Estimates (Monthly)

### Free Tier
- Render: Free (with limitations)
- MongoDB Atlas: Free (512MB)
- Vercel: Free
- **Total: $0/month**

### Production Tier
- Render/Railway: $7-20
- MongoDB Atlas: $9-57
- Cloudinary: $0-89
- **Total: $16-166/month**

---

## Need Help?

- Render Docs: https://render.com/docs
- Railway Docs: https://docs.railway.app
- Vercel Docs: https://vercel.com/docs
- MongoDB Atlas Docs: https://docs.atlas.mongodb.com
