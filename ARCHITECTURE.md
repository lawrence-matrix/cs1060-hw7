# CodeSnip: Architecture Overview

## System Components and Interactions

### Architectural Diagram (Text Representation)

```
┌─────────────────────────────────────────────────────────────────┐
│                     CLIENT LAYER (Browser)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │  Frontend    │  │  Routing &   │  │  Search /    │           │
│  │  Components  │  │  Navigation  │  │  Filter UI   │           │
│  │  (Comp 5,6,7│  │  (Comp 5)    │  │  (Comp 9)    │           │
│  │   9)         │  └──────────────┘  └──────────────┘           │
│  └──────────────┘                                               │
│        ↓↑                                                         │
│   HTTP/HTTPS REST API                                           │
│        ↓↑                                                         │
├─────────────────────────────────────────────────────────────────┤
│                  APPLICATION LAYER (Node.js)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │  Auth API    │  │  Snippet API │  │  Comment API │           │
│  │  (Comp 1,2)  │  │  (Comp 4,8)  │  │  (Comp 10)   │           │
│  └──────────────┘  └──────────────┘  └──────────────┘           │
│        ↓↑                ↓↑                ↓↑                    │
│   Google OAuth        PostgreSQL         PostgreSQL             │
│        ↓↑                ↓↑                ↓↑                    │
├─────────────────────────────────────────────────────────────────┤
│                   DATA LAYER (PostgreSQL)                       │
│  ┌──────────────────────────────────────────────────────┐       │
│  │  Users Table  │ Snippets Table │ Tags Table │ Cmts Tbl│    │
│  │  (Comp 3)     │ (Comp 3)       │ (Comp 3)   │ (Comp3) │    │
│  └──────────────────────────────────────────────────────┘       │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                  INFRASTRUCTURE LAYER (DevOps)                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │   Docker     │  │ GitHub Actn  │  │  Monitoring  │           │
│  │  Containers  │  │  (CI/CD)     │  │  & Analytics │           │
│  │  (Comp 11)   │  │  (Comp 11)   │  │  (Comp 12)   │           │
│  └──────────────┘  └──────────────┘  └──────────────┘           │
│        ↓↑                                                         │
│   Heroku / AWS Deployment (Comp 11)                            │
└─────────────────────────────────────────────────────────────────┘
```

## Component Details

### Component 1: Authentication Service (Frontend + Backend)
**Owner**: Developer A  
**Priority**: 1 (Foundation)  
**Estimated Hours**: 8  
**Dependencies**: None (independent)

**Description**:
- Integrates Google OAuth via Stytch or Auth0
- Manages user login, logout, session tokens
- Validates JWT tokens on protected API routes
- Stores user session in browser cookies/localStorage

**Key Interfaces**:
- `POST /auth/login` → Initiates OAuth flow
- `POST /auth/logout` → Clears session
- `GET /auth/me` → Returns current user info
- `GET /auth/verify` → Validates token

**Testing**: 
- Mock OAuth responses
- Test token validation
- Test session persistence

---

### Component 2: User Profile Management
**Owner**: Developer A  
**Priority**: 3  
**Estimated Hours**: 6  
**Dependencies**: Component 1 (Authentication)

**Description**:
- User profile CRUD endpoints
- Display and edit user bio, avatar, preferences
- Track user creation date and activity

**Key Interfaces**:
- `GET /users/:id` → Fetch user profile
- `PUT /users/:id` → Update user profile
- `GET /users/:id/snippets` → List user's snippets

---

### Component 3: Database Schema & Migrations
**Owner**: Developer C  
**Priority**: 2 (Foundation)  
**Estimated Hours**: 8  
**Dependencies**: None (independent)

**Description**:
- PostgreSQL schema for users, snippets, tags, comments
- Prisma ORM setup and migrations
- Connection pooling configuration
- Indexes for search performance

