# Contributing

Thank you for your interest in contributing.

## Guidelines

1. **Keep changes focused:** Prefer small, single-purpose pull requests with a clear problem statement and verification notes.
2. **Match existing style & safety conventions:**
   - Avoid shell interpolation (`shell=True`, unquoted strings) when invoking subprocesses.
   - Use `Text.PlainText` for dynamic UI text in Omarchy QML plugins and localize user-facing strings in `i18n/en.json`.
   - Keep external dependencies minimal and pinned.
3. **Test before opening a PR:** Run the repository's local unit tests and validation checks (for example, `node --test`, `python3 -m unittest`, `omarchy plugin validate .`, or `./gradlew testDebugUnitTest`).
4. **Be explicit about hardware or platform verification:** If a change affects hardware-specific or OS-specific behavior, state clearly what was tested on real hardware versus unit-tested.

## Pull Request Process

- Fork the repository and create a descriptive branch from `main`.
- Ensure all GitHub Actions checks pass.
- Describe what changed, why, and how you verified it in the PR description.
