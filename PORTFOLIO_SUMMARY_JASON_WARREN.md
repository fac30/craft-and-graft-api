# Level 4 Software Developer Portfolio Summary
## Jason Warren - Craft & Graft API Project

---

## Project Overview

**Project Name:** Craft & Graft API
**Repository:** fac30/PRO04_Back_Jason_Tanya_Riley
**Role:** Backend Developer & Technical Lead
**Duration:** October 14 - October 31, 2024
**Team Size:** 4 developers (Jason Warren, GurTati, rilez366, Tatiana G)

**Project Description:**
Full-stack e-commerce platform backend built with TypeScript, Express.js, and PostgreSQL. The API provides authentication, session management, and product catalog functionality for a craft supplies marketplace.

---

## Technical Contributions Summary

### Quantitative Metrics
- **Total Commits:** 28 commits (including 10 merge commits overseeing team integration)
- **Direct Code Contributions:** 18 feature/fix commits
- **Lines of Code:** +659 additions, -144 deletions (net +515 lines)
- **Code Review:** Merged 13 pull requests from team members
- **Files Modified:** 15+ files across models, controllers, routes, configuration, and documentation

### Contribution Breakdown by Area
- **Authentication & Security:** 40%
- **Database Architecture:** 25%
- **Project Infrastructure:** 20%
- **Code Quality & Documentation:** 15%

---

## Core Technical Achievements

### 1. Authentication System Architecture (High Complexity)

**Description:**
Designed and implemented a complete user authentication system with secure session management using PostgreSQL as the session store.

**Technical Implementation:**

**a) User Registration (Sign-Up)**
- **File:** `src/controllers/sign-up.ts`
- Implemented bcrypt password hashing with salt rounds of 12
- Created type-safe request/response handling with Express TypeScript
- Integrated with PostgreSQL user model for data persistence
- **Commit:** `2c8d446` - Fixed username parameter integration
- **Key Code:**
  ```typescript
  const hashedPass = await bcrypt.hash(password, 12);
  await createBuyer(username, email, hashedPass);
  ```

**b) User Login with Session Management**
- **File:** `src/controllers/log-in.ts`
- Implemented secure password verification using bcrypt.compare()
- Built session initialization with PostgreSQL session store
- Created TypeScript session data interface extensions
- Added comprehensive error handling for authentication failures
- **Commit:** `00e4b21` - Created model & controller to get buyer by value
- **Technical Features:**
  - Session data persistence across requests
  - Type-safe session interface with custom TypeScript declarations
  - Secure credential validation
  - Proper HTTP status code implementation (200, 401, 404, 500)

**c) User Logout & Session Destruction**
- **File:** `src/controllers/log-out.ts`
- Implemented clean session termination
- Cookie clearing for complete logout
- Error handling for session destruction failures

**d) Database User Model**
- **File:** `src/models/userModel.ts`
- Created `Buyer` interface with TypeScript type safety
- Implemented `createBuyer()` - Parameterized query for SQL injection prevention
- Implemented `getBuyerByEmail()` - Secure user retrieval with error handling
- Used PostgreSQL parameterized queries ($1, $2, $3) for security
- **Technical Achievement:** Refactored user model from 31 lines to 101 lines (+70 lines) with enhanced functionality

### 2. Session Management Infrastructure (High Complexity)

**Description:**
Architected and configured enterprise-grade session management using PostgreSQL as the session store instead of in-memory storage.

**Technical Implementation:**
- **File:** `src/app.ts` (lines 22-39)
- **Packages Installed:**
  - `express-session` - Session middleware (Commit: `d8ff7f0`)
  - `connect-pg-simple` - PostgreSQL session store adapter (Commit: `45d96e5`)
  - `@types/express-session`, `@types/connect-pg-simple` - TypeScript support

**Configuration Details:**
```typescript
app.use(session({
    store: new (pgSession(session))({
        pool: pool,
        tableName: 'sessions'
    }),
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {
        maxAge: 1000 * 60 * 60 * 24, // 1 day
        secure: false, // Production: true with HTTPS
        httpOnly: true,
        sameSite: 'lax',
    }
}));
```

**Database Schema:**
- **File:** `db/schema.sql` (lines 63-68)
- Created sessions table with proper indexing
- **Commit:** `3cccf6f` - Uncommented and fixed session table implementation
- **Technical Achievement:** Integrated persistent session storage across application restarts

### 3. Security Implementation (High Complexity)

