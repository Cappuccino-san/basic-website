# Contributing to basic-website

Thank you for your interest in contributing to `basic-website`!

## Development Workflow

1. Fork the repository and create a short-lived branch off `main`:
   ```bash
   git checkout -b feat/your-feature-name
   ```
2. Make your changes in `index.html` or supporting documentation.
3. Verify your changes locally by serving the site over HTTP:
   ```bash
   python -m http.server 8000
   ```
   Then open `http://localhost:8000` in your browser and check the DevTools console for errors.
4. Commit your changes using [Conventional Commits](https://www.conventionalcommits.org/):
   - `feat(ui): add dark mode toggle`
   - `fix(a11y): improve button contrast`
   - `docs(readme): update local server instructions`
   - `chore(ci): update workflow checks`
5. Open a Pull Request against `main` and ensure all CI checks pass.

## Code Standards

- Keep HTML semantic and valid (`<!DOCTYPE html>`, `lang`, `charset`, `viewport`).
- Ensure no secrets, `.env` files, or temporary artifacts are committed.
- Keep dependencies minimal (zero build step required).
