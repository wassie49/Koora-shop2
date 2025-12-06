# Deployment Checklist

Use this checklist to ensure a smooth deployment.

## Pre-Deployment

### Code Preparation
- [ ] All code committed to Git
- [ ] No sensitive data in code (API keys, passwords)
- [ ] `.env` files in `.gitignore`
- [ ] `.env.example` files created with dummy values
- [ ] All dependencies in `package.json`
- [ ] Build scripts tested locally

### Testing
- [ ] Backend runs locally without errors
- [ ] Frontend runs locally without errors
- [ ] All features tested (auth, products, cart, checkout, admin)
- [ ] Mobile responsive design checked
- [ ] Cross-browser testing done
- [ ] API endpoints tested

### Configuration Files
- [ ] `backend/.env.example` exists
- [ ] `frontend/.env.example` exists
- [ ] `render.yaml` or platform config exists
- [ ] `.gitignore` properly configured
- [ ] `README.md` updated with deployment info

## Database Setup

### MongoDB Atlas
- [ ] Account created at mongodb.com/cloud/atlas
- [ ] Free cluster created
- [ ] Database user created with password
- [ ] Network access set to 0.0.0.0/0 (allow all)
- [ ] Connection string copied
- [ ] Connection string tested locally

## Platform Setup

### GitHub
- [ ] Repository created
- [ ] Code pushed to main branch
- [ ] Repository is public or hosting platform has access

### Hosting Platform (Render/Railway/etc.)
- [ ] Account created
- [ ] GitHub connected
- [ ] Payment method added (if required)

## Backend Deployment

### Configuration
- [ ] Backend service created
- [ ] Root directory set to `backend`
- [ ] Build command: `npm install`
- [ ] Start command: `node server.js`
- [ ] Environment variables set:
  - [ ] `NODE_ENV=production`
  - [ ] `MONGO_URI=<your_mongodb_atlas_url>`
  - [ ] `JWT_SECRET=<random_secure_string>`
  - [ ] `PORT=5000`
  - [ ] `CLIENT_URL=<your_frontend_url>`

### Verification
- [ ] Backend deployed successfully
- [ ] Backend URL copied (e.g., https://your-app.onrender.com)
- [ ] Health check endpoint works: `/api/health`
- [ ] Products endpoint works: `/api/products`
- [ ] No errors in deployment logs

## Frontend Deployment

### Configuration
- [ ] Frontend service created
- [ ] Root directory set to `frontend`
- [ ] Build command: `npm install && npm run build`
- [ ] Publish directory: `dist`
- [ ] Environment variables set:
  - [ ] `VITE_API_URL=<your_backend_url>/api`

### Verification
- [ ] Frontend deployed successfully
- [ ] Frontend URL works
- [ ] No console errors in browser
- [ ] API calls working (check Network tab)

## Post-Deployment Testing

### Functionality Tests
- [ ] Homepage loads correctly
- [ ] Products page displays products
- [ ] Search works
- [ ] Filters work
- [ ] Product detail page loads
- [ ] User registration works
- [ ] User login works
- [ ] Add to cart works
- [ ] Cart page displays items
- [ ] Checkout process works
- [ ] Order creation works
- [ ] User profile loads
- [ ] Order history displays

### Admin Tests
- [ ] Admin login works (admin@example.com / admin123)
- [ ] Admin dashboard loads
- [ ] Product management works (create, edit, delete)
- [ ] Order management works
- [ ] User management works

### Performance Tests
- [ ] Page load time acceptable
- [ ] Images load properly
- [ ] No broken links
- [ ] Mobile responsive
- [ ] Dark mode works (if implemented)

## Database Seeding

### Seed Initial Data
- [ ] Seed endpoint called: `POST /api/products/seed`
- [ ] Products created successfully
- [ ] Admin user created
- [ ] Test users created

### Verify Data
- [ ] Products visible on frontend
- [ ] Admin login works
- [ ] Test user login works

## Security Checks

### Backend Security
- [ ] CORS configured correctly
- [ ] Rate limiting enabled
- [ ] Helmet middleware active
- [ ] JWT secret is strong and unique
- [ ] Passwords hashed with bcrypt
- [ ] Input validation working
- [ ] Error messages don't expose sensitive info

### Frontend Security
- [ ] No API keys in frontend code
- [ ] HTTPS enabled (automatic on most platforms)
- [ ] XSS protection in place
- [ ] Authentication tokens stored securely

## Performance Optimization

### Backend
- [ ] Database indexes created
- [ ] Query optimization done
- [ ] Compression enabled
- [ ] Caching strategy implemented (if needed)

### Frontend
- [ ] Images optimized
- [ ] Code splitting implemented
- [ ] Lazy loading used where appropriate
- [ ] Bundle size reasonable

## Monitoring & Maintenance

### Setup Monitoring
- [ ] Error tracking configured (optional: Sentry)
- [ ] Analytics added (optional: Google Analytics)
- [ ] Uptime monitoring (optional: UptimeRobot)
- [ ] Log aggregation (check platform logs)

### Documentation
- [ ] Deployment process documented
- [ ] Environment variables documented
- [ ] API endpoints documented
- [ ] Admin credentials saved securely

### Backup Plan
- [ ] Database backup strategy
- [ ] Code repository backed up
- [ ] Environment variables saved securely
- [ ] Rollback plan documented

## Optional Enhancements

### Production Features
- [ ] Custom domain configured
- [ ] SSL certificate verified
- [ ] Email service integrated (SendGrid, etc.)
- [ ] Payment gateway integrated (Stripe, etc.)
- [ ] Image hosting on Cloudinary/S3
- [ ] CDN configured
- [ ] Redis caching added
- [ ] Background jobs setup

### DevOps
- [ ] CI/CD pipeline configured
- [ ] Automated testing setup
- [ ] Staging environment created
- [ ] Deployment automation

## Troubleshooting

### Common Issues
- [ ] Backend won't start → Check MongoDB connection
- [ ] Frontend can't connect → Verify VITE_API_URL
- [ ] CORS errors → Check CLIENT_URL in backend
- [ ] Images not loading → Consider Cloudinary
- [ ] Slow cold starts → Normal on free tier
- [ ] 502 errors → Check backend logs

## Launch

### Final Steps
- [ ] All checklist items completed
- [ ] Team notified of deployment
- [ ] Users notified (if applicable)
- [ ] Social media announcement (if applicable)
- [ ] Documentation shared

### Post-Launch
- [ ] Monitor error logs for 24 hours
- [ ] Check performance metrics
- [ ] Gather user feedback
- [ ] Plan next iteration

---

## Quick Commands

### Test Deployment
```bash
node scripts/test-deployment.js <backend-url> <frontend-url>
```

### Pre-deployment Check
```bash
node scripts/deploy-check.js
```

### Build for Production
```bash
# Linux/Mac
bash scripts/production-build.sh

# Windows
scripts\production-build.bat
```

### Seed Database
```bash
curl -X POST https://your-backend-url.com/api/products/seed
```

---

## Support

If you encounter issues:
1. Check TROUBLESHOOTING.md
2. Review platform logs
3. Check environment variables
4. Verify MongoDB connection
5. Test API endpoints directly

---

**Remember**: First deployment always takes the longest. Future deployments will be automatic!

Good luck! 🚀
