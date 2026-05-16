# HW7 Submission Checklist

Complete this checklist to ensure all HW7 components are ready for submission.

## Part 1: Architecture (10 points)

- [ ] Define 12 system components with clear names and descriptions
- [ ] Assign owner to each component (Developer A, B, or C)
- [ ] Document component dependencies and blocking relationships
- [ ] Create visual architecture diagram (Lucidchart, Draw.io, or similar)
- [ ] Place diagram in Google Drive (top-level team folder)
- [ ] Share Google Drive folder with course staff (read access)
- [ ] Add link to diagram in PROJECT_INDEX.md
- [ ] Number components in construction order (1-12)

### Diagram Checklist
- [ ] Shows all 12 components as boxes
- [ ] Shows interfaces as labeled dots/circles
- [ ] Shows interactions as labeled arrows
- [ ] Includes owner labels on components
- [ ] Includes numbered construction order
- [ ] Includes third-party services (Google OAuth, etc.)
- [ ] Clear legend if using colors/styles

## Part 2: Planning & Scheduling (10 points)

- [ ] Defined rough construction order (MVP first, then extensions)
- [ ] Identified foundation components that block others
- [ ] Created schedule with phases:
  - [ ] Phase 1: Foundation (Auth, DB, Deployment) - Weeks 1-2
  - [ ] Phase 2: MVP Core (Snippet CRUD, Basic UI) - Weeks 3-4
  - [ ] Phase 3: Features (Search, Comments, Profiles) - Weeks 5-6
  - [ ] Phase 4: Testing & Polish - Weeks 7+
- [ ] Assigned component owners to team members
- [ ] Noted estimated hours per component
- [ ] Identified critical path (long-pole items)
- [ ] Plan to have MVP code by Nov 26 (Thanksgiving)
- [ ] Added Schedule section to PROJECT_INDEX.md

### Planning Checklist
- [ ] Decision: Which component is implemented first? (should be foundation)
- [ ] Decision: Auth provider chosen (Stytch, Auth0, or similar - NOT custom)
- [ ] Decision: Database is PostgreSQL (not Firebase, not SQLite)
- [ ] Decision: Tech stack finalized (backend framework, frontend framework)
- [ ] Decision: Deployment platform identified (Heroku, AWS, DigitalOcean)

## Part 3: Linear Board Setup (10 points)

- [ ] Created Linear workspace/project
- [ ] Enabled estimates with "Linear" scale (0-7) and "allow zero"
- [ ] Created 12 Feature stories (one per component):
  - [ ] CODESNIP-1: Authentication Service (8 hrs, Owner: Dev A)
  - [ ] CODESNIP-2: User Profile Management (6 hrs, Owner: Dev A)
  - [ ] CODESNIP-3: Database Schema (8 hrs, Owner: Dev C)
  - [ ] CODESNIP-4: Snippet CRUD API (16 hrs, Owner: Dev A)
  - [ ] CODESNIP-5: Frontend Framework (10 hrs, Owner: Dev B)
  - [ ] CODESNIP-6: Snippet Display (12 hrs, Owner: Dev B)
  - [ ] CODESNIP-7: Snippet Creation Form (10 hrs, Owner: Dev B)
  - [ ] CODESNIP-8: Search Backend (12 hrs, Owner: Dev A)
  - [ ] CODESNIP-9: Search UI (8 hrs, Owner: Dev B)
  - [ ] CODESNIP-10: Comments System (14 hrs, Owner: Dev A)
  - [ ] CODESNIP-11: Deployment & DevOps (16 hrs, Owner: Dev C)
  - [ ] CODESNIP-12: Monitoring & Analytics (6 hrs, Owner: Dev C)
- [ ] Each story includes:
  - [ ] Clear title and description
  - [ ] Estimated hours
  - [ ] Assigned owner
  - [ ] List of dependencies/blocking relationships
