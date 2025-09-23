## Understanding Git Fundamentals
Git is a distributed version control system that helps track changes in source code during software development. It allows multiple developers to work together on the same project while maintaining a complete history of changes.

## Basic Git Configuration
Before you start using Git, you need to configure your identity. These configurations are used in commit messages to identify who made the changes.

```bash
# Set your username globally (used in commit messages)
git config --global user.name "Your Name"       
# This name will appear in your commit history and is visible to others

# Set your email globally (used for commit identification)
git config --global user.email "email@example.com"  
# Use the same email as your GitHub account for proper integration

# View all configurations
git config --list                               
# Useful for verifying your settings and troubleshooting

# Set configurations for a specific repository only (omit --global)
git config user.name "Your Name"
git config user.email "email@example.com"

# Set your default branch name
git config --global init.defaultBranch main
# Modern practice is to use 'main' instead of 'master'
```

## Repository Operations
Understanding how to create, clone, and manage repositories is fundamental to using Git.

```bash
# Initialize a new Git repository
git init                    
# Creates a new .git directory in your project folder
# This command transforms a regular directory into a Git repository
# All Git's tracking information will be stored in the .git directory

# Clone an existing repository
git clone [url]            
# Downloads a complete copy of a remote repository
# Includes all files, branches, and commit history
# Example: git clone https://github.com/username/repository.git
# You can also specify a different directory name:
# git clone [url] my-project-name

# Add a remote repository
git remote add origin [url]  
# 'origin' is the conventional name for the primary remote repository
# This links your local repository with a remote one
# Essential for pushing your changes to GitHub
# Example: git remote add origin https://github.com/username/repository.git

# View all remote repositories
git remote -v              
# Shows URLs of remote repositories
# Displays both fetch (download) and push (upload) URLs
# Useful for verifying remote connections
# Shows all remotes if you have multiple (like origin, upstream)

# Remove a remote repository
git remote remove [name]
# Example: git remote remove origin
# Useful when you need to change the remote URL

# Change remote URL
git remote set-url origin [new-url]
# Update the URL of an existing remote
# Useful when repository URL changes or when switching between HTTPS and SSH
```

## Basic Commands
These are the commands you'll use most frequently in your daily Git workflow. Understanding these thoroughly is essential.

```bash
# Check repository status
git status                 
# Shows the state of your working directory
# Displays:
# - Changes not staged for commit (modified files)
# - Changes staged for commit (added files)
# - Untracked files
# - Current branch name
# Use this command frequently to understand your repo's state

# Add specific file to staging area
git add [file]            
# Marks file to be included in next commit
# Example: git add index.html
# You can add multiple files: git add file1.js file2.js
# Use with -p flag for interactive staging: git add -p [file]

# Add all changes to staging area
git add .                 
# Stages ALL changes in current directory
# Including:
#  - Modified files
#  - New files
#  - Deleted files
# Be careful with this command to avoid adding unwanted files

# Commit staged changes
git commit -m "message"   
# Creates a permanent snapshot of staged changes
# Good commit message format:
# - Start with a verb (Add, Fix, Update, Refactor, etc.)
# - Keep it under 50 characters
# - Be specific about what changed
# Example: git commit -m "Add user authentication feature"

# Commit with detailed message
git commit
# Opens default editor for longer commit messages
# First line: Short summary (50 chars)
# Skip line
# Detailed explanation (wrap at 72 chars)

# Push commits to remote
git push origin [branch]  
# Uploads local branch commits to remote repository
# Example: git push origin main
# Use -u flag for setting up tracking: git push -u origin feature-branch
# Use --force with caution: overwrites remote history

# Pull latest changes
git pull origin [branch]  
# Downloads changes from remote and merges them
# Equivalent to: git fetch + git merge
# Example: git pull origin main
# Use --rebase flag to rebase instead of merge: git pull --rebase origin main

# Fetch changes without merging
git fetch                 
# Downloads changes from remote without merging
# Safer than pull as it doesn't modify your working files
# Review changes before merging: git diff origin/main
```

