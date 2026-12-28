# Contributing

## Branch and pull-request workflow

- Keep `main` stable; do not commit directly to it.
- Create branches from the latest `main`: `feature/<short-name>`, `fix/<short-name>`, or `docs/<short-name>`.
- Keep each pull request focused and reasonably small.
- Open pull requests against `main`, describe the change, and request at least one teammate review.
- Resolve review conversations and wait for required checks before merging.
- Do not force-push shared branches.

## Commit messages

Use a short imperative description with one of these prefixes:

- `feat:` new functionality
- `fix:` bug fix
- `docs:` documentation
- `test:` tests
- `refactor:` code restructuring without behavior change
- `chore:` maintenance

Example: `feat: add temperature threshold handling`.

## Coding standards

### General
- Use meaningful, consistent names.
- Keep functions and modules focused.
- Avoid duplicated logic; extract reusable helpers when appropriate.
- Handle errors explicitly and avoid silently swallowing failures.
- Add or update tests when behavior changes.
- Document setup steps, configuration, and non-obvious design decisions.
- Never commit passwords, API keys, tokens, private certificates, or real secrets. Use environment variables and provide a sanitized example configuration when needed.

### Python (backend/tools)
- Follow PEP 8.
- Use four spaces for indentation.
- Prefer clear type hints for public functions and data structures.
- Keep dependencies documented.

### JavaScript/TypeScript (frontend)
- Use consistent formatting and the project's configured linter when one is introduced.
- Prefer `const`; use `let` only when reassignment is needed.
- Use descriptive component, variable, and function names.
- Keep UI components focused and reusable.

### Embedded / ESP32 firmware
- Use descriptive names for pins, sensor values, and thresholds.
- Keep sensor acquisition, communication, and alert logic separated where practical.
- Document units, sampling assumptions, and hardware pin mappings.
- Avoid blocking operations in time-sensitive acquisition paths where possible.

## Pull-request checklist

- [ ] The change has a clear description and scope.
- [ ] Relevant tests or manual checks were performed.
- [ ] Documentation is updated where necessary.
- [ ] No secrets or unrelated generated files are included.
- [ ] The PR is based on the latest `main`.
