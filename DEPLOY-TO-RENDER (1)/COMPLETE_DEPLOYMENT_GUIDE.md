# COMPLETE DEPLOYMENT GUIDE - HBCU Enrollment Platform

## 🎯 Quick Answer: Which Platform?

**✅ USE RENDER** - Best for your backend + database + Redis needs

**❌ DON'T USE:**
- Lovable (no backend support)
- Netlify alone (frontend only)

---

## Option 1: Deploy to Render (Recommended) 🏆

### Prerequisites
- GitHub account
- Render account (render.com)
- AWS account (for S3)
- Anthropic API key

### Step 1: Prepare Your Repository

```bash
# Clone or navigate to your project
cd hbcu-enrollment-platform

# Ensure these files exist
ls render.yaml          # Deployment config
ls database-schema.sql  # Database schema
ls package.json         # Dependencies
ls tsconfig.json        # TypeScript config

# Create .gitignore if not exists
cat > .gitignore << EOF
node_modules/
dist/
.env
.env.local
*.log
.DS_Store
EOF

# Initialize git if not already
git init
git add .
git commit -m "Initial commit - HBCU Enrollment Platform v2.0"
```

### Step 2: Push to GitHub

```bash
# Create repo on GitHub, then:
git remote add origin https://github.com/YOUR-USERNAME/hbcu-enrollment-platform.git
git branch -M main
git push -u origin main
```

### Step 3: Set Up Render Account

1. Go to https://render.com
2. Click "Get Started"
3. Sign up with GitHub
4. Authorize Render to access your repositories

### Step 4: Create PostgreSQL Database

1. In Render dashboard, click **"New +"** → **"PostgreSQL"**
2. Configure:
   ```
   Name: hbcu-db
   Database: hbcu_enrollment
   User: hbcu_admin
   Region: Oregon (or closest to you)
   Plan: Starter ($7/month) or Free (limited)
   ```
