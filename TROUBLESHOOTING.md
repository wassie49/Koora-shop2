# Troubleshooting Guide

## Admin Login Issues

### Issue 1: Can't Login as Admin

**Symptoms:**
- Login fails with "Invalid email or password"
- No error but redirects back to login

**Solutions:**

1. **Verify admin user exists in database:**
```bash
cd backend
npm run seed
```

2. **Check credentials:**
- Email: `admin@example.com`
- Password: `admin123`

3. **Clear browser storage:**
- Open browser DevTools (F12)
- Go to Application/Storage tab
- Clear localStorage
- Refresh page and try again

### Issue 2: Login Works but Can't Access Admin Dashboard

**Symptoms:**
- Login successful
- Redirected to home page instead of admin
- "Not authorized" message

**Solutions:**

1. **Check user role in localStorage:**
```javascript
// In browser console (F12)
JSON.parse(localStorage.getItem('userInfo'))
// Should show: { role: 'admin', ... }
```

2. **Re-login:**
- Logout
- Clear localStorage
- Login again with admin credentials

### Issue 3: CORS Errors

**Symptoms:**
- Console shows: "CORS policy blocked"
- Network requests fail

**Solutions:**

1. **Verify backend is running:**
```bash
# Should return: {"success":true,"message":"Server is running"}
curl http://localhost:5000/api/health
```

2. **Check backend .env:**
```env
FRONTEND_URL=http://localhost:5173
```

3. **Restart backend:**
```bash
cd backend
npm run dev
```

### Issue 4: "Cannot read properties of undefined"

**Symptoms:**
- White screen
- Console error about undefined properties

**Solutions:**

1. **Check if products are loaded:**
- Open browser console
- Check Redux state
- Verify API calls are successful

2. **Reseed database:**
```bash
cd backend
npm run seed
```

### Issue 5: Network Request Failed

**Symptoms:**
- "Failed to fetch"
- "Network error"

**Solutions:**

1. **Verify proxy configuration:**
Check `frontend/vite.config.js`:
```javascript
proxy: {
  '/api': {
    target: 'http://localhost:5000',
    changeOrigin: true
  }
}
```

2. **Restart frontend:**
```bash
cd frontend
npm run dev
```

## Common Fixes

### Complete Reset

If nothing works, do a complete reset:

```bash
# Backend
cd backend
npm run seed -- -d  # Clear database
npm run seed        # Reseed
npm run dev         # Restart server

# Frontend (in new terminal)
cd frontend
# Clear browser cache and localStorage
npm run dev
```

### Check Browser Console

Always check the browser console (F12) for specific error messages:
- Red errors indicate problems
- Look for failed network requests
- Check Redux state in Redux DevTools

### Verify Both Servers Running

```bash
# Backend should show:
✅ MongoDB Connected: localhost
🚀 Server running in development mode on port 5000

# Frontend should show:
➜  Local:   http://localhost:5173/
```

## Testing Admin Access

### Step-by-Step Test:

1. **Open browser:** http://localhost:5173
2. **Click Login**
3. **Enter credentials:**
   - Email: admin@example.com
   - Password: admin123
4. **After login, check navbar:**
   - Should show "Dashboard" link
5. **Click Dashboard**
6. **Should see:** Admin Dashboard with Products/Orders/Users tabs

### Manual API Test:

Test login directly:
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"admin123"}'
```

Should return:
```json
{
  "success": true,
  "data": {
    "_id": "...",
    "name": "Admin User",
    "email": "admin@example.com",
    "role": "admin",
    "token": "..."
  }
}
```

## Still Having Issues?

1. Check MongoDB is running
2. Verify .env file exists in backend
3. Check all dependencies installed
4. Look for specific error messages
5. Check network tab in browser DevTools

## Quick Diagnostic Commands

```bash
# Check if MongoDB is running
# Windows: 
net start | findstr MongoDB

# Check if backend is running
curl http://localhost:5000/api/health

# Check if frontend is accessible
curl http://localhost:5173
```