## Branch Operations
Branches are fundamental to Git workflow, allowing parallel development and feature isolation. Understanding branch operations is crucial for collaborative development.

```bash
# List all local branches
git branch                
# Shows all branches in your local repository
# Current branch is marked with an asterisk (*)
# Example output:
#   * main
#     feature-login
#     bugfix-123

# List all remote branches
git branch -r            
# Shows branches that exist on the remote
# Useful for seeing what others are working on
# Example output:
#     origin/main
#     origin/develop
#     origin/feature-x

# List all branches (local and remote)
git branch -a
# Shows complete picture of all branches
# Combines local and remote branch information

# Create a new branch
git branch [name]        
# Creates a new branch from current HEAD
# Example: git branch feature-user-auth
# Branch is created but you remain on current branch
# Follow good naming conventions:
#  - feature/... for new features
#  - bugfix/... for bug fixes
#  - hotfix/... for urgent fixes

# Switch to specified branch
git checkout [branch]    
# Changes your working directory to specified branch
# Example: git checkout feature-user-auth
# Warning: Uncommitted changes might prevent checkout
# Use -f to force (careful: may lose changes)

# Create and switch to new branch
git checkout -b [branch] 
# Combines branch creation and checkout
# Example: git checkout -b feature-payment
# Shortcut for: git branch [name] + git checkout [name]
# Can also create from specific point:
# git checkout -b [branch] [starting-point]

# Merge branch into current branch
git merge [branch]       
# Combines changes from specified branch into current
# Example: git merge feature-login
# Always checkout target branch first
# Common workflow:
#   git checkout main
#   git merge feature-x

# Delete a branch
git branch -d [branch]   
# Removes branch label (safe delete)
# Won't delete unmerged branches
# Use -D for force delete: git branch -D [branch]
# Example: git branch -d feature-completed

# Rename a branch
git branch -m [old-name] [new-name]
# Rename branch locally
# Example: git branch -m feature-login auth-feature

# Track remote branch
git checkout --track origin/[branch]
# Creates local branch that tracks remote branch
# Shortcut for: git checkout -b [branch] origin/[branch]
```

## History and Differences
Understanding how to view and analyze project history is crucial for tracking changes and debugging issues.

```bash
# View commit history
git log                  
# Shows detailed commit history
# Displays:
#  - Commit hash
#  - Author
#  - Date
#  - Commit message
# Press 'q' to exit log view

# View formatted commit history
git log --oneline       
# Shows compact version of history
# One line per commit
# Shows shortened commit hash
# Great for quick overview

# View commit history with changes
git log -p              
# Shows commits with actual changes
# Useful for code review
# Can be combined with other options

# View history with graph
git log --graph --oneline --decorate
# Visual representation of branch history
# Shows merge relationships
# Great for understanding complex branching

# View changes in working directory
git diff                
# Shows unstaged changes in detail
# Compare working directory with staging area
# Color coded: 
#  - Red for removed lines
#  - Green for added lines

# View staged changes
git diff --staged       
# Shows what will be in next commit
# Compare staging area with last commit
# Essential before committing

# View specific commit
git show [commit]       
# Shows details of specific commit
# Example: git show abc123
# Shows:
#  - Commit message
#  - Author
#  - Date
#  - Changes made

# View file history
git log -p [file]
# Shows commit history for specific file
# Including all changes made to that file

# Compare branches
git diff branch1..branch2
# Shows differences between two branches
# Useful before merging

# Blame view
git blame [file]
# Shows who changed each line
# When it was changed
# In which commit
# Great for tracking down bugs
```

## Undoing Changes
Git provides several ways to undo changes. Understanding the differences between these commands is crucial to avoid losing work.

