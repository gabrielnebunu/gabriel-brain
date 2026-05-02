# .gitignore Template

Use this in EVERY project. Copy-paste to project root as `.gitignore`.

```
# Secrets — NEVER commit
.env
.env.local
.env.production
.env.staging
.env.*.local

# Dependencies
node_modules/
.pnp
.pnp.js

# Python
__pycache__/
*.py[cod]
*$py.class
*.egg-info/
dist/
build/
venv/
.venv/

# Build output
.next/
out/
dist/
build/

# Logs
*.log
npm-debug.log*

# OS files
.DS_Store
Thumbs.db

# Editor
.vscode/settings.json
.idea/
*.swp

# Test coverage
coverage/
.nyc_output/
```
