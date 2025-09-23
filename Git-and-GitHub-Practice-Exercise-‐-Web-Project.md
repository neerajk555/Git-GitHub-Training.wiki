# Git and GitHub Practice Exercise -  Team Collaboration on a Web Project

### Scenario Setup
You're working on a small web project with a team. The project is a simple landing page with HTML, CSS, and JavaScript. You'll simulate both working alone and collaborating with team members.

### Project Structure
```
landing-page/
├── index.html
├── css/
│   └── style.css
└── js/
    └── main.js
```

### Exercise Tasks

#### 1. Initial Setup
- Create a new repository on GitHub called "landing-page"
- Clone it to your local machine
- Create the basic folder structure shown above
- Create initial files with basic content:
  - index.html (with a basic HTML5 template)
  - style.css (empty file)
  - main.js (empty file)
- Add, commit, and push these files

#### 2. Feature Development
- Create a new branch called `feature/header-section`
- In this branch, add the following to your files:
  - Add a navigation bar in index.html
  - Style the navigation bar in style.css
  - Add a simple menu toggle function in main.js
- Commit these changes with appropriate commit messages
- Push your branch to GitHub

#### 3. Simulate Team Collaboration
- Switch back to the main branch
- Pretend to be another team member
- Create a new branch called `feature/footer-section`
- Add a footer to the website
- Push this branch to GitHub

#### 4. Code Review Process
- Create a pull request for your `feature/header-section` branch
- Review your own code (in a real scenario, teammates would do this)
- Make any necessary improvements
- Merge the pull request

#### 5. Handling Updates
- Switch to your `feature/footer-section` branch
- Pull the latest changes from main (which now has the header section)
- Resolve any conflicts if they arise
- Complete the footer section
- Create and merge a pull request for the footer

#### 6. Bug Fix Scenario
- Create an issue on GitHub reporting a bug in the navigation
- Create a new branch called `fix/nav-mobile`
- Fix the issue
- Reference the issue number in your commit message
- Create and merge a pull request that closes the issue

### Expected Final Result
- A GitHub repository with:
  - Multiple branches (main + feature branches)
  - Closed pull requests showing your work
  - At least one issue and its resolution
  - A commit history showing your development process
  - A working landing page with header and footer sections

### Bonus Challenges
1. Add GitHub Actions for basic HTML validation
2. Create a project board to track your tasks
3. Add documentation in the README.md file
4. Create a release/tag when you're finished

### Skills Practiced
- Repository creation and cloning
- Branch management
- Commit best practices
- Pull request workflow
- Issue tracking
- Conflict resolution
- GitHub project features

### Tips for Success
1. Use clear, descriptive commit messages
2. Make small, focused commits
3. Test changes before committing
4. Document your work in pull request descriptions
5. Use appropriate .gitignore file for your project

### Validation Checklist
- [ ] Repository created and properly structured
- [ ] All branches show correct commit history
- [ ] Pull requests include descriptions and successful merges
- [ ] Issues are properly linked to commits/PRs
- [ ] Final code works as expected
- [ ] Documentation is clear and complete
