# Backend Files Complete Explanation (Backend Files Muzhu Vilakkam)

## 📁 Backend Folder Structure

```
backend/
├── server.js              # Main server file (Mudhanmai server koppu)
├── package.json           # Dependencies & scripts (Sarpugal matrum scripts)
├── createAdmin.js         # Admin user create script (Admin payanar uruvakkum script)
├── models/               # Database models (Database modelgal)
│   ├── User.js           # User model
│   └── Product.js        # Product model
├── routes/               # API routes (API vazhigal)
│   ├── auth.js           # Authentication routes
│   └── products.js       # Product routes
└── middleware/           # Middleware functions (Idainilai seyalpadugal)
    └── auth.js           # Authentication middleware
```

---

## 1. 📄 server.js (Main Server File)

### Purpose (Nokkam):
**Main entry point** - Server start pannum, MongoDB connect pannum, routes setup pannum

### Code Explanation:

```javascript
require('dotenv').config();
// .env file la irukkura variables load pannum
// Example: MONGODB_URI, PORT, JWT_SECRET

const express = require('express');
// Express framework - API create panna use pannum

const mongoose = require('mongoose');
// MongoDB connect panna use pannum

const cors = require('cors');
// Cross-Origin Resource Sharing - Frontend ku access kodukkum

const app = express();
// Express app create pannum

app.use(cors());
// All origins ku access kodukkum (development la)

app.use(express.json());
// Request body la JSON data parse pannum

mongoose.connect(process.env.MONGODB_URI)
// MongoDB Atlas ku connect pannum
// .env file la irukkura MONGODB_URI use pannum

app.use('/api/auth', require('./routes/auth'));
// /api/auth/* routes ku auth.js file use pannum
// Example: POST /api/auth/login, POST /api/auth/register

app.use('/api/products', require('./routes/products'));
// /api/products/* routes ku products.js file use pannum
// Example: GET /api/products, POST /api/products

app.get('/api/health', (req, res) => {
  res.json({ status: 'OK', message: 'Server is running' });
});
// Health check endpoint - Server running a irukka check pannum

app.listen(PORT, () => {
  console.log(`🚀 Server running on port ${PORT}`);
});
// Server start pannum specified port la
```

### Flow:
1. Dependencies load pannum
2. Express app create pannum
3. Middleware setup pannum (CORS, JSON parser)
4. MongoDB connect pannum
5. Routes mount pannum
6. Server start pannum

---

## 2. 📦 package.json (Dependencies File)

### Purpose:
**Project dependencies, scripts, metadata** define pannum

### Key Sections:

```json
{
  "name": "ecom-backend",
  "version": "1.0.0",
  "description": "Ecommerce backend with MongoDB Atlas",
  
  "scripts": {
    "start": "node server.js",      // Production la run panna
    "dev": "nodemon server.js"      // Development la auto-reload
  },
  
  "dependencies": {
    "express": "^4.18.2",          // Web framework
    "mongoose": "^8.0.3",           // MongoDB ODM (Object Document Mapper)
    "cors": "^2.8.5",               // CORS middleware
    "dotenv": "^16.3.1",            // Environment variables
    "bcryptjs": "^2.4.3",           // Password hashing
    "jsonwebtoken": "^9.0.2"        // JWT token generation
  },
  
  "devDependencies": {
    "nodemon": "^3.0.2"             // Auto-restart on file changes
  }
}
```

### Dependencies Explanation:

1. **express**: Web server framework - API create panna use pannum
2. **mongoose**: MongoDB ku connect panna, models define panna
3. **cors**: Frontend ku API access kodukkum
4. **dotenv**: .env file la irukkura variables read panna
5. **bcryptjs**: Password hash panna (security ku)
6. **jsonwebtoken**: JWT token create panna (authentication ku)

---

## 3. 👤 models/User.js (User Model)

### Purpose:
**User database schema** define pannum - User data structure

### Code Explanation:

```javascript
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,        // Mandatory field - Compulsory
    trim: true            // Spaces remove pannum
  },
  email: {
    type: String,
    required: true,
    unique: true,          // Duplicate email allow pannathu
    lowercase: true,       // Always lowercase la save pannum
    trim: true
  },
  password: {
    type: String,
    required: true,
    minlength: 6          // Minimum 6 characters
  },
  role: {
    type: String,
    enum: ['admin', 'user'],  // Only 'admin' or 'user' allow
    default: 'user'          // Default 'user'
  }
}, {
  timestamps: true        // createdAt, updatedAt automatically add aagum
});
```