- [ ] Created subtasks for stories >12 hours
- [ ] Set up blocking relationships between stories
- [ ] Added link to Linear board in PROJECT_INDEX.md

### Linear Workflow
- [ ] Team understands: Backlog → Todo → In Progress → In Review → Done
- [ ] Team understands: Each commit should reference a Linear ticket ID
- [ ] Team knows how to update Linear as work progresses

## Part 4: Implementation - First Developer Component (10 points)

**Developer A: Component 4 (Snippet CRUD API)**

- [ ] Created feature branch: `feature/codesnip-4-snippet-api`
- [ ] Linear ticket CODESNIP-4 created with full description
- [ ] Implemented core endpoints:
  - [ ] `POST /snippets` - Create snippet
  - [ ] `GET /snippets` - List snippets
  - [ ] `GET /snippets/:id` - Get snippet
  - [ ] `PUT /snippets/:id` - Update snippet
  - [ ] `DELETE /snippets/:id` - Delete snippet
- [ ] Added authorization checks (only owner can edit/delete)
- [ ] Added input validation
- [ ] Frequent commits with message format: `CODESNIP-4: Description`
- [ ] Rebased on latest main: `git rebase origin/main`
- [ ] Final commit squashed/organized (optional: use `git rebase -i`)
- [ ] Final commit includes ticket ID: `CODESNIP-4: Implement snippet CRUD API endpoints`
- [ ] Merged to main: `git merge --no-ff feature/codesnip-4-snippet-api`
- [ ] Code passes linting and any existing tests
- [ ] Screenshots of working code added to Linear ticket

### Implementation Checklist
- [ ] Code is properly typed (TypeScript)
- [ ] Error handling is in place
- [ ] Logs important events
- [ ] Ready for teammates to build on top of it

## Part 4: Implementation - Second Developer Component (10 points)

**Developer A: Component 8 (Search Backend)**

- [ ] Created feature branch: `feature/codesnip-8-search`
- [ ] Linear ticket CODESNIP-8 created with full description
- [ ] Implemented:
  - [ ] Full-text search on snippet content and titles
  - [ ] Tag-based filtering
  - [ ] `GET /snippets/search?q=keyword` endpoint
  - [ ] `GET /tags` endpoint
  - [ ] `GET /snippets?tags=python,django` endpoint
- [ ] Frequent commits with ticket ID
- [ ] Rebased on latest main
- [ ] Final commit includes `CODESNIP-8:` prefix
- [ ] Merged to main after rebasing
- [ ] Depends on CODESNIP-3 (DB) and CODESNIP-4 (Snippet API)

**Developer B: Components 5 & 6**
**Developer C: Components 3 & 11**

## Part 5: Testing & Bug Fixes - First Bug (5 points)

- [ ] Ran application with all merged code
- [ ] Found real bug (logic, UX, performance, or other defect)
- [ ] Created Linear bug issue: `CODESNIP-4: Bug - [description]`
- [ ] Fixed bug in code
- [ ] Added test case to unit test suite
- [ ] Committed bug fix: `git commit -m "CODESNIP-4-BUG: Fix [bug description]"`
- [ ] Merged to main
- [ ] Screenshot of fix added to Linear ticket

### Bug Categories
- [ ] Logic bug (incorrect calculation, wrong condition)
- [ ] UX bug (UI not responding, confusing flow)
- [ ] Performance bug (slow query, memory leak)
- [ ] Edge case (null check, boundary condition)

## Part 5: Testing & Bug Fixes - Second Bug (5 points)

- [ ] Found second bug (same or different component)
- [ ] Created Linear bug issue
- [ ] Fixed bug with test coverage
- [ ] Committed: `git commit -m "CODESNIP-X-BUG: Fix [description]"`
- [ ] Merged to main

## Testing Infrastructure (Part of Individual Component Scores)

Each developer completes this for their components:

