# Ecommerce Backend API

Node.js/Express backend for the ecommerce application.

## Setup

1. Install dependencies:
```bash
npm install
```

2. Create `.env` file:
```env
PORT=5000
MONGODB_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_jwt_secret_key
```

3. Start server:
```bash
npm start
```

## MongoDB Atlas Setup

1. Create account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a free cluster
3. Create database user
4. Whitelist your IP address (or use 0.0.0.0/0 for development)
5. Get connection string from "Connect" → "Connect your application"
6. Replace `<password>` with your database password
7. Add database name: `mongodb+srv://username:password@cluster.mongodb.net/ecom?retryWrites=true&w=majority`

## API Documentation

See main README.md for API endpoints.



