# Bbrains Backend - Developer Guide

## Table of Contents
1. [Getting Started](#getting-started)
2. [Project Structure](#project-structure)
3. [Development Setup](#development-setup)
4. [Code Architecture](#code-architecture)
5. [Coding Standards](#coding-standards)
6. [Testing](#testing)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)
9. [Contributing](#contributing)

---

## Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18.0.0 or higher)
- **npm** (v8.0.0 or higher) or **yarn**
- **PostgreSQL** (v14.0 or higher)
- **Git**
- **Code Editor** (VS Code recommended)

### Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/harshhhh1/Bbrains.git
cd Bbrains/Backend

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# 4. Set up database
npx prisma migrate dev
npx prisma generate

# 5. Seed database (optional)
npm run db:seed

# 6. Start development server
npm start
```

The server will start on `http://localhost:3000` by default.

---

## Project Structure

### Directory Layout

```
Backend/
├── controllers/              # Request handlers
│   ├── auth.controller.js
│   ├── user_management.controller.js
│   ├── user_actions.controller.js
│   ├── userDetails.controller.js
│   ├── academic.controller.js
│   ├── market.controller.js
│   ├── wallet.controller.js
│   ├── course.controller.js
│   ├── enrollment.controller.js
│   ├── grade.controller.js
│   ├── xp.controller.js
│   ├── leaderboard.controller.js
│   ├── achievement.controller.js
│   ├── order.controller.js
│   ├── transaction.controller.js
│   ├── role.controller.js
│   ├── college.controller.js
│   ├── address.controller.js
│   ├── log.controller.js
│   └── dashboard.controller.js
│
├── routes/                   # API route definitions
│   ├── auth.routes.js
│   ├── user.routes.js
│   ├── academic.routes.js
│   ├── market.route.js
│   ├── wallet.routes.js
│   ├── course.routes.js
│   ├── enrollment.routes.js
│   ├── grade.routes.js
│   ├── xp.routes.js
│   ├── leaderboard.routes.js
│   ├── achievement.routes.js
│   ├── order.routes.js
│   ├── transaction.routes.js
│   ├── role.routes.js
│   ├── college.routes.js
│   ├── address.routes.js
│   ├── log.routes.js
│   └── dashboard.routes.js
│
├── middleware/               # Express middleware
│   ├── auth.middleware.js   # JWT verification
│   ├── authorize.js         # Role-based access control
│   ├── validate.js          # Request validation
│   └── errorHandler.js      # Global error handler
│
├── services/                 # Business logic layer
│   ├── user.service.js
│   ├── wallet.service.js
│   └── ...
│
├── utils/                    # Utility functions
│   ├── prisma.js           # Prisma client instance
│   ├── tokengen.js         # JWT token generation
│   ├── response.js         # Response helpers
│   ├── errors.js           # Custom error classes
│   ├── auditLog.js         # Audit logging
│   └── randomavatar.js     # Avatar generation
│
├── prisma/                   # Prisma ORM files
│   ├── schema.prisma       # Database schema
│   ├── seed.js             # Database seeding
│   └── migrations/         # Migration files
│
├── server.js                 # Application entry point
├── test.js                   # Test file
├── package.json              # Dependencies and scripts
├── .env                      # Environment variables
└── documentation.md          # API documentation
```

### File Naming Conventions

- **Controllers:** `{entity}.controller.js` (e.g., `user.controller.js`)
- **Routes:** `{entity}.routes.js` (e.g., `auth.routes.js`)
- **Services:** `{entity}.service.js` (e.g., `wallet.service.js`)
- **Middleware:** `{purpose}.middleware.js` or `{purpose}.js`
- **Utils:** `{purpose}.js` (lowercase)

---

## Development Setup

### Environment Configuration

Create a `.env` file in the Backend directory:

```bash
# Database Connection
DATABASE_URL="postgresql://username:password@localhost:5432/Bbrains_dev"

# Server Configuration
PORT=3000
NODE_ENV=development

# JWT Configuration
JWT_SECRET="your-super-secret-jwt-key-min-32-characters-long"

# Optional: CORS Configuration
CORS_ORIGIN="http://localhost:5173"

# Optional: Logging
LOG_LEVEL=debug
```

### Database Setup

#### 1. Create PostgreSQL Database

```bash
# Login to PostgreSQL
psql -U postgres

# Create database
CREATE DATABASE Bbrains_dev;

# Exit psql
\q
```

#### 2. Run Migrations

```bash
# Run all pending migrations
npx prisma migrate dev

# This will:
# - Create/update database tables
# - Generate Prisma Client
# - Apply schema changes
```

#### 3. Generate Prisma Client

```bash
npx prisma generate
```

This generates TypeScript types and the Prisma Client based on your schema.

#### 4. Seed Database (Optional)

```bash
npm run db:seed
```

This populates the database with initial data for development.

### IDE Setup (VS Code)

#### Recommended Extensions

1. **Prisma** - Syntax highlighting for Prisma schema
2. **ESLint** - JavaScript linting
3. **Prettier** - Code formatting
4. **REST Client** - Test API endpoints
5. **Git Graph** - Visualize git history

#### VS Code Settings

Create `.vscode/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "[prisma]": {
    "editor.defaultFormatter": "Prisma.prisma"
  }
}
```

---

## Code Architecture

### Request Flow

Understanding how a request flows through the application:

```
1. Client Request
   ↓
2. Express Router (routes/)
   ↓
3. Middleware Chain
   - Body Parser
   - Cookie Parser
   - verifyToken (authentication)
   - authorize (authorization)
   - validate (request validation)
   ↓
4. Controller (controllers/)
   - Parse request
   - Validate input (Zod)
   - Call service layer
   - Format response
   - Handle errors
   ↓
5. Service Layer (services/)
   - Business logic
   - Database operations
   - Data transformations
   ↓
6. Prisma ORM (utils/prisma.js)
   - Type-safe queries
   - Database operations
   ↓
7. PostgreSQL Database
   ↓
8. Response to Client
```

### Creating a New Feature

#### Example: Adding a "Notification" Feature

**Step 1: Define Database Schema**

Edit `prisma/schema.prisma`:

```prisma
model Notification {
  id        Int      @id @default(autoincrement())
  userId    String   @map("user_id")
  title     String   @db.VarChar(100)
  message   String   @db.VarChar(255)
  read      Boolean  @default(false)
  createdAt DateTime @default(now()) @map("created_at")
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@map("notification")
}

// Add to User model:
model User {
  // ... existing fields
  notifications Notification[]
}
```

**Step 2: Run Migration**

```bash
npx prisma migrate dev --name add_notifications
```

**Step 3: Create Service** (`services/notification.service.js`)

```javascript
import prisma from '../utils/prisma.js';

export const createNotification = async (userId, title, message) => {
  return await prisma.notification.create({
    data: { userId, title, message }
  });
};

export const getUserNotifications = async (userId) => {
  return await prisma.notification.findMany({
    where: { userId },
    orderBy: { createdAt: 'desc' }
  });
};

export const markAsRead = async (notificationId, userId) => {
  return await prisma.notification.update({
    where: { id: notificationId, userId },
    data: { read: true }
  });
};
```

**Step 4: Create Controller** (`controllers/notification.controller.js`)

```javascript
import { z } from 'zod';
import { createNotification, getUserNotifications, markAsRead } from '../services/notification.service.js';
import { sendSuccess, sendCreated, sendError } from '../utils/response.js';

const createSchema = z.object({
  title: z.string().min(1).max(100),
  message: z.string().min(1).max(255)
});

export const createNotificationHandler = async (req, res) => {
  try {
    const validated = createSchema.parse(req.body);
    const notification = await createNotification(
      req.user.id, 
      validated.title, 
      validated.message
    );
    return sendCreated(res, notification, 'Notification created');
  } catch (error) {
    if (error.name === 'ZodError') {
      return sendError(res, 'Validation failed', 400, error.errors);
    }
    return sendError(res, 'Failed to create notification', 500);
  }
};

export const getNotifications = async (req, res) => {
  try {
    const notifications = await getUserNotifications(req.user.id);
    return sendSuccess(res, { notifications });
  } catch (error) {
    return sendError(res, 'Failed to fetch notifications', 500);
  }
};

export const markReadHandler = async (req, res) => {
  try {
    const { id } = req.params;
    await markAsRead(parseInt(id), req.user.id);
    return sendSuccess(res, null, 'Notification marked as read');
  } catch (error) {
    return sendError(res, 'Failed to update notification', 500);
  }
};
```

**Step 5: Create Routes** (`routes/notification.routes.js`)

```javascript
import express from 'express';
import { 
  createNotificationHandler, 
  getNotifications, 
  markReadHandler 
} from '../controllers/notification.controller.js';
import verifyToken from '../middleware/auth.middleware.js';

const router = express.Router();

router.post('/', verifyToken, createNotificationHandler);
router.get('/', verifyToken, getNotifications);
router.put('/:id/read', verifyToken, markReadHandler);

export default router;
```

**Step 6: Register Routes** (`server.js`)

```javascript
import notificationRouter from './routes/notification.routes.js';

// ... existing code

app.use('/notifications', notificationRouter);
```

---

## Coding Standards

### JavaScript/Node.js Style Guide

#### 1. Use ES6+ Features

```javascript
// ✓ Good - Use arrow functions
const square = (x) => x * x;

// ✗ Avoid - Traditional function expressions
const square = function(x) {
  return x * x;
};

// ✓ Good - Use destructuring
const { email, password } = req.body;

// ✗ Avoid
const email = req.body.email;
const password = req.body.password;

// ✓ Good - Use template literals
const message = `Welcome, ${username}!`;

// ✗ Avoid - String concatenation
const message = 'Welcome, ' + username + '!';
```

#### 2. Async/Await

```javascript
// ✓ Good - Use async/await
const getUser = async (id) => {
  try {
    const user = await prisma.user.findUnique({ where: { id } });
    return user;
  } catch (error) {
    throw new Error('User not found');
  }
};

// ✗ Avoid - Promise chains
const getUser = (id) => {
  return prisma.user.findUnique({ where: { id } })
    .then(user => user)
    .catch(error => {
      throw new Error('User not found');
    });
};
```

#### 3. Error Handling

```javascript
// ✓ Good - Comprehensive error handling
export const createUser = async (req, res) => {
  try {
    const validated = schema.parse(req.body);
    const user = await userService.create(validated);
    return sendCreated(res, user, 'User created');
  } catch (error) {
    if (error.name === 'ZodError') {
      return sendError(res, 'Validation failed', 400, error.errors);
    }
    if (error.code === 'P2002') {
      return sendError(res, 'User already exists', 409);
    }
    console.error('Create user error:', error);
    return sendError(res, 'Failed to create user', 500);
  }
};

// ✗ Avoid - Generic error handling
export const createUser = async (req, res) => {
  try {
    const user = await userService.create(req.body);
    res.json(user);
  } catch (error) {
    res.status(500).json({ error: 'Error' });
  }
};
```

#### 4. Naming Conventions

```javascript
// Variables and functions: camelCase
const userName = 'john';
const getUserById = (id) => {};

// Constants: UPPER_SNAKE_CASE
const MAX_LOGIN_ATTEMPTS = 5;
const DEFAULT_PAGE_SIZE = 10;

// Classes: PascalCase
class UserService {}

// Private functions: prefix with _
const _validateEmail = (email) => {};

// Boolean variables: use is/has/can prefix
const isActive = true;
const hasPermission = false;
const canEdit = true;
```

#### 5. Function Length and Complexity

```javascript
// ✓ Good - Small, focused functions
const validateUser = (user) => {
  return isValidEmail(user.email) && isValidPassword(user.password);
};

const isValidEmail = (email) => {
  return email.includes('@') && email.length > 5;
};

const isValidPassword = (password) => {
  return password.length >= 8;
};

// ✗ Avoid - Long, complex functions
const validateUser = (user) => {
  if (!user.email || !user.email.includes('@') || user.email.length < 5) {
    return false;
  }
  if (!user.password || user.password.length < 8) {
    return false;
  }
  // ... more validation
  return true;
};
```

### Prisma Best Practices

#### 1. Select Only Needed Fields

```javascript
// ✓ Good - Select specific fields
const user = await prisma.user.findUnique({
  where: { id },
  select: {
    id: true,
    username: true,
    email: true
  }
});

// ✗ Avoid - Fetching all fields (including password!)
const user = await prisma.user.findUnique({
  where: { id }
});
```

#### 2. Use Transactions for Related Operations

```javascript
// ✓ Good - Use transactions
const result = await prisma.$transaction(async (tx) => {
  const order = await tx.order.create({
    data: { userId, totalAmount }
  });
  
  await tx.wallet.update({
    where: { userId },
    data: { balance: { decrement: totalAmount } }
  });
  
  return order;
});

// ✗ Avoid - Separate operations
const order = await prisma.order.create({
  data: { userId, totalAmount }
});
await prisma.wallet.update({
  where: { userId },
  data: { balance: { decrement: totalAmount } }
});
```

#### 3. Eager Loading with Include

```javascript
// ✓ Good - Eager load related data
const user = await prisma.user.findUnique({
  where: { id },
  include: {
    userDetails: true,
    wallet: true,
    xp: true
  }
});

// ✗ Avoid - N+1 queries
const user = await prisma.user.findUnique({ where: { id } });
const details = await prisma.userDetails.findUnique({ where: { userId: id } });
const wallet = await prisma.wallet.findUnique({ where: { userId: id } });
```

### Validation with Zod

```javascript
import { z } from 'zod';

// Define schemas at the top of the file
const createUserSchema = z.object({
  username: z.string()
    .min(3, 'Username must be at least 3 characters')
    .max(32, 'Username cannot exceed 32 characters')
    .regex(/^[a-zA-Z0-9_]+$/, 'Username must be alphanumeric'),
  email: z.string()
    .email('Invalid email format')
    .max(50, 'Email cannot exceed 50 characters'),
  password: z.string()
    .min(8, 'Password must be at least 8 characters'),
  collegeId: z.number().int().positive().optional()
});

// Use in controller
export const createUser = async (req, res) => {
  try {
    const validated = createUserSchema.parse(req.body);
    // ... use validated data
  } catch (error) {
    if (error.name === 'ZodError') {
      return sendError(res, 'Validation failed', 400, 
        error.errors.map(e => ({
          field: e.path.join('.'),
          message: e.message
        }))
      );
    }
  }
};
```

### Response Formatting

Always use response helpers from `utils/response.js`:

```javascript
import { sendSuccess, sendCreated, sendError } from '../utils/response.js';

// Success (200)
return sendSuccess(res, { user }, 'User retrieved');

// Created (201)
return sendCreated(res, { user }, 'User created');

// Error (various status codes)
return sendError(res, 'User not found', 404);
return sendError(res, 'Validation failed', 400, validationErrors);
return sendError(res, 'Internal error', 500);
```

### Audit Logging

Log all significant actions:

```javascript
import { createAuditLog } from '../utils/auditLog.js';

// After successful operation
await createAuditLog(
  req.user.id,          // User who performed action
  'ACADEMIC',           // Category
  'CREATE',             // Action
  'Assignment',         // Entity type
  assignment.id,        // Entity ID
  null,                 // Optional: change details
  'Created new assignment'  // Optional: reason
);
```

**Log Categories:**
- `AUTH` - Authentication and authorization
- `ACADEMIC` - Academic operations
- `MARKET` - Marketplace transactions
- `FINANCE` - Wallet operations
- `USER` - User management
- `SYSTEM` - System operations

---

## Testing

### Manual Testing with REST Client

Create `test.http` file:

```http
### Variables
@baseUrl = http://localhost:3000
@token = your-jwt-token-here

### Health Check
GET {{baseUrl}}/health

### Register User
POST {{baseUrl}}/register
Content-Type: application/json

{
  "username": "testuser",
  "email": "test@example.com",
  "password": "password123",
  "confirmpassword": "password123"
}

### Login
POST {{baseUrl}}/login
Content-Type: application/json

{
  "email": "test@example.com",
  "password": "password123"
}

### Get Current User
GET {{baseUrl}}/user/me
Cookie: token={{token}}

### Create Product
POST {{baseUrl}}/market/products
Cookie: token={{token}}
Content-Type: application/json

{
  "name": "Test Product",
  "description": "A test product",
  "price": 29.99,
  "stock": 100
}
```

### Unit Testing (Coming Soon)

Framework recommendations:
- **Jest** - Testing framework
- **Supertest** - HTTP assertions
- **@faker-js/faker** - Test data generation

Example test structure:

```javascript
describe('User Controller', () => {
  describe('POST /register', () => {
    it('should create a new user', async () => {
      const response = await request(app)
        .post('/register')
        .send({
          username: 'testuser',
          email: 'test@example.com',
          password: 'password123',
          confirmpassword: 'password123'
        });
      
      expect(response.status).toBe(201);
      expect(response.body.success).toBe(true);
      expect(response.body.data).toHaveProperty('id');
    });

    it('should reject duplicate email', async () => {
      // Test implementation
    });
  });
});
```

---

## Common Tasks

### Adding a New Route

1. **Create Controller Function** (`controllers/`)
2. **Define Route** (`routes/`)
3. **Register Route** (`server.js`)
4. **Test Endpoint**

### Adding a New Database Table

1. **Update Schema** (`prisma/schema.prisma`)
2. **Create Migration**
   ```bash
   npx prisma migrate dev --name add_table_name
   ```
3. **Generate Client**
   ```bash
   npx prisma generate
   ```
4. **Update Code** (services, controllers, routes)

### Modifying Existing Table

1. **Update Schema** (`prisma/schema.prisma`)
2. **Create Migration**
   ```bash
   npx prisma migrate dev --name modify_table_name
   ```
3. **Update Code** as needed

### Resetting Database

```bash
# Drop database and recreate with migrations
npx prisma migrate reset

# This will:
# 1. Drop the database
# 2. Create a new database
# 3. Run all migrations
# 4. Run seed script (if configured)
```

### Viewing Database

```bash
# Open Prisma Studio (GUI for database)
npx prisma studio
```

### Generating Seed Data

Edit `prisma/seed.js`:

```javascript
import { PrismaClient } from '@prisma/client';
import { faker } from '@faker-js/faker';
import bcrypt from 'bcrypt';

const prisma = new PrismaClient();

async function main() {
  // Create colleges
  const college = await prisma.college.create({
    data: {
      name: 'Test University',
      email: 'info@test.edu',
      regNo: 'REG12345'
    }
  });

  // Create users
  for (let i = 0; i < 10; i++) {
    const hashedPassword = await bcrypt.hash('password123', 10);
    await prisma.user.create({
      data: {
        username: faker.internet.userName(),
        email: faker.internet.email(),
        password: hashedPassword,
        collegeId: college.id,
        type: i === 0 ? 'admin' : 'student'
      }
    });
  }

  console.log('Database seeded successfully');
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

Run seed:
```bash
npm run db:seed
```

---

## Troubleshooting

### Common Issues

#### 1. Port Already in Use

**Error:** `EADDRINUSE: address already in use :::3000`

**Solution:**
```bash
# Find process using port 3000
lsof -i :3000

# Kill process (replace PID)
kill -9 <PID>

# Or use different port in .env
PORT=3001
```

#### 2. Database Connection Error

**Error:** `Can't reach database server`

**Solutions:**
- Check if PostgreSQL is running: `pg_isready`
- Verify DATABASE_URL in `.env`
- Check PostgreSQL credentials
- Ensure database exists: `psql -l`

#### 3. Prisma Client Not Generated

**Error:** `Cannot find module '@prisma/client'`

**Solution:**
```bash
npx prisma generate
```

#### 4. Migration Issues

**Error:** Migration fails or database out of sync

**Solution:**
```bash
# Reset and recreate
npx prisma migrate reset

# Or force push schema (dev only!)
npx prisma db push
```

#### 5. JWT Token Invalid

**Error:** `Invalid or expired token`

**Solutions:**
- Check JWT_SECRET in `.env`
- Verify token is being sent in cookie
- Check token expiration
- Clear browser cookies and re-login

### Debug Mode

Enable detailed logging:

```javascript
// Add to server.js
if (process.env.NODE_ENV === 'development') {
  app.use((req, res, next) => {
    console.log(`${req.method} ${req.url}`);
    console.log('Headers:', req.headers);
    console.log('Body:', req.body);
    next();
  });
}
```

---

## Contributing

### Git Workflow

#### 1. Branch Naming

```bash
# Feature branches
git checkout -b feature/add-notifications

# Bug fixes
git checkout -b fix/wallet-transfer-error

# Refactoring
git checkout -b refactor/optimize-queries
```

#### 2. Commit Messages

Follow conventional commits:

```bash
# Format: type(scope): message

# Types: feat, fix, docs, style, refactor, test, chore

# Examples:
git commit -m "feat(auth): add password reset functionality"
git commit -m "fix(wallet): correct balance calculation bug"
git commit -m "docs(api): update endpoint documentation"
git commit -m "refactor(user): simplify user service methods"
git commit -m "test(market): add product controller tests"
```

#### 3. Pull Request Process

1. **Create Branch**
   ```bash
   git checkout -b feature/your-feature
   ```

2. **Make Changes and Commit**
   ```bash
   git add .
   git commit -m "feat(scope): description"
   ```

3. **Push to Remote**
   ```bash
   git push origin feature/your-feature
   ```

4. **Create Pull Request**
   - Provide clear description
   - Link related issues
   - Request review

5. **Address Review Comments**
   - Make requested changes
   - Push updates to same branch

6. **Merge**
   - Squash and merge into main
   - Delete feature branch

### Code Review Checklist

Before submitting PR, verify:

- [ ] Code follows style guide
- [ ] All tests pass
- [ ] No console.logs in production code
- [ ] Error handling is comprehensive
- [ ] Sensitive data is not exposed
- [ ] Database queries are optimized
- [ ] API documentation is updated
- [ ] Environment variables are documented
- [ ] Migrations are included (if schema changed)
- [ ] Audit logs are implemented (if applicable)

### Development Workflow

```
1. Pick an issue/task
   ↓
2. Create feature branch
   ↓
3. Implement changes
   ↓
4. Test locally
   ↓
5. Commit with descriptive message
   ↓
6. Push to remote
   ↓
7. Create pull request
   ↓
8. Code review
   ↓
9. Address feedback
   ↓
10. Merge to main
   ↓
11. Deploy (if applicable)
```

---

## Additional Resources

### Documentation

- [Express.js Documentation](https://expressjs.com/)
- [Prisma Documentation](https://www.prisma.io/docs)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Zod Documentation](https://zod.dev/)
- [JWT.io](https://jwt.io/)

### Tools

- [Postman](https://www.postman.com/) - API testing
- [TablePlus](https://tableplus.com/) - Database GUI
- [DB Diagram](https://dbdiagram.io/) - Database design
- [Git Kraken](https://www.gitkraken.com/) - Git GUI

### Learning Resources

- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)
- [REST API Design Best Practices](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/)
- [Prisma Examples](https://github.com/prisma/prisma-examples)

---

## Getting Help

### Community`

- **GitHub Issues** - Report bugs or request features
- **Discussions** - Ask questions and share ideas
- **Email** - contact@Bbrains.com

### FAQ

**Q: How do I add a new user role?**
A: Update the `UserRole` enum in `prisma/schema.prisma`, run migration, and update authorization middleware.

**Q: Can I use a different database?**
A: Prisma supports MySQL, SQLite, MongoDB. Update `datasource` in schema.prisma and connection string.

**Q: How do I deploy to production?**
A: See TECHNICAL_DOCUMENTATION.md deployment section for detailed instructions.

**Q: How do I handle file uploads?**
A: Consider using multer middleware and cloud storage (AWS S3, Cloudinary).

---

**Last Updated:** February 2026  
**Version:** 1.0.0

**Happy Coding!**
