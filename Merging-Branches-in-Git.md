## Objective
Learn how to create a new branch, make changes, and merge it back into the main branch.

## Prerequisites
- Ubuntu operating system
- Git installed on your system
- GitHub account
- Existing Git repository
- Basic understanding of Git commands

## Tools Required
- Git

## Steps

### 1. Create a New Branch
1. Ensure you're in your repository's directory
2. Check current branch and status:
```bash
git status
```

3. Create and switch to a new branch:
```bash
git checkout -b feature-branch
```

4. Verify you're on the new branch:
```bash
git branch
```

### 2. Create a New File in the New Branch
1. Create a new file:
```bash
touch new-feature.txt
```

2. Add some content to the file:
```bash
echo "This is a new feature" > new-feature.txt
```

3. Stage the new file:
```bash
git add new-feature.txt
```

4. Commit the changes:
```bash
git commit -m "Add new feature file"
```

### 3. Switch to the Main Branch
1. Switch back to the main branch:
```bash
git checkout main
```

2. Verify you're on the main branch:
```bash
git status
```

### 4. Merge the Branches
1. Ensure you're on the main branch and it's up to date:
```bash
git checkout main
git pull origin main
```

2. Merge the feature branch into main:
```bash
git merge feature-branch
```

### 5. Push Changes to Remote Repository
1. Push the merged changes to remote:
```bash
git push origin main
```

## Verification Steps
1. Check the status of your repository:
```bash
git status
```

2. View the commit history to confirm the merge:
```bash
git log --graph --oneline --decorate
```

## Common Issues and Solutions

### 1. Merge Conflicts
If you encounter merge conflicts:

1. Check which files have conflicts:
```bash
git status
```

2. Open the conflicted files and look for conflict markers:
```
<<<<<<< HEAD
Your changes
=======
Changes from feature branch
>>>>>>> feature-branch
```

3. Resolve conflicts by editing the files
4. Stage the resolved files:
```bash
git add <resolved-file>
```

5. Complete the merge:
```bash
git commit -m "Resolve merge conflicts"
```

### 2. Abort a Merge
If you need to cancel a merge in progress:
```bash
git merge --abort
```

### 3. Wrong Branch Merged
If you merged the wrong branch:
1. Reset to the state before the merge:
```bash
git reset --hard HEAD~1
```
2. Verify the reset:
```bash
git status
```

## Best Practices
1. Always pull the latest changes before merging
2. Create meaningful commit messages
3. Test your changes before merging
4. Use feature branches for new development
5. Delete feature branches after successful merges
6. Review changes before merging

## Practice Exercise
1. Create a new branch called "add-readme"
2. Create or modify README.md file
3. Commit your changes
4. Switch to main branch
5. Merge the "add-readme" branch
6. Push changes to remote
7. Delete the "add-readme" branch

## Expected Results
- The new file should appear in the main branch
- Git log should show the merge commit
- Remote repository should be updated with all changes
- No merge conflicts (if steps followed correctly)

## Additional Resources
- [Git Merge Documentation](https://git-scm.com/docs/git-merge)
- [Git Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [Resolving Merge Conflicts](https://docs.github.com/en/github/collaborating-with-pull-requests/addressing-merge-conflicts)

## Clean Up
After completing the exercise:
1. Delete the feature branch locally:
```bash
git branch -d feature-branch
```

2. Delete the feature branch remotely:
```bash
git push origin --delete feature-branch
```
