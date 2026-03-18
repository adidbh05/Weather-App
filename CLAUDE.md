# CLAUDE.md — Weather-App

## Project Overview

**Weather-App** is a UK-focused weather application that displays live weather data via a weather API. The project is in its early/planning stage — no application source code exists yet beyond documentation files.

## Repository Structure

```
Weather-App/
├── README.md       # Project description
├── NOTES.md        # Developer notes and scratch pad
└── CLAUDE.md       # This file — AI assistant guidance
```

## Current State

- No source code, build system, or dependencies exist yet.
- The project intent (from README) is to fetch and display live UK weather data through a weather API.
- All commits so far are documentation-only.

## Development Conventions (To Be Established)

Since the project has no code yet, follow these guidelines when adding source code:

### General
- Keep the project focused: UK weather display, driven by a weather API (e.g. OpenWeatherMap, Met Office DataPoint, or Open-Meteo).
- Prefer simplicity — this appears to be a personal/learning project.
- Document API key requirements clearly; never commit secrets or API keys.

### Branching
- Feature branches follow the pattern `claude/<description>-<id>` for AI-assisted work.
- The default branch is `master`; the upstream remote default is `main`.

### Commit Messages
- Use short, descriptive imperative messages (e.g. `Add weather fetch component`, `Fix temperature unit toggle`).

## Working with AI Assistants

- Before adding source code, confirm the intended tech stack (vanilla JS, React, Python, etc.) with the repository owner.
- Check README.md and NOTES.md for any updated context before making changes.
- Do not commit API keys, `.env` files, or credentials.
- When scaffolding new files, prefer editing/extending existing structure over creating many new files.

## Key Questions Before Coding

1. What language/framework will be used? (No package.json, `*.py`, or other indicators exist yet.)
2. Which weather API provider is targeted?
3. Is this a web app, CLI tool, or something else?
4. Will there be automated tests? If so, what framework?

## Git Workflow

```bash
# Switch to the feature branch
git checkout claude/add-claude-documentation-x5YkJ

# Push changes
git push -u origin claude/add-claude-documentation-x5YkJ
```
