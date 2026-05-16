# CodeSnip - Collaborative Code Snippet Sharing Platform

A web application for developers to share, organize, comment on, and collaborate on code snippets with syntax highlighting, tagging, and community features.

## Project Overview

**CodeSnip** is designed as a learning platform for CS1060 HW7, demonstrating full-stack web development practices with proper architecture, planning, testing, and deployment.

### Key Features (MVP)
- User authentication with Google OAuth
- Create, read, update, delete code snippets
- Tag-based organization and search
- Syntax highlighting for 100+ languages
- Comments and discussion on snippets
- User profiles and following

### Tech Stack
- **Frontend**: React + TypeScript + Tailwind CSS
- **Backend**: Node.js + Express + TypeScript
- **Database**: PostgreSQL
- **Auth**: Google OAuth (via Stytch/Auth0)
- **Deployment**: Docker + GitHub Actions + Heroku/AWS
- **Testing**: Jest + React Testing Library

## Team Structure

| Role | Developer | Primary Components |
|------|-----------|-------------------|
| Backend Lead | Developer A | Auth, Snippet API, Search, Comments |
| Frontend Lead | Developer B | UI Framework, Components, Forms |
| DevOps Lead | Developer C | Database, Infrastructure, Monitoring |

## Project Timeline

- **Weeks 1-2**: Foundation (Auth, DB, Deployment scaffolding)
- **Weeks 3-4**: Core MVP (Snippet CRUD, Basic UI)
- **Weeks 5-6**: Extended Features (Search, Profiles, Comments)
- **Weeks 7-8**: Polish, Testing, Bug Fixes
- **Target**: Deployable, tested, production-ready system by late November

## Getting Started

### Prerequisites
- Node.js 18+
- PostgreSQL 13+
- Docker & Docker Compose
- Git

### Local Development Setup

1. **Clone and setup**:
   ```bash
   git clone https://github.com/lawrence-matrix/cs1060-hw7.git
   cd cs1060-hw7
   ```

2. **Backend setup**:
   ```bash
   cd backend
   npm install
   cp .env.example .env.local
   # Edit .env.local with your database and OAuth credentials
   npx prisma migrate dev
   npm run dev
   ```

3. **Frontend setup**:
   ```bash
   cd frontend
   npm install
   cp .env.example .env.local
   npm start
   ```

4. **Database** (using Docker):
   ```bash
   docker-compose -f docker-compose.dev.yml up
   ```

### Environment Variables

**Backend (.env.local)**:
```
DATABASE_URL=postgresql://user:password@localhost:5432/codesnip
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret
JWT_SECRET=your_secret_key
NODE_ENV=development
```

**Frontend (.env.local)**:
```
REACT_APP_API_URL=http://localhost:3001
REACT_APP_GOOGLE_CLIENT_ID=your_client_id
```

## Architecture

For detailed architecture documentation, see [ARCHITECTURE.md](ARCHITECTURE.md).

### High-Level System Design
```
Browser → React Frontend → Express API → PostgreSQL Database
                ↓                ↓
           Google OAuth    Stytch/Auth0
```

### Component Dependencies
- Authentication (Comp 1) → blocks everything else
- Database (Comp 3) → blocks all API components
- Frontend Framework (Comp 5) → blocks all UI components
- Core API (Comp 4) + Core UI (Comp 6) → enables MVP deployment

## Project Management

### Linear Board
- 12 Feature stories (one per component)
- Estimates using linear scale (0-7)
- Blocking relationships for dependency management
- See [PROJECT_INDEX.md](PROJECT_INDEX.md) for board link

### Git Workflow
- **Feature branches**: `feature/comp-1-auth`, `feature/comp-4-snippet-api`
- **Commit messages**: Include Linear ticket ID (e.g., `CODESNIP-4: Implement snippet CRUD endpoints`)
- **Rebasing**: Keep history clean with `git rebase -i` before merge
- **Testing**: All commits must pass CI/CD pipeline

### Commit Strategy

Each developer will follow this pattern:
1. Create feature branch from main
2. Make frequent commits for experimentation
3. Before merge: squash/reorder commits with ticket IDs
4. Rebase on latest main
5. Create pull request or merge directly (depends on team preference)

## Code Organization