```bash
# Discard changes in working directory
git restore [file]      
# Removes all changes in specified file
# Returns file to state of last commit
# WARNING: This operation cannot be undone
# Example: git restore src/index.js

# Unstage changes (opposite of git add)
git restore --staged [file]
# Removes file from staging area
# Keeps modifications in working directory
# Safe operation - doesn't remove changes
# Example: git restore --staged config.json

# Unstage changes (alternative method)
git reset [file]        
# Removes file from staging area
# Keeps modifications in working directory
# Same effect as git restore --staged
# Example: git reset package.json

# Discard all local changes
git reset --hard HEAD   
# DANGEROUS: Removes all changes since last commit
# Returns everything to last commit state
# Cannot be undone - use with extreme caution
# Affects:
#  - Working directory
#  - Staging area

# Undo last commit (keeping changes staged)
git reset --soft HEAD~1
# Undoes last commit
# Keeps changes in staging area
# Useful for combining commits
# Safe operation - doesn't lose changes

# Create reverse commit
git revert [commit]     
# Creates new commit that undoes specified commit
# Safest way to undo changes
# Preserves history
# Example: git revert abc123
# Good for:
#  - Shared branches
#  - Already pushed changes

# Modify last commit
git commit --amend
# Adds staged changes to last commit
# Can also change commit message
# WARNING: Don't amend pushed commits
# Example workflow:
#  1. Make changes
#  2. git add .
#  3. git commit --amend

# Clean untracked files
git clean -n            # Dry run - show what would be deleted
git clean -f            # Force delete untracked files
# WARNING: Cannot be undone
# Only affects untracked files
```

## Stashing
Stashing is a powerful feature that allows you to temporarily store modified files when you need to switch context quickly.

```bash
# Save current changes to stash
git stash              
# Stores all tracked, modified files
# Cleans working directory
# Returns to last commit state
# Include untracked files with -u flag
# Example: git stash -u

# List all stashes
git stash list        
# Shows all stored stashes
# Format: stash@{n}: message
# Most recent stash is stash@{0}
# Example output:
#   stash@{0}: WIP on feature: abc123 Add login form
#   stash@{1}: WIP on main: xyz789 Update README

# Apply and remove latest stash
git stash pop         
# Applies most recent stash
# Removes it from stash list
# Can cause conflicts
# Resolve conflicts manually if needed

# Apply stash without removing
git stash apply       
# Applies most recent stash
# Keeps stash in list
# Good for applying same changes multiple places
# Can specify stash: git stash apply stash@{2}

# Remove latest stash
git stash drop        
# Deletes most recent stash
# Cannot be undone
# Can specify stash: git stash drop stash@{1}

# Create stash with message
git stash save "message"
# Adds descriptive message to stash
# Helpful for identifying stashes later
# Example: git stash save "Half-implemented login feature"

# Stash specific files
git stash push -m "message" [file1] [file2]
# Stash only specified files
# Other changes remain in working directory
# Example: git stash push -m "CSS changes" style.css

# Show stash contents
git stash show
# Shows files changed in stash
# Use -p flag for full diff
# Example: git stash show -p stash@{1}

# Clear all stashes
git stash clear
# Removes all stashed changes
# Cannot be undone
# Use with caution
```

## Advanced Operations
These operations are more complex but powerful. They're essential for maintaining a clean project history and managing releases.