**Tables**:
- `users` (id, email, name, avatar_url, created_at)
- `snippets` (id, title, code, language, owner_id, created_at, updated_at)
- `tags` (id, name)
- `snippet_tags` (snippet_id, tag_id)
- `comments` (id, content, author_id, snippet_id, created_at)

---

### Component 4: Snippet Management API
**Owner**: Developer A  
**Priority**: 4  
**Estimated Hours**: 16  
**Dependencies**: Component 1, 3

**Description**:
- RESTful API for snippet CRUD operations
- Authorization checks (only owners can edit/delete)
- Metadata tracking (timestamps, view count)

**Key Endpoints**:
- `GET /snippets` → List all snippets (paginated)
- `POST /snippets` → Create new snippet
- `GET /snippets/:id` → Get snippet details
- `PUT /snippets/:id` → Update snippet
- `DELETE /snippets/:id` → Delete snippet

---

### Component 5: Frontend - Core UI Framework
**Owner**: Developer B  
**Priority**: 5  
**Estimated Hours**: 10  
**Dependencies**: Component 1 (for auth context)

**Description**:
- React + TypeScript project scaffolding
- Layout component (header, sidebar, main content)
- Routing setup with React Router
- Global state management (Context or Redux)
- Tailwind CSS styling

**Key Pages**:
- Login page
- Dashboard (list of snippets)
- Snippet detail page
- Create/edit snippet page
- User profile page

---

### Component 6: Frontend - Snippet Display Component
**Owner**: Developer B  
**Priority**: 6  
**Estimated Hours**: 12  
**Dependencies**: Component 5, 4

**Description**:
- Snippet card component with syntax highlighting
- Code display with line numbers
- Language badge, tags display
- Metadata (author, creation date, view count)

**Key Libraries**:
- Highlight.js for syntax highlighting
- Date formatting utilities

---

### Component 7: Frontend - Snippet Creation Form
**Owner**: Developer B  
**Priority**: 7  
**Estimated Hours**: 10  
**Dependencies**: Component 5, 4

**Description**:
- Code editor component (Monaco Editor or CodeMirror)
- Language dropdown selector
- Title and description fields
- Tag input with autocomplete
- Form validation

---

### Component 8: Tagging & Search Backend
**Owner**: Developer A  
**Priority**: 8  
**Estimated Hours**: 12  
**Dependencies**: Component 3, 4

**Description**:
- Full-text search on snippet content and titles
- Tag-based filtering
- Search result ranking and pagination

**Key Endpoints**:
- `GET /snippets/search?q=keyword` → Search snippets
- `GET /tags` → List all tags
- `GET /snippets?tags=python,django` → Filter by tags

---

### Component 9: Frontend - Search & Filter UI
**Owner**: Developer B  
**Priority**: 9  
**Estimated Hours**: 8  
**Dependencies**: Component 5, 8

**Description**:
- Search bar with autocomplete suggestions
- Filter chips for language and tags
- Sort options (newest, most viewed, trending)
- Results display with pagination

---

### Component 10: Commenting System
**Owner**: Developer A  
**Priority**: 10  
**Estimated Hours**: 14  
**Dependencies**: Component 1, 3, 4

**Description**:
- Add comments to snippets
- Nested/threaded replies
- Comment CRUD operations
- Authorization (only comment authors can delete)

**Key Endpoints**:
- `GET /snippets/:id/comments` → List comments
- `POST /snippets/:id/comments` → Add comment
- `DELETE /comments/:id` → Delete comment

---

### Component 11: Deployment & DevOps
**Owner**: Developer C  
**Priority**: 11 (Deploy after components 1-10)  
**Estimated Hours**: 16  
**Dependencies**: All other components

**Description**:
- Docker containerization for frontend and backend
- GitHub Actions CI/CD pipeline
- Automated testing on every push
- Deployment to Heroku or AWS
- Environment variable management
- Database migrations on deploy

