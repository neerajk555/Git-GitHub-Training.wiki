This guide provides step-by-step instructions for installing GitHub CLI (gh) on Ubuntu and setting up authentication using HTTPS.

## Prerequisites
- Ubuntu operating system
- Sudo privileges
- Active GitHub account

## Installation Steps

1. First, ensure your system's package list is up to date:
   ```bash
   sudo apt update
   ```

2. Install dependencies required for adding custom repositories:
   ```bash
   sudo apt install curl gnupg lsb-release
   ```

3. Download and add the GitHub CLI repository's GPG key:
   ```bash
   curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
   ```

4. Add the GitHub CLI repository to your system:
   ```bash
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
   ```

5. Update the package list again to include the new repository:
   ```bash
   sudo apt update
   ```

6. Install GitHub CLI:
   ```bash
   sudo apt install gh
   ```

7. Verify the installation:
   ```bash
   gh --version
   ```

## Setting Up GitHub Authentication Using HTTPS

1. Start the login process:
   ```bash
   gh auth login
   ```

2. When prompted, follow these steps:
   - Select `HTTPS` as the protocol
   - Choose `Y` to authenticate Git with your GitHub credentials
   - Select `Login with a web browser` as the authentication method

3. The CLI will display a one-time code and open your default web browser

4. If the browser doesn't open automatically, copy the displayed URL and open it manually

5. Enter the one-time code shown in your terminal

6. Authorize GitHub CLI in your browser

7. Return to your terminal and verify the authentication:
   ```bash
   gh auth status
   ```

## Verifying the Setup

To ensure everything is working correctly:

1. Try listing your repositories:
   ```bash
   gh repo list
   ```

2. View your GitHub profile information:
   ```bash
   gh api user
   ```

## Troubleshooting

If you encounter any issues:

1. Check your authentication status:
   ```bash
   gh auth status
   ```

2. If needed, reset your authentication:
   ```bash
   gh auth logout
   ```
   Then repeat the login process.

3. Verify your Git configuration:
   ```bash
   git config --list
   ```

## Next Steps

Now that GitHub CLI is installed and configured, you can:
- Create repositories (`gh repo create`)
- Clone repositories (`gh repo clone`)
- Create issues (`gh issue create`)
- Create pull requests (`gh pr create`)
- And much more!

For a complete list of commands, use:
```bash
gh help
```
