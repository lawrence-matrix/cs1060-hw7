# Deployment Guide - CodeSnip HW7

This guide explains how the automated CI/CD pipeline works and how to set up production deployment.

## GitHub Actions CI/CD Pipeline

Three automated workflows run on every push:

### 1. **test.yml** - Run Tests (On Every Push)

Runs on: `push` to main/develop, `pull_request`

**Backend Tests**:
- Installs dependencies
- Runs linter (ESLint)
- Runs Jest tests with PostgreSQL test database
- Uploads coverage to Codecov

**Frontend Tests**:
- Installs dependencies
- Runs linter
- Runs React Testing Library tests
- Builds production bundle
- Uploads coverage to Codecov

**Status**: ✅ **Ready to use** (no secrets needed)

### 2. **build.yml** - Build Docker Images (On Main Push)

Runs on: `push` to main, `pull_request`

**Builds**:
- Backend Docker image from `backend.Dockerfile`
- Frontend Docker image from `frontend.Dockerfile`
- Pushes to GitHub Container Registry (GHCR)

**Status**: ✅ **Ready to use** (uses GITHUB_TOKEN automatically)

**Images will be available at**:
- `ghcr.io/lawrence-matrix/cs1060-hw7/backend:main`
- `ghcr.io/lawrence-matrix/cs1060-hw7/frontend:main`

### 3. **deploy.yml** - Deploy to Heroku (On Main Push Only)

Runs on: `push` to main only

**Steps**:
1. Builds Docker image
2. Pushes to Heroku Container Registry
3. Deploys to Heroku app
4. Runs database migrations
5. Verifies deployment (checks /health endpoint)
6. Posts status to Slack

**Status**: ⚠️ **Requires configuration** (see below)

---

## Setup Instructions

### Step 1: Create GitHub Repository Secrets

Go to: **Settings → Secrets and variables → Actions**

#### For Heroku Deployment (deploy.yml)

Create these secrets:

```
HEROKU_API_KEY
  → Your Heroku API token
  → Get from: https://dashboard.heroku.com/account/applications/authorizations

HEROKU_APP_NAME
  → Your Heroku app name (e.g., "codesnip-team-name")
  → Create app first: heroku create codesnip-team-name

SLACK_WEBHOOK (Optional)
  → Slack webhook URL for deployment notifications
  → Get from: https://api.slack.com/messaging/webhooks
```

#### For Codecov (test.yml) (Optional)

```
CODECOV_TOKEN
  → Get from: https://codecov.io/
  → Links coverage reports to your repo
```

### Step 2: Set Up Heroku

```bash
# Install Heroku CLI
brew install heroku-cli

# Login
heroku login

# Create app
heroku create codesnip-team-name

# Add PostgreSQL
heroku addons:create heroku-postgresql:hobby-dev -a codesnip-team-name

# Get API key
heroku authorizations:create --description="GitHub Actions"
# Copy the token
```

### Step 3: Configure Environment Variables

In Heroku dashboard (Settings → Config Vars) or via CLI:

```bash
heroku config:set \
  GOOGLE_CLIENT_ID="your_client_id" \
  GOOGLE_CLIENT_SECRET="your_client_secret" \
  JWT_SECRET="your_secret_key" \
  NODE_ENV="production" \
  -a codesnip-team-name
```

The DATABASE_URL is set automatically by Heroku PostgreSQL addon.

### Step 4: Enable GitHub Branch Protection

Go to: **Settings → Branches → main**

Enable:
- [ ] Require a pull request before merging
- [ ] Require status checks to pass before merging
  - Select: `backend-tests`, `frontend-tests`, `build-backend`, `build-frontend`
- [ ] Require branches to be up to date before merging

---

## How the Pipeline Works

```
Push to main
    ↓
┌─────────────────────────────────────┐
│ 1. Run Tests (test.yml)             │
│    - Backend: Lint + Jest           │
│    - Frontend: Lint + React Tests   │
│    - Upload coverage               │
└─────────────────────────────────────┘
    ↓
┌─────────────────────────────────────┐
│ 2. Build Docker Images (build.yml)  │
│    - Backend image                  │
│    - Frontend image                 │
│    - Push to GHCR                   │
└─────────────────────────────────────┘
    ↓
┌─────────────────────────────────────┐
│ 3. Deploy to Heroku (deploy.yml)    │
│    - Push image to Heroku           │
│    - Run migrations                 │
│    - Verify health                  │
│    - Post to Slack                  │
└─────────────────────────────────────┘
    ↓
✅ Production Live at https://codesnip-team-name.herokuapp.com
```

### What Happens on Failures

- **Test Failure**: 
  - Pipeline stops
  - PR shows red X
  - Cannot merge without fixing tests
  
