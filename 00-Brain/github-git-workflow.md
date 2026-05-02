# GitHub & Git Workflow

## Core concepts
- **Repo**: your project folder on GitHub
- **Branch**: a separate line of work, never touch main directly
- **Commit**: a saved checkpoint
- **Push**: upload local commits to GitHub
- **Pull Request (PR)**: propose merging your branch into main
- **Merge**: combine approved branch into main

## My standard workflow for every feature

```bash
# 1. Start from latest main
git checkout main
git pull

# 2. Create a feature branch
git checkout -b feature/my-feature-name

# 3. Make changes, then save
git add .
git commit -m "Short description of what changed"

# 4. Push branch to GitHub
git push -u origin feature/my-feature-name

# 5. Open a PR
gh pr create --web

# 6. After review and approval, merge
gh pr merge
```

## Branch naming rules
- New feature: `feature/feature-name`
- Bug fix: `fix/bug-description`
- Security fix: `security/what-was-fixed`
- Experiment: `experiment/what-im-testing`

## Commit message rules
- Start with an emoji for quick scanning:
  - ✨ new feature
  - 🐛 bug fix
  - 🔒 security fix
  - 📝 docs/notes
  - ♻️ refactor
  - 🧪 experiment
- Keep it under 72 characters
- Example: `✨ Add Stripe payment integration`

## PR rules
- One feature per PR — never mix unrelated changes
- Always write a short description of what the PR does
- Wait for Gemini Code Assist review before merging
- Never merge a PR with security warnings unresolved
