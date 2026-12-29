# Contributing to Mini-Digi 🛒

Thanks for your interest in contributing! This guide explains how to set up your environment, propose changes, and get them merged.

By participating, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

---

## 📋 Table of Contents

- [Ways to Contribute](#ways-to-contribute)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Project Structure & Conventions](#project-structure--conventions)
- [Testing](#testing)
- [Linting & Code Quality](#linting--code-quality)
- [Database Migrations](#database-migrations)
- [Commit Message Guidelines](#commit-message-guidelines)
- [Pull Request Process](#pull-request-process)
- [Reporting Bugs](#reporting-bugs)
- [Security Issues](#security-issues)
- [Questions & Support](#questions--support)

---

## Ways to Contribute

- **Bug reports** — open an issue describing the problem, steps to reproduce, and expected behavior.
- **Feature requests** — open an issue first to discuss the idea before writing code.
- **Pull requests** — fixes, features, tests, documentation, translations (`locale/`: de, es, fr, ru).
- **Documentation** — improvements to `README.md`, docstrings, and comments.

For larger changes (new apps, schema redesigns, AI/Vex behavior changes), please open an issue for discussion first.

---

## Getting Started

### 1. Fork & Clone

```bash
git clone https://github.com/<your-username>/mini-digi.git
cd mini-digi
git remote add upstream https://github.com/cmd-3324/mini-digi.git
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

> **Note:** Python 3.10+ is required (CI runs on Python 3.13). Keep `requirements.txt` pinned and free of merge-conflict markers.

### 4. Environment Variables

Create a `.env` file in the project root:

```
SECRET_KEY=your_dev_secret_key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
```

**Never commit `.env`, `SECRET_KEY`, API keys, or credentials.**

### 5. Migrate & Seed

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py seed_products
```

### 6. Run the Server

```bash
python manage.py runserver
```

App: **http://127.0.0.1:8000** — admin panel at `/admin/`.

### Docker (alternative)

```bash
docker build -t mini-digi .
docker run -p 8000:8000 mini-digi
# or
docker-compose up
```

---

## Development Workflow

1. Sync with upstream before starting work:
   ```bash
   git fetch upstream
   git checkout main
   git merge upstream/main
   ```
2. Create a feature branch from `main`:
   ```bash
   git checkout -b feature/amazing-feature
   # or: fix/bug-description, docs/..., test/...
   ```
3. Make your changes in small, focused commits.
4. Run tests and linters (see below).
5. Push your branch and open a Pull Request against `main`.

---

## Project Structure & Conventions

| App / Path | Purpose |
|---|---|
| `shop/` | Products, categories, variants, Vex chatbot (`shop/views/chat.py`), auth, newsletter |
| `cart/` | Shopping cart logic |
| `orders/` | Checkout & order management |
| `dashboard/` | User profile, notifications, wishlist |
| `support/` | Tickets & support |
| `mini_digi/` | Project settings, middleware, URLs |
| `templates/` | Django HTML templates (components, partials, per-app dirs) |
| `static/` | CSS, JS, images, fonts (Tailwind + Bootstrap 5) |
| `locale/` | Translations (de, es, fr, ru) |
| `.github/workflows/` | CI: tests, Docker build, link check, release, notifications |

**Conventions:**

- Follow Django best practices: fat models, thin views; split views/models into modules (`shop/views/`, `shop/models/`) as the codebase already does.
- Keep each app self-contained and loosely coupled.
- Templates: reuse `templates/components/` partials (navbar, footer, card) instead of duplicating markup.
- Frontend: mobile-first; Tailwind utility classes with the existing custom styles — match surrounding code style.
- Never hardcode secrets or environment-specific values; use `python-decouple` / `.env`.
- User uploads belong in `media/` (already git-ignored patterns — don't commit generated media).

---

## Testing

Run the full test suite before opening a PR:

```bash
python manage.py test
```

With coverage (optional):

```bash
pytest --cov=.
```

- Add tests for new behavior and bug fixes (`shop/tests.py`, per-app `tests.py`, or `tests/` modules).
- CI runs `python manage.py test` on pushes to `main` (`.github/workflows/test.yml`).

---

## Linting & Code Quality

```bash
ruff check .
ruff format .
```

- Keep functions small and focused; avoid unnecessary comments.
- Use meaningful names; follow existing naming patterns (e.g., `product.py`, `cart_models.py`).
- Validate user input on the server side; escape user content in templates to prevent XSS.
- Preserve CSRF protection on all state-changing forms and endpoints.

---

## Database Migrations

- Generate migrations for model changes:
  ```bash
  python manage.py makemigrations
  python manage.py migrate
  ```
- Commit migration files together with the model change.
- Never edit an already-committed migration that exists on `main`; create a new one instead.
- Review migrations for reversibility (`--reverse`) when possible.

---

## Commit Message Guidelines

- Use the imperative mood: `Add product variant filter`, not `Added...`.
- Keep the subject line short; add body details for complex changes.
- Reference issues: `Fix cart quantity bug (#42)`.
- **Skipping CI:** prefix the message with `[actions skip]` (or include `[skip-ci]` / `[skip-tests]`) only for docs/infra-only changes that don't need the test pipeline.

Examples:

```
[actions skip] Add CONTRIBUTING.md

Fix stale cart price recalculation on variant switch

Add tests for newsletter unsubscribe flow
```

---

## Pull Request Process

1. **Title:** concise summary of the change.
2. **Description:** what changed, why, and how to test it. Screenshots for UI changes.
3. **Checklist:**
   - [ ] Branch is up to date with `main`
   - [ ] `python manage.py test` passes
   - [ ] `ruff check .` passes
   - [ ] New code has tests; migrations committed if models changed
   - [ ] No secrets, `.env` files, or conflict markers committed
   - [ ] Docs updated if behavior changed (`README.md`, docstrings)
4. Maintainers may request changes. Squash-merge is preferred for messy histories.
5. One feature/fix per PR — unrelated changes make review harder.

---

## Reporting Bugs

Open an issue including:

- **Environment:** OS, Python version, browser (for frontend bugs).
- **Steps to reproduce.**
- **Expected vs. actual behavior.**
- **Screenshots / logs** where applicable.
- Search existing issues first to avoid duplicates.

---

## Security Issues

**Do not open public issues for vulnerabilities.**

Report privately to the maintainers (see contact info in `README.md`). Include a description, affected component, and reproduction steps. We will acknowledge and coordinate a fix before any disclosure.

---

## Questions & Support

- **Issues / discussion:** [github.com/cmd-3324/mini-digi](https://github.com/cmd-3324/mini-digi)
- **Email:** programmers378@gmail.com
- **WhatsApp:** @minidigiSupport

---

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE) of this project.
