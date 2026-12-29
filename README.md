# Mini-Digi 🛒

**An AI-powered e-commerce platform built with Django, featuring intelligent product recommendations and a conversational shopping assistant named "Vex".**

---

## 🚀 Overview

Mini-Digi is a full-featured, production-grade e-commerce web application that combines a modern, responsive frontend with a robust Django backend. It integrates an intelligent chatbot assistant, "Vex," to provide users with personalized product recommendations, real-time support, and a seamless shopping experience.

### 🌟 Key Features

- **Product Catalog:** Browse, search (with autocomplete), and filter products by category, price, color, size, and other attributes — including product **variants** with their own images and rates.
- **Intelligent Chatbot (Vex):** An AI-powered assistant (OpenRouter-backed) that helps users find products, answers queries, and provides recommendations via a floating chat widget with local chat history.
- **Dynamic Shopping Cart:** Add, update, and remove items with real-time price calculations.
- **Order Management:** Secure checkout, order confirmation, payment step, and user order history with search.
- **Reviews & Comments:** Product comments with likes/dislikes, edit, and delete (`reviews` app).
- **Wishlist & Favorites:** Toggle favorites, dedicated wishlist page with AJAX search.
- **User Authentication:** Sign-up, login, email flows, and profile management powered by Django-Allauth.
- **User Dashboard:** Profile editing, password change, order list, notifications, and support tickets.
- **Support Tickets:** Create and track support tickets with file attachments.
- **Newsletter & Contact:** Newsletter subscribe endpoint and contact form.
- **Currency Switching:** Session-based currency selection (`/currency/set/`).
- **Internationalization:** URL-prefixed locales — English, French, Russian, German, Spanish (`locale/`).
- **Rate Limiting:** Global per-IP request rate limit middleware + `django-ratelimit`.
- **Responsive & Modern UI:** Mobile-first frontend built with Tailwind CSS, Bootstrap 5, and custom styles.
- **Admin Dashboard:** Django admin for managing products, categories, orders, reviews, and users.

---

## 🏗️ Project Architecture

### 📁 Project Structure

```
mini-digi/
├── .env                    # Environment variables (local only, never commit)
├── .env.example            # Template for required env vars
├── .gitignore
├── .dockerignore
├── Dockerfile              # python:3.13-slim image
├── docker-compose.yml      # App + MySQL 8 services
├── manage.py
├── requirements.txt        # Pinned Python dependencies
├── robots.txt
├── LICENSE                 # MIT
├── README.md
├── CONTRIBUTING.md         # How to contribute
├── CODE_OF_CONDUCT.md
├── HOW_TO_INTEGRATE.md     # Vex chatbot integration steps
├── AGENTS.md / CLAUDE.md   # AI-agent project instructions
├── .github/
│   └── workflows/
│       ├── test.yml                # Django tests (main)
│       ├── docker-build.yml        # Build & push image to Docker Hub
│       ├── link-check.yml          # Broken-link checker
│       ├── notification-sender.yml # Email notifications
│       ├── backup.yml              # Zip + rclone backup to Drive
│       └── release.yml             # Tag & GitHub release (postgres branch)
├── commands/               # Project-level management commands app
│   └── management/commands/
│       ├── cache_cleanup.py
│       ├── compile_with_date.py
│       └── touch_flow.py
├── mini_digi/              # Project settings & configuration
│   ├── settings.py         # Apps, middleware, DB (PostgreSQL), Redis cache, i18n, email
│   ├── urls.py             # Root URLconf (i18n_patterns)
│   ├── middleware.py       # GlobalRateLimitMiddleware
│   ├── views.py / views/
│   ├── asgi.py / wsgi.py
├── migrations/             # Project-level migrations
├── shop/                   # Core catalog, Vex chat, auth views, newsletter
│   ├── models/             # product.py, variant.py, category.py, cart_models.py, newsletter.py
│   ├── views/              # products.py, chat.py, auth.py, contact.py, newsletter.py
│   ├── templatetags/       # shop_tags.py, emoji_tags.py
│   ├── management/commands/  # seed_products.py, 0004_product_available.py
│   ├── migrations/         # 0001–0018
│   ├── urls.py, admin.py, validators.py, context_processors.py, tests.py
├── cart/                   # Cart models, views, context processor (item count)
├── orders/                 # Checkout, confirmation, order models
├── dashboard/              # Profile, notifications, wishlist, order history
├── support/                # Tickets, attachments, support_tags
├── reviews/                # Product comments, likes, review_tags
├── locale/                 # Translations: de, es, fr, ru
├── static/                 # css/, js/ (chatbot-widget, main, …), lib/, img/, fonts/
├── media/                  # User uploads (categories, products, ticket attachments)
├── structure/              # flowchart.txt, diagram.png (architecture notes)
└── templates/
    ├── base.html
    ├── account/            # Allauth authentication templates
    ├── components/         # navbar, footer, card, FAQs, helps
    ├── cart/  orders/  shop/  dashboard/  reviews/  support/
    └── partials/
```

