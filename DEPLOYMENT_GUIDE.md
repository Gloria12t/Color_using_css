# Deployment Guide

## Step 1: Install Dependencies
```bash
npm install
```

## Step 2: Update package.json
Change the "homepage" field to:
```
"homepage": "https://YOUR_GITHUB_USERNAME.github.io/YOUR_REPO_NAME"
```

## Step 3: Create GitHub Repo and Push
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

## Step 4: Deploy
```bash
npm run deploy
```

Your site will be live at: https://YOUR_USERNAME.github.io/YOUR_REPO_NAME

Wait 2-5 minutes for first deployment.

## Troubleshooting
- If blank page: Check homepage URL in package.json
- If 404: Go to Settings → Pages → Set source to gh-pages branch