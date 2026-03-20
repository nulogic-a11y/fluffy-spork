# CLAUDE.md

This file provides guidance for AI assistants (and developers) working in this repository.

## Project Overview

**fluffy-spork** is an early-stage repository. It currently contains foundational setup files with no application code yet. The `.gitignore` is configured for both **Node.js** and **Python** development.

## Repository Structure

```
fluffy-spork/
├── .gitignore          # Ignore rules for OS, editor, Node.js, Python artifacts
├── README.md           # Project readme
└── CLAUDE.md           # This file — AI assistant guidance
```

## Tech Stack

Not yet determined. The `.gitignore` supports:

- **Node.js** — `node_modules/`, `dist/`, `.env`, `.env.local`
- **Python** — `__pycache__/`, `*.pyc`, `.venv/`, `venv/`

## Development Setup

No build system, package manager, or dependencies are configured yet. When they are added, update this section with:

- How to install dependencies
- How to run the project
- How to run tests
- How to lint/format code

## Git Conventions

- **Default branch:** `main`
- **Commit messages:** Use clear, descriptive messages explaining *what* and *why*
- **Branch naming:** Feature branches use the pattern `claude/<description>-<id>` for AI-assisted work

## Code Style

No linter or formatter is configured yet. When added, document the tools and commands here.

## Testing

No test framework is configured yet. When added, document:

- Test runner and framework
- How to run tests (`npm test`, `pytest`, etc.)
- Test file naming conventions
- Coverage requirements

## CI/CD

No CI/CD pipelines are configured yet. When added, document the workflows and their triggers here.

## Guidelines for AI Assistants

- Read existing code before making changes
- Keep changes minimal and focused on the task at hand
- Do not add unnecessary abstractions, comments, or features beyond what is requested
- Respect existing patterns and conventions when code is present
- Update this CLAUDE.md when adding new tooling, scripts, or conventions