- **Build Failure**:
  - Pipeline stops
  - Cannot deploy
  
- **Deploy Failure**:
  - Previous version stays live
  - Check GitHub Actions logs for error
  - Fix and push again

---

## Monitoring Deployments

### GitHub Actions Dashboard

View live status:
1. Go to repo → **Actions** tab
2. Click workflow name (test.yml, build.yml, deploy.yml)
3. See logs for each job

### Heroku Dashboard

View app status:
1. Go to https://dashboard.heroku.com/apps/codesnip-team-name
2. Check **Activity** tab for deployment history
3. Check **Resources** for database status
4. Check **Logs** for runtime errors

### Slack Notifications

Receive deployment status in Slack channel (if configured).

---

## Common Issues

### Issue: Tests Fail

```bash
# Check error in GitHub Actions logs
# Fix locally and push:
git add .
git commit -m "Fix: Failing test"
git push origin feature-branch
```

### Issue: Docker Build Fails

- Check Dockerfile syntax
- Verify all files referenced in COPY commands exist
- Push fix and retry

### Issue: Heroku Deployment Fails

```bash
# Check Heroku logs
heroku logs --tail -a codesnip-team-name

# Common causes:
# 1. Database migration error
heroku run "npx prisma migrate deploy" -a codesnip-team-name

# 2. Missing env var
heroku config -a codesnip-team-name

# 3. Container won't start
heroku ps -a codesnip-team-name
```

### Issue: Database Connection Error

```bash
# Check database is running
heroku addons -a codesnip-team-name

# Check DATABASE_URL is set
heroku config:get DATABASE_URL -a codesnip-team-name

# Reset if needed
heroku pg:reset DATABASE -a codesnip-team-name
heroku run "npx prisma migrate deploy" -a codesnip-team-name
```

---

## Manual Deployment (If Needed)

If CI/CD fails and you need to deploy manually:

```bash
# Option 1: Heroku Git Push
git push heroku main

# Option 2: Manual Docker Build & Push
docker build -t codesnip:latest -f backend.Dockerfile .
docker tag codesnip:latest registry.heroku.com/codesnip-team-name/web
docker push registry.heroku.com/codesnip-team-name/web
heroku container:release web -a codesnip-team-name

# Option 3: Scale up if needed
heroku ps:scale web=1 -a codesnip-team-name
```

---

## Viewing Live Application

After successful deployment:

```bash
# Open in browser
heroku open -a codesnip-team-name

# View logs
heroku logs --tail -a codesnip-team-name

# Get URL
heroku apps:info -a codesnip-team-name
```

App will be available at: `https://codesnip-team-name.herokuapp.com`

---

## Alternative Deployment Targets

### AWS EC2

```bash
# Push Docker image to ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789.dkr.ecr.us-east-1.amazonaws.com
docker tag backend:latest 123456789.dkr.ecr.us-east-1.amazonaws.com/codesnip:latest
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/codesnip:latest

# Deploy with CloudFormation or Terraform
```

### DigitalOcean

```bash
# Push to DigitalOcean Container Registry
doctl registry login
docker tag backend:latest registry.digitalocean.com/codesnip/backend:latest
docker push registry.digitalocean.com/codesnip/backend:latest

# Deploy with DigitalOcean App Platform or Kubernetes
```

---

## Rollback Procedure

If deployment breaks production:

```bash
# Option 1: Revert commit
git revert <commit-hash>
git push origin main
# CI/CD will automatically redeploy

# Option 2: Rollback in Heroku
heroku releases -a codesnip-team-name
heroku rollback -a codesnip-team-name
# Or rollback to specific release
heroku releases:rollback v123 -a codesnip-team-name
```

---

## Performance Monitoring

### Application Performance Monitoring (APM)

Add APM tools for monitoring:

```bash
# Example: New Relic
npm install newrelic --save

# In backend/src/index.ts, add at top:
require('newrelic');

# Set secrets:
heroku config:set NEW_RELIC_LICENSE_KEY="your_key" -a codesnip-team-name
```

### Error Tracking

```bash
# Sentry (recommended)
npm install @sentry/node @sentry/tracing

# Configure in backend and frontend
# Set secret:
heroku config:set SENTRY_DSN="your_dsn" -a codesnip-team-name
```

---

## Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Heroku Deployment](https://devcenter.heroku.com/)
- [Docker Documentation](https://docs.docker.com/)
- [Prisma Migrations](https://www.prisma.io/docs/orm/prisma-migrate/understanding-prisma-migrate)

---

**Setup Status**: Ready for team to configure

**Next Actions**:
1. Create Heroku account and app
2. Add secrets to GitHub
3. Push code and watch CI/CD run
4. Verify deployment succeeds
