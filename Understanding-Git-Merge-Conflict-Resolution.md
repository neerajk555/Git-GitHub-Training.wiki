# Lab Exercise: Understanding Git Merge Conflict Resolution

This hands-on lab will help you understand how merge conflicts occur and how to resolve them effectively.

## Prerequisites
- Ubuntu operating system
- Git installed (`sudo apt-get install git`)
- GitHub account
- Basic understanding of Git commands

## Lab Exercise Steps

### Step 1: Initial Setup
```bash
# Create a new directory for our exercise
mkdir merge-conflict-lab
cd merge-conflict-lab

# Initialize a new Git repository
git init

# Create a new file with initial content
echo "# Merge Conflict Exercise" > readme.md
echo "This is line 1" >> readme.md
echo "This is line 2" >> readme.md
echo "This is line 3" >> readme.md

# Initial commit
git add readme.md
git commit -m "Initial commit with readme file"
```

### Step 2: Create and Switch to a New Branch
```bash
# Create and switch to a new feature branch
git checkout -b feature-branch

# Now you're on the feature-branch
```

### Step 3: Make Changes in Feature Branch
```bash
# Edit readme.md in feature branch
echo "This is line 4 added in feature branch" >> readme.md
echo "This is line 5 added in feature branch" >> readme.md

# Commit changes in feature branch
git add readme.md
git commit -m "Added lines 4 and 5 in feature branch"
```

### Step 4: Switch Back to Main Branch and Make Different Changes
```bash
# Switch to main branch
git checkout main

# Make different changes to the same file
echo "This is line 4 added in main branch" >> readme.md
echo "This is line 5 added in main branch" >> readme.md

# Commit changes in main branch
git add readme.md
git commit -m "Added lines 4 and 5 in main branch"
```

### Step 5: Create the Merge Conflict
```bash
# Try to merge feature-branch into main
git merge feature-branch
```

At this point, Git will report a merge conflict because the same lines were modified in both branches.

### Step 6: Resolve the Merge Conflict

1. Open readme.md in your text editor. You'll see something like this:
```
# Merge Conflict Exercise
This is line 1
This is line 2
This is line 3
<<<<<<< HEAD
This is line 4 added in main branch
This is line 5 added in main branch
=======
This is line 4 added in feature branch
This is line 5 added in feature branch
>>>>>>> feature-branch
```

2. To resolve the conflict:
   - Remove the conflict markers (<<<<<<< HEAD, =======, and >>>>>>> feature-branch)
   - Decide which changes to keep, or modify the content to incorporate both changes
   - Save the file

3. After editing, the file might look like:
```
# Merge Conflict Exercise
This is line 1
This is line 2
This is line 3
This is line 4 from both branches (resolved)
This is line 5 from both branches (resolved)
```

### Step 7: Complete the Merge
```bash
# Add the resolved file
git add readme.md

# Complete the merge by committing
git commit -m "Resolved merge conflict between main and feature-branch"
```

## GitHub Integration Exercise

### Step 1: Create a Remote Repository
1. Go to GitHub.com
2. Create a new repository named "merge-conflict-lab"
3. Follow the instructions to push your local repository:
```bash
git remote add origin https://github.com/YOUR-USERNAME/merge-conflict-lab.git
git branch -M main
git push -u origin main
```

### Step 2: Simulate a Team Environment
```bash
# Create a clone in a different directory (simulating a teammate's computer)
cd ..
git clone https://github.com/YOUR-USERNAME/merge-conflict-lab.git merge-conflict-lab-teammate
cd merge-conflict-lab-teammate

# Create a new branch and make changes
git checkout -b new-feature
echo "This is a new line added by teammate" >> readme.md
git add readme.md
git commit -m "Added new line by teammate"
git push origin new-feature
```

### Step 3: Create a Pull Request
1. Go to your GitHub repository
2. Click on "Pull requests"
3. Click "New pull request"
4. Select base: main and compare: new-feature
5. Create the pull request

### Step 4: Create a Conflict
```bash
# Go back to your original directory
cd ../merge-conflict-lab

# Make changes to the same line
echo "This is a different line added locally" >> readme.md
git add readme.md
git commit -m "Added different line locally"
git push origin main
```

### Step 5: Resolve Conflict through GitHub
1. Notice the conflict warning on the Pull Request
2. Click on "Resolve conflicts" button
3. Use GitHub's web editor to resolve the conflict
4. Remove conflict markers and decide on final content
5. Click "Mark as resolved"
6. Click "Commit changes"

## Key Learning Points:
1. Merge conflicts occur when Git can't automatically merge changes
2. Conflict markers (<<<<<<< HEAD, =======, >>>>>>>) indicate the conflicting sections
3. Resolution involves manual editing to determine the final content
4. Both local (command line) and remote (GitHub) conflict resolution workflows
5. Importance of clear commit messages during conflict resolution
6. Best practices for avoiding conflicts through regular pulls and communication

## Best Practices:
- Always pull latest changes before starting new work
- Communicate with team members about which files you're working on
- Keep commits small and focused
- Use meaningful commit messages
- Resolve conflicts promptly to avoid blocking team progress
- Test the application after resolving conflicts
- Document significant conflict resolutions in commit messages
