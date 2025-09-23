## Objective
Learn how to create a pull request by forking a repository, making changes, and contributing back to the original project.

## Prerequisites
- Ubuntu operating system
- Git installed on your system
- GitHub account
- Basic understanding of Git commands
- Internet connection

## Steps

### 1. Create a Fork
1. Navigate to the original repository on GitHub that you want to contribute to
2. Click the "Fork" button in the top-right corner
3. Wait for GitHub to complete the forking process
4. You'll be redirected to your fork of the repository

### 2. Clone your Fork
1. On your forked repository page, click the green "Code" button
2. Copy the HTTPS URL of your fork
3. Open terminal in Ubuntu
4. Navigate to your desired directory:
```bash
cd ~/Documents
```
5. Clone your forked repository:
```bash
git clone https://github.com/your-username/repository-name.git
cd repository-name
```

### 3. Sync Fork with the Original Repository
1. Add the original repository as an upstream remote:
```bash
git remote add upstream https://github.com/original-owner/repository-name.git
```

2. Verify the new upstream repository:
```bash
git remote -v
```

3. Fetch all branches and their respective commits:
```bash
git fetch upstream
```

4. Check out your fork's local main branch:
```bash
git checkout main
```

5. Merge changes from upstream/main into your local main branch:
```bash
git merge upstream/main
```

### 4. Make and Push Your Changes
1. Create a new branch for your feature/fix:
```bash
git checkout -b feature-branch-name
```

2. Make your changes using your preferred text editor

3. Stage your changes:
```bash
git add .
```

4. Commit your changes:
```bash
git commit -m "Description of the changes made"
```

5. Push your changes to your fork:
```bash
git push origin feature-branch-name
```

### 5. Create a Pull Request
1. Go to your fork on GitHub
2. Click the "Compare & pull request" button
3. Ensure the following settings are correct:
   - Base repository: original repository
   - Base branch: main (or default branch)
   - Head repository: your fork
   - Compare branch: your feature branch
4. Fill in the pull request details:
   - Title: Brief description of your changes
   - Description: Detailed explanation of changes and why they're needed
5. Click "Create pull request"

## Verification Steps
1. Check that your pull request appears in the original repository's "Pull requests" tab
2. Verify that all your changes are included
3. Ensure any automated checks pass
4. Wait for repository maintainers to review your changes

## Common Issues and Solutions

### 1. Fork Out of Sync
If your fork is out of date:
```bash
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

### 2. Merge Conflicts
If you encounter merge conflicts:
1. Sync your fork with the upstream repository
2. Resolve conflicts locally
3. Commit resolved changes
4. Push updated changes

### 3. Permission Issues
- Ensure you have proper access to the repository
- Verify your GitHub credentials
- Check if you're working in the correct branch

## Best Practices
1. Always create a new branch for each pull request
2. Keep changes focused and minimal
3. Write clear commit messages
4. Follow the project's contribution guidelines
5. Respond promptly to review comments

## Additional Resources
- [GitHub Pull Request Documentation](https://docs.github.com/en/github/collaborating-with-pull-requests)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com)
