# Contributing Guide

This project uses documented coding conventions and repository instructions so that human contributors and AI assistants (including Copilot) produce consistent code.

## Core Conventions

- Follow PSR-12 style.
- Use 4-space indentation.
- Keep controller actions thin: validate, authorize, delegate.
- Keep business rules in services and persistence logic in models.
- Reuse helpers only for shared cross-cutting concerns.

## Security Conventions

- Validate and sanitize user input at boundaries.
- Use parameterized queries/prepared statements for database interactions.
- Require login and permission checks for protected actions.
- Verify CSRF tokens on all state-changing POST requests.
- Escape output in views using `htmlspecialchars` by default.

## Error and UX Conventions

- Use session flash messages consistently:
    - `$_SESSION['error']` for failures
    - `$_SESSION['success']` for successful actions
- Use redirects after successful POST actions.

## Copilot Standardization

Copilot follows project-specific instructions from:

- `.github/copilot-instructions.md`

Keep that file updated when conventions evolve.

## Linting and Formatting

A PHPCS ruleset is provided in `phpcs.xml.dist`.

Examples:

```bash
# If PHPCS is installed globally
phpcs

# If PHPCS is installed via Composer
vendor/bin/phpcs
```

## Pull Request Expectations

- Keep changes scoped to the task.
- Avoid unrelated refactors.
- Update docs/tests when behavior changes.
- Ensure style/security conventions are preserved.

## Feature Scope Discipline (AI + Humans)

- Implement only the requested feature and directly related code paths.
- Avoid touching unrelated files, routes, naming, or control flow.
- If a broad refactor seems necessary, propose it separately instead of mixing it into the feature PR.
- Include a short scope note in PR descriptions:
    - What changed
    - What was intentionally left unchanged
