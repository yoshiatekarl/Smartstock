# SmartStock

**An inventory and product management system with a secure Python REST API.**

SmartStock helps small businesses replace notebooks and spreadsheets with one simple system. Admins and staff track products, record every stock-in and stock-out, and get low-stock alerts before items run out. A Django REST API handles all the logic, secured with JWT login and role-based access.

> Built as the final project for **Intermediate Application Development** at De La Salle-College of Saint Benilde, 2026.

![SmartStock dashboard](docs/screenshots/03-dashboard.png)

---

## Features

- **Secure login:** JWT access and refresh tokens, with refresh token rotation
- **Role-based access:** Admin and Staff roles, each seeing only what they need
- **Dashboard:** total products, low-stock alerts and the 5 most recent transactions
- **Product management:** add, edit and delete products with unit cost, unit and a per-product low-stock threshold
- **Inventory tracking:** record stock-in and stock-out with notes, and view the full transaction history with filters
- **User management:** admins can add and remove staff accounts
- **Dark mode:** toggle in the top bar, remembered on your browser

## Screenshots

| Login | Products |
|---|---|
| ![Login](docs/screenshots/01-login.png) | ![Products](docs/screenshots/04-products.png) |

| Inventory | User Management |
|---|---|
| ![Inventory](docs/screenshots/05-inventory.png) | ![User Management](docs/screenshots/06-users.png) |

| Register | Dark Mode |
|---|---|
| ![Register](docs/screenshots/02-register.png) | ![Dashboard in dark mode](docs/screenshots/07-dashboard-dark.png) |

## Tech stack

| Layer | Tools |
|---|---|
| Backend | Python, Django, Django REST Framework |
| Authentication | JWT via djangorestframework-simplejwt |
| Database | SQLite |
| Front end | Django Templates, Bootstrap 5, Font Awesome |
| API testing | Postman |

## API endpoints

All endpoints are under `/api/`. Endpoints that need a login expect an `Authorization: Bearer <access token>` header.

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/auth/register/` | Register a new account | Public |
| POST | `/api/auth/login/` | Log in and get access and refresh tokens | Public |
| POST | `/api/auth/refresh/` | Get a new access token | Public |
| GET, PATCH | `/api/users/profile/` | View or update your profile | Logged in |
| GET | `/api/products/` | List products | Staff, Admin |
| POST | `/api/products/` | Create a product | Admin |
| GET | `/api/products/<id>/` | View a product | Staff, Admin |
| PUT, PATCH, DELETE | `/api/products/<id>/` | Update or delete a product | Admin |
| GET | `/api/products/low-stock/` | List products at or below their threshold | Staff, Admin |
| POST | `/api/inventory/stock-in/` | Record a stock-in | Admin |
| POST | `/api/inventory/stock-out/` | Record a stock-out | Admin |
| GET | `/api/inventory/history/` | View the transaction history | Staff, Admin |

## Getting started

### Requirements
- Python 3.10 or newer

### Setup
```bash
git clone https://github.com/yoshiatekarl/Smartstock.git
cd Smartstock
pip install django djangorestframework djangorestframework-simplejwt requests
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open http://127.0.0.1:8000/ and log in with the account you just created.

> The superuser is created with the default **Staff** role. To give it admin access, open http://127.0.0.1:8000/admin/, edit the user and set **Role** to **Admin**.

## Project structure

```
smartstock/     Project settings and URL routing
users/          Custom user model, JWT auth, roles and all front-end pages
products/       Product model, serializers and API views
inventory/      Stock-in / stock-out transactions and history API
static/css/     SmartStock styles, including dark mode
```

## Notes

This is a class project. `SECRET_KEY` is stored in `settings.py` and `DEBUG` is on, which is fine for running it locally but not for a public deployment.
