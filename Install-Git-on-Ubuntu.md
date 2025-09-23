# Installing Git on Ubuntu

Follow these steps to install Git on Ubuntu:

1. First, update your package index:
```bash
sudo apt update
```

2. Install Git using Ubuntu's package manager (apt):
```bash
sudo apt install git -y
```

3. After installation, verify Git was installed correctly by checking the version:
```bash
git --version
```

4. Configure your Git identity (replace with your information):
```bash
git config --global user.name "Your Name"
git config --global user.email "youremail@example.com"
```

5. (Optional) Verify your Git configuration:
```bash
git config --list
```

## Additional Notes
- The `-y` flag in the install command automatically answers "yes" to prompts
- If you need a newer version of Git than what's in Ubuntu's default repositories, you can add Git's PPA before installing:
  ```bash
  sudo add-apt-repository ppa:git-core/ppa
  sudo apt update
  sudo apt install git -y
  ```
- Your Git configuration is stored in `~/.gitconfig`
- You can generate and add SSH keys for GitHub/GitLab using:
  ```bash
  ssh-keygen -t ed25519 -C "youremail@example.com"
  ```
