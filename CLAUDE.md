# CLAUDE.md - Repository Guide for AI Assistants

## Repository Overview

**Repository Name:** health-tracker
**Actual Content:** Compiled Next.js web application artifact (Claude AI chat interface)

> **Important Notice:** This repository contains a pre-built distribution artifact, NOT source code. The repository name "health-tracker" does not reflect the actual content.

## Current Repository State

### File Structure
```
health-tracker/
├── .git/           # Git repository metadata
├── CLAUDE.md       # This file
└── index.html      # Compiled Next.js application (~907KB)
```

### What the Repository Contains

The single `index.html` file is a **compiled/bundled Next.js application** containing:
- A complete Claude AI chat interface (from Anthropic)
- Minified JavaScript (~90+ code-split chunks referenced)
- Compiled Tailwind CSS stylesheets
- React Server Components with streaming capabilities
- Google Tag Manager integration

**Build metadata from the HTML:**
- Build ID: `3633a3ba1e`
- Theme: `claude` (light/dark mode support)
- Organization plan: `claude_pro`
- Apple App ID: `6473753684`

## Key Understanding for AI Assistants

### This is NOT a Development Environment

1. **No source code available** - Only compiled output exists
2. **No package.json** - Cannot run npm/yarn commands
3. **No build configuration** - No tsconfig, next.config.js, etc.
4. **No tests** - No testing infrastructure present
5. **Cannot be modified meaningfully** - The HTML is minified/bundled output

### What You CAN Do

- Read and analyze the compiled HTML structure
- Examine the application's routes and features from chunk references
- Identify the technologies used (Next.js, React, Tailwind CSS)
- Review git history for changes

### What You CANNOT Do

- Run the application locally (external asset dependencies)
- Modify source code (none exists)
- Add features or fix bugs (no source to modify)
- Run build, test, or lint commands

## Application Features (from HTML analysis)

The compiled application appears to include:
- `/new` - Create new chat
- `/recents` - View recent chats
- `/projects` - Projects management
- `/artifacts` - Artifacts storage
- `/chat/[uuid]` - Individual chat threads
- Sidebar navigation
- Light/dark theme toggle
- Mobile-responsive design

## Git Workflow

### Branch Naming Convention
Feature branches should follow: `claude/<feature-name>-<session-id>`

### Commit History
The repository has minimal history with uploads via GitHub's web interface:
1. Initial upload of compiled application
2. Deletion and re-upload of index.html

## Recommendations

If the goal is to create an actual health tracking application:

1. **Start fresh** - Create proper source files (package.json, src/, etc.)
2. **Remove artifact** - Delete the unrelated index.html
3. **Choose a framework** - React, Vue, Next.js, or vanilla JS
4. **Set up tooling** - Configure ESLint, TypeScript, testing

If the goal is to serve the existing Claude interface:
- This HTML requires external assets from `/_next/static/` paths
- It cannot run standalone without a proper Next.js server

## Questions to Ask the User

When working with this repository, consider asking:
1. "Do you want to build an actual health tracking application?"
2. "Should I remove the existing index.html and set up a new project?"
3. "What features should the health tracker include?"
