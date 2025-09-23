## Prerequisites
- Ubuntu operating system
- Git installed on your system
- GitHub account
- Internet connection

## Steps

### 1. Install Git (if not already installed)
```bash
sudo apt update
sudo apt install git -y
```

### 2. Configure Git
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### 3. Create a New Repository on GitHub
1. Open your web browser and go to [GitHub](https://github.com)
2. Log in to your GitHub account
3. Click the "+" icon in the top-right corner
4. Select "New repository"
5. Fill in the repository details:
   - Repository name (e.g., "my-first-repo")
   - Description (optional)
   - Choose Public or Private
   - Check "Initialize this repository with a README"
6. Click "Create repository"

### 4. Clone the Repository
1. On your new repository page, click the green "Code" button
2. Copy the HTTPS URL (looks like: https://github.com/username/my-first-repo.git)
3. Open terminal in Ubuntu
4. Navigate to where you want to clone the repository:
```bash
cd ~/Documents
```
5. Clone the repository:
```bash
git clone https://github.com/username/my-first-repo.git
```

### 5. Verify the Clone
```bash
cd my-first-repo
ls -la
git status
```

## Expected Results
- You should see the repository files in your local directory
- `git status` should show that you're on branch `main` and working tree is clean

## Common Issues and Solutions
1. **Permission denied error**
   - Ensure you're using the correct GitHub credentials
   - Check if you have the necessary permissions for the repository

2. **SSL Certificate error**
   - Update your CA certificates:
   ```bash
   sudo apt-get install ca-certificates
   ```

3. **Authentication failed**
   - Verify your GitHub credentials
   - Consider using SSH keys for authentication

## Next Steps
- Create new files in your repository
- Make changes to existing files
- Commit and push changes back to GitHub

## Additional Resources
- [GitHub Documentation](https://docs.github.com)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com)
