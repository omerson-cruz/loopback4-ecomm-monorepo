# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a LoopBack 4 example application demonstrating an e-commerce platform with online shopping APIs. It showcases authentication, authorization, microservices architecture, and integration with MongoDB and Redis.

## Monorepo Structure

This is a Lerna-managed monorepo with two main packages:

- **packages/shopping** - Main e-commerce application (port 3000)
- **packages/recommender** - Product recommendation microservice (port 3001, gRPC on 50051)

## Common Commands

### Setup and Installation
```bash
npm install                    # Install dependencies and bootstrap packages
npm run docker:start          # Start MongoDB and Redis containers
npm run docker:stop           # Stop database containers
npm run migrate              # Run database migrations
```

### Development
```bash
npm start                     # Start both shopping app and recommender service
npm run build                 # Build all packages
npm run build:watch          # Build in watch mode (in package directory)
npm run clean                # Clean build artifacts
```

### Testing
```bash
npm test                      # Run all tests (unit, integration, acceptance)
npm run pretest              # Clean and build before tests
npm start                     # Must run BEFORE e2e tests
npm run test:ui              # Run Cypress e2e tests (requires app running)
npm run test:dev             # Run tests with linting
npm run test:ci              # CI-specific test command
```

### Linting and Formatting
```bash
npm run lint                 # Run prettier and eslint checks
npm run lint:fix            # Fix prettier and eslint issues
npm run prettier:check      # Check code formatting
npm run prettier:fix        # Auto-format code
npm run eslint              # Run eslint
npm run eslint:fix          # Fix eslint issues
```

### Package-Specific Commands
From within `packages/shopping/` or `packages/recommender/`:
```bash
npm run build               # Build this package only
npm run test               # Test this package only
npm start                  # Start this package only
```

## Architecture

### Data Layer
- **MongoDB** - Primary datastore for users, products, orders
- **Redis** - Shopping cart persistence using key-value storage
- **DataSources** in `packages/shopping/src/datasources/`:
  - `mongo.datasource.ts` - MongoDB connector
  - `redis.datasource.ts` - Redis connector for shopping carts
  - `recommender.datasource.ts` - REST connector to recommender service
  - `recommender-grpc.datasource.ts` - gRPC connector to recommender service

### Models
Located in `packages/shopping/src/models/`:
- `User` - User accounts with `@hasOne` relationship to `UserCredentials` and `@hasMany` to `Order`
- `UserCredentials` - Hashed passwords (separate for security)
- `Product` - Product catalog mapped to recommender service
- `ShoppingCart` - User shopping carts with `@belongsTo` User
- `ShoppingCartItem` - Items within carts
- `Order` - Completed orders with `@belongsTo` User

### Controllers
Located in `packages/shopping/src/controllers/`:
- `user-management.controller.ts` - User CRUD, login, password reset
- `shopping-cart.controller.ts` - Cart operations
- `user-order.controller.ts` - Order management
- `product.controller.ts` - Product catalog
- `ping.controller.ts` - Health check

### Services
Located in `packages/shopping/src/services/`:
- `user-management.service.ts` - User verification and creation
- `hash.password.bcryptjs.ts` - Password hashing with bcrypt (10 rounds)
- `jwt.service.ts` - JWT token generation/verification
- `validator.ts` - Email and password validation
- `email.service.ts` - Password reset emails via Nodemailer
- `recommender.service.ts` - Product recommendations from microservice
- `basic.authorizor.ts` - Authorization voter function

### Authentication & Authorization
- Uses `@loopback/authentication` with JWT strategy
- Three roles: `admin`, `support`, `customer`
- Protected routes use `@authorize` decorator with `allowedRoles` and `voters`
- Authorization rules (in `basic.authorizor.ts`):
  1. Users must have a `roles` property
  2. User's role must be in `allowedRoles`
  3. Users can only access their own resources
  4. `admin` and `support` bypass ownership checks

### Configuration
- **JWT_SECRET** - Set via environment variable (defaults to random 64-char hex)
- **Email/SMTP** - Requires `.env` file with SMTP credentials for password reset:
  ```
  SMTP_PORT=587
  SMTP_SERVER=smtp.gmail.com
  APPLICATION_URL=http://localhost:3000/
  SMTP_USERNAME=<username>
  SMTP_PASSWORD=<password>
  PASSWORD_RESET_EMAIL_LIMIT=2
  ```

### Database Seeding
- On startup, `databaseSeeding` (default: true) triggers data reset and pre-population
- Fixtures loaded from `packages/shopping/fixtures/`:
  - `products/*.yml` - Product catalog
  - `users/*.yml` - Test users with passwords
- All existing data (products, users, carts, orders) is deleted on seed

### Application Entry Point
- Main class: `ShoppingApplication` in `packages/shopping/src/application.ts`
- Extends `BootMixin`, `ServiceMixin`, `RepositoryMixin`, `RestApplication`
- Uses custom sequence: `ShoppySequence` in `packages/shopping/src/sequence.ts`
- API Explorer at `/explorer`
- Static files served from `packages/shopping/public/` at `/`
- Shoppy UI at `/shoppy.html`

### Binding Keys
Defined in `packages/shopping/src/keys.ts`:
- `PasswordHasherBindings.PASSWORD_HASHER` - Password hashing service
- `PasswordHasherBindings.ROUNDS` - Bcrypt rounds (10)
- `UserServiceBindings.USER_SERVICE` - User management service
- `TokenServiceBindings.TOKEN_SERVICE` - JWT service
- `TokenServiceBindings.TOKEN_SECRET` - JWT secret

## Testing Structure
Located in `packages/shopping/src/__tests__/`:
- `acceptance/` - API acceptance tests
- `integration/` - Integration tests with databases
- `unit/` - Unit tests
- `e2e/` - Cypress end-to-end tests (run via `npm run test:ui`)

## Docker & Kubernetes
- Dockerfiles in root: `Dockerfile.shopping`, `Dockerfile.recommender`, `Dockerfile.monorepo`
- Build scripts: `bin/build-images.sh`
- Database scripts: `bin/start-dbs.sh`, `bin/stop-dbs.sh`
- Kubernetes deployment configs in `kubernetes/`
- OpenShift deployment configs in `openshift/`

## Code Style
- TypeScript strict mode
- ESLint with LoopBack config
- Prettier for formatting
- Conventional commits (enforced via commitlint)
- Husky pre-commit hooks
- All commits must include DCO sign-off: `git commit -s`
