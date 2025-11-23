# Railway Deployment Setup Guide

## Environment Variables to Set in Railway

Go to your Railway project → Variables tab and add these:

### Required Variables:
```
PORT=5000
NODE_ENV=production
MONGO_URI=mongodb+srv://rishabh17garg2004_db_user:nXW3oDFyOhOQAVdF@arogyaai.0xhnrty.mongodb.net/?appName=ArogyaAI
JWT_SECRET=7b30f8cbb88514b9560c2a77af7dd2d4627540cdadaf7f2169c5d4de2cc2d9c5f9378543c46a4d2d8b3a0f6b29606704c93b423833fd1583e8acd8ecccf9af47
JWT_EXPIRES_IN=7d
GEMINI_API_KEY=AIzaSyAd_2y9fTBxgIwfkDpWMbY8752IKB18f1E
```

### IMPORTANT - CORS Configuration:
```
FRONTEND_URL=https://your-frontend-url.vercel.app
```

**OR** if you have multiple frontend URLs:
```
PRODUCTION_ORIGINS=https://your-frontend-url.vercel.app,https://another-url.com
```

## Steps to Fix the 500 Error:

### 1. Check Railway Logs
In Railway dashboard:
- Click on your deployment
- Go to "Deployments" tab
- Click on the latest deployment
- Check the logs for errors

### 2. Update FRONTEND_URL
Make sure to set `FRONTEND_URL` to your actual Vercel frontend URL:
```
FRONTEND_URL=https://arogya-ai.vercel.app
```

### 3. MongoDB Atlas IP Whitelist
In MongoDB Atlas:
- Go to Network Access
- Click "Add IP Address"
- Click "Allow Access from Anywhere" (0.0.0.0/0)
- This allows Railway's dynamic IPs to connect

### 4. Test the Backend
Test if the backend is working:

```bash
# Health check
curl https://arogyaai-backend-arogyaai.up.railway.app/health

# Should return: {"ok":true,"env":"production"}
```

### 5. Test API endpoint
```bash
curl https://arogyaai-backend-arogyaai.up.railway.app/api/doctors
```

## Common Issues and Solutions

### Issue: CORS Error
**Solution**: Add your frontend URL to `FRONTEND_URL` environment variable in Railway

### Issue: 500 Internal Server Error
**Possible causes**:
1. MongoDB connection failed - Check MONGO_URI and IP whitelist
2. Missing environment variables - Verify all variables are set
3. Code error - Check Railway logs

### Issue: "Cannot connect to database"
**Solution**: 
1. Verify MONGO_URI is correct
2. Check MongoDB Atlas is allowing connections from 0.0.0.0/0
3. Ensure MongoDB cluster is running

## Testing After Deployment

### 1. Test Health Endpoint
```bash
curl https://arogyaai-backend-arogyaai.up.railway.app/health
```

Expected response:
```json
{"ok":true,"env":"production"}
```

### 2. Test Login
```bash
curl -X POST https://arogyaai-backend-arogyaai.up.railway.app/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"dr.kumar@arogyaai.com","password":"Doctor@123"}'
```

### 3. Check CORS
Open browser console and try:
```javascript
fetch('https://arogyaai-backend-arogyaai.up.railway.app/health')
  .then(r => r.json())
  .then(console.log)
```

## Frontend Environment Variable

In your Vercel frontend deployment, set:
```
VITE_API_URL=https://arogyaai-backend-arogyaai.up.railway.app/api
```

**Note**: No trailing slash after `/api`

## Debugging Steps

1. **Check Railway Logs**: Look for startup errors
2. **Verify Environment Variables**: All required vars are set
3. **Test MongoDB Connection**: Can Railway connect to MongoDB?
4. **Test CORS**: Is your frontend URL whitelisted?
5. **Check API Response**: What's the actual error message?

## Quick Fix Commands

If you need to redeploy:
```bash
# In Railway dashboard, click "Redeploy"
# Or push a new commit to trigger deployment
```

## Support

If issues persist:
1. Check Railway logs for specific error messages
2. Verify MongoDB Atlas connection
3. Test API endpoints directly with curl
4. Check browser console for detailed error messages
