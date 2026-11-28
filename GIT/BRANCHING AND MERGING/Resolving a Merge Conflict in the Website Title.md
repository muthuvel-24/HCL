git merge feature/footer
git diff --name-only --diff-filter=U

# Edit index.html and replace the conflict block with:
# <title>TechSoft Student Portal</title>

git add index.html
git commit -m "Merge feature/footer into main"
git log --oneline --graph --all
