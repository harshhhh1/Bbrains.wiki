# Bbrains Backend - Technical Documentation

## Table of Contents
1. [System Overview](#system-overview)
2. [Technology Stack](#technology-stack)
3. [Architecture](#architecture)
4. [Database Schema](#database-schema)
5. [Data Models](#data-models)
6. [Security](#security)
7. [Performance](#performance)
8. [Deployment](#deployment)
9. [Monitoring](#monitoring)

---

## System Overview

**Bbrains** is a comprehensive learning management system with integrated gamification features and marketplace functionality. The backend provides a RESTful API built on Node.js and Express, using PostgreSQL as the primary database with Prisma ORM for type-safe database access.

### Key Features
- **Academic Management** - Courses, assignments, submissions, and grading
- **User Management** - Multi-role authentication and authorization (student, teacher, admin, staff)
- **Gamification** - XP system, levels, leaderboards, and achievements
- **Marketplace** - Product catalog, shopping cart, and order processing
- **Digital Wallet** - Virtual currency management with PIN protection and transfers
- **Audit Logging** - Comprehensive activity tracking for compliance and debugging

---

## Technology Stack

### Core Technologies

#### Backend Framework
- **Node.js** (v18+) - JavaScript runtime
- **Express.js** (v5.2.1) - Web application framework
- **TypeScript** (v5.9.3) - Type safety and development tooling

#### Database & ORM
- **PostgreSQL** (v14+) - Primary relational database
- **Prisma** (v7.3.0) - Next-generation ORM with type safety
- **@prisma/client** (v7.4.0) - Prisma client for database queries
- **@prisma/adapter-pg** (v7.3.0) - PostgreSQL adapter

#### Authentication & Security
- **jsonwebtoken** (v9.0.3) - JWT token generation and verification
- **bcrypt** (v6.0.0) - Password hashing with salt
- **cookie-parser** (v1.4.7) - HTTP cookie parsing
- **validator** (v13.12.0) - String validation and sanitization

#### Validation
- **Zod** (v4.3.6) - TypeScript-first schema validation

#### Utilities
- **dotenv** (v17.2.3) - Environment variable management
- **uuid** (v13.0.0) - UUID generation for user IDs
- **snowflake-id** (v1.1.0) - Distributed ID generation

#### Development Tools
- **nodemon** (v3.1.11) - Hot reload during development
- **tsx** (v4.21.0) - TypeScript execution
- **@faker-js/faker** (v10.3.0) - Test data generation

---

## Architecture

### High-Level Architecture

```
┌─────────────────┐
│   Client Apps   │
│  (Web/Mobile)   │
└────────┬────────┘
         │ HTTPS/REST
         ▼
┌─────────────────┐
│  Load Balancer  │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────┐
│      Express.js Server          │
│                                 │
│  ┌──────────────────────────┐   │
│  │   Middleware Layer       │   │
│  │  - Authentication        │   │
│  │  - Authorization         │   │
│  │  - Validation            │   │
│  │  - Error Handling        │   │
│  └──────────┬───────────────┘   │
│             │                   │
│  ┌──────────▼───────────────┐   │
│  │   Route Layer            │   │
│  │  - Auth Routes           │   │
│  │  - User Routes           │   │
│  │  - Academic Routes       │   │
│  │  - Market Routes         │   │
│  │  - Wallet Routes         │   │
│  └──────────┬───────────────┘   │
│             │                   │
│  ┌──────────▼───────────────┐   │
│  │   Controller Layer       │   │
│  │  - Business Logic        │   │
│  │  - Request Validation    │   │
│  │  - Response Formatting   │   │
│  └──────────┬───────────────┘   │
│             │                   │
│  ┌──────────▼───────────────┐   │
│  │   Service Layer          │   │
│  │  - Business Operations   │   │
│  │  - Data Aggregation      │   │
│  │  - Complex Queries       │   │
│  └──────────┬───────────────┘   │
│             │                   │
│  ┌──────────▼───────────────┐   │
│  │   Prisma ORM             │   │
│  │  - Type-safe Queries     │   │
│  │  - Migrations            │   │
│  └──────────┬───────────────┘   │
└─────────────┼───────────────────┘
              │
              ▼
     ┌────────────────┐
     │   PostgreSQL   │
     │    Database    │
     └────────────────┘
```

### Layer Responsibilities

#### 1. Middleware Layer
- **Authentication** (`auth.middleware.js`) - Verifies JWT tokens, loads user context
- **Authorization** (`authorize.js`) - Checks role-based permissions
- **Validation** (`validate.js`) - Request body validation using Zod schemas
- **Error Handling** (`errorHandler.js`) - Centralized error processing and formatting

#### 2. Route Layer
Routes map HTTP endpoints to controller functions and apply middleware:
- `auth.routes.js` - Authentication endpoints
- `user.routes.js` - User management
- `academic.routes.js` - Courses, assignments, submissions
- `market.route.js` - Products, cart, checkout
- `wallet.routes.js` - Wallet operations and transfers
- Plus 13 additional route modules for specialized functionality

#### 3. Controller Layer
Controllers handle request/response logic:
- Parse and validate request parameters
- Call service layer for business logic
- Format responses using standardized helpers
- Handle errors appropriately
- Create audit log entries

#### 4. Service Layer
Services encapsulate business logic:
- `user.service.js` - User CRUD operations
- `wallet.service.js` - Wallet transactions and transfers
- Additional services for complex operations

#### 5. Data Access Layer
Prisma ORM provides:
- Type-safe database queries
- Automated migrations
- Connection pooling
- Query optimization

---

## Database Schema

### Entity Relationship Diagram

```
┌──────────────┐         ┌──────────────┐
│   College    │◄────────│     User     │
└──────────────┘         └──────┬───────┘
                                │
                    ┌───────────┼───────────┐
                    │           │           │
              ┌─────▼─────┐ ┌───▼──────┐ ┌─▼────────┐
              │UserDetails│ │  Wallet  │ │    Xp    │
              └───────────┘ └──────────┘ └──────────┘
                                │
                    ┌───────────┼──────────┐
                    │           │          │
         ┌──────────▼──┐  ┌─────▼──────┐   │
         │TransactionH.│  │   Order    │   │
         └─────────────┘  └─────┬──────┘   │
                                │          │
                          ┌─────▼────┐     │
                          │OrderItem │     │
                          └──────────┘     │
                                           │
┌──────────────┐         ┌─────────────────▼┐
│   Course     │◄────────│    Enrollment    │
└──────┬───────┘         └──────────────────┘
       │
  ┌────▼─────────┐
  │  Assignment  │
  └────┬─────────┘
       │
  ┌────▼─────────┐
  │  Submission  │
  └──────────────┘
       │
  ┌────▼─────────┐
  │    Grade     │
  └──────────────┘

┌──────────────┐         ┌──────────────┐
│ Achievement  │◄────────│UserAchievemt.│
└──────────────┘         └──────────────┘

┌──────────────┐         ┌──────────────┐
│    Role      │◄────────│  UserRoles   │
└──────────────┘         └──────────────┘

┌──────────────┐
│ Leaderboard  │
└──────────────┘

┌──────────────┐
│  AuditLog    │
└──────────────┘
```

### Core Tables

#### User
The central entity for all users in the system.

| Column | Type | Description |
|--------|------|-------------|
| id | UUID | Primary key, user identifier |
| collegeId | Integer | Foreign key to College |
| email | String(50) | Unique email address |
| username | String(32) | Unique username |
| password | String(255) | Hashed password |
| type | Enum | User role: student, teacher, admin, staff |
| createdAt | Timestamp | Account creation date |
| updatedAt | Timestamp | Last update timestamp |

**Relationships:**
- One-to-One: UserDetails, Wallet, Xp
- One-to-Many: Addresses, Enrollments, Orders, Grades, Submissions, etc.
- Many-to-One: College

**Indexes:**
- Primary: `id`
- Unique: `email`, `username`

---

#### UserDetails
Extended profile information for users.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| userId | UUID | Foreign key to User (unique) |
| avatar | String | Avatar URL |
| firstName | String(25) | First name |
| middlename | String | Middle name |
| lastName | String(25) | Last name |
| sex | Enum | male, female, other |
| dob | Date | Date of birth |
| phone | String(15) | Phone number |
| addressId | Integer | Foreign key to Address |
| createdAt | Timestamp | Creation date |
| updatedAt | Timestamp | Last update |

**Cascade:** Deletes when User is deleted

---

#### College
Educational institution information.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| name | String(50) | College name |
| addressId | Integer | Foreign key to Address |
| email | String(50) | Contact email |
| regNo | String(50) | Registration number |
| createdAt | Timestamp | Creation date |

**Relationships:**
- One-to-Many: Users

---

#### Course
Academic courses offered.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| name | String(100) | Course name |
| description | String(255) | Course description |

**Relationships:**
- One-to-Many: Assignments, Enrollments

---

#### Enrollment
Links users to courses they're enrolled in.

| Column | Type | Description |
|--------|------|-------------|
| userId | UUID | Foreign key to User |
| courseId | Integer | Foreign key to Course |
| enrolledAt | Timestamp | Enrollment date |
| grade | String(5) | Final grade |

**Composite Primary Key:** (userId, courseId)

**Indexes:**
- Index on courseId for efficient lookups

---

#### Assignment
Course assignments.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| courseId | Integer | Foreign key to Course |
| title | String(100) | Assignment title |
| description | String(255) | Assignment description |
| content | Text | Full content/instructions |
| file | String | Attachment URL |
| dueDate | Date | Submission deadline |
| createdAt | Timestamp | Creation date |
| updatedAt | Timestamp | Last update |

**Relationships:**
- Many-to-One: Course
- One-to-Many: Submissions, Grades

---

#### Submission
Student assignment submissions.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| assignmentId | Integer | Foreign key to Assignment |
| userId | UUID | Foreign key to User |
| filePath | String(255) | Submission file path |
| submittedAt | Timestamp | Submission time |

**Indexes:**
- Index on assignmentId
- Index on userId

---

#### Grade
Assignment grades.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| userId | UUID | Foreign key to User |
| assignmentId | Integer | Foreign key to Assignment |
| grade | String(5) | Grade value (A, B+, etc.) |
| gradedAt | Timestamp | Grading time |
| gradedBy | String(50) | Grader's username |

**Indexes:**
- Index on userId
- Index on assignmentId

---

#### Wallet
Digital wallet for in-system currency.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| userId | UUID | Foreign key to User (unique) |
| pin | String(6) | Hashed PIN |
| balance | Decimal(10,2) | Current balance |

**Default Balance:** 500.00

**Cascade:** Deletes when User is deleted

---

#### TransactionHistory
Wallet transaction records.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| userId | UUID | Foreign key to User |
| transactionDate | Timestamp | Transaction time |
| amount | Decimal(10,2) | Transaction amount |
| type | Enum | credit or debit |
| status | Enum | success, failed, pending |
| note | String(255) | Transaction note |

**Indexes:**
- Composite index on (userId, transactionDate DESC) for efficient history queries

**Cascade:** Deletes when User is deleted

---

#### Product
Marketplace products.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| creatorId | UUID | Foreign key to User |
| name | String(100) | Product name |
| description | String(255) | Product description |
| image | String(255) | Product image URL |
| price | Decimal(10,2) | Product price |
| stock | Integer | Available quantity |
| createdAt | Timestamp | Creation date |

**Indexes:**
- Index on name for search

**Cascade:** Deletes when creator User is deleted

---

#### Cart
Shopping cart items.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| userId | UUID | Foreign key to User |
| productId | Integer | Foreign key to Product |
| quantity | Integer | Item quantity |
| price | Decimal(10,2) | Price at time of adding |

**Unique Constraint:** (userId, productId) - prevents duplicate cart entries

**Cascade:** Deletes when User or Product is deleted

---

#### Order
Purchase orders.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| userId | UUID | Foreign key to User |
| status | String | Order status (pending, completed, etc.) |
| orderDate | Timestamp | Order creation time |
| totalAmount | Decimal(10,2) | Total order value |

**Indexes:**
- Index on userId

**Cascade:** Deletes when User is deleted

---

#### OrderItem
Individual items in an order.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| orderId | Integer | Foreign key to Order |
| productId | Integer | Foreign key to Product |
| quantity | Integer | Quantity purchased |
| price | Decimal(10,2) | Price at purchase time |

**Cascade:** Deletes when Order is deleted

---

#### Xp
User experience points and level tracking.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| userId | UUID | Foreign key to User (unique) |
| xp | Decimal | Total experience points |
| level | Integer | Current level |
| updatedAt | Timestamp | Last update |

**Defaults:** xp=0, level=1

**Cascade:** Deletes when User is deleted

---

#### Level
XP requirements for each level.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| levelNumber | Integer | Level number (unique) |
| requiredXp | Decimal(10,2) | XP required to reach level |

---

#### Leaderboard
User rankings and scores.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| userId | UUID | Foreign key to User |
| score | Decimal(10,2) | User's score |
| category | Enum | weekly, monthly, allTime, course |
| periodStart | Timestamp | Period start date |
| periodEnd | Timestamp | Period end date |
| rank | Integer | User's rank |
| createdAt | Timestamp | Creation date |
| updatedAt | Timestamp | Last update |

**Unique Constraint:** (userId, category, periodStart)

**Indexes:**
- Composite index on (category, score DESC) for efficient ranking queries

**Cascade:** Deletes when User is deleted

---

#### Achievement
Unlockable achievements.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| name | String(100) | Achievement name |
| description | String(255) | Achievement description |
| icon | String | Icon identifier/URL |
| requiredXp | Decimal(10,2) | XP required to unlock |
| category | String(50) | Achievement category |

---

#### UserAchievements
User-achievement unlock records.

| Column | Type | Description |
|--------|------|-------------|
| userId | UUID | Foreign key to User |
| achievementId | Integer | Foreign key to Achievement |
| unlockedAt | Timestamp | Unlock time |

**Composite Primary Key:** (userId, achievementId)

**Cascade:** Deletes when User or Achievement is deleted

---

#### Role
Custom roles for fine-grained permissions.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| name | String(50) | Role name (unique) |
| description | String(255) | Role description |

---

#### UserRoles
User-role assignments.

| Column | Type | Description |
|--------|------|-------------|
| userId | UUID | Foreign key to User |
| roleId | Integer | Foreign key to Role |
| assignedAt | Timestamp | Assignment time |

**Composite Primary Key:** (userId, roleId)

**Cascade:** Deletes when User or Role is deleted

---

#### Address
Physical addresses for users and colleges.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| userId | UUID | Foreign key to User |
| addressLine1 | String(255) | Address line 1 |
| addressLine2 | String(255) | Address line 2 |
| city | String(50) | City |
| state | String(100) | State/Province |
| postalCode | String(10) | Postal/ZIP code |
| country | String(100) | Country |

**Cascade:** Deletes when User is deleted

---

#### Announcement
System-wide or course announcements.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| userId | UUID | Foreign key to User (creator) |
| title | String(100) | Announcement title |
| description | Text | Announcement content |
| image | String | Image URL |
| createdAt | Timestamp | Creation date |

**Cascade:** Deletes when User is deleted

---

#### AuditLog
System activity audit trail.

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| userId | UUID | Foreign key to User |
| category | Enum | AUTH, ACADEMIC, MARKET, FINANCE, USER, SYSTEM |
| action | String | Action performed |
| entity | String | Entity type affected |
| entityId | String | Entity ID |
| change | JSON | Change details |
| reason | String | Action reason |
| createdAt | Timestamp | Log creation time |

**Indexes:**
- Index on category
- Index on userId

---

## Data Models

### Enums

#### Sex
```typescript
enum Sex {
  male
  female
  other
}
```

#### UserRole
```typescript
enum UserRole {
  student    // Default role for new users
  teacher    // Can create assignments and grade
  admin      // Full system access
  staff      // Limited administrative access
}
```

#### TransactionType
```typescript
enum TransactionType {
  credit     // Money added to wallet
  debit      // Money deducted from wallet
}
```

#### TransactionStatus
```typescript
enum TransactionStatus {
  success    // Transaction completed
  failed     // Transaction failed
  pending    // Transaction in progress
}
```

#### LeaderboardCategory
```typescript
enum LeaderboardCategory {
  weekly     // Weekly rankings
  monthly    // Monthly rankings
  allTime    // All-time rankings
  course     // Course-specific rankings
}
```

#### LogCategory
```typescript
enum LogCategory {
  AUTH       // Authentication and authorization events
  ACADEMIC   // Academic system activities
  MARKET     // Marketplace transactions
  FINANCE    // Wallet and financial operations
  USER       // User management actions
  SYSTEM     // System-level events
}
```

---

## Security

### Authentication

#### JWT Token Structure
```json
{
  "id": "user-uuid",
  "username": "johndoe",
  "type": "student",
  "iat": 1234567890,
  "exp": 1234654290
}
```

**Token Storage:** HTTP-only cookies for enhanced security against XSS attacks

**Token Expiration:** Configurable via `JWT_SECRET` environment variable

#### Password Security
- **Algorithm:** bcrypt with salt rounds = 10
- **Minimum Length:** 8 characters
- **Storage:** Never stored in plain text
- **Validation:** Regex patterns for username and email

#### PIN Security (Wallet)
- **Length:** Exactly 6 digits
- **Hashing:** bcrypt with salt (same as passwords)
- **Default PIN:** "000000" (must be changed before use)
- **Verification:** Required for sensitive operations (transfers, checkout)

### Authorization

#### Role-Based Access Control (RBAC)

**Permission Hierarchy:**
```
admin > teacher > staff > student
```

**Role Permissions:**

| Feature | student | teacher | admin | staff |
|---------|---------|---------|-------|-------|
| View own data | ✓ | ✓ | ✓ | ✓ |
| View students | - | ✓ | ✓ | ✓ |
| View teachers | ✓ | ✓ | ✓ | ✓ |
| Create assignments | - | ✓ | ✓ | - |
| Grade assignments | - | ✓ | ✓ | - |
| Create products | - | ✓ | ✓ | - |
| Delete products | - | - | ✓ | - |
| User management | - | - | ✓ | - |
| System settings | - | - | ✓ | - |

#### Middleware Chain
```javascript
// Example: Protected route with role check
router.post('/products', 
  verifyToken,              // 1. Authenticate
  authorize('teacher', 'admin'),  // 2. Authorize
  createProduct             // 3. Execute
);
```

### Data Protection

#### Input Validation
- **Zod schemas** for all request bodies
- **Sanitization** of user inputs
- **Type checking** with TypeScript
- **Length limits** on all string fields

#### SQL Injection Prevention
- **Prisma ORM** parameterized queries
- **No raw SQL** in application code
- **Prepared statements** for all database operations

#### XSS Prevention
- **HTTP-only cookies** for tokens
- **Content Security Policy** headers
- **Input sanitization**
- **Output encoding**

### Audit Logging

All sensitive operations are logged to the `AuditLog` table:

```javascript
await createAuditLog(
  userId,           // Who
  'FINANCE',        // Category
  'TRANSFER',       // What action
  'Wallet',         // On what entity
  walletId,         // Which specific entity
  { amount: 50 }    // Additional context
);
```

**Logged Categories:**
- Authentication events (login, logout, register)
- Academic operations (assignment creation, grading)
- Market transactions (purchases, product creation)
- Financial operations (transfers, PIN changes)
- User management (creation, updates, deletion)
- System events (configuration changes)

---

## Performance

### Database Optimization

#### Indexes
Strategic indexes for common query patterns:

```sql
-- User lookups
CREATE INDEX idx_user_email ON user(email);
CREATE INDEX idx_user_username ON user(username);

-- Transaction history
CREATE INDEX idx_transaction_user_date ON transaction_history(user_id, transaction_date DESC);

-- Leaderboard rankings
CREATE INDEX idx_leaderboard_category_score ON leaderboard(category, score DESC);

-- Enrollment lookups
CREATE INDEX idx_enrollment_course ON enrollment(course_id);

-- Audit log queries
CREATE INDEX idx_auditlog_category ON audit_log(category);
CREATE INDEX idx_auditlog_user ON audit_log(user_id);
```

#### Query Optimization
- **Select specific fields** instead of `SELECT *`
- **Eager loading** with Prisma includes for related data
- **Pagination** for large result sets
- **Connection pooling** via Prisma

### Caching Strategy

Recommended caching for production:

```
┌─────────────┐
│   Redis     │  Cache Layer
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Application │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ PostgreSQL  │  Database
└─────────────┘
```

**Cache Candidates:**
- User profile data (5 min TTL)
- Course lists (10 min TTL)
- Leaderboard rankings (1 min TTL)
- Product catalog (5 min TTL)
- XP levels (1 hour TTL)

### Rate Limiting

Recommended rate limits:

| Endpoint Type | Rate Limit |
|--------------|------------|
| Authentication | 5 requests/min |
| Read operations | 100 requests/min |
| Write operations | 30 requests/min |
| Wallet transfers | 10 requests/min |

---

## Deployment

### Environment Variables

Required configuration in `.env`:

```bash
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/Bbrains"

# Application
PORT=3000
NODE_ENV=production

# Security
JWT_SECRET=your-secret-key-min-32-chars

# Optional
CORS_ORIGIN=https://yourdomain.com
LOG_LEVEL=info
```

### Database Migration

```bash
# Generate Prisma client
npx prisma generate

# Run migrations
npx prisma migrate deploy

# Seed database (optional)
npm run db:seed
```

### Production Deployment

#### Prerequisites
1. Node.js 18+ installed
2. PostgreSQL 14+ running
3. Environment variables configured
4. SSL certificates for HTTPS

#### Deployment Steps

```bash
# 1. Clone repository
git clone https://github.com/harshhhh1/Bbrains.git
cd Bbrains/Backend

# 2. Install dependencies
npm install --production

# 3. Generate Prisma client
npx prisma generate

# 4. Run migrations
npx prisma migrate deploy

# 5. Start application
npm start
```

#### Process Management

Use PM2 for production process management:

```bash
# Install PM2
npm install -g pm2

# Start application
pm2 start server.js --name Bbrains-api

# Enable startup script
pm2 startup
pm2 save
```

#### Reverse Proxy (Nginx)

```nginx
upstream Bbrains_api {
    server localhost:3000;
}

server {
    listen 80;
    server_name api.Bbrains.com;

    location / {
        proxy_pass http://Bbrains_api;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Docker Deployment

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

RUN npx prisma generate

EXPOSE 3000

CMD ["node", "server.js"]
```

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/Bbrains
      - JWT_SECRET=${JWT_SECRET}
    depends_on:
      - db

  db:
    image: postgres:14-alpine
    environment:
      - POSTGRES_DB=Bbrains
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

---

## Monitoring

### Health Checks

**Endpoint:** `GET /health`

Monitors:
- API availability
- Database connectivity
- Current timestamp

**Response:**
```json
{
  "success": true,
  "message": "API is running",
  "timestamp": "2024-01-15T10:30:00.000Z"
}
```

### Logging

Recommended logging structure:

```javascript
{
  timestamp: "2024-01-15T10:30:00.000Z",
  level: "info",
  message: "User logged in",
  userId: "550e8400-e29b-41d4-a716-446655440000",
  ip: "192.168.1.1",
  userAgent: "Mozilla/5.0..."
}
```

**Log Levels:**
- **ERROR** - Application errors
- **WARN** - Warning conditions
- **INFO** - Informational messages
- **DEBUG** - Debug information

### Metrics to Monitor

1. **Application Metrics**
   - Request rate (requests/second)
   - Response time (average, p95, p99)
   - Error rate (errors/total requests)
   - Active connections

2. **Database Metrics**
   - Connection pool usage
   - Query execution time
   - Slow query count
   - Database size

3. **Business Metrics**
   - Active users
   - Daily registrations
   - Transaction volume
   - Assignment submissions

### Error Tracking

Recommended tools:
- **Sentry** - Error tracking and monitoring
- **LogRocket** - Session replay and monitoring
- **DataDog** - Full-stack observability

---

## Backup and Recovery

### Database Backup

Daily automated backups recommended:

```bash
# Backup command
pg_dump -h localhost -U postgres Bbrains > backup_$(date +%Y%m%d).sql

# Restore command
psql -h localhost -U postgres Bbrains < backup_20240115.sql
```

### Disaster Recovery Plan

1. **Regular Backups** - Daily database dumps stored off-site
2. **Point-in-Time Recovery** - PostgreSQL WAL archiving
3. **Hot Standby** - Streaming replication to standby server
4. **Monitoring** - Automated alerts for backup failures

---

**Last Updated:** February 2026  
**Version:** 1.0.0
