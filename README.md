# Northstar Store — Django E-commerce Starter

A responsive fashion-store demo built with Django, HTML, CSS, and JavaScript. It includes customer registration/login, product catalogue and search, category filtering, a session-based shopping cart, checkout, order history, staff order management, Django Admin, and optional Stripe Checkout integration.

> **Important:** This is a starter project, not a certified production store. Before real sales, configure production hosting, HTTPS, backups, email, privacy/terms, delivery/tax rules, payment webhooks, monitoring, and security review. Stripe works only after you add your own test keys and configure the webhook.

## 1. Requirements

- Python 3.10 or newer
- pip
- A terminal (Windows PowerShell, macOS/Linux, or GitHub Codespaces)

## 2. Run on Windows

Open PowerShell in the extracted `northstar_store` folder:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

If PowerShell blocks activation, you can use Command Prompt and run:
```bat
.venv\Scripts\activate.bat
```

Open `http://127.0.0.1:8000/`. Admin is at `http://127.0.0.1:8000/admin/`.

## 3. Run in GitHub Codespaces

In the terminal, from the project folder:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 0.0.0.0:8000
```

Open port 8000 from the Codespaces **Ports** tab. Keep the `.env` file private and never commit it.

## 4. Add products

1. Sign in to `/admin/` with the superuser created above.
2. Create one or more **Categories**.
3. Create **Products** and choose a category, name, price in AED, stock, and optional image URL.
4. Set `is_active` to enabled.
5. Visit the storefront.

The site starts with an empty database; sample products are not automatically created.

## 5. Customer and staff features

- Customers register at `/register/`, sign in at `/accounts/login/`, add products to their cart, and place orders.
- Customers see only their own orders at `/account/`.
- Staff/superusers can use `/staff/orders/` to update order statuses.
- Django Admin at `/admin/` manages categories, products, users, and orders.
- For a staff account, create a user in Admin and enable **Staff status**. Give permissions carefully.

## 6. Optional Stripe test payments

1. Create a Stripe account and obtain **test-mode** API keys from the Stripe Dashboard.
2. Put the test secret key and publishable key in `.env` as `STRIPE_SECRET_KEY` and `STRIPE_PUBLISHABLE_KEY`. The publishable key is currently not displayed in the UI; keep it available for future frontend use.
3. Set `SITE_URL` to the externally reachable development URL.
4. Install/run Stripe CLI and forward events to `http://127.0.0.1:8000/stripe/webhook/`, then put the webhook signing secret in `STRIPE_WEBHOOK_SECRET`.
5. Test only with Stripe test-mode cards documented by Stripe. Never use real card details in test mode.

The app marks an order paid only when a valid signed `checkout.session.completed` webhook confirms payment. If the browser returns before the webhook, the order may temporarily remain pending.

## 7. Run tests and checks

```bash
python manage.py test
python manage.py check
python manage.py check --deploy
```

`check --deploy` will warn about settings that should be adjusted before production. Do not deploy with the development secret key or `DEBUG=True`.

## 8. Before production

- Set a long random `DJANGO_SECRET_KEY` and `DJANGO_DEBUG=False`.
- Set `DJANGO_ALLOWED_HOSTS` to your exact domain(s).
- Configure HTTPS, secure cookies, CSRF trusted origins as required by your host, and a production database (e.g. PostgreSQL).
- Configure static file collection (`python manage.py collectstatic`) and persistent media storage.
- Configure backups, error monitoring, email verification/password reset email, privacy policy, terms, tax, delivery fees, refunds, and customer support.
- Review stock reservation/expiry for abandoned Stripe sessions. This starter decrements stock when an order is created; cancelled/expired Stripe sessions require an operational reconciliation policy.
- Configure and test Stripe webhooks on the deployed URL.
- Review all business rules with your developer before accepting payments.

## Project structure

```text
northstar_store/
├── config/                 # Django settings and URL routing
├── store/                  # Products, cart, orders, views, admin, tests
├── templates/              # HTML templates
├── static/css/site.css     # Responsive design system
├── static/js/site.js       # Mobile navigation and form UX
├── manage.py
├── requirements.txt
└── .env.example
```
