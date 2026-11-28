ssh-keygen -t ed25519 -C "rahul@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub

# Copy the displayed public key and add it to GitHub SSH keys.
ssh -T git@github.com

git remote set-url origin git@github.com:rahul/payroll.git
git remote -v
