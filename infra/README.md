# Infrastructure & DevOps - CODESNIP-11

This directory contains all infrastructure-as-code and deployment configurations.

## Structure

```
infra/
├── docker-compose.dev.yml   # Local development setup
├── docker-compose.prod.yml  # Production setup (optional)
├── Dockerfile.backend       # Backend container
├── Dockerfile.frontend      # Frontend container
├── .github/
│   └── workflows/
│       ├── test.yml         # Run tests on PR
│       ├── build.yml        # Build Docker images
│       └── deploy.yml       # Deploy to Heroku/AWS
├── terraform/               # Infrastructure-as-code (optional)
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
└── README.md
```

## Local Development with Docker

### Quick Start

```bash
# From repo root
docker-compose -f infra/docker-compose.dev.yml up

# Services:
# - Frontend: http://localhost:3000
# - Backend: http://localhost:3001
# - Database: postgres://localhost:5432
```

### Docker Compose Services

**docker-compose.dev.yml** defines:

```yaml
services:
  postgres:
    image: postgres:15
    ports: ["5432:5432"]
    environment:
      POSTGRES_DB: codesnip
      POSTGRES_PASSWORD: dev_password

  backend:
    build: ../backend
    ports: ["3001:3001"]
    environment:
      DATABASE_URL: postgresql://postgres:dev_password@postgres:5432/codesnip
      NODE_ENV: development
    depends_on:
      - postgres

  frontend:
    build: ../frontend
    ports: ["3000:3000"]
    environment:
      REACT_APP_API_URL: http://localhost:3001
    depends_on:
      - backend
```

### Useful Docker Commands

```bash
# View running containers
docker-compose -f infra/docker-compose.dev.yml ps

# View logs
docker-compose -f infra/docker-compose.dev.yml logs backend
docker-compose -f infra/docker-compose.dev.yml logs -f  # Follow logs

# Stop services
docker-compose -f infra/docker-compose.dev.yml down

# Rebuild containers (after code changes)
docker-compose -f infra/docker-compose.dev.yml up --build

# Run one-off command
docker-compose -f infra/docker-compose.dev.yml exec backend npm test

# Shell into container
docker-compose -f infra/docker-compose.dev.yml exec backend bash
```

## Dockerfiles

### Backend (Dockerfile.backend)

Multi-stage build:

```dockerfile
# Build stage
FROM node:18-alpine AS builder
WORKDIR /app
COPY backend/package*.json ./
RUN npm ci
COPY backend/src ./src
RUN npm run build

# Runtime stage
FROM node:18-alpine
WORKDIR /app
COPY backend/package*.json ./
RUN npm ci --only=production
COPY --from=builder /app/dist ./dist
EXPOSE 3001
CMD ["node", "dist/index.js"]
```

### Frontend (Dockerfile.frontend)

```dockerfile
# Build stage
FROM node:18-alpine AS builder
WORKDIR /app
COPY frontend/package*.json ./
RUN npm ci
COPY frontend/src ./src
COPY frontend/public ./public
RUN npm run build

# Serve with nginx
FROM nginx:alpine
COPY --from=builder /app/build /usr/share/nginx/html
COPY infra/nginx.conf /etc/nginx/nginx.conf
EXPOSE 3000
CMD ["nginx", "-g", "daemon off;"]
```

## CI/CD Pipeline (GitHub Actions)

### Workflow Files

#### 1. test.yml - Run Tests on Every Push

```yaml
name: Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
      - run: cd backend && npm install && npm test
      - run: cd frontend && npm install && npm test
```

#### 2. build.yml - Build Docker Images

```yaml
name: Build
on:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: docker/setup-buildx-action@v2
      - uses: docker/build-push-action@v4
        with:
          context: .
          file: ./Dockerfile.backend
          tags: backend:latest
```

#### 3. deploy.yml - Deploy to Heroku/AWS

```yaml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Heroku
        run: |
          # Heroku login and push
          echo ${{ secrets.HEROKU_AUTH_TOKEN }} | docker login --username=_ --password-stdin registry.heroku.com
          docker tag backend:latest registry.heroku.com/${{ secrets.HEROKU_APP }}/web
          docker push registry.heroku.com/${{ secrets.HEROKU_APP }}/web
          # Run migrations
          heroku run "npm run migrate" --app=${{ secrets.HEROKU_APP }}
```

### Secrets Configuration

Add these to GitHub repository settings (Settings → Secrets and variables → Actions):

```
HEROKU_AUTH_TOKEN          # Heroku API token
HEROKU_APP                 # Heroku app name
DATABASE_URL               # Production database URL
GOOGLE_CLIENT_ID           # OAuth credentials
GOOGLE_CLIENT_SECRET       # OAuth credentials
```

