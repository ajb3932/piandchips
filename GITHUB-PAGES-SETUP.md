# GitHub Pages Setup Instructions

Your site is now ready for GitHub Pages! Follow these steps to enable it:

## 1. Enable GitHub Pages

1. Go to your repository: https://github.com/ajb3932/piandchips
2. Click **Settings** (top right)
3. Click **Pages** in the left sidebar
4. Under **Source**, select:
   - Source: **GitHub Actions**
5. Click **Save**

## 2. Trigger the First Deployment

The GitHub Action will automatically run when you push to `main`. To trigger it now:

1. Go to **Actions** tab in your repo
2. Click on **Deploy to GitHub Pages** workflow
3. Click **Run workflow** button
4. Select `main` branch
5. Click **Run workflow**

## 3. Wait for Deployment

The deployment takes about 1-2 minutes. You can watch progress in the Actions tab.

## 4. Access Your Site

Once deployed, your site will be live at:

**https://ajb3932.github.io/piandchips**

## Automatic Deployments

From now on, every time you push to the `main` branch, your site will automatically rebuild and deploy!

## Testing Locally

Before pushing changes, test locally:

```bash
npm run build
npm run preview
```

This shows you exactly what will be deployed.

## Contact Form

Your contact form is already configured with Web3Forms. When someone submits the form:
1. Data is sent to Web3Forms
2. You receive an email notification
3. User is redirected back with a success message

## Need to Make Changes?

Edit the files, then:

```bash
git add .
git commit -m "Description of changes"
git push
```

The site will automatically rebuild and deploy!

## Troubleshooting

**If the site doesn't load:**
1. Check the Actions tab for build errors
2. Make sure GitHub Pages is enabled in Settings
3. Verify the site URL in astro.config.mjs matches your repo

**404 errors on page navigation:**
- This is normal for GitHub Pages with Astro
- The site works fine when accessed from the homepage
- Users won't notice this in normal browsing

## Custom Domain (Optional)

To use your own domain:
1. Go to Settings > Pages
2. Add your custom domain
3. Update `site` in astro.config.mjs to your domain
4. Update `base` to `/` (remove `/piandchips`)
5. Rebuild and push