### Pre-save Hook (Password Hashing):

```javascript
userSchema.pre('save', async function(next) {
  if (!this.isModified('password')) return next();
  // Password change aagala na, skip pannum
  
  this.password = await bcrypt.hash(this.password, 10);
  // Password ku hash create pannum (security ku)
  // 10 = salt rounds (higher = more secure, slower)
  
  next();
});
```

### Methods:

```javascript
userSchema.methods.comparePassword = async function(candidatePassword) {
  return await bcrypt.compare(candidatePassword, this.password);
};
// Login time la password verify panna use pannum
// Plain password ku hash password compare pannum
```

### Database Collection:
- Collection name: `users` (Mongoose automatically pluralize pannum)
- Fields: name, email, password (hashed), role, createdAt, updatedAt

---

## 4. 📦 models/Product.js (Product Model)

### Purpose:
**Product database schema** define pannum

### Code Explanation:

```javascript
const productSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
    trim: true
  },
  description: {
    type: String,
    required: true
  },
  price: {
    type: Number,
    required: true,
    min: 0              // Negative price allow pannathu
  },
  image: {
    type: String,
    default: 'https://via.placeholder.com/300'  // Default image URL
  },
  category: {
    type: String,
    required: true,
    trim: true
  },
  stock: {
    type: Number,
    required: true,
    min: 0,            // Negative stock allow pannathu
    default: 0
  },
  isActive: {
    type: Boolean,
    default: true      // By default active
  }
}, {
  timestamps: true     // createdAt, updatedAt
});
```

### Database Collection:
- Collection name: `products`
- Fields: name, description, price, image, category, stock, isActive, createdAt, updatedAt

---

## 5. 🔐 routes/auth.js (Authentication Routes)

### Purpose:
**User registration and login** handle pannum

### Routes:

#### A. POST /api/auth/register (User Registration)

```javascript
router.post('/register', async (req, res) => {
  // 1. Request body la data extract pannum
  const { name, email, password, role } = req.body;
  
  // 2. Email already exist a check pannum
  const existingUser = await User.findOne({ email });
  if (existingUser) {
    return res.status(400).json({ message: 'User already exists' });
  }
  
  // 3. New user create pannum
  const user = new User({
    name,
    email,
    password,        // Pre-save hook la automatically hash aagum
    role: role || 'user'  // Role specify pannala na 'user' default
  });
  
  await user.save();  // Database la save pannum
  
  // 4. JWT token generate pannum
  const token = jwt.sign(
    { userId: user._id, role: user.role },  // Token la user info
    process.env.JWT_SECRET || 'your-secret-key',
    { expiresIn: '7d' }  // 7 days valid
  );
  
  // 5. Response send pannum
  res.status(201).json({
    message: 'User created successfully',
    token,           // Frontend la save pannum
    user: {          // User info (password exclude)
      id: user._id,
      name: user.name,
      email: user.email,
      role: user.role
    }
  });
});
```

#### B. POST /api/auth/login (User Login)

```javascript
router.post('/login', async (req, res) => {
  // 1. Email & password extract pannum
  const { email, password } = req.body;
  
  // 2. Database la user find pannum
  const user = await User.findOne({ email });
  if (!user) {
    return res.status(401).json({ message: 'Invalid credentials' });
  }
  
  // 3. Password verify pannum
  const isMatch = await user.comparePassword(password);
  if (!isMatch) {
    return res.status(401).json({ message: 'Invalid credentials' });
  }
  
  // 4. JWT token generate pannum
  const token = jwt.sign(
    { userId: user._id, role: user.role },
    process.env.JWT_SECRET || 'your-secret-key',
    { expiresIn: '7d' }
  );
  
  // 5. Response send pannum
  res.json({
    message: 'Login successful',
    token,
    user: {
      id: user._id,
      name: user.name,
      email: user.email,
      role: user.role  // 'admin' or 'user'
    }
  });
});
```