```
codesnip/
├── backend/
│   ├── src/
│   │   ├── auth/         # Comp 1, 2
│   │   ├── snippets/     # Comp 4, 8
│   │   ├── comments/     # Comp 10
│   │   ├── database/     # Comp 3
│   │   ├── middleware/
│   │   └── utils/
│   ├── tests/
│   ├── Dockerfile
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/   # Comp 5, 6, 7, 9
│   │   ├── pages/
│   │   ├── services/     # API client
│   │   ├── hooks/
│   │   └── styles/
│   ├── tests/
│   ├── Dockerfile
│   └── package.json
├── infra/
│   ├── docker-compose.yml
│   ├── .github/workflows/  # Comp 11
│   └── terraform/          # Optional: IaC
├── docs/
│   ├── ARCHITECTURE.md     # This repo
│   ├── PROJECT_INDEX.md
│   └── API.md
└── README.md               # This file
```

## Testing Strategy

### Backend Testing (Jest + Supertest)
- Unit tests for each API endpoint
- Authentication middleware tests
- Database query tests
- Error handling tests
- Target: >70% coverage

### Frontend Testing (React Testing Library)
- Component rendering tests
- User interaction tests
- Form validation tests
- State management tests
- Target: >60% coverage

### Integration Testing
- End-to-end flows (auth → create snippet → search)
- Database integration
- API contract testing

### Running Tests
```bash
# Backend
cd backend
npm test
npm run test:coverage

# Frontend
cd frontend
npm test
npm run test:coverage
```

## Deployment

### Development Deployment
```bash
docker-compose -f docker-compose.dev.yml up
# Runs on http://localhost:3000 (frontend) and :3001 (API)
```

### Production Deployment
- GitHub Actions auto-deploys on push to main
- Runs tests, builds containers, deploys to Heroku/AWS
- Database migrations run automatically
- See `.github/workflows/` for CI/CD setup

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) - System design, components, dependencies
- [PROJECT_INDEX.md](PROJECT_INDEX.md) - Schedule, team info, Linear board
- `backend/README.md` - Backend-specific setup and API docs
- `frontend/README.md` - Frontend-specific setup and component docs

## Submission Requirements

Per HW7 assignment:

1. **Architecture Diagram** (Google Drive link)
2. **Project Index** (with schedule, Linear board, component owners)
3. **Linear Board** (12 feature stories, estimates, dependencies)
4. **Implementation Commits**:
   - Developer A: Comp 4 (Snippet API) + Comp 8 (Search)
   - Developer B: Comp 5 (UI Framework) + Comp 6 (Snippet Display)
   - Developer C: Comp 3 (Database) + Comp 11 (DevOps)
5. **Bug Fixes**: 2 commits per developer with tests
6. **Tests**: Unit tests for all components

## Code Standards

- **TypeScript**: Strict mode enabled, no `any` types
- **Formatting**: Prettier with 2-space indents
- **Linting**: ESLint with airbnb config
- **Testing**: Jest with minimum 70% coverage
- **Commits**: Clear messages with ticket IDs
- **Code Review**: All PRs reviewed before merge

## Common Commands

```bash
# Backend development
cd backend
npm install
npm run dev           # Start with hot reload
npm test              # Run tests
npm run build         # TypeScript build
npm run lint          # Run ESLint

# Frontend development
cd frontend
npm install
npm start             # Start dev server
npm test              # Run tests
npm run build         # Production build

# Database
npx prisma studio    # Visual DB browser
npx prisma migrate dev --name "add_comments_table"
npx prisma db seed   # Load seed data

# Docker
docker-compose -f docker-compose.dev.yml up
docker-compose down
```

## Troubleshooting

**Port already in use**:
```bash
# Kill process on port 3000
lsof -ti:3000 | xargs kill -9
```

**Database connection error**:
- Check PostgreSQL is running: `docker-compose ps`
- Verify DATABASE_URL in .env.local
- Run migrations: `npx prisma migrate dev`

**Auth not working**:
- Verify Google OAuth credentials in .env files
- Check OAuth redirect URIs match deployment URL

**Tests failing**:
- Clear node_modules: `rm -rf node_modules && npm install`
- Reset test database: `npm run test:reset`

## Resources

- [React Documentation](https://react.dev)
- [Express.js Guide](https://expressjs.com)
- [Prisma ORM](https://www.prisma.io/docs)
- [PostgreSQL Docs](https://www.postgresql.org/docs)
- [GitHub Actions](https://docs.github.com/en/actions)
- [The Mythical Man-Month](https://en.wikipedia.org/wiki/The_Mythical_Man-Month)

## Questions?

Refer to:
1. [ARCHITECTURE.md](ARCHITECTURE.md) for system design questions
2. [PROJECT_INDEX.md](PROJECT_INDEX.md) for schedule and planning
3. Component-specific README in backend/, frontend/, infra/
4. Course materials and office hours

---

**Last Updated**: May 16, 2026  
**Team**: CodeSnip Team  
**Due**: October 27, 2026, 9 PM ET