**GITHUB COMMANDS**
1. Initializes a new Git repository in your local folder. Run this inside the folder that
contains your webpage.
git init

2. Sets your Git identity. Required once per machine.
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

3. Adds all modified/created files to the staging area (prepares them to be committed).
git add .

4. Commits the changes with a message (a snapshot of your current work)
git commit -m "Your commit message"

5. Links your local repo to GitHub remote repo. Replace with your actual repo URL.
git remote add origin https://github.com/yourusername/your-repo.git

6. Verifies the connected remote repository.
git remote -v

7. Pushes your local code to GitHub’s main branch for the first time (the -u links your
local and remote branch).
git push -u origin main

8. Pushes changes after the initial -u is set.
git push

9. Pulls the latest code from GitHub into your local project. Resolves if others have
updated the repo.

10. Downloads a GitHub repo to your local system.
git clone https://github.com/username/repo.git

11. Shows the status of your files (tracked, modified, untracked).
git status

12. Shows commit history.
git log

13. Shows the changes between commits or your working directory and the last commit.
git diff

14. Lists all branches and highlights the current one.
git branch

15. Creates a new branch.
git branch branch_name

16. Switches to another branch.
git checkout branch_name

17. Merges another branch into your current branch.
git merge branch_name

18. Discards changes in the working directory (uncommitted).
git restore filename

19. Unstages a file (removes it from staging area)
git reset HEAD filename

20. Resets the entire project to the last commit (DANGEROUS!).
Example Flow to Upload Your Webpage to GitHub
cd your-project-folder
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/username/repo-name.git
git branch -M main
git push -u origin main
GitHub Container Registry (GHCR) using GitHub
Actions

Docker file:

FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
git reset --hard
21. Temporarily saves your work and resets working directory.
git stash

22. Restores the saved stash.
git stash pop

23. Tags a version release (useful in production).
git tag v1.0