### Flow:
1. Request receive pannum
2. Data validate pannum
3. Database operation perform pannum
4. JWT token generate pannum
5. Response send pannum

---

## 6. 📦 routes/products.js (Product Routes)

### Purpose:
**Product CRUD operations** handle pannum

### Routes:

#### A. GET /api/products (Get All Active Products - Public)

```javascript
router.get('/', async (req, res) => {
  // Anyone access panna mudiyum (no authentication)
  const products = await Product.find({ isActive: true })
    .sort({ createdAt: -1 });  // Latest first
  res.json(products);
});
```

#### B. GET /api/products/:id (Get Single Product - Public)

```javascript
router.get('/:id', async (req, res) => {
  const product = await Product.findById(req.params.id);
  if (!product) {
    return res.status(404).json({ message: 'Product not found' });
  }
  res.json(product);
});
```

#### C. POST /api/products (Create Product - Admin Only)

```javascript
router.post('/', authenticate, isAdmin, async (req, res) => {
  // authenticate: JWT token verify pannum
  // isAdmin: Role 'admin' check pannum
  
  const product = new Product(req.body);
  await product.save();
  res.status(201).json(product);
});
```

#### D. PUT /api/products/:id (Update Product - Admin Only)

```javascript
router.put('/:id', authenticate, isAdmin, async (req, res) => {
  const product = await Product.findByIdAndUpdate(
    req.params.id,
    req.body,                    // Update data
    { new: true, runValidators: true }  // Updated data return, validation run
  );
  
  if (!product) {
    return res.status(404).json({ message: 'Product not found' });
  }
  res.json(product);
});
```

#### E. DELETE /api/products/:id (Delete Product - Admin Only)

```javascript
router.delete('/:id', authenticate, isAdmin, async (req, res) => {
  const product = await Product.findByIdAndDelete(req.params.id);
  if (!product) {
    return res.status(404).json({ message: 'Product not found' });
  }
  res.json({ message: 'Product deleted successfully' });
});
```

#### F. GET /api/products/admin/all (Get All Products - Admin Only)

```javascript
router.get('/admin/all', authenticate, isAdmin, async (req, res) => {
  // Active + Inactive products return pannum
  const products = await Product.find().sort({ createdAt: -1 });
  res.json(products);
});
```

### Middleware Chain:
```
Request → authenticate → isAdmin → Route Handler → Response
         (Token verify)  (Role check)
```

---

## 7. 🛡️ middleware/auth.js (Authentication Middleware)

### Purpose:
**JWT token verification and admin role check** pannum

### Functions:

#### A. authenticate (Token Verification)

```javascript
const authenticate = async (req, res, next) => {
  try {
    // 1. Request header la token extract pannum
    // Format: "Bearer <token>"
    const token = req.headers.authorization?.split(' ')[1];
    
    if (!token) {
      return res.status(401).json({ message: 'No token provided' });
    }
    
    // 2. JWT token verify pannum
    const decoded = jwt.verify(
      token,
      process.env.JWT_SECRET || 'your-secret-key'
    );
    // decoded = { userId: '...', role: 'admin' }
    
    // 3. User find pannum (password exclude)
    const user = await User.findById(decoded.userId).select('-password');
    
    if (!user) {
      return res.status(401).json({ message: 'User not found' });
    }
    
    // 4. User data request object la attach pannum
    req.user = user;
    // Next middleware ku pass pannum
    next();
    
  } catch (error) {
    res.status(401).json({ message: 'Invalid token' });
  }
};
```

#### B. isAdmin (Admin Role Check)

```javascript
const isAdmin = (req, res, next) => {
  // authenticate middleware already req.user la user data attach pannirukkum
  if (req.user.role !== 'admin') {
    return res.status(403).json({ message: 'Admin access required' });
  }
  // Admin a irundha, next middleware ku pass pannum
  next();
};
```

### Usage:
```javascript
// Single middleware
router.get('/protected', authenticate, handler);

// Multiple middleware (chain)
router.post('/admin-only', authenticate, isAdmin, handler);
```

### Flow:
1. Request header la token extract
2. Token verify pannum
3. User find pannum
4. User data attach pannum (req.user)
5. Role check pannum (if isAdmin)
6. Next handler ku pass pannum

---

## 8. 🛠️ createAdmin.js (Admin User Creation Script)

