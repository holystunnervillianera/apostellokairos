# Railway Deployment Setup

## Quick Start

1. **Go to Railway Dashboard**: https://railway.app/dashboard
2. **Create New Project** → Select "Deploy from GitHub"
3. **Connect Repository**: `holystunnervillianera/apostellokairos`
4. **Add Environment Variables** (see below)
5. **Deploy** → Railway auto-deploys on GitHub push

## Environment Variables to Add

Copy and paste these into Railway's environment variables section:

```
DATABASE_URL=mysql://2E4sbJaQBNvkfVU.root:C2L0CZRV807YhOgwiQt8@gateway02.us-east-1.prod.aws.tidbcloud.com:4000/k34vdRSuTTg6LH2qk6Hd2c?ssl={"rejectUnauthorized":true}
BUILT_IN_FORGE_API_KEY=oTyaxgsJa4xV3UxFkVfH5K
BUILT_IN_FORGE_API_URL=https://forge.manus.ai
JWT_SECRET=CfaZ3XfEK3EugSnv6obpd4
OAUTH_SERVER_URL=https://api.manus.im
OWNER_NAME=K Williamson
OWNER_OPEN_ID=aARmmq48cGFBRYbjCmVXcL
VITE_ANALYTICS_ENDPOINT=https://manus-analytics.com
VITE_ANALYTICS_WEBSITE_ID=31e6cead-ab40-45d0-8222-e0f9dde33d08
VITE_APP_ID=k34vdRSuTTg6LH2qk6Hd2c
VITE_APP_LOGO=https://files.manuscdn.com/user_upload_by_module/web_dev_logo/310519663311308236/ytYmGIIJBNeDGXWL.png
VITE_APP_TITLE=Apostello Kairos
VITE_FRONTEND_FORGE_API_KEY=PK3a3yPpNYV2qGbftsVhBh
VITE_FRONTEND_FORGE_API_URL=https://forge.manus.ai
VITE_OAUTH_PORTAL_URL=https://manus.im
NODE_ENV=production
PORT=3000
```

## Build & Start Commands

Railway will automatically use:
- **Build**: `pnpm install && pnpm run build`
- **Start**: `pnpm start`

## Stripe Configuration

Once deployed, add Stripe keys to Railway:
- `STRIPE_PUBLISHABLE_KEY` = Your Stripe public key (pk_*)
- `STRIPE_SECRET_KEY` = Your Stripe secret key (sk_*)
- `STRIPE_WEBHOOK_SECRET` = Your webhook secret (whsec_*)

## Deployment Status

After adding variables and connecting GitHub:
1. Railway automatically builds from `railway.json`
2. Deployment takes 2-5 minutes
3. You'll get a public URL (e.g., `apostellokairos.railway.app`)
4. All environment variables are injected automatically

## Testing After Deployment

1. Visit your Railway URL
2. Test homepage loads
3. Try products page
4. Test checkout flow (with test Stripe card)
5. Verify admin dashboard access

## Monitoring

In Railway Dashboard:
- View deployment logs
- Monitor resource usage
- Check error logs in real-time
- Restart service if needed

## Custom Domain

To add custom domain (e.g., apostellokairos.com):
1. In Railway → Settings → Domains
2. Add your domain
3. Update DNS records as instructed
4. SSL certificate auto-generated

---

**Status**: Ready for deployment
**Repository**: https://github.com/holystunnervillianera/apostellokairos
**Project ID**: ae352d07-f3d0-49b4-a9d7-ae2517bd3e29