## Deployment Targets

### Option 1: Heroku (Simple)

**Pros**: Free tier available, easy setup, handles scaling
**Cons**: Limited free tier, slower cold starts

```bash
# Setup
heroku login
heroku create codesnip-app
heroku addons:create heroku-postgresql:hobby-dev -a codesnip-app

# Deploy
git push heroku main

# View logs
heroku logs --tail -a codesnip-app
```

### Option 2: AWS (More Control)

**Pros**: Scalable, reasonable pricing, many services available
**Cons**: More complex setup

Services:
- **ECS Fargate** - Run Docker containers
- **RDS** - Managed PostgreSQL
- **CloudFront** - CDN for static assets
- **Route 53** - DNS

### Option 3: DigitalOcean (Middle Ground)

**Pros**: Simple, affordable, good documentation
**Cons**: Less automated than Heroku

```bash
# Create droplet, install Docker, push images
# Run with Docker Compose
```

## Database Migrations

Automated on deployment:

```bash
# In deploy.yml
heroku run "npx prisma migrate deploy" --app=codesnip-app

# Or manually
npx prisma migrate deploy --skip-generate
```

## Monitoring & Logging

### Error Tracking (Sentry)

```javascript
// backend/src/index.ts
import * as Sentry from "@sentry/node";

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
});

// frontend/src/index.tsx
Sentry.init({
  dsn: process.env.REACT_APP_SENTRY_DSN,
});
```

### Application Logs

Log levels:
- **ERROR**: Something failed
- **WARN**: Unexpected but handled
- **INFO**: Important lifecycle events
- **DEBUG**: Development info

```typescript
logger.info('User logged in', { userId: 123 });
logger.error('Database connection failed', error);
```

### Performance Monitoring

- **Backend**: New Relic or Datadog
- **Frontend**: Google Analytics or Segment
- **Infrastructure**: CloudWatch or Prometheus

## Networking & Security

### HTTPS/SSL

All production traffic must be HTTPS:
- Heroku: Automatic with Heroku domain
- AWS: Use ACM (AWS Certificate Manager) with ALB
- Custom domain: Use Let's Encrypt with Certbot

### Environment Secrets

Never commit:
- Database passwords
- API keys
- OAuth secrets
- JWT secrets

Use environment variables from GitHub Secrets.

### Database Backups

Automated daily backups:
- Heroku: Automated backups included
- AWS RDS: Enable automated backups (retention: 30 days)
- Manual: `pg_dump` and store in S3

## Health Checks

Add health check endpoints:

```typescript
// backend/src/health.ts
app.get('/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date() });
});
```

Load balancer checks this endpoint to detect unhealthy instances.

## Scaling

Horizontal scaling (add more instances):
- Frontend: Static files, scales easily
- Backend: Stateless, scales with multiple instances
- Database: Use connection pooling, read replicas

Vertical scaling (more powerful machines):
- Last resort, more expensive per unit

## Troubleshooting

**Deployment fails**:
1. Check GitHub Actions logs
2. Verify secrets are set
3. Check database connection
4. Review application logs

**High latency**:
1. Check database queries with `EXPLAIN ANALYZE`
2. Add database indexes
3. Enable caching (Redis)
4. Use CDN for static files

**Database connection pool exhausted**:
1. Check for long-running queries
2. Increase pool size
3. Add connection pooler (PgBouncer)

## Rollback Procedure

If deployment fails:

```bash
# Heroku
heroku releases             # View release history
heroku rollback -a codesnip-app

# Git
git revert <commit-hash>
git push main
```

## Disaster Recovery Plan

1. **Database**: Nightly automated backups to S3
2. **Code**: GitHub is source of truth
3. **Secrets**: Stored in GitHub Secrets (backed up by GitHub)
4. **Recovery time**: <1 hour for database restore

## Cost Estimation

**Development**:
- Free tier (Heroku) or ~$15/month (AWS free tier)

**Production (small team)**:
- Heroku: $50-200/month
- AWS: $50-300/month
- DigitalOcean: $25-100/month

## Resources

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- [GitHub Actions](https://docs.github.com/en/actions)
- [Heroku Deployment](https://devcenter.heroku.com/)
- [AWS ECS](https://docs.aws.amazon.com/ecs/)
- [Prisma Migrations](https://www.prisma.io/docs/orm/prisma-migrate/understanding-prisma-migrate)

---

**Component Owner**: Developer C (DevOps Lead)
**Related Components**: All (requires full application)