---

## 💻 Technology Stack

### Backend
| Technology | Purpose |
|------------|---------|
| **Django 6.1** | Web framework (Python 3.13) |
| **PostgreSQL** | Primary database (configurable via `DB_*` env vars) |
| **Redis** | Cache backend (`django-redis`, fails open if down) |
| **Django-Allauth** | Authentication & user management |
| **Django Crispy Forms** | Form rendering & styling (Bootstrap 5) |
| **Django-Tailwind** | Tailwind CSS integration |
| **Django-Ratelimit / custom middleware** | Per-IP request throttling |
| **Pillow** | Image processing |
| **DRF / FastAPI** | Present in dependencies for API tooling |

### Frontend
| Technology | Purpose |
|------------|---------|
| **Tailwind CSS** | Utility-first CSS framework |
| **Bootstrap 5** | Responsive layout & components |
| **Owl Carousel** | Product carousels & sliders |
| **Font Awesome / Animate.css** | Icons & animations |
| **Vanilla JavaScript** | Chat widget, AJAX search, cart & profile interactions (`static/js/`) |

### AI & Integrations
| Technology | Purpose |
|------------|---------|
| **Vex (OpenRouter)** | Chat assistant via OpenAI-compatible SDK (`shop/views/chat.py`) |
| **n8n** | Workflow automation for backend tasks |
| **Docker** | Containerization & deployment |
| **Git / GitHub** | Version control & collaboration |

### CI/CD (GitHub Actions)
| Workflow | Trigger / purpose |
|----------|-------------------|
| `test.yml` | Push to `main` — `python manage.py test` (Python 3.13); skip with `[skip-ci]` / `[skip-tests]` |
| `docker-build.yml` | Build & push `docker.io/<user>/mini-digi:latest`; skip with `[skip-docker]` / `[skip-ci]` |
| `link-check.yml` | Broken-link scan on `main` and `postgres` |
| `notification-sender.yml` | Email notification jobs |
| `backup.yml` | Scheduled zip + rclone upload to Google Drive (25-day retention) |
| `release.yml` | Tag creation & GitHub release from `postgres` branch |

---

## 🤖 AI Assistant: Vex

"Vex" is an intelligent chatbot integrated into Mini-Digi:

- **Product Discovery:** Users can ask for product recommendations based on their preferences.
- **Instant Support:** Answers frequently asked questions about products, shipping, and returns.
- **Conversational Interface:** Floating widget (`static/js/chatbot-widget.js`) with per-session history saved in `localStorage` (12 messages/session).
- **Backend:** `shop/views/chat.py` calls OpenRouter (`https://openrouter.ai/api/v1`) using the `openai` SDK with the free `openrouter/free` model routing.

**Configuration:**

```
OPENROUTER_API_KEY=your_key_here   # in .env
```

The widget expects `POST /api/chat/`. Route wiring and deployment steps are documented in [`HOW_TO_INTEGRATE.md`](HOW_TO_INTEGRATE.md).

**Vex is designed to make shopping intuitive, engaging, and efficient.**

---

## 🛠️ Installation & Setup

### Requirements
- **Python 3.13** (CI and Docker use 3.13; 3.10+ should work)
- **PostgreSQL** running locally (defaults: db `mini-digi`, user `postgres`, password `1234`, host `127.0.0.1:5432`)
- **Redis** recommended (cache degrades gracefully if unavailable)

### 1. Clone the Repository
```bash
git clone https://github.com/cmd-3324/mini-digi.git
cd mini-digi
```

### 2. Create a Virtual Environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Set Up Environment Variables
Copy the example and fill in real values:
```bash
cp .env.example .env
```

`.env.example`:
```
REDIS_URL=redis://127.0.0.1:6379/
OPENROUTER_API_KEY=
EMAIL_HOST_PASSWORD=
DB_NAME=mini-digi
DB_USER=postgres
DB_PASSWORD=1234
DB_HOST=127.0.0.1
DB_PORT=5432
```

> **Never commit `.env`, API keys, or passwords.**

### 5. Apply Database Migrations
```bash
python manage.py migrate
```

### 6. Create a Superuser (Admin)
```bash
python manage.py createsuperuser
```

### 7. Seed the Database with Sample Products
```bash
python manage.py seed_products
```

### 8. Run the Development Server
```bash
python manage.py runserver
```

Your application will be accessible at **http://127.0.0.1:8000** (admin at `/admin/`).

---

## 🐳 Docker Deployment

`docker-compose.yml` runs the app plus **MySQL 8** (`db` service) with healthchecks.

