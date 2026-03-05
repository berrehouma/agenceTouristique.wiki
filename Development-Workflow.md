# 🔄 Git & GitHub Workflow Guide - Tourism Agency Platform PFE

## 📋 Table of Contents
1. [Understanding Our Workflow](https://github.com/berrehouma/agenceTouristique/wiki/Development-Workflow/_edit#1%EF%B8%8F%E2%83%A3-understanding-our-workflow)
2. [Setting Up Your Git Environment](https://github.com/berrehouma/agenceTouristique/wiki/Development-Workflow/_edit#2%EF%B8%8F%E2%83%A3-setting-up-your-git-environment)
3. [Daily Development Workflow](https://github.com/berrehouma/agenceTouristique/wiki/Development-Workflow/_edit#3%EF%B8%8F%E2%83%A3-daily-development-workflow)
4. [Making Pull Requests](https://github.com/berrehouma/agenceTouristique/wiki/Development-Workflow/_edit#4%EF%B8%8F%E2%83%A3-making-pull-requests)
5. [Summary](https://github.com/berrehouma/agenceTouristique/wiki/Development-Workflow/_edit#-summary---the-simple-workflow)


---

# 1️⃣ Understanding Our Workflow

### Simple 3-Step Flow
<p align="center">
<img width="1008" height="1070" alt="Gemini_Generated_Image_vfe8jevfe8jevfe8" src="https://github.com/user-attachments/assets/c4813a0f-dbee-4631-acc2-b959a21013cf" /></p>


### Simple Rules:
- ✅ You ONLY work with **YOUR fork** (votreusername/agencetouristique)
- ✅ The main repo (berrehouma/agencetouristique) is READ-ONLY for you
- ✅ You'll **sync your fork on GitHub website** before starting work
- ✅ You'll **pull** from your fork to your PC
- ✅ You'll **push** to your fork from your PC
- ✅ You'll create **Pull Requests** from your fork to main repo

---

# 2️⃣ Setting Up Your Git Environment

### Step 1: Install Git on Your Local Machine

**For Windows:**
1. Download Git from [https://git-scm.com/download/win](https://git-scm.com/download/win)
2. Run the installer (keep all default options)
3. Open **Git Bash** (right-click anywhere → "Git Bash Here")

**For macOS:**
```bash
# Using Homebrew (if installed)
brew install git

# Or download from https://git-scm.com/download/mac
```

**For Linux:**
```bash
sudo apt-get update
sudo apt-get install git
```
### Step 2: Configure Git with Your Identity
🖥️ CLI METHOD (Terminal/Git Bash):
```bash
# Set your name (use your REAL NAME)
git config --global user.name "Votre Nom"

# Set your email (use the email linked to GitHub)
git config --global user.email "votre.email@example.com"

# Set default branch name to main
git config --global init.defaultBranch main

# Enable colorful output (easier to read)
git config --global color.ui auto

# Verify your configuration
git config --list
```

### 🖱️ VSCODE GUI METHOD:
* Open VS Code

* Press Ctrl+Shift+P (or Cmd+Shift+P on Mac)

* Type Git: Configure User Name and press Enter

* Enter your name

* Repeat for Git: Configure User Email

* To verify: View → SCM (Source Control) or click on Source Control icon in left sidebar

### Step 3: Fork the Main Project (DO THIS ONCE)
A fork is your personal copy of the main project on GitHub.
1. Go to the main repository:
```text
https://github.com/berrehouma/agencetouristique
```

2. **Click the "Fork" button** (top-right corner)
* ⭐ This creates a copy under YOUR GitHub account

* Your fork URL will be: https://github.com/VOTRE_USERNAME/agencetouristique

After forking, you'll be redirected to YOUR fork

### Step 4: Clone YOUR Fork to Local Machine
Cloning = downloading the project from YOUR fork to your computer:

🖥️ CLI METHOD:
```bash 
# Clone YOUR fork (NOT the main repo!)
git clone https://github.com/VOTRE_USERNAME/agencetouristique.git

# Navigate into the project folder
cd agencetouristique

# See what you have
ls -la
```

### 🖱️ VSCODE GUI METHOD:
1. Open VS Code

2. Press Ctrl+Shift+P (or Cmd+Shift+P on Mac)

3. Type Git: Clone and press Enter

4. Paste your fork URL: https://github.com/VOTRE_USERNAME/agencetouristique.git

5. Choose a folder on your computer to save the project

6. Click "Open" when prompted

### Step 5: Set Up Remotes (DO THIS ONCE)

We'll set up ONLY ONE remote - origin pointing to YOUR fork:

🖥️ CLI METHOD:
```bash
# Check current remote connections
git remote -v
# You should see 'origin' pointing to YOUR fork

# If you don't see origin, add it:
git remote add origin https://github.com/VOTRE_USERNAME/agencetouristique.git

# Verify
git remote -v
```
You should see:
```bash
origin   https://github.com/votreusername/agencetouristique.git (fetch)
origin   https://github.com/votreusername/agencetouristique.git (push)
```
### 🖱️ VSCODE GUI METHOD:
1. Open the cloned project in VS Code

2. Click on Source Control icon (or press Ctrl+Shift+G)

3. Click on "..." (more actions) at the top of Source Control panel

4. Select "Remote" → "Add Remote"

5. Enter name: origin

6. Enter URL: https://github.com/VOTRE_USERNAME/agencetouristique.git

7. To verify: Click on "..." → "Remote" → "Show Remote"

# 3️⃣ Daily Development Workflow

Every Day Before Starting Work:

### **Step 1: Sync Your Fork on GitHub Website (EASY!)**

This is the KEY STEP - you do this on [GitHub.com](https://github.com/):

1. Open your browser and go to YOUR fork:
```
https://github.com/VOTRE_USERNAME/agencetouristique
```
2. **Click "Sync fork" button** (you'll see it near the top)

> * If it says "This branch is up to date" → you're good!

> * If it says "This branch is behind" → click "Update branch"

3. **Wait** a few seconds while GitHub syncs your fork

4. **Verify you see:** "This branch is up to date with berrehouma/agencetouristique"

**That's it!** Your fork on GitHub is now updated with all latest changes from the main project.

## **Step 2: Pull the Updates to Your Local Machine**
🖥️ CLI METHOD:
```bash
# Make sure you're on main branch
git checkout main

# Pull the latest changes from YOUR fork
git pull origin main

# Your local code is now updated!
```

**🖱️ VSCODE GUI METHOD:**
1. Open VS Code

2. Click on Source Control icon (or press Ctrl+Shift+G)

3. Make sure you're on main branch (check bottom-left corner)

4. Click on "..." (more actions)

5. Select "Pull" → "Pull from..."

6. Select origin as remote and main as branch

7. VS Code will show progress and completion message

### Step 3: Create a New Branch for Your Feature
🖥️ CLI METHOD:
```bash
# Create and switch to a new branch
git checkout -b feature/issue-8-user-schema

# NEVER work on main branch!
```
**🖱️ VSCODE GUI METHOD:**
1. Click on the branch name in bottom-left corner (it says main)

2. Select "Create new branch..." from the dropdown

3. Enter branch name: feature/issue-8-user-schema

4. Press Enter

5. VS Code automatically switches to your new branch

**Branch Naming Convention**

Always use this format:


```text
feature/issue-NUMBER-short-description
bugfix/issue-NUMBER-short-description
docs/issue-NUMBER-short-description
```
**While You Work:**

```text
# Check what files you changed
git status

# See what's in your code
git diff

# Add specific files when ready
git add src/models/User.js
git add src/controllers/authController.js

# Or add ALL changed files (be careful!)
git add .

# Commit with descriptive message
git commit -m "Issue #8: Create User schema with roles"
```
**🖱️ VSCODE GUI METHOD:**
1. Check changes: In Source Control panel, you'll see all changed files with M (modified) or U (untracked)

2. Review changes: Click on any file to see the diff (what changed)

3. Stage files:

> * Hover over a file and click + to stage individual files

> * Or click + next to "Changes" to stage all files

4. Commit:

> * Type your commit message in the text box

> * Press Ctrl+Enter (or click the checkmark icon) to commit

# Push Your Work to YOUR Fork:
🖥️ CLI METHOD:
```bash
# First push (branch doesn't exist on GitHub yet)
git push origin feature/issue-8-user-schema

# After this, GitHub will show a link to create a Pull Request
# Subsequent pushes to same branch
git push origin feature/issue-8-user-schema
```
**🖱️ VSCODE GUI METHOD:**
1. After committing, you'll see a "Publish Branch" button in Source Control panel

2. Click "Publish Branch" (or click "..." → "Push")

3. VS Code will show a notification when push is successful

4. A link will appear to "Create Pull Request" - click it!

## 4️⃣ Making Pull Requests
What is a Pull Request (PR)?
A PR is how you ask the project owner to pull your changes into the main project. It's where code review happens.

**Step-by-Step PR Creation**

### Step 1: Push Your Branch (as shown above)
### Step 2: Create PR on GitHub
 **From VS Code (after push):**

1. Click the "Create Pull Request" link that appears after push

2. This opens GitHub in your browser with PR form pre-filled

**From GitHub Website:**

1. Go to YOUR fork on GitHub: https://github.com/VOTRE_USERNAME/agencetouristique

2. You'll see a yellow banner: "feature/issue-8-user-schema had recent pushes"

3. Click **"Compare & pull request"**

OR manually:

1.Go to YOUR fork**

2. Click "Pull requests" tab

3. Click "New pull request"

4. GitHub automatically sets:

> *Base repository: berrehouma/agencetouristique (main project)

> *Base branch: main

5. Head repository: VOTRE_USERNAME/agencetouristique (your fork)

6. Compare branch: feature/issue-8-user-schema (your branch)


OR manually:

Go to YOUR fork

Click "Pull requests" tab

Click "New pull request"

GitHub automatically sets:

Base repository: berrehouma/agencetouristique (main project)

Base branch: main

Head repository: VOTRE_USERNAME/agencetouristique (your fork)

Compare branch: feature/issue-8-user-schema (your branch)

### Step 3: Write a Perfect PR Description
```markdown
# Pull Request: Issue #8 - User Schema

## 📝 Description
This PR implements the User schema with role-based access control.

## ✅ Changes Made
- [x] Created User model with email, password, role fields
- [x] Added email validation and uniqueness constraint
- [x] Implemented role enum (client, admin, hotel, manager)
- [x] Set up automatic timestamps

## 🔗 Related Issue
Closes #8

## 🧪 How to Test
1. Pull this branch locally
2. Run `npm install`
3. Test creating a user via Postman:
   POST /api/users
   Body: { "email": "test@test.com", "password": "123456", "role": "client" }
4. Check MongoDB to verify user was created

## 📸 Screenshots
<!-- If UI changes, add screenshots here -->
```

**After PR Review**

If reviewer requests changes:

**🖥️ CLI METHOD:**
```bash
# Make changes locally
git add .
git commit -m "Issue #8: Fix requested changes - update validation"
git push origin feature/issue-8-user-schema
```

**🖱️ VSCODE GUI METHOD:**
1. Make the requested changes

2. Stage the changed files (click + next to files)

3. Commit with message (e.g., "Issue #8: Fix requested changes")

4. Click "..." → "Push" (or use Ctrl+Shift+P → "Git: Push")

5. The PR automatically updates with your new commits!

# 🎯 Summary - The Simple Workflow
1. 🌐 SYNC ON GITHUB WEBSITE (click "Sync fork")
2. 💻 PULL in VS Code (Source Control → Pull)
3. 🌿 CREATE branch (click branch name → Create new branch)
4. ✏️ WRITE code (make your changes)
5. ✅ COMMIT (stage files + write message + commit)
6. 📤 PUSH (Publish Branch or Push)
7. 🔀 CREATE PR (click the link or go to GitHub)
8. 💬 WAIT for review and merge
9. 🔄 REPEAT from step 1!