### Purpose:
**Quick admin user create panna** helper script

### Code Explanation:

```javascript
mongoose.connect(MONGODB_URI)
  .then(async () => {
    // 1. Already admin exist a check pannum
    const existingAdmin = await User.findOne({ email: 'admin@test.com' });
    if (existingAdmin) {
      console.log('⚠️  Admin user already exists!');
      return;
    }
    
    // 2. New admin user create pannum
    const admin = new User({
      name: 'Admin User',
      email: 'admin@test.com',
      password: 'admin123',  // Pre-save hook la automatically hash aagum
      role: 'admin'          // Important: role = 'admin'
    });
    
    await admin.save();
    console.log('✅ Admin user created successfully!');
  });
```

### Usage:
```bash
cd backend
node createAdmin.js
```

### Output:
```
✅ Connected to MongoDB
✅ Admin user created successfully!

📝 Login Credentials:
   Email: admin@test.com
   Password: admin123
   Role: admin
```

---

## 🔄 Complete Request Flow Example

### Admin Login Flow:

```
1. Frontend → POST /api/auth/login
   Body: { email: "admin@test.com", password: "admin123" }
   
2. routes/auth.js → Login handler
   - Find user in database
   - Verify password
   - Generate JWT token (with role: 'admin')
   - Return token + user data
   
3. Frontend → Save token
   - Store in SharedPreferences
   - Navigate to AdminProductsScreen
   
4. Frontend → GET /api/products/admin/all
   Header: Authorization: Bearer <token>
   
5. middleware/auth.js → authenticate
   - Extract token from header
   - Verify JWT token
   - Find user from database
   - Attach to req.user
   
6. middleware/auth.js → isAdmin
   - Check req.user.role === 'admin'
   - Allow if admin, reject if not
   
7. routes/products.js → GET /admin/all handler
   - Find all products (active + inactive)
   - Return products
   
8. Frontend → Receive products
   - Display in AdminProductsScreen
```

---

## 📊 Database Collections

### users Collection:
```javascript
{
  _id: ObjectId("..."),
  name: "Admin User",
  email: "admin@test.com",
  password: "$2a$10$hashed_password...",  // Hashed
  role: "admin",  // or "user"
  createdAt: ISODate("..."),
  updatedAt: ISODate("...")
}
```

### products Collection:
```javascript
{
  _id: ObjectId("..."),
  name: "Product Name",
  description: "Product description",
  price: 99.99,
  image: "https://...",
  category: "Electronics",
  stock: 10,
  isActive: true,
  createdAt: ISODate("..."),
  updatedAt: ISODate("...")
}
```

---

## 🔑 Key Concepts

### 1. Middleware:
- Request process panna use pannum
- Chain la run aagum
- Example: authenticate → isAdmin → handler

### 2. JWT Token:
- User authentication verify panna use pannum
- Token la userId and role include aagum
- 7 days valid

### 3. Password Hashing:
- Plain password store pannathu
- bcrypt use panni hash pannum
- Compare time la bcrypt.compare use pannum

### 4. Role-Based Access:
- 'admin' role irundha admin routes access panna mudiyum
- 'user' role irundha public routes mattum access panna mudiyum

### 5. Mongoose:
- MongoDB ku connect panna, models define panna
- Schema validation, hooks, methods support pannum

---

## 🚀 Quick Reference

### Start Server:
```bash
cd backend
npm start          # Production
npm run dev        # Development (auto-reload)
```

### Create Admin:
```bash
node createAdmin.js
```

### API Endpoints:

**Public:**
- POST /api/auth/register
- POST /api/auth/login
- GET /api/products
- GET /api/products/:id

**Admin Only:**
- POST /api/products
- PUT /api/products/:id
- DELETE /api/products/:id
- GET /api/products/admin/all

---

## ✅ Summary

1. **server.js**: Main entry point, server setup
2. **package.json**: Dependencies and scripts
3. **models/User.js**: User database schema
4. **models/Product.js**: Product database schema
5. **routes/auth.js**: Registration and login
6. **routes/products.js**: Product CRUD operations
7. **middleware/auth.js**: Token verification and admin check
8. **createAdmin.js**: Helper script to create admin user

All files work together to create a complete ecommerce backend with authentication and role-based access control! 🎉
