# Quick Start Guide: CodeSnip HW7 Project

Welcome to the CodeSnip project! This guide helps you get started with HW7.

## What You Have

A fully-scaffolded CS1060 HW7 project for building a **code snippet sharing and collaboration platform**.

### Project Structure

```
codesnip-hw7/
├── README.md                    ← Start here for overview
├── ARCHITECTURE.md              ← 12 components, ownership, dependencies
├── PROJECT_INDEX.md             ← Schedule, team info, milestones
├── LINEAR_SETUP_GUIDE.md        ← How to set up Linear board
├── GIT_WORKFLOW.md              ← Git branching and commit strategy
├── HW7_CHECKLIST.md             ← Submission checklist
├── backend/                     ← Node.js + Express + TypeScript
│   ├── README.md               ← Backend-specific setup
│   ├── .env.example            ← Copy to .env.local
│   ├── src/
│   │   ├── auth/               ← Authentication (CODESNIP-1,2)
│   │   ├── snippets/           ← Snippet API (CODESNIP-4,8)
│   │   ├── comments/           ← Comments (CODESNIP-10)
│   │   ├── database/           ← DB setup (CODESNIP-3)
│   │   ├── middleware/
│   │   └── utils/
│   └── tests/
├── frontend/                    ← React + TypeScript + Tailwind
│   ├── README.md               ← Frontend-specific setup
│   ├── .env.example            ← Copy to .env.local
│   ├── src/
│   │   ├── components/         ← UI components (CODESNIP-5,6,7,9)
│   │   ├── pages/              ← Page routes
│   │   ├── services/           ← API client
│   │   ├── hooks/              ← Custom React hooks
│   │   └── styles/
│   └── tests/
└── infra/                       ← DevOps & Deployment (CODESNIP-11,12)
    ├── README.md               ← Infrastructure setup
    ├── docker-compose.dev.yml  ← Local development
    ├── backend.Dockerfile      ← Backend container
    ├── frontend.Dockerfile     ← Frontend container
    └── nginx.conf              ← Frontend web server config
```

## Next Steps (Do This First)

### 1. Read the Key Documents (30 minutes)

1. [README.md](README.md) - Project overview and tech stack
2. [ARCHITECTURE.md](ARCHITECTURE.md) - System design and components
3. [PROJECT_INDEX.md](PROJECT_INDEX.md) - Team schedule and milestones

### 2. Set Up Team & Assignments (1 hour)

- [ ] Assign three developers:
  - Developer A: Backend (Auth, Snippets, Search, Comments)
  - Developer B: Frontend (UI, Components, Forms)
  - Developer C: DevOps (Database, Infrastructure, Monitoring)
- [ ] Update team member names in PROJECT_INDEX.md
- [ ] Share repository with all team members

### 3. Create Google Drive Folder (15 minutes)

- [ ] Create folder: "CodeSnip - [Team Name]"
- [ ] Share with team and course staff (read access)
- [ ] Update link in PROJECT_INDEX.md

### 4. Set Up Linear Board (1 hour)

Follow [LINEAR_SETUP_GUIDE.md](LINEAR_SETUP_GUIDE.md):

- [ ] Create Linear workspace
- [ ] Enable estimates (linear scale: 0-7, allow zero)
- [ ] Create 12 Feature stories (copy from guide)
- [ ] Set up dependencies between stories
- [ ] Update link in PROJECT_INDEX.md

### 5. Create Architecture Diagram (1-2 hours)

Using Lucidchart, Draw.io, Miro, or similar:

- [ ] Draw 12 components as boxes
- [ ] Connect with dependencies
- [ ] Number in construction order
- [ ] Label owners
- [ ] Upload to Google Drive
- [ ] Update link in PROJECT_INDEX.md

### 6. Understand Git Workflow (30 minutes)

Read [GIT_WORKFLOW.md](GIT_WORKFLOW.md) to understand:

- Feature branch naming: `feature/codesnip-X-description`
- Commit format: `CODESNIP-X: Description`
- Rebase before merge strategy
- How to handle conflicts

## Development Timeline

### Phase 1: Foundation (Weeks 1-2)
**Goal**: Deployable "hello world" with basic features

Priority order:
1. CODESNIP-3: Database schema (Dev C) ← Start here
2. CODESNIP-1: Authentication (Dev A) ← Blocks most others
3. CODESNIP-11: Deployment (Dev C) ← Enable CI/CD
4. CODESNIP-5: Frontend framework (Dev B)

### Phase 2: MVP Core (Weeks 3-4)
**Goal**: Create, read, view, search snippets

Priority order:
1. CODESNIP-4: Snippet API (Dev A)
2. CODESNIP-6: Display component (Dev B)
3. CODESNIP-7: Creation form (Dev B)
4. CODESNIP-8: Search backend (Dev A)

### Phase 3: Extended Features (Weeks 5-6)
1. CODESNIP-9: Search UI (Dev B)
2. CODESNIP-2: User profiles (Dev A)
3. CODESNIP-10: Comments (Dev A)
4. CODESNIP-12: Monitoring (Dev C)