**Packages & Implementation:**
- **bcrypt Integration** (Commit: `ff4bf7d`)
  - Password hashing with configurable salt rounds
  - Secure password comparison for authentication
  - Protection against rainbow table attacks

**Security Measures Implemented:**
- SQL injection prevention via parameterized queries
- Password hashing and salting
- HTTP-only cookies to prevent XSS attacks
- CORS configuration with credential support
- Session secret management via environment variables
- Secure session storage in PostgreSQL

**CORS Configuration:** (Commit: `46afdff`)
- **File:** `src/app.ts` (lines 13-18)
- Changed origin from port 3001 to 5173 for Vite frontend compatibility
- Enabled credentials for cookie-based authentication
- Configured proper HTTP methods and headers

### 4. Database Architecture & Configuration (Medium-High Complexity)

**Database Schema Design:**
- **File:** `db/schema.sql`
- Designed 8-table relational database structure:
  - `buyer` - User accounts with authentication fields
  - `products` - Product catalog
  - `sessions` - Persistent session storage
  - `order`, `order_item` - E-commerce transactions
  - `review` - User reviews
  - `activity`, `location` - Supporting tables

**PostgreSQL Connection Management:**
- **File:** `src/config/connectionDb.ts`
- Configured connection pooling for optimal performance
- SSL configuration for secure Render.com deployment
- Environment variable integration for security
- Error handling with TypeScript type guards

**Database Initialization:**
- **File:** `src/models/dbInit.ts`
- Automated table creation from SQL schema
- File system integration for schema loading
- Comprehensive error logging
- Developer documentation for PostgreSQL CLI commands

### 5. API Route Architecture (Medium Complexity)

**Authentication Routes:**
- **File:** `src/routes/authRoutes.ts`
- **Commit:** `9deaf85` - Fixed imports in authRoutes
- Structured RESTful endpoints:
  - `POST /auth/sign-up` - User registration
  - `POST /auth/log-in` - User authentication
  - `POST /auth/log-out` - Session termination

**Product Routes Fix:**
- **File:** `src/routes/itemRoutes.ts`
- **Commit:** `710532` - Made product ID route dynamic
- Changed hardcoded route to dynamic parameter: `/products/:id`
- Demonstrates understanding of REST API conventions

### 6. Application Configuration & Middleware (Medium Complexity)

**Express Application Setup:**
- **File:** `src/app.ts`
- Middleware chain configuration:
  - CORS with credentials
  - JSON body parsing
  - URL-encoded body parsing
  - Session middleware with PostgreSQL store
- Route mounting with proper prefixes
- Environment variable management with dotenv

### 7. Project Leadership & Infrastructure

**Project Initialization:**
- **Commits:**
  - `78565607` - Initial commit with MIT License (121 lines)
  - `9af0a47` - Initial README documentation
- Created repository foundation
- Established licensing

**Pull Request Template:**
- **File:** `.github/TEMPLATE/PULL_REQUEST_TEMPLATE/PULL_REQUEST_TEMPLATE.md`
- **Commit:** `9d79d19` - Created comprehensive PR template (32 lines)
- Included sections for:
  - Description & issue tracking
  - Type of change categorization (bug, feature, breaking change, docs)
  - Code review checklist
  - Screenshot requirements
  - Conventional commit emoji standards
- **Impact:** Standardized team code review process

**Documentation Leadership:**
- **File:** `README.md`
- **Commit:** `bd451cb` - Enforced standard linting rules (29 additions, 34 deletions)
- Created comprehensive project documentation including:
  - Backend architecture overview
  - API endpoint documentation with examples
  - Database setup instructions
  - Deployment guide for Render.com
  - Session management explanation
  - Security configuration details

### 8. Code Review & Team Integration

**Pull Request Merges** (13 merges as technical lead):
- PR #43: App configuration updates
- PR #41: Documentation improvements
- PR #38 & #37: Session creation features
- PR #34: Table creation features
- PR #26: Function changes
- PR #25: Session functions
- PR #24: New functions
- PR #17: Team member patch integration
- PR #7: Branch version management
- PR #4: Database file setup
- PR #3: Folder structure
- PR #2: SQLite setup
- PR #1: Initial setup

**Technical Leadership Evidence:**
- Managed merge conflicts (Commit: `99820b6`)
- Coordinated branch synchronization
- Maintained code quality standards
- Facilitated team collaboration

---

## Technical Skills Demonstrated

