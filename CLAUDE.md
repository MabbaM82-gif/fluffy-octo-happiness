# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Overview

- **Repository**: MabbaM82-gif/fluffy-octo-happiness
- **Status**: Newly initialized — no source files committed yet
- **Branch convention**: Feature/AI branches follow the pattern `claude/<description>-<session-id>`

> Update this section once the project type, purpose, and technology stack are established.

## Git Workflow

### Branch Naming
- AI-assisted branches: `claude/<short-description>-<session-id>`
- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`

### Commit Messages
Write clear, imperative-mood commit messages:
```
Add user authentication module
Fix null pointer in payment handler
Refactor database connection pooling
```

### Push Instructions
Always push with upstream tracking:
```bash
git push -u origin <branch-name>
```

Retry on network failure using exponential backoff (2s → 4s → 8s → 16s), up to 4 retries.

### Pull Requests
- Target branch: `main` (or `master` — confirm once established)
- Squash commits before merging when the branch has noisy WIP commits
- Include a summary of changes and testing steps in the PR description

## Development Setup

> This section should be filled in once the project is initialized with a tech stack.

Expected steps (update as appropriate):
```bash
# Clone the repository
git clone <remote-url>
cd fluffy-octo-happiness

# Install dependencies (update command for your stack)
# npm install        # Node.js
# pip install -r requirements.txt  # Python
# go mod download    # Go

# Run tests
# npm test / pytest / go test ./...

# Start development server (if applicable)
# npm run dev / python main.py / go run .
```

## Project Structure

> Update once source files are added. Document the purpose of each top-level directory.

```
fluffy-octo-happiness/
├── CLAUDE.md          # This file
└── .git/              # Git internals
```

Expected structure to define as the project grows:
- `src/` or `lib/` — main source code
- `tests/` — test files mirroring source structure
- `docs/` — project documentation
- `scripts/` — build, deploy, and utility scripts
- `.github/workflows/` — CI/CD pipelines

## Code Conventions

> Define language-specific conventions here once the stack is chosen.

General guidelines until specifics are established:

- **Naming**: Use descriptive names; avoid abbreviations unless widely understood
- **Functions**: Keep functions small and single-purpose
- **Comments**: Comment the *why*, not the *what*; self-documenting code is preferred
- **Error handling**: Handle errors explicitly; do not silently swallow exceptions
- **Tests**: Write tests alongside new features; aim for meaningful coverage, not just high percentages

## Testing

> Fill in once a test framework is chosen.

```bash
# Run all tests
<test command>

# Run a single test file
<test command> <file>

# Run with coverage
<test command> --coverage
```

Key principles:
- Tests live close to the code they test
- Each test should be independent and not rely on external state
- Use descriptive test names that explain what is being tested

## Environment Variables

> Document required environment variables here once established.

| Variable | Required | Description |
|----------|----------|-------------|
| _(none yet)_ | — | — |

Store secrets in `.env` (never commit this file). Use `.env.example` to document required variables without values.

## CI/CD

> Document pipeline steps once `.github/workflows/` or equivalent is configured.

Typical pipeline stages to implement:
1. Lint and format check
2. Unit tests
3. Integration tests
4. Build / compile
5. Deploy (on merge to `main`)

## Key Decisions Log

> Record significant architectural or tooling decisions here as the project evolves.

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-03-08 | Repository created | Initial setup |

## Notes for AI Assistants

- This repository is empty — do not assume any framework, language, or file structure exists
- When adding the first source files, update the **Project Structure** section of this file
- When choosing a tech stack or making architectural decisions, document them in the **Key Decisions Log**
- Always run existing tests before and after making changes (once tests exist)
- Prefer editing existing files over creating new ones unless a new file is clearly needed
- Do not add unnecessary dependencies; keep the dependency footprint minimal
- Security: never commit secrets, tokens, or credentials; use environment variables
