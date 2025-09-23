## Exercise 1: Merge Conflict Resolution
### Scenario
You're working on a team project where multiple developers are modifying the same file. This exercise will help you understand and resolve merge conflicts.

### Detailed Steps
#### Initial Setup
```bash
# Create and setup the repository
git init merge-conflict-practice
cd merge-conflict-practice
git branch -M main

# Configure your Git (if not done already)
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Create remote repository on GitHub and link it
git remote add origin https://github.com/your-username/merge-conflict-practice.git
```

#### Create Initial Content
```bash
# Create and add team.txt
echo "Team Members:
1. Alice - Developer
2. Bob - Designer
3. Charlie - Manager" > team.txt

# Add and commit the file
git add team.txt
git commit -m "Initial commit: Add team members"
git push -u origin main
```

#### Create and Work on Feature Branch
```bash
# Create and checkout feature branch
git checkout -b feature-1

# Modify Alice's title in feature branch
# Edit team.txt to change "Alice - Developer" to "Alice - Senior Developer"
git add team.txt
git commit -m "Update: Alice promoted to Senior Developer"
```

#### Create Conflict in Main Branch
```bash
# Switch to main branch
git checkout main

# Modify Alice's title differently
# Edit team.txt to change "Alice - Developer" to "Alice - Lead Developer"
git add team.txt
git commit -m "Update: Alice promoted to Lead Developer"
git push origin main
```

#### Resolve the Conflict
```bash
# Switch back to feature branch
git checkout feature-1

# Try to push (this will fail)
git push origin feature-1

# Pull changes from main
git pull origin main

# You'll see a conflict like this:
# <<<<<<< HEAD
# 1. Alice - Senior Developer
# =======
# 1. Alice - Lead Developer
# >>>>>>> main

# After resolving the conflict in your text editor
git add team.txt
git commit -m "Resolve merge conflict: Combine Alice's titles"
git push origin feature-1
```

### Steps
1. Create a new repository on GitHub named "merge-conflict-practice"
2. Clone the repository locally
3. Create a new file called `team.txt` with the following content:
   ```
   Team Members:
   1. Alice - Developer
   2. Bob - Designer
   3. Charlie - Manager
   ```
4. Commit and push this file to main branch
5. Create a new branch called `feature-1`
6. In `feature-1`, modify `team.txt` to add "Senior" to Alice's title
7. Commit these changes but don't push yet
8. Switch back to main branch
9. Modify Alice's title to "Lead"
10. Commit and push these changes
11. Switch to `feature-1` and try to push
12. Pull the changes from main and resolve the merge conflict
13. Push the resolved changes

### Questions
1. What caused the merge conflict?
2. What are the different sections in a merge conflict marker?
3. How could this conflict have been prevented?
4. What's the difference between `git merge` and `git rebase` in this scenario?

## Exercise 2: Git History Manipulation
### Scenario
You accidentally committed sensitive information and need to remove it from the git history.

### Detailed Steps
#### Initial Setup
```bash
# Create and initialize the repository
git init git-history-practice
cd git-history-practice
git branch -M main

# Link to GitHub
git remote add origin https://github.com/your-username/git-history-practice.git
```

#### Create Files with Sensitive Information
```bash
# Create config.js with sensitive data
echo 'const config = {
  apiKey: "sensitive_key_123",
  apiEndpoint: "https://api.example.com",
  debug: true
};' > config.js

# Initial commit with sensitive data
git add config.js
git commit -m "Add initial configuration"

# Create and commit additional files
echo "# Project Documentation" > README.md
git add README.md
git commit -m "Add README"

echo "node_modules/" > .gitignore
git add .gitignore
git commit -m "Add gitignore"

git push -u origin main
```

#### Remove Sensitive Information
```bash
# Install git-filter-repo (recommended over git filter-branch)
# On Windows: pip install git-filter-repo
# On Linux/Mac: brew install git-filter-repo

# Create a backup first
git clone --mirror git-history-practice git-history-practice-backup

# Use git-filter-repo to remove sensitive information
git filter-repo --invert-paths --path config.js
# Or use pattern replacement
git filter-repo --replace-text <<EOF
sensitive_key_123=PLACEHOLDER_API_KEY
EOF

# Update config.js with safe content
echo 'const config = {
  apiKey: "PLACEHOLDER_API_KEY",
  apiEndpoint: "https://api.example.com",
  debug: true
};' > config.js

# Commit and force push
git add config.js
git commit -m "Add safe configuration"
git push origin main --force
```

