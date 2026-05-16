# Linear Board Setup Guide

This guide explains how to configure the Linear project board for CodeSnip with proper estimates, relationships, and tracking.

## Initial Setup

1. **Create a new Linear workspace** (or use existing CS1060 workspace)
2. **Enable Estimates**:
   - Go to Settings → Estimates
   - Select "Linear" scale
   - Enable "Allow zero"
   - Save (scale: 0, 1, 2, 3, 5, 7)

3. **Create Teams/Projects**:
   - Project: "CodeSnip"
   - Team: "CodeSnip Team"

## Feature Stories to Create

Create 12 Feature stories corresponding to the 12 components in ARCHITECTURE.md:

### Component 1: Authentication Service (8 hours)
- **Title**: CODESNIP-1: Implement Google OAuth authentication
- **Description**: Set up Google OAuth with Stytch/Auth0, JWT tokens, session management
- **Owner**: Developer A
- **Estimate**: 5 (5 hours)
- **Dependencies**: None (blocks all others)
- **Subtasks**:
  - Set up OAuth provider configuration
  - Implement token generation and validation
  - Add authentication middleware

### Component 2: User Profile Management (6 hours)
- **Title**: CODESNIP-2: User profile CRUD and preferences
- **Description**: User profile endpoints, bio, avatar, preferences storage
- **Owner**: Developer A
- **Estimate**: 3 (3 hours)
- **Blocked by**: CODESNIP-1

### Component 3: Database Schema & Migrations (8 hours)
- **Title**: CODESNIP-3: Set up PostgreSQL schema and Prisma ORM
- **Description**: Users, snippets, tags, comments tables with indexes; connection pooling
- **Owner**: Developer C
- **Estimate**: 5 (5 hours)
- **Dependencies**: None (blocks API development)

### Component 4: Snippet Management API (16 hours)
- **Title**: CODESNIP-4: Implement snippet CRUD API endpoints
- **Description**: Create/read/update/delete snippets with authorization checks
- **Owner**: Developer A
- **Estimate**: 7 (7 hours)
- **Blocked by**: CODESNIP-1, CODESNIP-3
- **Subtasks**:
  - POST /snippets - Create snippet
  - GET /snippets - List with pagination
  - GET /snippets/:id - Get detail
  - PUT /snippets/:id - Update
  - DELETE /snippets/:id - Delete

### Component 5: Frontend Core UI Framework (10 hours)
- **Title**: CODESNIP-5: React app scaffolding with routing and layout
- **Description**: React + TypeScript setup, routing, global layout, state management
- **Owner**: Developer B
- **Estimate**: 5 (5 hours)
- **Blocked by**: CODESNIP-1 (for auth context)

### Component 6: Snippet Display Component (12 hours)
- **Title**: CODESNIP-6: Build snippet card with syntax highlighting
- **Description**: Render snippets with Highlight.js, line numbers, metadata
- **Owner**: Developer B
- **Estimate**: 7 (7 hours)
- **Blocked by**: CODESNIP-5, CODESNIP-4

### Component 7: Snippet Creation Form (10 hours)
- **Title**: CODESNIP-7: Build code editor form for creating snippets
- **Description**: Code editor, language selector, tag input, form validation
- **Owner**: Developer B
- **Estimate**: 5 (5 hours)
- **Blocked by**: CODESNIP-5, CODESNIP-4

### Component 8: Tagging & Search Backend (12 hours)
- **Title**: CODESNIP-8: Implement full-text search and tag filtering
- **Description**: Search API, tag management, ranking, pagination
- **Owner**: Developer A
- **Estimate**: 7 (7 hours)
- **Blocked by**: CODESNIP-3, CODESNIP-4
- **Subtasks**:
  - Full-text search endpoint
  - Tag CRUD endpoints
  - Filter by tags

### Component 9: Search & Filter UI (8 hours)
- **Title**: CODESNIP-9: Build search bar and filter interface
- **Description**: Search input with autocomplete, tag filters, sort options
- **Owner**: Developer B
- **Estimate**: 5 (5 hours)
- **Blocked by**: CODESNIP-5, CODESNIP-8

### Component 10: Commenting System (14 hours)
- **Title**: CODESNIP-10: Implement snippet comments and threading
- **Description**: Comment CRUD, nested replies, authorization, display in UI
- **Owner**: Developer A
- **Estimate**: 7 (7 hours)
- **Blocked by**: CODESNIP-1, CODESNIP-3, CODESNIP-4