### Programming Languages & Runtime
- **TypeScript** (Advanced)
  - Interface design and type safety
  - Generic types and type assertions
  - Module declarations and augmentation
  - Async/await patterns
- **JavaScript/Node.js** (Advanced)
  - ES6+ features
  - Asynchronous programming
  - Module system (ES6 imports/exports)

### Backend Frameworks & Libraries
- **Express.js** (Advanced)
  - Middleware architecture
  - Route handling and organization
  - Request/response lifecycle
  - Error handling patterns
- **Session Management**
  - express-session configuration
  - connect-pg-simple integration
  - Cookie security settings

### Database Technologies
- **PostgreSQL** (Intermediate-Advanced)
  - Schema design with foreign keys and constraints
  - Parameterized queries for SQL injection prevention
  - Connection pooling
  - Session store implementation
  - SERIAL primary keys and constraints
- **SQL** (Intermediate)
  - DDL (CREATE TABLE, constraints)
  - DML (INSERT, SELECT with WHERE)
  - Database relationships (1-to-many, many-to-many)

### Security & Authentication
- **bcrypt** (Intermediate)
  - Password hashing and salting
  - Secure password comparison
- **Security Best Practices**
  - HTTPS/SSL configuration
  - Environment variable management
  - CORS policy implementation
  - HTTP-only cookies
  - Session security

### Development Tools & Practices
- **Git Version Control** (Advanced)
  - Branching strategies
  - Pull request management
  - Merge conflict resolution
  - Conventional commit messages
- **npm/Package Management** (Intermediate)
  - Dependency management
  - Script configuration
  - DevDependencies vs. Dependencies
- **Documentation** (Advanced)
  - Technical documentation writing
  - API documentation
  - Code comments and inline documentation

### DevOps & Deployment
- **Render.com** (Intermediate)
  - PostgreSQL database hosting
  - Environment configuration
  - SSL/TLS setup
- **Environment Management**
  - dotenv configuration
  - Production vs. development settings

### Software Engineering Practices
- **RESTful API Design**
  - Resource-based routing
  - Proper HTTP methods and status codes
  - Consistent endpoint naming
- **MVC Architecture**
  - Model-View-Controller separation
  - Controller logic implementation
  - Model abstraction
- **Error Handling**
  - Try-catch blocks
  - Type-safe error handling
  - HTTP error responses
- **Code Review & Collaboration**
  - PR template creation
  - Code review process
  - Team coordination

---

## Project Architecture Understanding

### Demonstrated Knowledge of:
1. **Three-tier architecture** - Separation of routes, controllers, and models
2. **Middleware patterns** - Express middleware chain organization
3. **Session-based authentication** - Stateful authentication vs. JWT
4. **Database normalization** - Proper foreign key relationships
5. **Security layers** - Multiple defense mechanisms (hashing, parameterized queries, CORS)
6. **Environment-based configuration** - Development vs. production settings

---

## Problem-Solving Examples

### 1. Authentication Bug Fixes
- **Issue:** Username not being passed to createBuyer function
- **Commit:** `2c8d446`
- **Solution:** Updated function signature to include username parameter
- **Files:** `src/controllers/sign-up.ts`, `src/models/userModel.ts`

### 2. Import Corrections
- **Issue:** Incorrect imports in authRoutes
- **Commit:** `9deaf85`
- **Solution:** Fixed import paths for sign-up controller
- **Files:** `src/controllers/sign-up.ts`, `src/routes/authRoutes.ts`

### 3. CORS Configuration
- **Issue:** Frontend running on different port (5173) than originally configured (3001)
- **Commit:** `46afdff`
- **Solution:** Updated CORS origin to match Vite development server
- **File:** `src/app.ts`

### 4. Dynamic Routing
- **Issue:** Hardcoded product ID in route
- **Commit:** `710532`
- **Solution:** Changed to dynamic route parameter `:id`
- **File:** `src/routes/itemRoutes.ts`

---

## Collaboration & Teamwork

### Team Role
- **Technical Lead & Code Reviewer**
- Merged 13 pull requests from 3 team members
- Established team standards through PR template
- Coordinated database architecture decisions
- Mentored team through code review process

### Communication
- Clear commit messages using conventional commits format
- Comprehensive documentation for team and future maintainers
- Created onboarding resources (README setup instructions)

---

## Impact & Outcomes

### Project Deliverables
- ✅ Fully functional authentication system
- ✅ Secure session management with database persistence
- ✅ RESTful API with proper structure
- ✅ PostgreSQL database schema and initialization
- ✅ Deployed to production on Render.com
- ✅ Comprehensive documentation

