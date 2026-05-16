# CS1060 HW7 Project Index

## Project Overview: CodeSnip - Collaborative Code Snippet Platform

A web application for developers to share, organize, comment on, and collaborate on code snippets with syntax highlighting, tagging, and community features.

## Team Information
- Team name: CodeSnip Team
- Team members:
  - Developer A (Backend Lead)
  - Developer B (Frontend Lead)
  - Developer C (DevOps/Database)

## Architecture Diagram
- Google Drive link: [To be created and shared](https://drive.google.com)
- Notes: Visual diagram in the top-level team Google Drive folder, shared with course staff.

## Schedule

### Milestone 1: Foundation & MVP (Due Nov 26)
**Goal**: Deployable "hello world" with basic snippet creation and viewing

**Phase 1 (Week 1-2): Infrastructure Setup**
- Deploy basic frontend and backend scaffolding (Developer A & B, ~12 hrs each)
- Set up PostgreSQL database and connection pooling (Developer C, ~8 hrs)
- Set up authentication with Google OAuth (Developer A, ~6 hrs)
- Initial deployment pipeline (Developer C, ~8 hrs)

**Phase 2 (Week 3-4): Core Features**
- Snippet create/read API and UI (Developer A & B, ~16 hrs each)
- Tagging and search backend (Developer A, ~12 hrs)
- Basic frontend for listing and viewing snippets (Developer B, ~14 hrs)
- Integration testing (All, ~6 hrs)

**Phase 3 (Week 5-6): Polish & Stabilize**
- Bug fixes and UX improvements
- Deploy to production
- Add basic unit tests (~10 hrs per person)

### Milestone 2: Extended Features (Nov 27 - Dec 10)
- Commenting system
- User profiles and following
- Advanced search and filtering
- Analytics dashboard

### Milestone 3: Final Polish (Dec 11 - Jan 10)
- Performance optimization
- Additional tests and bug fixes
- Code review and refactoring
- Final deployment

### Upcoming work in the next few weeks
1. Create architecture diagram in Google Drive
2. Set up Linear board with feature stories and estimates
3. Developer A: Begin backend scaffolding (Node.js + Express)
4. Developer B: Begin frontend scaffolding (React)
5. Developer C: Set up PostgreSQL and deployment infrastructure

## Linear Project
- Linear board: [To be created](https://linear.app)
- Estimates: Linear scale (0-7) with allow zero enabled
- Features: 12 Feature stories corresponding to architecture components
- Relationships: Create blocking/dependency links between stories

## Architecture & Ownership

### Component 1: Authentication Service (Developer A)
- Third-party OAuth provider (Google)
- Session token generation and validation
- User model in database
- ~8 hours

### Component 2: User Profile Management (Developer A)
- User profile CRUD endpoints
- User preferences storage
- ~6 hours

### Component 3: Database Schema & Migration (Developer C)
- Users, snippets, tags, comments tables
- Connection pooling
- ~8 hours

### Component 4: Snippet Management API (Developer A)
- Create, read, update, delete snippets
- Snippet metadata (created_at, updated_at, owner)
- ~16 hours

### Component 5: Frontend - Core UI Framework (Developer B)
- React app scaffolding
- Layout, navigation, routing
- ~10 hours

### Component 6: Frontend - Snippet Display (Developer B)
- Snippet card component
- Syntax highlighting (Highlight.js or Prism)
- ~12 hours

### Component 7: Frontend - Snippet Creation Form (Developer B)
- Code editor component
- Language selection
- Tag input
- ~10 hours

### Component 8: Tagging & Search Backend (Developer A)
- Tag CRUD
- Full-text search on snippet content and tags
- ~12 hours

### Component 9: Frontend - Search & Filter UI (Developer B)
- Search bar and autocomplete
- Tag filtering and display
- ~8 hours

### Component 10: Commenting System (Developer A)
- Comment CRUD endpoints
- Threading and nested replies
- ~14 hours

### Component 11: Deployment & DevOps (Developer C)
- CI/CD pipeline (GitHub Actions)
- Container setup (Docker)
- Heroku or AWS deployment
- Database backup and monitoring
- ~16 hours

### Component 12: Monitoring & Analytics (Developer C)
- Error logging (Sentry or similar)
- Basic usage analytics
- Performance monitoring
- ~6 hours

## Assignment-specific task plan

### Part 1: Architecture (10 points)
- ✓ Components defined above
- Ownership assigned to Developer A, B, or C
- Diagram to be created in Google Drive with numbered construction order

### Part 2: Planning & Scheduling (10 points)
- ✓ Rough schedule defined with phases and dependencies
- ✓ Component ordering (foundation first, parallelizable items identified)
- ✓ Estimated hours per component
- Code deliverable target: Nov 26 (Thanksgiving)

### Part 3: Linear Setup (10 points)
- Create 12 Feature stories (one per component above)
- Add estimates for each
- Link related stories with blocking relationships
- Create subtasks for larger components (>12 hours)

### Part 4: Software Engineering (30 points)
- **Developer A**: Implement Component 4 (Snippet API) + Component 8 (Search Backend)
- **Developer B**: Implement Component 5 (UI Framework) + Component 6 (Snippet Display)
- **Developer C**: Implement Component 3 (Database) + Component 11 (Deployment)
- Each: 2 commits with Linear ticket IDs, plus 2 bug fix commits with tests

### Part 5: Testing & Bug Fixing (10 points per person)
- Unit tests for implemented components
- Bug identification and fixes with tests

## Tech Stack
- **Frontend**: React, TypeScript, Tailwind CSS, Highlight.js
- **Backend**: Node.js, Express, TypeScript
- **Database**: PostgreSQL, Prisma ORM
- **Auth**: Google OAuth via Auth0 or Stytch
- **Deployment**: Docker, GitHub Actions, Heroku or AWS
- **Testing**: Jest, React Testing Library

## Notes
- The architecture diagram should reflect the complete system (all 12 components), not only the MVP
- Use generative AI for implementation and test creation
- Avoid custom auth; use Google OAuth + managed auth service
- Commit frequently; use feature branches for experimentation
- Linear ticket IDs should be included in all commits
- All work must be rebased on main before merging