### Component 11: Deployment & DevOps (16 hours)
- **Title**: CODESNIP-11: Docker, CI/CD, and production deployment
- **Description**: Dockerfiles, GitHub Actions workflows, Heroku/AWS setup
- **Owner**: Developer C
- **Estimate**: 7 (7 hours)
- **Blocked by**: All implementation components (4-10)
- **Subtasks**:
  - Docker setup (frontend, backend, database)
  - GitHub Actions CI/CD pipeline
  - Heroku/AWS deployment configuration
  - Secrets and environment management

### Component 12: Monitoring & Analytics (6 hours)
- **Title**: CODESNIP-12: Error logging and usage analytics
- **Description**: Sentry integration, basic metrics, uptime monitoring
- **Owner**: Developer C
- **Estimate**: 3 (3 hours)
- **Blocked by**: CODESNIP-11

## Setting Up Relationships

After creating all stories, add relationships:

### Blocking Relationships
In Linear, use "relates to" or create explicit blocking:
- CODESNIP-1 blocks: 2, 4, 5, 10
- CODESNIP-3 blocks: 4, 8, 10, 11
- CODESNIP-4 blocks: 6, 7, 8, 10, 11
- CODESNIP-5 blocks: 6, 7, 9
- CODESNIP-8 blocks: 9
- CODESNIP-10 through CODESNIP-12 use blocking relationships

### Dependency Notes
Add in story description:
```
## Dependencies
- Blocks: CODESNIP-X, CODESNIP-Y
- Blocked by: CODESNIP-A, CODESNIP-B

## Implementation Order
1. Do this first (foundation)
2. Then this (depends on foundation)
3. Finally this (parallel with others if possible)
```

## Workflow: From Story to Commit

### Process for Each Developer

1. **Pick a story** from Linear backlog (sorted by dependency)
2. **Assign to self** and move to "In Progress"
3. **Create branch** with story ID: `git checkout -b feature/codesnip-4-snippet-api`
4. **Implement** with frequent commits: `git commit -m "CODESNIP-4: Add GET /snippets endpoint"`
5. **Add tests** and update story with code links
6. **Ready for merge?** Run final rebase and update Linear status to "In Review"
7. **After merge**: Update Linear status to "Done"
8. **Commit message format**: Always include `CODESNIP-X:` prefix

### Example Commit Messages
```
CODESNIP-4: Add snippet creation endpoint with validation
CODESNIP-4: Add authorization checks to snippet update
CODESNIP-8: Implement full-text search on snippet content
CODESNIP-11: Create GitHub Actions deployment workflow
```

## Linear Board Status Flow

- **Backlog**: Not yet started
- **Todo**: Ready to start, dependencies met
- **In Progress**: Currently working
- **In Review**: Ready for code review, awaiting merge
- **Done**: Merged to main branch

## Milestone Tracking

Create milestones in Linear:
- **MVP Foundation** (due Nov 15): Components 1, 3, 5
- **MVP Complete** (due Nov 26): Components 1, 3, 4, 5, 6, 7, 11
- **Extended Features** (due Dec 10): All 12 components
- **Final Release** (due Jan 10): Polish, tests, documentation

## Best Practices

1. **Update story regularly**: Add notes on progress, blockers, decisions
2. **Link related stories**: Use "relates to" for components that work together
3. **Break large stories**: Stories >10 hours should have subtasks
4. **Estimate conservatively**: Add buffer for unknowns
5. **Track time**: Use Linear's time tracking if available
6. **Communicate blockers**: Update status immediately if waiting on another team member

## Linear Features to Use

- **Estimates**: All stories should have estimates
- **Assignees**: Assign to relevant developer
- **Labels**: Use for story type (frontend, backend, devops, testing)
- **Cycles/Sprints**: Group by phase (foundation, core, extended)
- **Filters**: Filter by assignee, estimate, blocked status

## Example Filters/Views

- **My Tasks**: Assigned to me, not done
- **Blocked Tasks**: Blocked by other stories (prioritize these)
- **Ready to Start**: Dependencies met, in backlog
- **By Phase**: Filter by component group
- **Overestimated**: Completed in <50% of estimate (refine future estimates)

## Troubleshooting

**Story marked "Done" but work not merged?**
- Don't mark Done until code is on main branch
- Use "In Review" status while awaiting merge

**Can't start a story?**
- Check blocked by relationships
- Ask responsible developer for ETA on blocking work

**Estimate changed?**
- Update with explanation in story notes
- Helps calibrate future estimates

**Merge conflicts when rebasing?**
- Post in team chat for help
- Don't force push without team sync

---

For more Linear features and workflows, see: https://linear.app/docs
