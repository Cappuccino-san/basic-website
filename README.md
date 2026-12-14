# basic-website

[![CI](https://github.com/Cappuccino-san/basic-website/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Cappuccino-san/basic-website/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Cappuccino-san/basic-website)](https://github.com/Cappuccino-san/basic-website/releases)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A zero-build, single-file static website starter built with semantic HTML5, Tailwind CSS (CDN), and vanilla JavaScript. Designed as a clean, immediately runnable local homepage template with automated HTML/JS validation in CI.

## Key Systems / Features

- **Zero-Build Architecture**: Single self-contained `index.html` with no bundler, transpiler, or `node_modules` required.
- **Responsive Layout**: Centered card container styled with custom CSS3 and Tailwind CSS utility classes.
- **Interactive DOM Control**: Vanilla ES6+ event listener (`#actionButton`) with state and style updates.
- **Automated Quality Gates**: GitHub Actions CI (`ci.yml`) running `html-validate` and inline JavaScript syntax verification on every push and pull request.

## Quick Start / Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Cappuccino-san/basic-website.git
   cd basic-website
   ```

2. **Serve locally over HTTP:**
   ```bash
   python -m http.server 8000
   ```
   Open `http://localhost:8000` in your browser (or open `index.html` directly).

## Verification / Testing

Run the same HTML validation check used in CI:

```bash
npx --yes html-validate index.html
```

## Latest Release Highlights

- **v0.1.0**: Initial standardized release with semantic HTML5 validation, GitHub Actions CI, Dependabot for `github-actions`, governance templates, and security policy.

## Roadmap

- [ ] Add optional GitHub Pages deployment workflow
- [ ] Add dark mode toggle with `prefers-color-scheme` support
- [ ] Add Playwright/browser smoke test for button interaction
