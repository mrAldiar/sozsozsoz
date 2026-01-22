# How to Upload QazaqWordle to GitHub

## 📋 Prerequisites

- Git installed on your computer ([download here](https://git-scm.com/downloads))
- GitHub account ([sign up here](https://github.com/join))

---

## 🚀 Method 1: Using GitHub Desktop (Easiest)

### Step 1: Install GitHub Desktop
- Download from: https://desktop.github.com/
- Install and sign in with your GitHub account

### Step 2: Create Repository
1. Open GitHub Desktop
2. Click **File** → **New Repository**
3. Fill in:
   - **Name**: `qazaq-wordle` (or your preferred name)
   - **Description**: `Daily Kazakh word guessing game - Wordle clone`
   - **Local Path**: Choose where you want to store it
   - Check "Initialize with README" (optional)
   - Choose "None" for license (or MIT if you prefer)
4. Click **Create Repository**

### Step 3: Add Your Files
1. Copy all files from `kazakh-wordle-complete/` folder
2. Paste into the repository folder GitHub Desktop created
3. GitHub Desktop will show all the new files

### Step 4: Commit and Push
1. In GitHub Desktop, you'll see all files listed
2. Add commit message: `Initial commit - Complete Kazakh Wordle game`
3. Click **Commit to main**
4. Click **Publish repository** button
5. Choose:
   - Keep code private or make it public
   - Click **Publish repository**

✅ Done! Your project is now on GitHub!

---

## 💻 Method 2: Using Command Line

### Step 1: Navigate to Project Folder
```bash
cd kazakh-wordle-complete
```

### Step 2: Initialize Git
```bash
# Initialize git repository
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial commit - Complete Kazakh Wordle game"
```

### Step 3: Create GitHub Repository
1. Go to https://github.com/new
2. Fill in:
   - **Repository name**: `qazaq-wordle`
   - **Description**: `Daily Kazakh word guessing game - Wordle clone`
   - **Public** or **Private**: Your choice
   - **DO NOT** initialize with README (you already have one)
3. Click **Create repository**

### Step 4: Push to GitHub
GitHub will show you commands. Use these:

```bash
# Add GitHub as remote
git remote add origin https://github.com/YOUR-USERNAME/qazaq-wordle.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Replace `YOUR-USERNAME` with your actual GitHub username.

✅ Done! Visit your repository at: `https://github.com/YOUR-USERNAME/qazaq-wordle`

---

## 🌐 Method 3: Upload Files Directly (Simplest)

### Step 1: Create New Repository
1. Go to https://github.com/new
2. Fill in:
   - **Repository name**: `qazaq-wordle`
   - **Description**: `Daily Kazakh word guessing game`
   - Make it **Public** or **Private**
3. Click **Create repository**

### Step 2: Upload Files
1. On the repository page, click **uploading an existing file**
2. Drag and drop the entire `kazakh-wordle-complete` folder
3. Or click **choose your files** and select all files
4. Add commit message: `Initial commit`
5. Click **Commit changes**

✅ Done!

---

## 📝 After Uploading

### 1. Add Repository Description
On your repository page:
- Click the **⚙️ gear icon** next to "About"
- Add description: "Daily Kazakh Wordle - Guess the 5-letter Kazakh word"
- Add website (if deployed)
- Add topics: `wordle`, `kazakh`, `game`, `typescript`, `react`
- Click **Save changes**

### 2. Update README (Optional)
Add this to the top of README.md:

```markdown
# QazaqWordle - Қазақша Wordle 🇰🇿

[![Live Demo](https://img.shields.io/badge/demo-live-success)](YOUR-DEMO-URL)
[![GitHub](https://img.shields.io/github/license/YOUR-USERNAME/qazaq-wordle)](LICENSE)

Daily Kazakh word guessing game with 6,345+ words.

[**Play Now →**](YOUR-DEMO-URL)
```

### 3. Create GitHub Pages (Free Hosting!)

#### Option A: Using GitHub Actions (Recommended)

1. Create `.github/workflows/deploy.yml`:
```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          
      - name: Install dependencies
        run: npm install
        
      - name: Build
        run: npm run build
        
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

2. Commit and push this file
3. Go to repository **Settings** → **Pages**
4. Under "Source", select `gh-pages` branch
5. Click **Save**

Your game will be live at: `https://YOUR-USERNAME.github.io/qazaq-wordle`

#### Option B: Manual Deployment

```bash
# Build the project
npm run build

# Install gh-pages package
npm install -g gh-pages

# Deploy to GitHub Pages
gh-pages -d dist
```

Then enable GitHub Pages in Settings → Pages → Source: `gh-pages` branch

---

## 🔒 .gitignore File

The project already includes `.gitignore`. Make sure it has:

```
node_modules
dist
dist-ssr
*.local
.DS_Store
```

This prevents uploading unnecessary files.

---

## 📊 Repository Settings (Recommended)

### 1. Add Topics
Go to repository page → Click **⚙️** next to About → Add:
- `wordle`
- `kazakh`
- `typescript`
- `react`
- `vite`
- `game`
- `wordle-clone`

### 2. Add License (Optional)
1. Click **Add file** → **Create new file**
2. Name it `LICENSE`
3. Click **Choose a license template**
4. Select **MIT License** (most common for open source)
5. Click **Review and submit**
6. Commit the file

### 3. Add Social Preview (Optional)
1. Go to repository **Settings**
2. Scroll to **Social preview**
3. Upload an image (1280×640px) showing your game
4. Click **Save**

---

## 🔄 Making Updates Later

After uploading, when you make changes:

### Using GitHub Desktop:
1. Make your changes to files
2. GitHub Desktop will show changes
3. Add commit message
4. Click **Commit to main**
5. Click **Push origin**

### Using Command Line:
```bash
# Save changes
git add .
git commit -m "Description of changes"
git push
```

---

## 🎯 Complete Workflow Example

```bash
# 1. Navigate to project
cd kazakh-wordle-complete

# 2. Initialize git
git init
git add .
git commit -m "Initial commit - Complete Kazakh Wordle"

# 3. Create repository on GitHub (via website)
# Then connect it:
git remote add origin https://github.com/YOUR-USERNAME/qazaq-wordle.git
git branch -M main
git push -u origin main

# 4. Set up automatic deployment (optional)
# Create .github/workflows/deploy.yml as shown above
git add .github/workflows/deploy.yml
git commit -m "Add GitHub Pages deployment"
git push

# 5. Your game is now live at:
# https://YOUR-USERNAME.github.io/qazaq-wordle
```

---

## 📱 Share Your Project

After uploading, share:
- Repository URL: `https://github.com/YOUR-USERNAME/qazaq-wordle`
- Live game (if deployed): `https://YOUR-USERNAME.github.io/qazaq-wordle`

Add to README:
```markdown
## 🎮 Play Online
Visit: https://YOUR-USERNAME.github.io/qazaq-wordle

## 📦 Source Code
GitHub: https://github.com/YOUR-USERNAME/qazaq-wordle
```

---

## ⚡ Quick Commands Reference

```bash
# Clone your repository later
git clone https://github.com/YOUR-USERNAME/qazaq-wordle.git

# Update repository
git pull

# Make changes
git add .
git commit -m "Your change description"
git push

# Create new branch
git checkout -b feature-name

# View status
git status

# View commit history
git log
```

---

## 🆘 Troubleshooting

### Error: "fatal: remote origin already exists"
```bash
git remote remove origin
git remote add origin https://github.com/YOUR-USERNAME/qazaq-wordle.git
```

### Error: "Please tell me who you are"
```bash
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```

### Error: "Updates were rejected"
```bash
git pull origin main --rebase
git push
```

### Large files error (words.json might be large)
If words.json is over 100MB, use Git LFS:
```bash
git lfs install
git lfs track "*.json"
git add .gitattributes
git commit -m "Add Git LFS"
```

---

## 🎓 Learn More

- [GitHub Guides](https://guides.github.com/)
- [Git Handbook](https://guides.github.com/introduction/git-handbook/)
- [GitHub Pages Docs](https://docs.github.com/en/pages)

---

## ✅ Checklist

Before uploading, make sure:
- [ ] All files are in the folder
- [ ] `.gitignore` exists
- [ ] `README.md` is complete
- [ ] Project builds successfully (`npm run build`)
- [ ] No sensitive data (API keys, passwords)
- [ ] node_modules is NOT included (it's in .gitignore)

---

**Need help?** GitHub has excellent documentation and a supportive community!

🎉 **Your Kazakh Wordle will soon be on GitHub!** 🇰🇿