#### Cleanup and Notification
```bash
# Notify team members to rebase
echo "Important: All team members need to run:
git fetch origin
git reset --hard origin/main
git clean -fd"

# Update local repository
git remote prune origin
git gc --aggressive
```

### Steps
1. Create a new repository called "git-history-practice"
2. Create a file called `config.js` with the following content:
   ```javascript
   const config = {
     apiKey: "sensitive_key_123",
     apiEndpoint: "https://api.example.com",
     debug: true
   };
   ```
3. Commit this file
4. Create a few more commits with other files
5. Realize that you accidentally committed the API key
6. Use `git filter-branch` or `git filter-repo` to remove the sensitive information
7. Update the file with a placeholder and commit again
8. Force push the changes

### Questions
1. Why is `git filter-branch` considered a dangerous command?
2. What's the difference between `git reset`, `git revert`, and `git filter-branch`?
3. How can you prevent committing sensitive information in the future?
4. What are the implications of force pushing to a shared repository?

## Exercise 3: Advanced Branching Strategies
### Scenario
Implement a GitFlow workflow for a feature release.

### Detailed Steps
#### Initialize Repository with GitFlow
```bash
# Create and setup repository
git init gitflow-practice
cd gitflow-practice
git branch -M main

# Create develop branch
git checkout -b develop
git push -u origin develop

# Optional: Install gitflow extension
# On Windows: git flow init
# On Linux/Mac: brew install git-flow
```

#### Setup Project Structure
```bash
# Create basic project structure
mkdir src tests docs
echo "# User Authentication Module" > src/auth.js
echo "# Payment Processing System" > src/payment.js
echo "# Test Suite" > tests/test.js
git add .
git commit -m "Initial project setup"
git push
```

#### Feature: User Authentication
```bash
# Create feature branch
git checkout -b feature/user-auth develop

# Make changes to auth feature
echo "function login() {
  // TODO: Implement login
}" >> src/auth.js
git add src/auth.js
git commit -m "Add login function skeleton"

echo "function validateUser() {
  // TODO: Add validation
}" >> src/auth.js
git add src/auth.js
git commit -m "Add user validation"

# Complete the feature
git checkout develop
git merge --no-ff feature/user-auth
git push origin develop
```

#### Feature: Payment System
```bash
# Create payment feature branch
git checkout -b feature/payment-system develop

# Implement payment feature
echo "function processPayment() {
  // TODO: Implement payment processing
}" >> src/payment.js
git add src/payment.js
git commit -m "Add payment processing"

# Complete the feature
git checkout develop
git merge --no-ff feature/payment-system
git push origin develop
```

#### Create Release
```bash
# Create release branch
git checkout -b release/1.0.0 develop

# Update version numbers
echo "version: 1.0.0" > version.txt
git add version.txt
git commit -m "Bump version to 1.0.0"

# Fix last-minute bugs
echo "// Bug fixes applied" >> src/auth.js
git add src/auth.js
git commit -m "Fix authentication edge cases"

# Finalize release
git checkout main
git merge --no-ff release/1.0.0
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin main --tags

git checkout develop
git merge --no-ff release/1.0.0
git push origin develop

# Delete release branch
git branch -d release/1.0.0
```

### Steps
1. Create a new repository called "gitflow-practice"
2. Initialize it with a `develop` branch
3. Create the following branches:
   - `feature/user-auth`
   - `feature/payment-system`
   - `release/1.0.0`
4. Make several commits in each feature branch
5. Merge `feature/user-auth` into `develop`
6. Create a bug fix in `feature/user-auth` and merge it
7. Merge `feature/payment-system` into `develop`
8. Create `release/1.0.0` from `develop`
9. Make bug fixes in the release branch
10. Merge the release branch into both `main` and `develop`
11. Create a version tag

### Questions
1. What are the benefits of using GitFlow?
2. How does GitFlow handle hotfixes?
3. What's the purpose of the `develop` branch?
4. When should you create a release branch?

## Exercise 4: Git Hooks and Automation
### Scenario
Set up git hooks to automate code quality checks and prevent bad commits.

### Detailed Steps
#### Repository Setup
```bash
# Create and initialize repository
git init git-hooks-practice
cd git-hooks-practice
git branch -M main

# Initialize npm project (for linting)
npm init -y
npm install eslint --save-dev
npx eslint --init
```

