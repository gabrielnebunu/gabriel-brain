# Claude Code Workflow

## How to use Claude efficiently (save credits)

### Before starting a session
1. Open the relevant project folder
2. Tell Claude: "Read CLAUDE.md and the relevant files in 00-Brain/ before we start"
3. Describe ONE task only
4. Ask Claude to plan first, then implement

### Session template (copy-paste this to start every Claude session)
```
Read CLAUDE.md first.
We are working on: [project name]
Current task: [one sentence description]
Relevant snippets: [path to snippet if exists]
Do NOT start coding yet — first tell me your plan in 3-5 bullet points.
```

### After each session
1. Save any new patterns to 20-Snippets/
2. Write a short log in 30-Sessions/YYYY-MM-DD.md
3. Commit all changes with a clear message

## What Claude is good at (use for these)
- Implementing features from a clear description
- Refactoring messy code
- Writing tests
- Debugging with error messages
- Explaining code I don't understand

## What Claude wastes credits on (avoid)
- Re-explaining the same context every session → use CLAUDE.md
- Vague tasks like "make it better" → always be specific
- Asking Claude to research → use Perplexity first
- Large file rewrites → do it in small steps
