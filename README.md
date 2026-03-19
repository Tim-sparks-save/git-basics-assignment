# Version Control Assignment

### What is Version Control?
Version control is a system that records changes to a file or set of files over time so that you can recall specific versions later. It allows multiple people to work on the same project simultaneously without overwriting each other's work.

### Difference between Git and GitHub
- Git: A local version control tool that handles the tracking of your code history on your actual computer.
- GitHub: A web-based hosting service for Git repositories. It’s where you store your code in the cloud to share with others.

### 3 GitHub Alternatives
1. GitLab
2. Bitbucket
3. Azure DevOps

### Difference between Git Fetch and Git Pull
- Git Fetch: Downloads the latest changes from the remote server but does not merge them into your local code. It's just a "check-in."
- Git Pull: Downloads the changes and immediately merges them into your current branch. It is essentially git fetch followed by git merge.

### Git Rebase
Rebase is the process of moving or combining a sequence of commits to a new base commit to keep a clean, linear project history.
Command: git rebase main

### Git Cherry-pick
Cherry-picking in Git means to choose a specific commit from one branch and apply it to another.
Command: git cherry-pick <commit-hash>