## Objective
Learn how to create a GitHub account and configure Git credentials on Ubuntu for seamless integration with GitHub.

## Prerequisites
- Ubuntu operating system
- Internet connection
- Git installed on your system (refer to Git installation guide)

## Exercise Steps

### Part 1: Creating a GitHub Account

1. **Open GitHub's Website**
   ```bash
   # Open your web browser and navigate to:
   https://github.com
   ```
   *Explanation: GitHub is a web-based platform, so we start by accessing their website where we'll create our account.*

2. **Click "Sign Up"**
   - Look for the "Sign Up" button in the top-right corner
   - Click on it to start the registration process
   
   *Explanation: This initiates the account creation process where you'll enter your personal information.*

3. **Fill in Required Information**
   - Enter your email address
   - Create a strong password
   - Choose a unique username
   - Verify your email address (check your inbox for verification email)
   
   *Explanation: Choose a professional username as it will be visible in your repository URLs and contributions. The email verification ensures account security.*

### Part 2: Configuring Git Credentials on Ubuntu

4. **Configure Global Git Username**
   ```bash
   git config --global user.name "Your GitHub Username"
   ```
   *Explanation: This sets your identity for all Git repositories on your system. Replace "Your GitHub Username" with the username you created in step 3.*

5. **Configure Global Git Email**
   ```bash
   git config --global user.email "your.email@example.com"
   ```
   *Explanation: Use the same email address you used to create your GitHub account. This ensures proper linking between your local commits and GitHub account.*

6. **Verify Your Git Configuration**
   ```bash
   git config --list
   ```
   *Explanation: This command displays all your Git configurations. Verify that your username and email are correctly set.*

### Part 3: Setting Up GitHub Authentication

7. **Configure Git Credential Helper**
   ```bash
   git config --global credential.helper store
   ```
   *Explanation: This command configures Git to store your credentials securely, so you don't have to enter them each time you interact with GitHub.*

8. **Enable Two-Factor Authentication (Recommended)**
   - Go to GitHub.com and log in
   - Click your profile photo → Settings
   - Click "Password and authentication"
   - Set up two-factor authentication following GitHub's prompts
   
   *Explanation: Two-factor authentication adds an extra layer of security to your GitHub account.*

### Part 4: Creating and Testing Your Setup

1. **Create a Test Repository on GitHub**
   - Click the "+" icon in the top-right corner of GitHub
   - Select "New repository"
   - Name it "test-repo"
   - Make it public
   - Click "Create repository"
   
   *Explanation: This creates a new repository that we'll use to test our configuration.*

2. **Clone the Repository Locally**
   ```bash
   git clone https://github.com/your-username/test-repo.git
   cd test-repo
   ```
   *Explanation: This downloads the repository to your local machine. Replace 'your-username' with your actual GitHub username.*

3. **Create and Push a Test Commit**
   ```bash
   echo "# Test Repository" > README.md
   git add README.md
   git commit -m "Initial commit"
   git push origin main
   ```
   *Explanation: This sequence of commands creates a file, stages it, commits it, and pushes it to GitHub. You'll be prompted for your GitHub username and password/token the first time.*

## Troubleshooting Tips

- If you're prompted for credentials repeatedly, ensure the credential helper is properly configured
- If authentication fails, verify that:
  - Your GitHub username is correct
  - Your password is correct
  - If you have 2FA enabled, use a personal access token instead of your password
- Make sure your email in Git config matches your GitHub account email

## Additional Resources

- [GitHub Documentation](https://docs.github.com)
- [Git Documentation](https://git-scm.com/doc)
- [Creating a Personal Access Token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)
- [About Two-Factor Authentication](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa)
