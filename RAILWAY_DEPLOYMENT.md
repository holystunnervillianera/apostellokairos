# Railway Deployment Guide - Apostello Kairos

This guide walks you through deploying Apostello Kairos to Railway with Stripe payment integration.

## Prerequisites

1. **Railway Account** - Sign up at https://railway.app
2. **GitHub Account** - Repository must be public or you must grant Railway access
3. **Stripe Account** - Get API keys from https://dashboard.stripe.com/apikeys
4. **Database** - Railway provides MySQL, or use your own

## Step 1: Connect GitHub Repository

1. Go to https://railway.app/dashboard
2. Click "New Project"
3. Select "Deploy from GitHub"
4. Authorize Railway to access your GitHub account
5. Select the `apostellokairos` repository
6. Click "Deploy Now"

## Step 2: Configure Environment Variables

Railway will prompt you to add environment variables. Configure these:

### Required Variables

```
DATABASE_URL=mysql://username:password@host:port/database
STRIPE_SECRET_KEY=sk_live_your_stripe_secret_key
STRIPE_PUBLISHABLE_KEY=pk_live_your_stripe_publishable_key
JWT_SECRET=your-random-secret-key-min-32-chars
VITE_APP_ID=your_manus_app_id
OAUTH_SERVER_URL=https://api.manus.im
VITE_OAUTH_PORTAL_URL=https://manus.im
OWNER_NAME=Your Name
OWNER_OPEN_ID=your_open_id
VITE_APP_TITLE=Apostello Kairos
VITE_APP_LOGO=https://your-logo-url.png
```

### Getting Your Stripe Keys

1. Go to https://dashboard.stripe.com/apikeys
2. Copy your **Secret Key** (starts with `sk_`)
3. Copy your **Publishable Key** (starts with `pk_`)
4. Use **Live Keys** for production, **Test Keys** for testing

### Getting Manus OAuth Keys

1. Go to your Manus project settings
2. Copy your App ID and OAuth Server URL
3. Set these in the environment variables

## Step 3: Add Database

Railway provides a MySQL database plugin:

1. In your Railway project, click "Add Service"
2. Select "MySQL"
3. Railway will automatically create `DATABASE_URL`
4. The database is ready to use

## Step 4: Deploy

1. Railway will automatically build and deploy when you push to GitHub
2. Watch the deployment logs in the Railway dashboard
3. Once complete, you'll get a public URL

## Step 5: Test Payment Flow

1. Go to your deployed URL
2. Navigate to `/products`
3. Click "Get Access Now" on any product
4. Enter test email and name
5. Click "Pay with Stripe"
6. Use Stripe test card: `4242 4242 4242 4242`
7. Verify order appears in Stripe dashboard

## Environment Variables Reference

| Variable | Purpose | Example |
|----------|---------|---------|
| `DATABASE_URL` | MySQL connection | `mysql://user:pass@host/db` |
| `STRIPE_SECRET_KEY` | Stripe secret (private) | `sk_live_...` |
| `STRIPE_PUBLISHABLE_KEY` | Stripe public key | `pk_live_...` |
| `JWT_SECRET` | Session signing | Any random 32+ char string |
| `VITE_APP_ID` | OAuth app ID | Your Manus app ID |
| `OAUTH_SERVER_URL` | OAuth endpoint | `https://api.manus.im` |
| `VITE_OAUTH_PORTAL_URL` | Login portal | `https://manus.im` |
| `OWNER_NAME` | Your name | Your name |
| `OWNER_OPEN_ID` | Your Manus ID | Your Manus open ID |
| `VITE_APP_TITLE` | Website title | `Apostello Kairos` |
| `VITE_APP_LOGO` | Logo URL | `https://...` |

## Monitoring

1. **Logs** - View real-time logs in Railway dashboard
2. **Metrics** - Monitor CPU, memory, and network usage
3. **Deployments** - Track deployment history and rollbacks
4. **Alerts** - Set up alerts for failures

## Troubleshooting

### Build Fails
- Check `package.json` for syntax errors
- Verify all dependencies are in `package.json`
- Check Node.js version compatibility

### Database Connection Error
- Verify `DATABASE_URL` is correct
- Check database is running
- Ensure credentials are correct

### Stripe Errors
- Verify API keys are correct
- Check keys are for the right environment (live vs test)
- Ensure keys have required permissions

### Deployment Won't Start
- Check logs for error messages
- Verify environment variables are set
- Ensure `pnpm start` command works locally

## Custom Domain

1. In Railway project settings, go to "Domains"
2. Click "Add Domain"
3. Enter your domain (e.g., `apostellokairos.com`)
4. Follow DNS configuration instructions
5. Wait for SSL certificate (usually 5-10 minutes)

## Scaling

Railway automatically scales based on traffic:

- **Memory** - Default 512MB, increase if needed
- **CPU** - Shared by default, dedicated available
- **Replicas** - Add multiple instances for high availability

## Updates

To deploy updates:

1. Push changes to GitHub
2. Railway automatically rebuilds and deploys
3. Zero-downtime deployments with health checks

## Support

- Railway Docs: https://docs.railway.app
- Stripe Docs: https://stripe.com/docs
- GitHub Issues: Report bugs in your repository

---

**Apostello Kairos is now live and ready to accept payments!**