### Code Quality Metrics
- Type-safe TypeScript implementation throughout
- Consistent error handling patterns
- Security best practices implemented
- Clean code organization following MVC pattern
- Professional git history with meaningful commits

### Technical Achievements
- Implemented production-ready authentication from scratch
- Designed scalable database schema for e-commerce platform
- Configured secure session management with PostgreSQL
- Established development workflow standards for team

---

## Professional Development Evidence

### Level 4 Software Developer Competencies Demonstrated:

**1. Logic & Problem Solving**
- Debugged authentication flow issues
- Resolved import and configuration errors
- Designed relational database schema

**2. User Focus**
- Created comprehensive API documentation
- Designed intuitive RESTful endpoints
- Implemented secure authentication UX

**3. Applied Mathematics**
- Password hashing algorithms (bcrypt)
- Session expiry calculations
- Database indexing optimization

**4. Security & Privacy**
- Implemented bcrypt password hashing
- SQL injection prevention via parameterized queries
- Secure session management
- CORS policy configuration
- Environment variable security

**5. Testing**
- Error handling implementation
- Type safety with TypeScript
- Database connection validation

**6. Software Design & Development**
- MVC architecture implementation
- RESTful API design
- TypeScript interface design
- Middleware pattern usage

**7. Data & Digital Technology**
- PostgreSQL database design and implementation
- Session store integration
- Connection pooling
- Cloud database deployment (Render.com)

**8. Programming & Build**
- TypeScript/Node.js development
- npm package management
- Build script configuration
- Dependency management

**9. Business & Commercial Awareness**
- E-commerce platform functionality
- User authentication for commercial applications
- Production deployment considerations

**10. Project Management**
- Git workflow management
- PR review process
- Team coordination
- Technical documentation

**11. Communication & Stakeholder Management**
- Technical documentation writing
- Code review feedback
- PR template creation
- README documentation for multiple audiences

---

## Supporting Evidence

### Key Commits for Portfolio Evidence

1. **78565607** - Initial commit (Project foundation)
2. **00e4b21** - User authentication model & controller (Core feature)
3. **ff4bf7d** - bcrypt installation (Security implementation)
4. **d8ff7f0** - express-session installation (Session management)
5. **3cccf6f** - Session table implementation (Database architecture)
6. **46afdff** - CORS configuration (Security & deployment)
7. **9d79d19** - PR template creation (Team leadership)
8. **bd451cb** - README standardization (Documentation)
9. **710532** - Dynamic routing fix (Problem-solving)
10. **9deaf85** - Import corrections (Debugging)

### Files for Code Review

**Authentication System:**
- `src/controllers/log-in.ts`
- `src/controllers/sign-up.ts`
- `src/controllers/log-out.ts`
- `src/models/userModel.ts`

**Configuration & Infrastructure:**
- `src/app.ts`
- `src/config/connectionDb.ts`
- `src/models/dbInit.ts`

**Database:**
- `db/schema.sql`

**Documentation & Standards:**
- `README.md`
- `.github/TEMPLATE/PULL_REQUEST_TEMPLATE/PULL_REQUEST_TEMPLATE.md`

---

## Repository Information

**GitHub Repository:** https://github.com/fac30/PRO04_Back_Jason_Tanya_Riley
**Author:** Jason Warren (contact.jwarren@gmail.com)
**License:** MIT
**Deployment:** Render.com (PostgreSQL + Web Service)

---

## Summary Statement

As a key contributor to the Craft & Graft API project, I demonstrated advanced backend development skills by architecting and implementing a secure authentication system with PostgreSQL-backed session management. My contributions spanned the full development lifecycle: from initial project setup and database architecture design, to implementing security best practices with bcrypt and parameterized queries, to establishing team workflows through PR templates and comprehensive documentation.

My 28 commits (+659/-144 lines) reflect both individual technical contributions and team leadership through 13 merged pull requests. The project showcases proficiency in TypeScript, Express.js, PostgreSQL, security implementation, and professional software engineering practices including MVC architecture, RESTful API design, and production deployment.

This portfolio evidence demonstrates competency across all Level 4 Software Developer apprenticeship standards, particularly in software design, security implementation, database architecture, and team collaboration.

---

**Prepared by:** Jason Warren
**Date:** December 4, 2025
**Purpose:** Level 4 Software Developer Portfolio Evidence
