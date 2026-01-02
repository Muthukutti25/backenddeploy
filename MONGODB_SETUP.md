# MongoDB Atlas Setup Guide

## Current IP Address
Your current public IP: **42.106.178.53**

## Steps to Fix Connection Issue

### 1. Whitelist Your IP Address

1. Go to [MongoDB Atlas](https://cloud.mongodb.com/)
2. Log in to your account
3. Select your project
4. Click **"Network Access"** in the left sidebar
5. Click **"Add IP Address"** button
6. Choose one:
   - **Option A (Recommended)**: Enter your current IP: `42.106.178.53`
   - **Option B (Development)**: Enter `0.0.0.0/0` to allow all IPs
7. Click **"Confirm"**
8. Wait 1-2 minutes for changes to take effect

### 2. Verify Database User

1. Go to **"Database Access"** in MongoDB Atlas
2. Make sure you have a database user created
3. Username: `Test` (or your username)
4. Password: `Test123` (or your password)
5. User should have **"Atlas Admin"** or **"Read and write to any database"** role

### 3. Get Connection String

1. Go to **"Database"** → Click **"Connect"** on your cluster
2. Choose **"Connect your application"**
3. Copy the connection string
4. Format: `mongodb+srv://username:password@cluster.mongodb.net/database?retryWrites=true&w=majority`
5. Replace:
   - `<password>` with your actual password
   - `<database>` with `ecom` (or your database name)

### 4. Update .env File

Create a `.env` file in the `backend` folder:

```env
MONGODB_URI=mongodb+srv://Test:Test123@clusterecom.i9dzrqx.mongodb.net/ecom?retryWrites=true&w=majority
PORT=5000
JWT_SECRET=your-secret-key-here
```

### 5. Test Connection

After whitelisting your IP, restart the server:

```bash
cd backend
node server.js
```

You should see:
```
✅ MongoDB Atlas Connected Successfully
📊 Database: ecom
```

## Common Issues

### Issue: "IP not whitelisted"
**Solution**: Add your IP to Network Access (see step 1)

### Issue: "Authentication failed"
**Solution**: 
- Check username and password in connection string
- Verify database user exists in Database Access
- Make sure password doesn't have special characters that need URL encoding

### Issue: "Cluster not running"
**Solution**: 
- Go to your cluster in MongoDB Atlas
- Click "..." → "Resume" if cluster is paused
- Wait for cluster to start (takes 1-2 minutes)

### Issue: "Database doesn't exist"
**Solution**: 
- MongoDB Atlas creates databases automatically when you first write data
- The database name in connection string will be created on first use
- Make sure connection string includes database name: `/ecom?`

## Quick Fix for Development

For quick development setup, you can allow all IPs:

1. Network Access → Add IP Address
2. Enter: `0.0.0.0/0`
3. Add comment: "Development - Allow all IPs"
4. Confirm

**⚠️ Warning**: Only use `0.0.0.0/0` for development. For production, use specific IP addresses.



