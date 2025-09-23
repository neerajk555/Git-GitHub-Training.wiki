## Objective
Learn how to create, manage, rename, and delete branches in Git.

## Prerequisites
- Ubuntu operating system
- Git installed on your system
- GitHub account
- Basic understanding of Git commands
- Internet connection

## Steps

### 1. Create a New Repository
1. Go to [GitHub](https://github.com)
2. Click the "+" icon in the top-right corner
3. Select "New repository"
4. Fill in the repository details:
   - Repository name (e.g., "branch-practice")
   - Description (optional)
   - Choose Public or Private
   - Initialize with a README
5. Click "Create repository"

### 2. Clone the GitHub Repository
1. On your new repository page, click the green "Code" button
2. Copy the HTTPS URL
3. Open terminal and navigate to your desired directory:
```bash
cd ~/Documents
```
4. Clone the repository:
```bash
git clone https://github.com/your-username/branch-practice.git
cd branch-practice
```

### 3. List All Branches
1. List local branches:
```bash
git branch
```

2. List all branches (local and remote):
```bash
git branch -a
```

3. List remote branches only:
```bash
git branch -r
```

### 4. Create a New Branch
1. Create a new branch:
```bash
git branch feature-branch
```

2. Create and switch to the new branch in one command:
```bash
git checkout -b development-branch
```

Alternative using newer Git syntax:
```bash
git switch -c new-feature-branch
```

### 5. Verify Branch Creation
1. List all branches (the current branch will be marked with an asterisk):
```bash
git branch
```

2. Check your current branch:
```bash
git status
```

### 6. Rename an Existing Branch
1. If you're on the branch you want to rename:
```bash
git branch -m new-branch-name
```

2. To rename a different branch:
```bash
git branch -m old-branch-name new-branch-name
```

3. If you've already pushed the branch to remote:
```bash
git push origin -u new-branch-name
git push origin --delete old-branch-name
```

### 7. Delete a Branch
1. Delete a local branch:
```bash
git branch -d branch-name
```

2. Force delete a branch (if changes are not merged):
```bash
git branch -D branch-name
```

3. Delete a remote branch:
```bash
git push origin --delete branch-name
```

### 8. Verify Branch Deletion
1. Check local branches:
```bash
git branch
```

2. Check remote branches:
```bash
git branch -r
```

## Practice Exercise
1. Create a new repository named "branch-practice"
2. Clone it to your local machine
3. Create three new branches:
   - development
   - feature-1
   - bugfix-1
4. List all branches
5. Rename feature-1 to feature-login
6. Delete bugfix-1
7. Verify your changes

## Expected Results
- You should see the correct branches listed when using `git branch`
- The renamed branch should appear with its new name
- Deleted branches should no longer appear in the list

## Common Issues and Solutions

### 1. Cannot Delete Branch
Error: "branch not fully merged"
Solution: 
- Ensure changes are merged, or
- Use force delete: `git branch -D branch-name`

### 2. Branch Already Exists
Error: "branch already exists"
Solution:
- Choose a different branch name, or
- Delete the existing branch first

### 3. Cannot Rename Branch
Error: "cannot rename branch"
Solution:
- Ensure you have the right permissions
- Make sure you're not on the branch you're trying to rename
- Commit or stash changes first

## Best Practices
1. Use descriptive branch names
2. Follow branch naming conventions:
   - feature/ for new features
   - bugfix/ for bug fixes
   - hotfix/ for urgent fixes
3. Delete branches after merging
4. Keep your branch list clean and organized
5. Always verify branch operations

## Additional Resources
- [Git Branching Documentation](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
- [GitHub Flow Guide](https://guides.github.com/introduction/flow/)
- [Git Branch Command Reference](https://git-scm.com/docs/git-branch)