```bash
# Rebase current branch
git rebase [branch]    
# Replays commits on top of another branch
# Creates linear, cleaner history
# Example: git rebase main
# WARNING: Never rebase public/shared branches
# Interactive rebase: git rebase -i HEAD~3
# Common rebase operations:
#  - pick: keep commit
#  - squash: combine with previous
#  - edit: pause for changes
#  - drop: remove commit

# Cherry-pick specific commits
git cherry-pick [commit]  
# Apply specific commit to current branch
# Useful for:
#  - Moving commits between branches
#  - Applying specific fixes
# Example: git cherry-pick abc123
# Options:
#  --edit: Modify commit message
#  --no-commit: Stage changes without committing

# Create a tag
git tag [name]        
# Mark specific points in history
# Typically used for releases
# Example: git tag v1.0.0
# Annotated tag: git tag -a v1.0.0 -m "Release 1.0.0"
# Push tags: git push origin --tags
# Delete tag: git tag -d [tagname]

# Fetch from remote
git fetch             
# Download remote changes without merging
# Updates remote-tracking branches
# Safe operation - doesn't modify working files
# Options:
#  --all: Fetch from all remotes
#  --prune: Remove deleted remote branches

# Interactive rebase
git rebase -i [ref]
# Powerful history editing tool
# Can modify multiple commits
# Common uses:
#  - Squash commits
#  - Reorder commits
#  - Edit commit messages
#  - Drop commits

# Create and apply patches
git format-patch [branch]
# Create patch files for commits
# Share changes without repository access
git apply [patch-file]
# Apply patch to working directory

# Submodules
git submodule add [url]
# Add repository as submodule
# Track specific versions of dependencies
git submodule update --init
# Initialize and update submodules

# Worktree
git worktree add [path] [branch]
# Create linked working directory
# Work on multiple branches simultaneously
# Each worktree has its own working directory
```

## GitHub-Specific Operations
GitHub adds collaboration features on top of Git. Understanding these operations is crucial for working in teams.

```bash
# Fork Operations
# Forking (Done through GitHub interface)
# 1. Navigate to repository
# 2. Click 'Fork' button
# 3. Select destination account
# Benefits:
#  - Create personal copy of repository
#  - Make changes without affecting original
#  - Contribute back via Pull Requests

# Clone your fork
git clone https://github.com/[username]/[repository].git
# Downloads your fork to local machine
# Creates remote 'origin' pointing to your fork

# Pull Request Operations
# 1. Create and switch to feature branch
git checkout -b feature-name

# 2. Make your changes and commit
git add .
git commit -m "Implement new feature"

# 3. Push branch to your fork
git push origin feature-name
# If branch doesn't exist on remote:
git push -u origin feature-name

# 4. Create PR (Through GitHub interface)
# - Go to your fork on GitHub
# - Click 'New Pull Request'
# - Select branches to compare
# - Fill in description
# - Submit PR

# Syncing Fork with Original Repository
# 1. Add original repository as upstream
git remote add upstream [original-repo-url]
# Example:
# git remote add upstream https://github.com/original-owner/repository.git

# 2. Verify remotes
git remote -v
# Should show both origin (your fork) and upstream

# 3. Fetch changes from upstream
git fetch upstream
# Downloads all changes from original repo

# 4. Merge upstream changes
git checkout main              # Switch to main branch
git merge upstream/main        # Merge upstream changes
# Or use rebase for cleaner history:
git rebase upstream/main

# 5. Push to your fork
git push origin main
# Update your fork on GitHub

# Working with Pull Requests
# Checkout PR locally (if you have commit access)
git fetch origin pull/ID/head:BRANCHNAME
# Example:
# git fetch origin pull/123/head:fix-bug-123

# Review PR changes
git checkout BRANCHNAME
# Make changes, test, etc.

# Add changes to PR
git add .
git commit -m "Address review comments"
git push origin BRANCHNAME

# Squash commits before merging
git rebase -i main
# Then force push
git push -f origin BRANCHNAME

# Clean up after PR is merged
git branch -d BRANCHNAME  # Delete local branch
git push origin --delete BRANCHNAME  # Delete remote branch
```

## Best Practices
1. Always pull before starting new work
2. Create descriptive commit messages
3. Use branches for new features/fixes
4. Review changes before committing
5. Keep commits atomic and focused
6. Regularly sync with upstream repository

## Practice Exercises
1. Initialize a new repository and make your first commit
2. Create a branch, make changes, and merge it back
3. Practice resolving merge conflicts
4. Try stashing changes and applying them later
5. Fork a repository and create a pull request
6. Practice rebasing a branch
7. Create and manage tags
8. Collaborate with others using pull requests

Remember to practice these commands in a test repository first to get comfortable with their effects and behavior.