- [ ] Unit tests written (Jest for backend, React Testing Library for frontend)
- [ ] Tests follow test plan from Linear ticket
- [ ] Test coverage >60% for components
- [ ] Tests can be run with `npm test`
- [ ] All tests pass before merge
- [ ] Bug fixes include test cases
- [ ] CI/CD runs tests on every push (GitHub Actions)

### Test Files Location
- Backend: `backend/tests/`
- Frontend: `frontend/tests/`

### Test Requirements
- [ ] Happy path tests (normal usage)
- [ ] Error case tests (invalid input, auth failures)
- [ ] Edge cases (null, empty array, boundary values)
- [ ] Integration tests (multiple components working together)

## Final Submission (HW7 Canvas)

When ready to submit, prepare 7-line text entry:

```
1. URL of your Project Index
   https://github.com/lawrence-matrix/cs1060-hw7/blob/main/PROJECT_INDEX.md

2. URL of your Architecture Diagram (Google Drive)
   https://drive.google.com/file/d/ABC123XYZ/view?usp=sharing

3. URL of your Linear Project
   https://linear.app/cs1060-hw7/board

4. GitHub URL of your first feature commit (CODESNIP-4)
   https://github.com/lawrence-matrix/cs1060-hw7/commit/abc123...

5. GitHub URL of your second feature commit (CODESNIP-8)
   https://github.com/lawrence-matrix/cs1060-hw7/commit/def456...

6. GitHub URL of your first bug fix commit (CODESNIP-4-BUG)
   https://github.com/lawrence-matrix/cs1060-hw7/commit/ghi789...

7. GitHub URL of your second bug fix commit (CODESNIP-X-BUG)
   https://github.com/lawrence-matrix/cs1060-hw7/commit/jkl012...
```

## How to Find Commit URLs

1. Go to [https://github.com/lawrence-matrix/cs1060-hw7](https://github.com/lawrence-matrix/cs1060-hw7)
2. Click "Commits" tab
3. Find your specific commit
4. Right-click commit hash → Copy link address
5. Should look like: `https://github.com/lawrence-matrix/cs1060-hw7/commit/abc123def456...`

## Verification Before Submission

- [ ] All 7 links are valid and live
- [ ] Architecture diagram is in Google Drive and shared
- [ ] Linear board has 12 stories with estimates
- [ ] Each commit has Linear ticket ID in message
- [ ] Code passes all tests
- [ ] README.md and docs are clear and complete
- [ ] Team members understand their components

## Submission Deadline

**Due**: October 27, 2026, 9:00 PM ET

- [ ] Submitted 7-line text to Canvas HW7 assignment
- [ ] Google Drive folder is shared with cs1060-staff@gmail.com
- [ ] Main branch has all commits merged and is deployment-ready

---

## Notes for Team

### Before You Start Implementation
1. Complete architecture and planning documents
2. Set up Linear board with all 12 stories
3. Assign components to team members based on workload and skills
4. Set up git repository with branch rules (require commit message format)

### During Implementation
1. Update Linear ticket status daily
2. Commit frequently (multiple commits per component is good)
3. Use branches for experimentation; only merge clean, working code
4. Leave design decisions documented in Linear ticket notes
5. Help teammates if they're blocked; communicate blockers immediately

### Before Final Submission
1. Verify all tests pass: `npm test` in backend and frontend
2. Run the full system locally: `docker-compose -f infra/docker-compose.dev.yml up`
3. Test end-to-end user flows
4. Review code one more time for obvious issues
5. Ensure commit messages all have CODESNIP-X: prefix
6. Create PR links or merge to main (based on team preference)

### If Something Goes Wrong
1. It's OK to have imperfect code (that's real software engineering!)
2. If your work is incomplete but you made a solid effort, you'll get credit
3. If something breaks, document it in Linear and explain what you tried
4. Ask for help in team chat or office hours
5. Git mishaps are fixable; don't panic (worst case: delete and re-clone)

---

**Last Updated**: May 16, 2026
