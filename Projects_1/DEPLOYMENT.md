# Deployment Guide

This guide will help you deploy the M.C DENTAL CLINIC application to GitHub Pages.

## Prerequisites

- A GitHub account
- Git installed on your local machine
- Basic knowledge of Git commands

## Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Name your repository (e.g., `clinic-appointment-system`)
5. Choose **Public** or **Private** (Public is free and works with GitHub Pages)
6. **DO NOT** initialize with README, .gitignore, or license (we already have these)
7. Click "Create repository"

## Step 2: Initialize Git and Push to GitHub

Open your terminal/command prompt in the project directory and run:

```bash
# Initialize Git repository
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: M.C DENTAL CLINIC Application"

# Rename branch to main (if needed)
git branch -M main

# Add GitHub repository as remote (replace with your repository URL)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git

# Push to GitHub
git push -u origin main
```

## Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on **Settings** (top menu)
3. Scroll down to **Pages** in the left sidebar
4. Under **Source**, select:
   - **Branch**: `main`
   - **Folder**: `/ (root)`
5. Click **Save**

## Step 4: Wait for Deployment

- GitHub Pages will build your site (usually takes 1-2 minutes)
- You'll see a green checkmark when deployment is complete
- Your site URL will be: `https://YOUR_USERNAME.github.io/YOUR_REPOSITORY_NAME/`

## Step 5: Access Your Live Site

Once deployed, visit:
```
https://YOUR_USERNAME.github.io/YOUR_REPOSITORY_NAME/
```

## Updating Your Site

After making changes:

```bash
git add .
git commit -m "Description of your changes"
git push
```

GitHub Pages will automatically rebuild and deploy your changes (usually within 1-2 minutes).

## Troubleshooting

### Site Not Loading
- Check that GitHub Pages is enabled in Settings > Pages
- Verify the branch is set to `main` and folder is `/ (root)`
- Wait a few minutes for initial deployment
- Check the Actions tab for any build errors

### 404 Errors
- Ensure `index.html` exists in the root directory
- Check that all file paths use relative paths (not absolute)
- Clear browser cache and try again

### Styling Not Loading
- Verify all CSS files are using relative paths
- Check browser console for any 404 errors on CSS files
- Ensure all file paths are correct relative to the root

## Alternative Deployment Options

### Netlify
1. Go to [Netlify](https://www.netlify.com/)
2. Sign up or log in
3. Drag and drop your project folder
4. Site is live instantly!

### Vercel
1. Go to [Vercel](https://vercel.com/)
2. Import your GitHub repository
3. Deploy automatically on every push

### Firebase Hosting
1. Install Firebase CLI: `npm install -g firebase-tools`
2. Run: `firebase init hosting`
3. Run: `firebase deploy`

## Notes

- This application uses **localStorage**, so data is stored in each user's browser
- Data is not shared across devices or browsers
- Clearing browser data will reset the application
- For production use, consider implementing a backend API

## Support

If you encounter issues:
1. Check the GitHub Actions tab for build errors
2. Review browser console for JavaScript errors
3. Verify all file paths are correct
4. Ensure all files are committed and pushed to GitHub

