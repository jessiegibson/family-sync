# CLAUDE.md — Family Sync

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Project Overview

**family-sync** is a family coordination and synchronization application. This document will be updated as the project evolves. At time of writing, the repository is freshly initialized with no source code yet committed.

## Repository State

- **Status**: Freshly initialized — no source files yet
- **Branch convention**: Feature branches must start with `claude/` followed by a session ID for AI-assisted branches
- **Remote**: Configured via `origin`

---

## Development Setup

> Update this section once the project is initialized with a framework/language.

### Prerequisites

Document required tools here (e.g., Node.js version, package manager, runtime).

### Installation

```bash
# Example — update when project is initialized
npm install
```

### Environment Variables

Copy `.env.example` to `.env` and fill in values before running locally. Never commit `.env` files.

### Running Locally

```bash
# Update once scripts are defined in package.json
npm run dev
```

---

## Project Structure

> Update this section as the codebase grows. Below is a placeholder structure.

```
family-sync/
├── CLAUDE.md            # This file
├── README.md            # Human-facing project documentation
├── .env.example         # Environment variable template
├── src/                 # Application source code
│   ├── components/      # UI components (if frontend)
│   ├── pages/           # Route-level components or pages
│   ├── api/             # API routes or server handlers
│   ├── lib/             # Shared utilities and helpers
│   ├── types/           # TypeScript type definitions
│   └── ...
├── tests/               # Test files
└── ...
```

---

## Git Conventions

### Branch Naming

- `main` — production-ready code
- `feature/<short-description>` — new features
- `fix/<short-description>` — bug fixes
- `claude/<description>-<session-id>` — AI-assisted branches (required format for Claude Code)

### Commit Messages

Use clear, imperative commit messages:

```
Add user authentication flow
Fix sync conflict resolution bug
Update CLAUDE.md with project structure
```

Avoid vague messages like "fix stuff" or "WIP".

### Pull Requests

- Keep PRs focused and small
- Include a description of what changed and why
- Link to relevant issues

---

## Code Conventions

> Update this section once a language/framework is chosen.

### General

- Prefer explicit over implicit
- Keep functions small and single-purpose
- Document non-obvious logic with inline comments

### TypeScript (if applicable)

- Enable strict mode (`"strict": true` in tsconfig)
- Prefer `interface` over `type` for object shapes
- Use explicit return types on exported functions
- Avoid `any` — use `unknown` and narrow with type guards

### Naming

- **Files**: `kebab-case` for most files, `PascalCase` for React components
- **Variables/functions**: `camelCase`
- **Types/interfaces**: `PascalCase`
- **Constants**: `UPPER_SNAKE_CASE` for module-level constants

### Formatting

- Use Prettier for formatting (run before committing)
- Use ESLint for linting (fix all errors before committing)

---

## Testing

> Update once a testing framework is configured.

### Running Tests

```bash
npm test           # Run all tests
npm run test:watch # Watch mode
npm run test:ci    # CI mode (no watch, coverage)
```

### Conventions

- Co-locate unit tests with source files: `foo.ts` → `foo.test.ts`
- Use integration/e2e tests for critical user flows
- Tests should be independent and not rely on shared mutable state

---

## AI Assistant Guidelines

When working in this repository as an AI assistant:

1. **Read before editing** — Always read relevant files before making changes.
2. **Stay on the designated branch** — Never push to `main` directly. Use the branch specified in the task.
3. **Minimal changes** — Make only the changes necessary for the task. Avoid refactoring unrelated code.
4. **No secrets** — Never commit API keys, tokens, or credentials.
5. **Update this file** — When significant architectural decisions are made or the project structure changes, update `CLAUDE.md` to reflect the current state.
6. **Commit messages** — Write descriptive commit messages that explain the *why*, not just the *what*.
7. **Push with `-u`** — Always use `git push -u origin <branch-name>`.
8. **Branch names** — Ensure AI-generated branches follow the `claude/<description>-<session-id>` pattern.

---

## Updating This File

This file should be updated when:

- A framework or language is chosen and the project is initialized
- New tooling is added (linter, formatter, test runner, CI/CD)
- Architectural patterns are established
- Naming or code conventions are decided
- The directory structure changes significantly