3. Click **"Create Database"**
4. Wait 2-3 minutes for provisioning
5. **Save the Internal Database URL** (you'll need it)

### Step 5: Initialize Database Schema

```bash
# Get database connection string from Render dashboard
export DATABASE_URL="postgres://hbcu_admin:..."

# Run schema migration
psql $DATABASE_URL -f database-schema.sql

# Verify tables created
psql $DATABASE_URL -c "\dt"

# Should see: users, students, financial_aid_awards, etc.
```

### Step 6: Create Redis Instance

1. Click **"New +"** → **"Redis"**
2. Configure:
   ```
   Name: hbcu-redis
   Region: Oregon (same as database)
   Plan: Starter ($10/month) or Free (limited)
   Max Memory Policy: allkeys-lru
   ```
3. Click **"Create Redis"**
4. **Save the Internal Redis URL**

### Step 7: Create Web Service (API)

1. Click **"New +"** → **"Web Service"**
2. Connect your GitHub repository
3. Configure:
   ```
   Name: hbcu-api
   Region: Oregon
   Branch: main
   Root Directory: . (leave empty)
   Runtime: Node
   Build Command: npm ci && npm run build
   Start Command: npm start
   Plan: Starter ($7/month) or Free (limited)
   ```

### Step 8: Add Environment Variables

In the Web Service settings, go to **"Environment"** tab and add:

```env
# Node Environment
NODE_ENV=production
PORT=3000

# Database (auto-filled from PostgreSQL service)
DATABASE_URL=[Link from hbcu-db service]

# Redis (auto-filled from Redis service)
REDIS_URL=[Link from hbcu-redis service]

# JWT Keys (generate these)
JWT_PRIVATE_KEY=-----BEGIN RSA PRIVATE KEY-----
[Your RSA private key - use openssl genrsa -out private.pem 2048]
-----END RSA PRIVATE KEY-----

JWT_PUBLIC_KEY=-----BEGIN PUBLIC KEY-----
[Your RSA public key - use openssl rsa -in private.pem -pubout]
-----END PUBLIC KEY-----

# Anthropic API
ANTHROPIC_API_KEY=sk-ant-api03-[your-key]

# AWS Credentials
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=[your-aws-key]
AWS_SECRET_ACCESS_KEY=[your-aws-secret]
KMS_KEY_ID=arn:aws:kms:us-east-1:123456789012:key/[your-key-id]

# S3 Buckets
S3_QUARANTINE_BUCKET=hbcu-enrollment-quarantine
S3_PROTECTED_BUCKET=hbcu-enrollment-protected

# Security
CORS_ORIGINS=https://your-frontend-domain.com
SALT=[generate with: openssl rand -base64 32]

# Optional: Email/SMS
SENDGRID_API_KEY=[if using SendGrid]
TWILIO_ACCOUNT_SID=[if using Twilio]
TWILIO_AUTH_TOKEN=[if using Twilio]
```

**To link DATABASE_URL and REDIS_URL:**
- Click on the input field
- Select "Link from service"
- Choose hbcu-db or hbcu-redis
- Select "Internal Connection String"

### Step 9: Configure Health Check

In Web Service settings:
```
Health Check Path: /health
Health Check Interval: 30 seconds
```

### Step 10: Deploy

1. Click **"Create Web Service"**
2. Render will automatically:
   - Clone your repo
   - Install dependencies
   - Build TypeScript
   - Start the server
3. Watch the logs for any errors
4. Wait for "Live" status (2-5 minutes)

### Step 11: Get Your API URL

```
Your API is now live at:
https://hbcu-api.onrender.com

Test it:
curl https://hbcu-api.onrender.com/health
```

### Step 12: Set Up Custom Domain (Optional)

1. In Web Service settings, go to **"Settings"** → **"Custom Domain"**
2. Add your domain: `api.hbcu-enrollment.com`
3. Update DNS records:
   ```
   Type: CNAME
   Name: api
   Value: hbcu-api.onrender.com
   ```
4. SSL certificate auto-generates (5-10 minutes)

### Step 13: Set Up Background Worker (Optional)

For virus scanning and background jobs:

1. Click **"New +"** → **"Background Worker"**
2. Use same repository
3. Configure:
   ```
   Name: hbcu-worker
   Build Command: npm ci && npm run build
   Start Command: node dist/worker.js
   ```
4. Add same environment variables as Web Service

---

## Option 2: Deploy to Railway (Alternative) 🚂

### Step 1: Install Railway CLI

```bash
npm install -g @railway/cli
railway login
```

### Step 2: Initialize Project

```bash
cd hbcu-enrollment-platform
railway init
```

### Step 3: Add Services

```bash
# Add PostgreSQL
railway add --plugin postgresql

# Add Redis
railway add --plugin redis

# Link to project
railway link
```

### Step 4: Deploy

```bash
# Deploy in one command
railway up

# Railway auto-detects:
# - package.json (Node.js)
# - Runs npm ci && npm run build
# - Starts with npm start
```

### Step 5: Add Environment Variables

```bash
# In Railway dashboard or CLI
railway variables set NODE_ENV=production
railway variables set JWT_PRIVATE_KEY="your-key"
railway variables set ANTHROPIC_API_KEY="your-key"
# ... add all other variables
```

### Step 6: Initialize Database

```bash
# Get database URL
railway variables get DATABASE_URL

# Run migrations
psql [DATABASE_URL] -f database-schema.sql
```

### Step 7: Get Domain

```bash
railway domain
# Generates: hbcu-enrollment-platform.railway.app
```

---

## Option 3: Frontend on Netlify + Backend on Render

If you want to split frontend and backend:

### Backend on Render (follow Option 1 above)

Result: `https://hbcu-api.onrender.com`

### Frontend on Netlify

```bash
# Create separate frontend repo
cd ..
npx create-vite hbcu-frontend --template react-ts
cd hbcu-frontend

# Install dependencies
npm install axios react-router-dom

# Create .env.production
cat > .env.production << EOF
VITE_API_URL=https://hbcu-api.onrender.com
EOF

# Build
npm run build

# Deploy to Netlify
npx netlify-cli deploy --prod
```

---

## Post-Deployment Checklist

### Security Verification

```bash
# 1. Check HTTPS is working
curl -I https://hbcu-api.onrender.com

# Should see:
# HTTP/2 200
# strict-transport-security: max-age=31536000

# 2. Test authentication endpoint
curl -X POST https://hbcu-api.onrender.com/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"TestPassword123!"}'

# 3. Verify health check
curl https://hbcu-api.onrender.com/health

# Should return: {"status":"healthy"}

# 4. Check security headers
curl -I https://hbcu-api.onrender.com | grep -E 'x-frame|content-security|x-content-type'
```

### Database Verification

```bash
# Connect to production database
psql [DATABASE_URL]

# Verify RLS is enabled
SELECT schemaname, tablename, rowsecurity 
FROM pg_tables 
WHERE schemaname IN ('public', 'security_vault', 'audit_logs');

# Should show rowsecurity = t (true) for all tables

# Check tables exist
\dt public.*
\dt security_vault.*
\dt audit_logs.*

# Verify seed data
SELECT COUNT(*) FROM campuses;
```

### Monitoring Setup

```bash
# Render provides built-in monitoring
# Access at: https://dashboard.render.com/[service]/metrics

# Set up alerts:
# 1. Go to service settings
# 2. Notifications → Add Webhook
# 3. Connect to Slack/Discord/Email
```

---

## Cost Summary

### Render (Recommended)
```
Web Service (API):        $7/month  (starter)
PostgreSQL:               $7/month  (starter)
Redis:                    $10/month (starter)
Background Worker:        $7/month  (optional)
Total:                    $24-31/month

Production Scale:
Web Service:              $25/month (standard)
PostgreSQL:               $20/month (standard)
Redis:                    $10/month
Total:                    $55/month
```

### Railway (Alternative)
```
Usage-based pricing:
Base:                     $5/month
Estimated usage:          $15-35/month
Total:                    $20-40/month
```

---

## Troubleshooting

### Build Fails

```bash
# Error: "Cannot find module 'tsx'"
# Fix: Add tsx to dependencies
npm install tsx --save-dev

# Error: "src/index.ts not found"
# Fix: Create missing file or update package.json
mkdir -p src
touch src/index.ts
```

### Database Connection Fails

```bash
# Error: "Connection refused"
# Fix 1: Check DATABASE_URL is set correctly
echo $DATABASE_URL

# Fix 2: Whitelist Render's IP in database settings
# (Not needed for internal connections)

# Fix 3: Ensure SSL is enabled
# Add to connection string: ?ssl=true&sslmode=require
```

### Redis Connection Fails

```bash
# Error: "Redis connection timeout"
# Fix: Use internal Redis URL (not external)
# In Render: Link REDIS_URL from service

# Fix: Check Redis is running
redis-cli -u $REDIS_URL ping
# Should return: PONG
```

### Health Check Fails

```bash
# Error: "Health check failed"
# Fix: Ensure /health endpoint exists and returns 200

# Test locally:
npm run dev
curl http://localhost:3000/health

# Should return: {"status":"healthy"}
```

---

## Scaling Considerations

### When to Scale Up

Signs you need more resources:
- Response times > 1 second
- CPU usage consistently > 80%
- Memory usage > 90%
- Queue backlog growing
- Error rate increasing

### Scaling on Render

```
Horizontal Scaling (more instances):
1. Go to service settings
2. Instance Count: 1 → 2 or more
3. Auto-scaling: Set min/max instances

Vertical Scaling (bigger instances):
1. Change plan: Starter → Standard → Pro
2. More CPU and RAM per instance
```

### Database Scaling

```
When database is slow:
1. Upgrade plan (Starter → Standard → Pro)
2. Add read replicas (Standard plan+)
3. Enable connection pooling
4. Add database indexes
5. Optimize slow queries
```

---

## Continuous Deployment

### Auto-Deploy from Git

Render automatically deploys when you push to `main`:

```bash
# Make changes
git add .
git commit -m "Add new feature"
git push origin main

# Render automatically:
# 1. Detects push
# 2. Runs build
# 3. Deploys new version
# 4. Zero-downtime rollout
```

### Deploy Specific Branch

```bash
# In Render dashboard:
# Settings → Branch: main → feature-branch

# Now pushes to feature-branch trigger deploys
```

---

## Final Checklist

Before going live:

- [ ] Database schema applied (`database-schema.sql`)
- [ ] All environment variables set
- [ ] Health check returning 200
- [ ] Authentication working
- [ ] HTTPS enabled (automatic on Render)
- [ ] Security headers verified
- [ ] CORS configured for your frontend domain
- [ ] Background worker running (if applicable)
- [ ] Monitoring/alerts configured
- [ ] Custom domain set up (optional)
- [ ] Backup strategy confirmed (Render auto-backups)
- [ ] Error tracking configured (optional: Sentry)
- [ ] Load testing completed (optional: k6, Artillery)

---

## Support & Resources

**Render:**
- Dashboard: https://dashboard.render.com
- Docs: https://render.com/docs
- Status: https://status.render.com
- Support: https://render.com/support

**Railway:**
- Dashboard: https://railway.app
- Docs: https://docs.railway.app
- Discord: https://discord.gg/railway

**Your Platform:**
- Health: https://hbcu-api.onrender.com/health
- API: https://hbcu-api.onrender.com/api/v1
- Logs: Render dashboard → Logs tab

---

## Summary

**Best Choice: Render**
- ✅ Everything you need in one platform
- ✅ Easy setup (< 30 minutes)
- ✅ Affordable ($24-31/month to start)
- ✅ Scales to production
- ✅ Auto-deploys from Git
- ✅ Built-in monitoring

**Don't Use: Lovable or Netlify for backend**
- ❌ They don't support full backend servers
- ❌ No PostgreSQL + Redis + background workers
- ⚠️ Use Netlify for frontend only if needed

**Your API will be live at:**
`https://hbcu-api.onrender.com`

**Time to deploy:** 20-30 minutes  
**Monthly cost:** $24-31 (starter) or $55 (production)
