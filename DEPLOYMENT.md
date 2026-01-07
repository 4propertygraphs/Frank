# FRank - Deployment Guide

## Database Configuration

### Supabase PostgreSQL
Connection string is configured in `dev/.env`:
```
DB_CR_URL=postgresql://postgres:Pokemon123@Aa9055@db.apcdxvfeyrziaahzwshc.supabase.co:5432/postgres
DB_URL_PG=postgresql://postgres:Pokemon123@Aa9055@db.apcdxvfeyrziaahzwshc.supabase.co:5432/postgres
```

## WebSocket Access Solution

### Issue
Cloudflare Tunnel blocks WebSocket connections from browsers due to CORS and protocol upgrade restrictions.

### Recommended Solutions

#### 1. Render.com (Free - RECOMMENDED)
- ✅ Free tier with 750 hours/month
- ✅ Native WebSocket support
- ✅ Automatic HTTPS
- ✅ No credit card required
- 🔗 https://render.com

#### 2. Ngrok (Quick Testing)
```bash
# Install
choco install ngrok

# Start tunnel
ngrok tcp 3332

# Update TRANSACTOR_URL with ngrok URL
```

#### 3. AWS EC2 + ALB
- EC2 t2.micro (free tier for 12 months)
- Application Load Balancer with WebSocket support
- Requires credit card but free for first year

#### 4. Railway.app
- $5 credit monthly (free)
- WebSocket support
- Simple deployment

## Running Locally

### Prerequisites
- Node.js 18+
- Docker & Docker Compose
- Rush (monorepo tool)

### Start Development Environment

```bash
# 1. Install dependencies
rush install

# 2. Build packages
rush build

# 3. Start infrastructure services
cd dev
docker-compose up -d

# 4. Start desktop app
cd ../desktop
npm run dev
```

## Environment Variables

Key variables in `dev/.env`:
- `DB_CR_URL` - Supabase PostgreSQL connection
- `STORAGE_CONFIG` - Object storage configuration
- `QUEUE_CONFIG` - Message queue (Redpanda)
- `BACKUP_STORAGE_CONFIG` - Backup storage

## Branding

All branding files updated from "Huly" to "FRank":
- `dev/branding.json`
- `desktop/src/ui/index.ejs`
- `desktop/src/ui/platform.ts`
- `services/sign/pod-sign/debug/branding.json`

## Support

For deployment issues, check logs in docker containers:
```bash
docker-compose logs -f [service-name]
```
