<div align="center">

# 💎 Crystal Readymades

**The online store for Crystal Readymades: clothing, accessories and home décor, with Razorpay checkout.**

[![Live site](https://img.shields.io/badge/Live-crystalreadymades.com-9333EA?style=for-the-badge)](https://crystalreadymades.com)

![Django](https://img.shields.io/badge/Django_6-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST_Framework-A30000?logo=django&logoColor=white)
![React](https://img.shields.io/badge/React_18-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-0C2451?logo=razorpay&logoColor=white)

</div>

<!-- Screenshot placeholder: add a capture of the home page as docs/screenshot.png and uncomment.
<p align="center"><img src="docs/screenshot.png" alt="Crystal Readymades home page" width="800" /></p>
-->

## 🎯 What it is and why

Crystal Readymades needed its own storefront instead of relying on marketplaces. This repo is the full stack behind [crystalreadymades.com](https://crystalreadymades.com): a Django REST API that handles the catalogue, accounts, orders and payments, and a React + TypeScript web app (installable as a PWA) for shoppers and store admins.

## ✨ Features

**For shoppers**
- Browse nested categories, brands and products, and read or write reviews.
- Cart, wishlist and checkout with **Razorpay** (order creation and payment verification on the server).
- Sign up with **email OTP verification**; changing your email is verified the same way.
- Account page with multiple saved addresses and a default address.
- Order history, order details and in-app notifications, plus welcome, order-placed and status-update emails.
- Support tickets.
- About, Our Story, Blog, FAQ, and Terms, Privacy, Refund and Shipping policy pages.

**For admins**
- Dashboard with stats and recent orders.
- Add and edit products, update order status, moderate reviews and handle support tickets.
- Store settings and homepage hero slides (with separate mobile images).
- Django admin at `/admin/`.

## 🧰 Tech stack

| Area | Tools |
|---|---|
| Backend | Django 6, Django REST Framework, custom JWT auth (PyJWT), django-cors-headers, WhiteNoise, Gunicorn |
| Database | SQLite by default; PostgreSQL via `psycopg2` |
| Payments and email | Razorpay, Zoho Mail SMTP |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, React Router, Axios, vite-plugin-pwa |

## 🚀 Install

**Backend:**

```bash
git clone https://github.com/akashch1512/crystalreadymades.com.git
cd crystalreadymades.com/myproject
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Set these environment variables (a `.env` file in `myproject/` works too):

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Django secret key |
| `DEBUG` | `True` for local development |
| `ALLOWED_HOSTS` | Comma-separated host names |
| `key_id`, `key_secret` | Razorpay API keys |
| `ZOHO_EMAIL`, `ZOHO_PASSWORD` | SMTP account for OTP and order emails |
| `CORS_ALLOWED_ORIGINS` | Comma-separated frontend origins |

```bash
python manage.py migrate
python seed_db.py                  # optional: sample data
python manage.py runserver         # http://127.0.0.1:8000
```

**Frontend:**

```bash
cd frontend
npm install
VITE_API_URL=http://127.0.0.1:8000 npm run dev    # http://localhost:5173
```

## 🎮 Usage

Open the frontend, create an account (check your email for the OTP), add products to the cart and check out with Razorpay test keys. To reach the admin dashboard, set your user's `role` to `admin` (for example in Django admin, after `python manage.py createsuperuser`).

The API lives under `/api/` (auth, products, orders, payment, addresses, notifications, support tickets, hero slides); see `myproject/myproject/urls.py` for the full list.

### Project layout

```
myproject/
  myproject/      Django settings and URLs
  store/          models, serializers, views, JWT auth, email service
  seed_db.py      sample data
frontend/
  src/pages/      storefront, account and admin pages
  src/components/ UI by area (home, products, cart, checkout, account, admin)
  src/contexts/   auth, cart and order state
```

## 🗺️ Roadmap

- [ ] Automated tests for the API
- [ ] Switch the default database to PostgreSQL (the config is in `settings.py`, commented out)

## 👥 Team

Built by [Akash Chaudhari](https://github.com/akashch1512), Neel Belsare and Aditya Tawde.

## 📄 License

No license has been chosen yet. All rights reserved by the owners.
