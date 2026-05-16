# Backend - Node.js + Express + TypeScript

This directory contains the CodeSnip backend server.

## Structure

```
backend/
├── src/
│   ├── index.ts              # Application entry point
│   ├── app.ts                # Express app setup
│   ├── auth/                 # CODESNIP-1,2: Authentication & user management
│   ├── snippets/             # CODESNIP-4,8: Snippet CRUD & search
│   ├── comments/             # CODESNIP-10: Comments
│   ├── database/             # CODESNIP-3: Database setup & models
│   ├── middleware/           # Shared middleware
│   └── utils/                # Helper functions
├── tests/                    # Test files
├── prisma/                   # Database migrations
├── package.json
├── tsconfig.json
├── .env.example
└── README.md
```

## Setup

### Prerequisites
- Node.js 18+
- PostgreSQL 13+
- npm or yarn

### Installation

```bash
npm install
cp .env.example .env.local
# Edit .env.local with your database and OAuth settings
npx prisma migrate dev
npm run dev
```

### Environment Variables

Create `.env.local`:
```
DATABASE_URL=postgresql://user:password@localhost:5432/codesnip
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
PORT=3001
FRONTEND_URL=http://localhost:3000
```

## Development

```bash
# Start dev server with hot reload
npm run dev

# Run tests
npm test

# Build for production
npm run build

# Run linting
npm run lint

# Format code
npm run format
```

## API Endpoints

### Authentication (CODESNIP-1)
- `POST /auth/login` - Initiate Google OAuth
- `POST /auth/logout` - Clear session
- `GET /auth/me` - Get current user
- `POST /auth/verify` - Verify JWT token

### Users (CODESNIP-2)
- `GET /users/:id` - Get user profile
- `PUT /users/:id` - Update user profile
- `GET /users/:id/snippets` - List user's snippets

### Snippets (CODESNIP-4, CODESNIP-8)
- `GET /snippets` - List all snippets (paginated)
- `POST /snippets` - Create new snippet
- `GET /snippets/:id` - Get snippet details
- `PUT /snippets/:id` - Update snippet
- `DELETE /snippets/:id` - Delete snippet
- `GET /snippets/search?q=keyword` - Search snippets
- `GET /tags` - List all tags
- `GET /snippets?tags=python,django` - Filter by tags

### Comments (CODESNIP-10)
- `GET /snippets/:id/comments` - List comments
- `POST /snippets/:id/comments` - Add comment
- `DELETE /comments/:id` - Delete comment

## Database Schema

See `prisma/schema.prisma` for full schema.

Main tables:
- `User` - User accounts
- `Snippet` - Code snippets
- `Tag` - Tags for organization
- `SnippetTag` - Many-to-many relationship
- `Comment` - Comments on snippets

## Testing

```bash
# Run all tests
npm test

# Run specific test file
npm test auth.test.ts

# Run with coverage
npm test -- --coverage

# Watch mode
npm test -- --watch
```

## Architecture Decisions

### Authentication
- Uses Google OAuth for user login
- JWT tokens stored in httpOnly cookies
- Stytch or Auth0 for managed OAuth service

### Database
- PostgreSQL with Prisma ORM
- Connection pooling with `pg` or `pgbouncer`
- Migrations tracked in `prisma/migrations/`

### API Design
- RESTful endpoints with consistent naming
- Standardized error responses
- Pagination for list endpoints
- Authentication middleware on protected routes

## Common Tasks

### Add New Endpoint

1. Add route in appropriate module (e.g., `src/snippets/routes.ts`)
2. Implement controller logic
3. Add middleware for auth/validation
4. Write tests in `tests/`
5. Document in this README

### Add Database Model

1. Update `prisma/schema.prisma`
2. Create migration: `npx prisma migrate dev --name "add_new_table"`
3. Update TypeScript types if needed
4. Generate Prisma client: `npx prisma generate`

### Debug Database Issues

```bash
# Open Prisma Studio (visual DB browser)
npx prisma studio

# View generated SQL
npm run dev  # Check console for SQL queries

# Reset database (WARNING: deletes all data)
npx prisma migrate reset
```

## Deployment

See parent directory `README.md` for deployment info.

Backend is containerized in `../Dockerfile.backend` and deployed via GitHub Actions.

## Contributing

1. Create feature branch: `git checkout -b feature/codesnip-4-snippet-api`
2. Make changes and commit with ticket ID: `git commit -m "CODESNIP-4: Add endpoint"`
3. Push and create PR/merge request
4. After merge, delete feature branch

See `../GIT_WORKFLOW.md` for detailed git instructions.

## Troubleshooting

**Port already in use**:
```bash
lsof -ti:3001 | xargs kill -9
```

**Database connection failed**:
```bash
# Check PostgreSQL is running
docker-compose -f ../docker-compose.dev.yml ps

# Verify DATABASE_URL in .env.local
echo $DATABASE_URL
```

**Tests failing**:
```bash
# Clear node_modules
rm -rf node_modules
npm install

# Reset test database
npm run test:reset
```

## Resources

- [Express Documentation](https://expressjs.com/)
- [Prisma ORM](https://www.prisma.io/docs/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [PostgreSQL](https://www.postgresql.org/docs/)

---

**Component Owners**:
- CODESNIP-1,2: Developer A (Auth & Users)
- CODESNIP-4,8: Developer A (Snippets & Search)
- CODESNIP-10: Developer A (Comments)
- CODESNIP-3: Developer C (Database)
