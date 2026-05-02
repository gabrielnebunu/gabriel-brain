# My AI Stack

## The division of labor

| Tool | Role | Cost |
|---|---|---|
| Perplexity | Research, planning, GitHub actions, prompt engineering | Free (chat) |
| Claude Code | Implementation, coding, refactoring, debugging | Credits (use sparingly) |
| Gemini Code Assist | PR review, inline suggestions on GitHub | Free tier |
| GitHub Copilot | Optional inline autocomplete in VS Code | Optional |

## Optimal flow
1. **Perplexity** → research the approach, find existing repos, plan
2. **Perplexity** → write the optimized prompt for Claude
3. **Claude Code** → implement with tight context (CLAUDE.md + snippets)
4. **Perplexity** → scan code for security issues before push
5. **GitHub** → open PR
6. **Gemini** → review PR, fix issues
7. **Merge** → done

## How to write a good Claude prompt
Bad: "Build me an app"
Good:
```
Read CLAUDE.md.
Task: Add a login page using Supabase Auth.
Stack: Next.js, Supabase, Tailwind CSS.
Reuse snippet from: 20-Snippets/supabase-auth.md
Requirements:
- Email + password login
- Redirect to /dashboard after login
- Show error message if login fails
Plan first, then implement.
```
