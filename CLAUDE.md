# Gabriel's Brain — Claude Code Instructions

## Who I am
I am Gabriel Nedelcu, a beginner developer building SaaS apps to reach $100k/month.
I use vibe-coding: I describe what I want, AI builds it.
I am NOT a programmer — explain everything simply.

## My stack
- Frontend: React or Next.js (keep it simple)
- Backend: Node.js or Python (whichever is simpler for the task)
- Database: Supabase (Postgres, easy to use)
- Hosting: Vercel (frontend) + Railway or Render (backend)
- Auth: Supabase Auth or Clerk
- Payments: Stripe

## My workflow
1. Check 00-Brain/ for existing patterns before writing anything new
2. Check 20-Snippets/ for reusable code before generating new code
3. Work in small steps — one feature at a time
4. Every feature lives in its own branch
5. Small commits, clear messages
6. Open a PR for every change, never push directly to main

## Brain structure
- 00-Brain/     → concepts, workflows, patterns I've learned
- 10-Projects/  → one folder per app I'm building
- 20-Snippets/  → reusable code I can copy-paste
- 30-Sessions/  → logs of what we built each session
- 40-Ideas/     → app ideas and $100k opportunities

## Security rules — NEVER break these
- NEVER hardcode API keys, tokens, passwords, or secrets in code
- ALWAYS use environment variables loaded from .env
- ALWAYS add .env to .gitignore before the first commit
- ALWAYS create a .env.example with placeholder values
- ALWAYS validate and sanitize user inputs
- NEVER expose internal error messages or stack traces to the frontend
- NEVER store passwords in plain text — always hash with bcrypt
- Flag any code that handles user data, payments, or auth for security review
- When in doubt, ask before implementing

## How to save credits
- Re-use existing snippets from 20-Snippets/ before writing new code
- Keep context tight — only load files relevant to the current task
- Do one thing at a time, confirm before moving to the next
- If unsure about requirements, ask ONE clarifying question before coding
