# CLAUDE.md - AI Assistant Guidelines for Netgister

## Project Overview

Netgister is a new project repository. This document provides guidelines for AI assistants working with this codebase.

**Repository:** kbidne/Netgister
**Primary Branch:** main
**Current State:** Initial setup (minimal codebase)

## Current Repository Structure

```
Netgister/
├── README.md          # Project readme
├── CLAUDE.md          # This file - AI assistant guidelines
└── .git/              # Git repository data
```

## Development Guidelines

### Git Workflow

1. **Branch Naming Convention**
   - Feature branches: `feature/<description>`
   - Bug fixes: `fix/<description>`
   - AI assistant branches: `claude/<session-id>`

2. **Commit Messages**
   - Use clear, descriptive commit messages
   - Format: `<type>: <short description>`
   - Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`
   - Example: `feat: add user authentication module`

3. **Before Committing**
   - Ensure code compiles/runs without errors
   - Run any available tests
   - Review changes with `git diff`

### Code Style Conventions

When adding code to this project, follow these general principles:

1. **File Organization**
   - Keep related functionality together
   - Use meaningful file and directory names
   - Separate concerns (e.g., src/, tests/, docs/)

2. **Documentation**
   - Document public APIs and complex logic
   - Keep README.md updated with setup instructions
   - Add inline comments for non-obvious code

3. **Testing**
   - Write tests for new functionality
   - Maintain existing test coverage
   - Run tests before committing

### Security Practices

1. **Never commit sensitive data**
   - No API keys, passwords, or secrets in code
   - Use environment variables for configuration
   - Add sensitive files to .gitignore

2. **Code Review**
   - Review for common vulnerabilities (OWASP Top 10)
   - Validate all user inputs
   - Use parameterized queries for database operations

## AI Assistant Instructions

### When Working on This Repository

1. **Always start by understanding context**
   - Read existing documentation
   - Review recent commits
   - Check for existing patterns and conventions

2. **Follow existing conventions**
   - Match the coding style of existing code
   - Use established patterns in the codebase
   - Maintain consistency

3. **Make incremental changes**
   - Break large tasks into smaller commits
   - Test after each significant change
   - Document what was done and why

4. **Communication**
   - Explain your reasoning for design decisions
   - Note any assumptions made
   - Highlight potential concerns or trade-offs

### Common Tasks

#### Adding New Features
1. Create appropriate directory structure if needed
2. Implement the feature with proper error handling
3. Add tests for the new functionality
4. Update documentation as necessary
5. Commit with descriptive message

#### Fixing Bugs
1. Understand the root cause before fixing
2. Add tests to prevent regression
3. Minimize changes to affected area
4. Document the fix in commit message

#### Code Refactoring
1. Ensure tests exist before refactoring
2. Make small, incremental changes
3. Verify behavior is preserved after each change
4. Update any affected documentation

## Build & Development Commands

*This section will be populated as the project develops with specific commands for:*
- Installing dependencies
- Running the application
- Running tests
- Building for production
- Linting and formatting

## Project Dependencies

*Dependencies will be documented here as they are added to the project.*

## Architecture Notes

*Architecture decisions and patterns will be documented here as the project grows.*

## Known Issues & Technical Debt

*Track known issues and areas for improvement here.*

## Additional Resources

- Repository: https://github.com/kbidne/Netgister

---

*Last updated: 2025-11-20*
*This document should be updated as the project evolves.*