### Phase 4: Testing & Polish (Weeks 7+)
- Write tests for all components
- Find and fix bugs
- Performance optimization
- Final polishing

## Local Setup (Skip if Not Starting Dev)

```bash
# Clone repo (already done if you're reading this)
cd /workspaces/cs1060-hw7

# Option A: Use Docker (recommended)
docker-compose -f infra/docker-compose.dev.yml up
# Services at:
#   Frontend: http://localhost:3000
#   Backend: http://localhost:3001
#   Database: localhost:5432

# Option B: Manual setup
# Backend
cd backend
cp .env.example .env.local
npm install
npm run dev  # Runs on :3001

# Frontend (new terminal)
cd frontend
cp .env.example .env.local
npm install
npm start   # Runs on :3000
```

## Key Decisions to Make

### 1. Authentication Provider
Choose one (don't build custom auth):
- [ ] **Stytch** - Modern, free tier good for teams (recommended)
- [ ] **Auth0** - Feature-rich, free tier available
- [ ] **Firebase** - Simple, but vendor lock-in

Register OAuth app now; you'll need credentials.

### 2. Deployment Platform
Choose one:
- [ ] **Heroku** - Easiest for beginners, free tier deprecated (costs ~$50/mo)
- [ ] **AWS** - Most flexible, free tier available for first year
- [ ] **DigitalOcean** - Good middle ground (~$25-100/mo)

### 3. Database Hosting
- [ ] **Local PostgreSQL** for dev (docker-compose handles this)
- [ ] **Heroku PostgreSQL** for production (if using Heroku)
- [ ] **AWS RDS** for production (if using AWS)

### 4. Error Tracking (Optional but recommended)
- [ ] **Sentry** - Best for both frontend and backend
- [ ] **DataDog** - More comprehensive monitoring

## HW7 Submission Requirements

When ready to submit (Oct 27, 9 PM ET), you'll need:

1. **Architecture Diagram** (Google Drive link)
2. **Project Index** (this repo)
3. **Linear Board** (with 12 stories, estimates, dependencies)
4. **Two Implementation Commits** (one per developer choice)
5. **Two Bug Fix Commits** (one per developer choice)
6. **Tests** (at least 5 per person per component)

See [HW7_CHECKLIST.md](HW7_CHECKLIST.md) for detailed submission checklist.

## Team Communication

### GitHub Issues & Discussion
- Use Linear for story/ticket tracking
- Use GitHub Issues for bugs/discussions
- Update Linear status regularly

### Commit Strategy
- **Frequent commits**: Multiple per day during development
- **Clear messages**: Include CODESNIP-X ticket ID
- **Feature branches**: One branch per story
- **Rebase before merge**: Keep history clean

### Blocking & Dependencies
If you're waiting on another component:
1. Post in team chat
2. Create stub issue in Linear
3. Mark your story as "blocked"
4. Keep working on tests/design while waiting

## Common Commands

```bash
# Git
git checkout -b feature/codesnip-4-snippet-api
git add .
git commit -m "CODESNIP-4: Implement GET /snippets endpoint"
git push origin feature/codesnip-4-snippet-api
git pull --rebase origin main
git rebase -i main  # Clean up history
git checkout main
git merge --no-ff feature/codesnip-4-snippet-api

# Backend
cd backend
npm install
npm run dev          # Start with hot reload
npm test             # Run tests
npm run lint         # Check code style
npm run build        # TypeScript compile

# Frontend
cd frontend
npm install
npm start            # Start dev server
npm test             # Run tests
npm run build        # Production build

# Docker
docker-compose -f infra/docker-compose.dev.yml up
docker-compose -f infra/docker-compose.dev.yml down
docker-compose -f infra/docker-compose.dev.yml logs -f backend
```

## Troubleshooting

### Problem: "Port already in use"
```bash
# Kill process on port
lsof -ti:3000 | xargs kill -9
lsof -ti:3001 | xargs kill -9
```

### Problem: "Database connection error"
```bash
# Check PostgreSQL running
docker-compose ps
# Verify DATABASE_URL in .env.local
echo $DATABASE_URL
```

### Problem: "Git rebase conflict"
1. Open conflicted file
2. Resolve (look for <<<<<<< markers)
3. `git add .`
4. `git rebase --continue`

### Problem: "Tests failing"
```bash
rm -rf node_modules
npm install
npm test
```

## Resources

- [Atlassian Git Branching Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
- [Express.js Docs](https://expressjs.com/)
- [React Docs](https://react.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [Docker Documentation](https://docs.docker.com/)

## Questions?

1. Check the READMEs in each folder (backend/, frontend/, infra/)
2. See GIT_WORKFLOW.md for git questions
3. See LINEAR_SETUP_GUIDE.md for project management
4. Ask course staff in office hours

---

## You're Ready!

You now have a complete project scaffold, clear architecture, scheduled timeline, and a submission checklist. 

**Next action**: Update team names in PROJECT_INDEX.md and start working on the architecture diagram.

Good luck! 🚀

---

**Scaffolding created**: May 16, 2026  
**For**: CS1060 HW7  
**Team**: CodeSnip  
**Due**: October 27, 2026, 9:00 PM ET