> **Note:** `settings.py` currently selects the **PostgreSQL** engine by default. Point `DB_*` env vars at the compose database (or switch the engine) before relying on compose for the database.

### Build & Run
```bash
docker build -t mini-digi .
docker run -p 8000:8000 mini-digi

# or full stack
docker-compose up
```

---

## 📜 Development Scripts

| Command | Description |
|---------|-------------|
| `python manage.py seed_products` | Populate database with sample product data |
| `python manage.py tailwind start` | Start Tailwind CSS build process |
| `python manage.py collectstatic` | Collect static files for production |
| `python manage.py test` | Run test suite |
| `python manage.py makemigrations` / `migrate` | Create/apply schema migrations |
| `python manage.py cache_cleanup` | Project cache cleanup command |
| `ruff check .` / `ruff format .` | Lint & format |
| `pytest --cov=.` | Tests with coverage (optional) |
| `docker-compose up` | Start application with Docker Compose |

---

## 🌐 API Endpoints

All app routes below are mounted under URL-language prefixes via `i18n_patterns` (e.g. `/en/shop/`, `/de/shop/`); the unprefixed forms are shown for clarity.

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Homepage with featured products |
| `/shop/` | GET | Product listing with filters & search |
| `/shop/<slug>/` | GET | Product detail page (variants, reviews) |
| `/search/autocomplete/` | GET | Product search autocomplete |
| `/favorite/<slug>/` | POST | Toggle product favorite |
| `/currency/set/` | POST | Set session currency |
| `/newsletter/subscribe/` | POST | Newsletter subscription |
| `/cart/` | GET | View shopping cart |
| `/cart/add/<product_id>/` | POST | Add item to cart |
| `/cart/update/<item_id>/` | POST | Update cart line |
| `/cart/remove/<item_id>/` | POST | Remove cart line |
| `/orders/checkout/` | GET/POST | Checkout and place order |
| `/orders/confirmation/<pk>/` | GET | Order confirmation |
| `/dashboard/` | GET | User dashboard home |
| `/dashboard/profile/` | GET/POST | Profile view / update |
| `/dashboard/orders/` | GET | Order history (AJAX search at `/orders/search/`) |
| `/dashboard/wishlist/` | GET | Wishlist |
| `/dashboard/notifications/` | GET | Notifications list |
| `/accounts/…` | GET/POST | Allauth authentication (login/signup/email) |
| `/support/tickets/` | GET | Support ticket list |
| `/support/tickets/create/` | GET/POST | Create support ticket |
| `/reviews/product/<slug>/` | GET | Product comments |
| `/reviews/<pk>/like/`, `/dislike/` | POST | Comment voting |
| `/admin/` | GET | Django admin |
| `/api/chat/` | POST | Vex chat endpoint (widget; see `HOW_TO_INTEGRATE.md`) |

---

## 🎯 Key Design Decisions

1. **Modular Architecture:** Each application (`shop`, `cart`, `orders`, `support`, `dashboard`, `reviews`) is self-contained and loosely coupled.
2. **Split Views & Models:** Complex apps split into `views/` and `models/` packages for maintainability.
3. **AI Integration:** Vex is OpenRouter-backed and extensible — swap models in `shop/views/chat.py` without touching the widget.
4. **Responsive by Default:** Mobile-first frontend for a seamless experience across devices.
5. **Fail-open infrastructure:** Redis cache errors never 500 the site; global rate limiter returns JSON 429 instead of blocking static/media.
6. **Developer Experience:** Seed data, `.env.example`, Docker support, CI tests, and docs (`CONTRIBUTING.md`, `HOW_TO_INTEGRATE.md`) reduce onboarding time.

---

## 🤝 Contributing

Contributions are welcome — see **[CONTRIBUTING.md](CONTRIBUTING.md)** for setup, branch naming, testing, linting, commit tags (`[actions skip]`, `[skip-ci]`), and PR checklist. All participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).

Quick path:

1. Fork the repository and create a branch (`git checkout -b feature/amazing-feature`).
2. Make changes, run `python manage.py test` and `ruff check .`.
3. Commit with a clear message (`[actions skip]` only for docs/infra-only changes).
4. Push the branch and open a Pull Request against `main`.

---

## 📝 License

This project is licensed under the MIT License. See the [`LICENSE`](LICENSE) file for details.

---

## 📬 Contact & Community

- **Author:** Max (cmd-3324)
- **Email:** programmers378@gmail.com
- **Whatsapp:** @minidigiSupport
- **GitHub:** [cmd-3324](https://github.com/cmd-3324)
- **Project Link:** [https://github.com/cmd-3324/mini-digi](https://github.com/cmd-3324/mini-digi)

---

**© 2026 Mini-Digi. All rights reserved.**
