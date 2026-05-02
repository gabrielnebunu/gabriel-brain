# Security Rules — Read Before Every Project

## The #1 rule
NEVER commit secrets to GitHub. Not even in private repos.
Secrets = API keys, passwords, tokens, database URLs.
Bots scan GitHub 24/7 and steal exposed keys within minutes.

## Every project must have

### .gitignore (always at project root)
```
.env
.env.local
.env.production
.env.*.local
node_modules/
__pycache__/
*.pyc
.DS_Store
*.log
```

### .env (NEVER commit — local only)
```
OPENAI_API_KEY=sk-real-key-here
DATABASE_URL=postgres://real-url-here
```

### .env.example (ALWAYS commit — safe placeholders)
```
OPENAI_API_KEY=your-openai-key-here
DATABASE_URL=your-database-url-here
```

## GitHub security checklist per repo
- [ ] 2FA enabled on GitHub account
- [ ] Dependabot alerts enabled
- [ ] Secret scanning enabled
- [ ] .env in .gitignore BEFORE first commit
- [ ] No real keys in .env.example
- [ ] GitHub Secrets used for all CI/CD keys

## 3 zones mental model
| Zone | What lives here | Rule |
|---|---|---|
| Public (GitHub) | Code, docs, .env.example | Zero secrets ever |
| Private (local .env) | Real API keys | Never commit |
| Cloud (GitHub Secrets) | CI/CD keys | Injected at runtime |

## Most common beginner mistakes
1. Committing .env file → always add to .gitignore FIRST
2. Hardcoding API key in code → always use process.env.KEY
3. Pushing to main directly → always use branches + PRs
4. Using weak/reused passwords → use a password manager
5. Ignoring Dependabot alerts → fix them within 48h
