# 1. Create and switch to feature branch
git switch -c feature/invoice

# 2. Edit invoice.c and add the invoice generation code
git add invoice.c
git commit -m "Add invoice generation"

# 3. Fetch latest remote changes
git fetch origin

# 4. Merge latest main into feature branch
git merge origin/main

# 5. Resolve the conflict in invoice.c manually
# Keep both changes and remove all conflict markers.

git add invoice.c
git commit -m "Merge origin/main into feature/invoice"

# 6. Push feature branch to GitHub
git push -u origin feature/invoice

# 7. Switch to main
git switch main

# 8. Merge feature branch with a visible merge commit
git merge --no-ff -m "Merge feature/invoice into main" feature/invoice

# 9. Push updated main to GitHub
git push origin main

# 10. Delete feature branch locally and remotely
git branch -d feature/invoice
git push origin --delete feature/invoice
