# GitHub Setup Checklist

Follow these steps to deploy your project to GitHub:

## ✅ Step 1: Create GitHub Repository

1. Go to https://github.com/new
2. Repository name: `clinic-appointment-system` (or your preferred name)
3. Description: "M.C DENTAL CLINIC - Appointment Management System"
4. Choose **Public** (required for free GitHub Pages)
5. **DO NOT** check "Initialize with README" (we already have one)
6. Click "Create repository"

## ✅ Step 2: Initialize Git (if not already done)

Open PowerShell or Command Prompt in your project folder:

```powershell
# Navigate to project directory
cd "C:\Users\justi\Desktop\Justine\Programs\Projects_1"

# Initialize Git
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: M.C DENTAL CLINIC Application"

# Add remote repository (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/clinic-appointment-system.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## ✅ Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top right)
3. Click **Pages** in the left sidebar
4. Under **Source**:
   - Branch: Select **main**
   - Folder: Select **/ (root)**
5. Click **Save**

## ✅ Step 4: Wait for Deployment

- Wait 1-2 minutes for GitHub Pages to build
- Check the **Actions** tab to see build progress
- When complete, you'll see a green checkmark

## ✅ Step 5: Access Your Site

Your live site will be available at:
```
https://YOUR_USERNAME.github.io/clinic-appointment-system/
```

## 🔄 Updating Your Site

After making changes to your code:

```powershell
git add .
git commit -m "Description of changes"
git push
```

GitHub Pages will automatically rebuild and deploy (usually within 1-2 minutes).

## 📝 Notes

- All file paths are relative, so they work on GitHub Pages
- The `index.html` in the root redirects to `home/index.html`
- Data is stored in localStorage (client-side only)
- No backend server required

## 🐛 Troubleshooting

**Site shows 404:**
- Verify GitHub Pages is enabled in Settings
- Check that the branch is `main` and folder is `/ (root)`
- Wait a few minutes and refresh

**Styles not loading:**
- Check browser console for errors
- Verify all CSS file paths are correct
- Clear browser cache

**Need help?**
- Check the Actions tab for build errors
- Review [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed instructions

