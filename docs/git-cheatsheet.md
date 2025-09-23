git add .
git commit -m "Added starter site and docs"
git push


---

## 📄 `docs/git-cheatsheet.md`

```markdown
# Git Cheatsheet

## Workflow
```bash
# See changes
git status

# Save all changes
git add .

# Commit with a message
git commit -m "Describe what you changed"

# Send to GitHub
git push

# Update from GitHub (on server)
git pull


Common Tasks
# View commit history
git log --oneline

# See differences before committing
git diff

# Undo last commit (if not pushed yet)
git reset --soft HEAD~1