#### Create Pre-commit Hook
```bash
# Create pre-commit hook file
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/sh

# Check for trailing whitespace
if git diff --cached --check | grep -E '^ +$'; then
  echo "Error: Trailing whitespace found in staged files"
  exit 1
fi

# Validate JSON files
for file in $(git diff --cached --name-only | grep -E '\.json$'); do
  if ! jq empty "$file" 2>/dev/null; then
    echo "Error: Invalid JSON in $file"
    exit 1
  fi
done

# Run ESLint
npx eslint . || exit 1

exit 0
EOF

chmod +x .git/hooks/pre-commit
```

#### Create Commit-msg Hook
```bash
# Create commit-msg hook
cat > .git/hooks/commit-msg << 'EOF'
#!/bin/sh

commit_msg=$(cat "$1")
max_length=72

# Check commit message format
if ! echo "$commit_msg" | grep -qE '^(feat|fix|docs|style|refactor|test|chore):'; then
  echo "Error: Commit message must start with type (feat|fix|docs|style|refactor|test|chore)"
  exit 1
fi

# Check message length
if [ ${#commit_msg} -gt $max_length ]; then
  echo "Error: Commit message too long (max $max_length characters)"
  exit 1
fi

exit 0
EOF

chmod +x .git/hooks/commit-msg
```

#### Create Pre-push Hook
```bash
# Create pre-push hook
cat > .git/hooks/pre-push << 'EOF'
#!/bin/sh

# Run tests
npm test || exit 1

# Check for debugger statements
if git grep -n "debugger" $(git diff --cached --name-only | grep .js$); then
  echo "Error: Debugger statements found"
  exit 1
fi

exit 0
EOF

chmod +x .git/hooks/pre-push
```

#### Test the Hooks
```bash
# Create test files with issues
echo "const x = 'test'   " > test.js  # Trailing whitespace
echo "{invalid: json}" > test.json    # Invalid JSON
echo "debugger;" >> test.js          # Debugger statement

# Try to commit (should fail)
git add .
git commit -m "test: invalid commit"

# Fix the issues
echo "const x = 'test';" > test.js
echo '{"valid": "json"}' > test.json

# Commit with valid files and message
git add .
git commit -m "feat: add test files"
```

#### Share Hooks with Team
```bash
# Create hooks directory in project
mkdir .hooks
cp .git/hooks/* .hooks/

# Add to package.json
echo '{
  "scripts": {
    "prepare": "cp .hooks/* .git/hooks/ && chmod +x .git/hooks/*"
  }
}' >> package.json

git add .hooks package.json
git commit -m "chore: add shared git hooks"
```

### Steps
1. Create a new repository called "git-hooks-practice"
2. Set up a pre-commit hook that:
   - Checks for trailing whitespace
   - Validates JSON files
   - Runs linting on JavaScript files
3. Create a commit-msg hook that:
   - Enforces conventional commit messages
   - Checks message length
4. Create a pre-push hook that:
   - Runs unit tests
   - Checks for debugger statements
5. Try to commit files that violate these rules
6. Fix the issues and commit successfully

### Questions
1. What's the difference between client-side and server-side git hooks?
2. How can you share git hooks with your team?
3. What are the limitations of git hooks?
4. How can you bypass git hooks when necessary?

## Exercise 5: Git Submodules and Project Management
### Scenario
Manage a project with multiple repositories using git submodules.

### Detailed Steps
#### Create Repositories
```bash
# Create shared library repository
git init shared-library
cd shared-library
echo "function sharedFunction() { return 'shared'; }" > lib.js
git add lib.js
git commit -m "Initial shared library commit"
git branch -M main
git remote add origin https://github.com/your-username/shared-library.git
git push -u origin main
cd ..

# Create documentation repository
git init documentation
cd documentation
echo "# Project Documentation" > README.md
echo "## API Reference" > api.md
git add .
git commit -m "Initial documentation commit"
git branch -M main
git remote add origin https://github.com/your-username/documentation.git
git push -u origin main
cd ..

# Create main project
git init main-project
cd main-project
git branch -M main
```

#### Add and Configure Submodules
```bash
# Add submodules
git submodule add https://github.com/your-username/shared-library.git libs/shared
git submodule add https://github.com/your-username/documentation.git docs

# Initialize submodules
git submodule init
git submodule update

# Commit submodule addition
git add .
git commit -m "Add shared-library and documentation submodules"
```

