# Deploying to Vercel

This guide will help you deploy your OTP Input Component demo to Vercel.

## Prerequisites

1. **Vercel Account** - Sign up at [vercel.com](https://vercel.com)
2. **Git Repository** - Your code should be in a Git repository (GitHub, GitLab, or Bitbucket)

## Quick Deployment (Recommended)

### Option 1: Deploy via Vercel Dashboard

1. Push your code to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/otp-component.git
   git push -u origin main
   ```

2. Go to [vercel.com/new](https://vercel.com/new)

3. Import your GitHub repository

4. Configure project:
   - **Framework Preset**: Other
   - **Root Directory**: `./` (leave as default)
   - **Build Command**: Leave empty
   - **Output Directory**: `./` (leave as default)

5. Click **Deploy**

6. Your site will be live at `https://your-project-name.vercel.app`

### Option 2: Deploy via Vercel CLI

1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Login to Vercel:
   ```bash
   vercel login
   ```

3. Deploy from your project directory:
   ```bash
   cd c:\VisualStudio\OTP
   vercel
   ```

4. Follow the prompts:
   - Set up and deploy? **Y**
   - Which scope? Select your account
   - Link to existing project? **N**
   - Project name? **otp-component** (or your preferred name)
   - In which directory is your code located? **.**
   - Want to override settings? **N**

5. Your site will be deployed and you'll get a URL!

## Project Structure

Your deployment includes:
```
otp-component/
├── demo.html          # Main demo page (served at root)
├── otp-input.js       # OTP component
├── README.md          # Documentation
├── vercel.json        # Vercel configuration
└── .gitignore         # Git ignore rules
```

## Configuration

The `vercel.json` file configures:
- **Root route**: `/` redirects to `demo.html`
- **Clean URLs**: Removes `.html` extensions
- **Security headers**: X-Content-Type-Options, X-Frame-Options, X-XSS-Protection

## Custom Domain (Optional)

1. Go to your project on Vercel Dashboard
2. Navigate to **Settings** → **Domains**
3. Add your custom domain
4. Update your DNS records as instructed
5. Wait for DNS propagation (5-10 minutes)

## Environment Variables (If needed later)

If you add backend functionality:
1. Go to **Settings** → **Environment Variables**
2. Add your variables (e.g., API keys)
3. Redeploy for changes to take effect

## Automatic Deployments

Vercel automatically deploys:
- **Production**: Every push to `main` branch
- **Preview**: Every pull request gets a preview URL

## Testing Your Deployment

After deployment, test:
- ✅ Main demo page loads
- ✅ All OTP examples work
- ✅ Theme switcher functions
- ✅ Validation and events work correctly
- ✅ Mobile responsiveness

## Troubleshooting

### Issue: Page not loading
- Check that `demo.html` exists in root directory
- Verify `vercel.json` configuration

### Issue: JavaScript not working
- Ensure `otp-input.js` is in the same directory
- Check browser console for errors

### Issue: CDN resources not loading
- Check internet connection
- Verify CDN URLs are correct in `demo.html`

## Performance Optimization

Your static site should score high on:
- ✅ **Lighthouse Performance**: 95+
- ✅ **Fast Load Time**: <1s
- ✅ **Mobile Friendly**: 100%

## Monitoring

View analytics in Vercel Dashboard:
- Page views
- Response times
- Bandwidth usage
- Error logs

## Updating Your Deployment

### Via Git:
```bash
git add .
git commit -m "Update demo"
git push
```
Vercel auto-deploys within 30 seconds!

### Via CLI:
```bash
vercel --prod
```

## Cost

- **Free Tier**: Perfect for this project
  - Unlimited deployments
  - 100 GB bandwidth/month
  - Automatic HTTPS
  - Preview deployments

## Links

- 📖 [Vercel Documentation](https://vercel.com/docs)
- 🚀 [Vercel CLI Reference](https://vercel.com/docs/cli)
- 💬 [Vercel Community](https://github.com/vercel/vercel/discussions)

---

Your OTP Component demo will be live and accessible worldwide in under a minute! 🎉
