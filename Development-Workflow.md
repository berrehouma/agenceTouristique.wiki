# 🔄 Git & GitHub Workflow Guide - Tourism Agency Platform PFE

## 📋 Table of Contents
1. [Understanding Our Workflow](#1-understanding-our-workflow)
2. [Setting Up Your Git Environment](#2-setting-up-your-git-environment)
3. [Daily Development Workflow](#3-daily-development-workflow)
4. [Making Pull Requests](#4-making-pull-requests)
5. [Complete Workflow Example](#5-complete-workflow-example)
6. [Quick Reference Checklist](#6-quick-reference-checklist)

---

## 1️⃣ Understanding Our Workflow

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

## 2️⃣ Setting Up Your Git Environment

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