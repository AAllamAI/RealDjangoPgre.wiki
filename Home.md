- install git on powershell
winget install --id git.git --source winget

# Check if Git is installed
git --version

# Configure your Git identity
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Create a new repository
git init

# Check repository status
git status

# Add files
git add .

# Commit changes
git commit -m "Initial commit"

# View commit history
git log --oneline

# Create a branch
git branch my-branch

# Switch to a branch
git switch my-branch

# Clone a repository
git clone https://github.com/user/repository.git

# Pull latest changes
git pull

# Push changes
git push


git status
git add .
git commit -m "Update project"
git push