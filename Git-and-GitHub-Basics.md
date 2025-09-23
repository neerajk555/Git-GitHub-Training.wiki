## Objective
Learn how to create a local Git repository, add files, and push them to GitHub.

## Prerequisites
- Ubuntu operating system
- Git installed (`sudo apt-get install git`)
- GitHub account
- Basic terminal knowledge

## Steps

### 1. Configure Git (if not done before)
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### 2. Create a New Directory for Your Project
```bash
mkdir my-first-repo
cd my-first-repo
```

### 3. Initialize a New Git Repository
```bash
git init
```

### 4. Create Some Sample Files
```bash
# Create a README file
echo "# My First Repository" > README.md

# Create a simple Python file
echo "print('Hello, Git!')" > hello.py

# Create an HTML file
echo "<html><body><h1>Hello Git!</h1></body></html>" > index.html
```

### 5. Check Repository Status
```bash
git status
```

### 6. Stage Files for Commit
```bash
# Add all files
git add .

# Or add files individually
git add README.md
git add hello.py
git add index.html
```

### 7. Create Your First Commit
```bash
git commit -m "Initial commit: Add README, Python script, and HTML file"
```

### 8. Create a New Repository on GitHub
1. Go to [GitHub](https://github.com)
2. Click the '+' icon in the top right
3. Select 'New repository'
4. Name your repository 'my-first-repo'
5. Leave it public
6. Don't initialize with README (since we already have one)
7. Click 'Create repository'

### 9. Link Local Repository to GitHub
```bash
# Replace YOUR-USERNAME with your GitHub username
git remote add origin https://github.com/YOUR-USERNAME/my-first-repo.git
```

### 10. Push Your Code to GitHub
```bash
# Push the main branch to GitHub
git push -u origin main
```

### 11. Verify Your Push
1. Go to your GitHub repository page
2. Refresh the page
3. You should see your files: README.md, hello.py, and index.html

## Common Issues and Solutions

### If 'main' Branch Doesn't Work
Some Git installations might still use 'master' as the default branch name. If the above push command fails, try:
```bash
git push -u origin master
```

### If Push Is Rejected
If GitHub repository has changes that aren't in your local repository:
```bash
# Pull the changes first
git pull origin main
# Then push
git push origin main
```

## Next Steps
- Make some changes to your files
- Use `git status` to check changes
- Stage changes with `git add`
- Commit changes with `git commit`
- Push changes with `git push`

## Verification
✅ You should now see your repository on GitHub with:
- README.md file
- hello.py file
- index.html file
- All files should contain the content we created