#### Work with Submodules
```bash
# Update shared library
cd libs/shared
echo "function newFeature() { return 'new'; }" >> lib.js
git add lib.js
git commit -m "Add new feature"
git push origin main
cd ../..

# Update documentation
cd docs
echo "### New Feature Documentation" >> api.md
git add api.md
git commit -m "Document new feature"
git push origin main
cd ..

# Update main project to use new versions
git submodule update --remote libs/shared
git submodule update --remote docs
git add libs/shared docs
git commit -m "Update submodules to latest versions"
```

#### Cloning Project with Submodules
```bash
# For team members: Clone with submodules
git clone --recursive https://github.com/your-username/main-project.git

# Or if already cloned:
git submodule init
git submodule update
```

#### Remove a Submodule (if needed)
```bash
# Remove submodule
git submodule deinit docs
git rm docs
git commit -m "Remove documentation submodule"
rm -rf .git/modules/docs
```

#### Sync All Changes
```bash
# Pull all changes in one command
git submodule foreach git pull origin main

# Push all changes
git submodule foreach git push origin main
git push origin main
```

### Steps
1. Create three repositories:
   - main-project
   - shared-library
   - documentation
2. Add some code to shared-library
3. Add documentation to the documentation repo
4. Add both repositories as submodules to main-project
5. Make changes in the submodules
6. Update the main project to use the new changes
7. Push all changes ensuring everything is in sync

### Questions
1. What are the advantages and disadvantages of using git submodules?
2. How do you update a submodule to its latest version?
3. What's the difference between submodules and subtrees?
4. How do you remove a submodule from a project?

## Bonus Challenge: Git Bisect
### Scenario
A bug was introduced somewhere in the project's history, and you need to find the commit that caused it.

### Detailed Steps
#### Create Test Repository
```bash
# Initialize repository
git init git-bisect-practice
cd git-bisect-practice
git branch -M main

# Create test script
echo "#!/bin/bash
result=\$(( 2 + 2 ))
if [ \$result -eq 4 ]; then
    exit 0
else
    exit 1
fi" > test.sh
chmod +x test.sh

# Create initial commits
for i in {1..10}; do
    echo "console.log('Version $i works correctly');" > app.js
    git add app.js
    git commit -m "Version $i: Working code"
    sleep 1
done

# Introduce the bug
echo "console.log('Bug introduced here');
const result = 2 + 3; // Should be 2 + 2" > app.js
git add app.js
git commit -m "Version 11: Potential bug"

# Create more commits after the bug
for i in {12..20}; do
    echo "console.log('Version $i still has the bug');" >> app.js
    git add app.js
    git commit -m "Version $i: More changes"
    sleep 1
done
```

#### Use Git Bisect
```bash
# Start bisect
git bisect start

# Mark current version as bad
git bisect bad

# Mark a known good version
git bisect good HEAD~10

# Create test script
echo '#!/bin/bash
node app.js
if grep -q "2 + 3" app.js; then
    exit 1
else
    exit 0
fi' > test.sh
chmod +x test.sh

# Automated bisect
git bisect run ./test.sh

# After finding the bad commit
git show HEAD
git bisect reset
```

#### Document Findings
```bash
# Create bug report
echo "## Bug Report
- Issue: Incorrect arithmetic operation
- Found in commit: $(git rev-parse HEAD)
- Fixed by reverting to: $(git rev-parse HEAD^)
- Time to find: $(date)
" > bug-report.md

git add bug-report.md
git commit -m "docs: Add bug investigation report"
```

#### Automated Bisect Script
```bash
# Create automated bisect script
echo '#!/bin/bash
git bisect start
git bisect bad HEAD
git bisect good HEAD~10
git bisect run ./test.sh
git bisect reset
' > automated-bisect.sh
chmod +x automated-bisect.sh
```

### Steps
1. Create a repository with at least 20 commits
2. Introduce a bug somewhere in the middle
3. Use `git bisect` to find the problematic commit
4. Document the process and findings

### Questions
1. How does git bisect work internally?
2. What's the maximum number of steps needed to find a bug in a repository with n commits?
3. Can git bisect be automated? How?
4. What are alternative approaches to finding problematic commits?

---

Remember to document your solutions and the commands used for each exercise. This will help build a reference for future use.