**Key Tasks**:
- Create Dockerfile for backend
- Create Dockerfile for frontend
- Set up GitHub Actions workflows
- Configure deployment target
- Set up secrets management

---

### Component 12: Monitoring & Analytics
**Owner**: Developer C  
**Priority**: 12  
**Estimated Hours**: 6  
**Dependencies**: Component 11

**Description**:
- Error logging and alerting (Sentry)
- Basic usage metrics dashboard
- Performance monitoring
- Uptime monitoring

---

## Construction Order Summary

**Phase 1 (Weeks 1-2): Foundation**
1. ✓ Component 3: Database schema (Dev C)
2. ✓ Component 1: Authentication (Dev A)
3. ✓ Component 11: Deployment scaffolding (Dev C)

**Phase 2 (Weeks 3-4): Core API & UI**
4. ✓ Component 4: Snippet API (Dev A)
5. ✓ Component 5: Frontend framework (Dev B)
6. ✓ Component 6: Snippet display (Dev B - in parallel with 4)
7. ✓ Component 7: Snippet creation (Dev B - after 5)

**Phase 3 (Weeks 5-6): Extended Features**
8. ✓ Component 8: Search backend (Dev A)
9. ✓ Component 9: Search UI (Dev B)
10. ✓ Component 2: User profiles (Dev A)
11. ✓ Component 10: Comments (Dev A)

**Phase 4 (Weeks 7+): Polish**
12. ✓ Component 12: Monitoring (Dev C)
13. Full deployment and testing

## Dependencies Matrix

| Component | Depends On | Depends On (Ctd) |
|-----------|-----------|-------------------|
| 1. Auth   | None      |                   |
| 2. Profile| 1         |                   |
| 3. DB     | None      |                   |
| 4. Snippet API | 1, 3 |                   |
| 5. Frontend Framework | 1 |               |
| 6. Snippet Display | 4, 5 |               |
| 7. Snippet Form | 4, 5 |                 |
| 8. Search | 3, 4      |                   |
| 9. Search UI | 5, 8    |                   |
| 10. Comments | 1, 3, 4 |                 |
| 11. DevOps | All (4-10) | for deployment |
| 12. Monitor | 11       |                   |

## Tech Stack

**Frontend**:
- React 18+
- TypeScript
- React Router v6
- Tailwind CSS
- Axios or Fetch API
- Highlight.js
- React Query or SWR

**Backend**:
- Node.js 18+
- Express.js
- TypeScript
- Prisma ORM
- PostgreSQL
- JWT / Stytch auth

**DevOps**:
- Docker & Docker Compose
- GitHub Actions
- PostgreSQL (managed or self-hosted)
- Heroku or AWS (EC2 or ECS)

**Testing**:
- Jest
- React Testing Library
- Supertest (for API)

## Key Design Principles

1. **Layered Architecture**: Clear separation between presentation, application, and data layers
2. **API-First**: Backend exposes RESTful APIs consumed by frontend
3. **Modular Components**: Each feature is independent and can be tested in isolation
4. **Managed Auth**: Uses third-party OAuth (no custom password handling)
5. **CI/CD Pipeline**: Automated testing and deployment on every push
6. **Scalability**: Connection pooling, indexed queries, pagination for large datasets

## Risk Mitigation

- **Search Performance**: Add database indexes on frequently queried columns
- **Authentication Complexity**: Use managed auth service (Stytch/Auth0) to reduce risk
- **Deployment Issues**: Start with simple container setup, iterate on complexity
- **Scope Creep**: Prioritize components; features after Phase 2 are stretch goals

## Notes for Linear Setup

Create 12 Feature stories corresponding to components 1-12. For components with high estimates (>10 hours), break into subtasks:
- Component 4 → 3 subtasks (API endpoints, auth checks, error handling)
- Component 11 → 4 subtasks (Docker, GitHub Actions, Heroku setup, secrets)
