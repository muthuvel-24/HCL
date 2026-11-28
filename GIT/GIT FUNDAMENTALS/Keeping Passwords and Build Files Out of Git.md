cat > .gitignore <<'EOF'
config.env
/build/
*.log
!audit.log
EOF

git status
git add main.c utils.c audit.log .gitignore
git commit -m "Add source files and gitignore"
