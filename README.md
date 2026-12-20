# 💰 Expense Tracker API

A feature-rich RESTful API built with **Django REST Framework** for managing personal expenses, tracking spending habits, and monitoring monthly budgets.

The application provides secure JWT authentication, multi-currency expense tracking with automatic currency conversion, budget threshold notifications through Telegram, and personalized expense category management.

## 🚀 Features

### 1. 🔐 JWT Authentication
- User registration and login.
- JWT-based authentication using Simple JWT.
- Access and refresh token support.
- User-specific expense and category management.
- Protected API endpoints.

### 2. 💱 Multi-Currency Expense Tracking
- Record expenses in different currencies using ISO currency codes.
- Automatic conversion into a configurable base currency.
- Real-time exchange rates through a third-party exchange-rate API.
- In-memory caching of exchange rates to minimize external API requests.
- Accurate monetary calculations using Python's `Decimal`.

### 3. 🔔 Budget Threshold Notifications
- Configure monthly spending limits for individual categories.
- Automatically monitor monthly expenses.
- Receive Telegram bot notifications when spending exceeds the configured budget.
- Background notification processing to avoid blocking API responses.

### 4. ⭐ Favorite Categories
- Mark frequently used expense categories as favorites.
- Retrieve favorite categories using query parameters.
- Toggle favorite status through a dedicated API endpoint.

### 5. 📊 Expense Management & Analytics
- Create, retrieve, update, and delete expenses.
- Organize expenses by category.
- Filter expenses using date ranges.
- Generate category-wise spending summaries.
- View converted expense amounts in the configured base currency.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| Django 5 | Web framework |
| Django REST Framework | REST API development |
| Simple JWT | Authentication and authorization |
| SQLite | Database |
| Requests | External API integration |
| python-dotenv | Environment variable management |
| Telegram Bot API | Budget notifications |
| uv | Python dependency and environment management |

---

## 📁 Project Structure

```text
Expense_Tracker_API/
│
├── config/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── ...
│
├── expenses/
│   ├── migrations/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
│
├── .gitignore
├── Expense Tracker API.json
├── manage.py
├── pyproject.toml
└── uv.lock
```

---

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have the following installed:

- Python 3.11 or higher
- Git
- uv (Python package manager)

### 1. Clone the repository

```bash
git clone https://github.com/MaheshVerma12/Expense_Tracker_API.git

cd Expense_Tracker_API
```

### 2. Install dependencies

```bash
uv sync
```

### 3. Configure environment variables

Create a `.env` file in the project root directory.

```env
SECRET_KEY=your_django_secret_key
DEBUG=True

BASE_CURRENCY=USD
EXCHANGE_RATE_API_URL=https://open.er-api.com/v6/latest

BOT_TOKEN=your_telegram_bot_token
BOT_CHAT_ID=your_telegram_chat_id
```

Replace the placeholder values with your actual credentials.

**Note:** Keep your `.env` file private. Never commit API credentials, bot tokens, or secret keys to GitHub.

### 4. Apply database migrations

```bash
uv run python manage.py migrate
```

### 5. Start the development server

```bash
uv run python manage.py runserver
```

The API will be available at:

```text
http://127.0.0.1:8000/
```

---

## 📡 API Endpoints

All endpoints are prefixed with `/api/`.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register/` | Register a new user |
| POST | `/api/auth/login/` | Authenticate and obtain JWT tokens |

### Categories

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/categories/` | Retrieve user categories |
| POST | `/api/categories/` | Create a new category |
| GET | `/api/categories/?favorite=true` | Retrieve favorite categories |
| PATCH | `/api/categories/{id}/favorite/` | Toggle favorite status |

### Expenses

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/expenses/` | Retrieve expenses |
| POST | `/api/expenses/` | Create a new expense |
| GET | `/api/expenses/{id}/` | Retrieve a specific expense |
| PUT | `/api/expenses/{id}/` | Update an expense |
| DELETE | `/api/expenses/{id}/` | Delete an expense |
| GET | `/api/expenses/summary/` | Retrieve category-wise spending summaries |

### Expense Filtering

Expenses can be filtered using date query parameters.

```http
GET /api/expenses/?start_date=2026-06-01&end_date=2026-06-30
```

The date range is inclusive.

---

## 📝 Example API Requests

### 1. User Registration

```http
POST /api/auth/register/
Content-Type: application/json
```

```json
{
    "username": "mahesh",
    "password": "your_password"
}
```

### 2. User Login

```http
POST /api/auth/login/
Content-Type: application/json
```

```json
{
    "username": "mahesh",
    "password": "your_password"
}
```

Example response:

```json
{
    "access": "<access_token>",
    "refresh": "<refresh_token>"
}
```

### 3. Create an Expense

```http
POST /api/expenses/
Authorization: Bearer <access_token>
Content-Type: application/json
```

```json
{
    "title": "Hotel Accommodation",
    "amount": "120.00",
    "currency": "EUR",
    "category": 1,
    "date": "2026-06-09"
}
```

### 4. Create a Category with Monthly Budget

```http
POST /api/categories/
Authorization: Bearer <access_token>
Content-Type: application/json
```

```json
{
    "name": "Dining",
    "monthly_limit": "200.00"
}
```

### 5. Retrieve Expense Summary

```http
GET /api/expenses/summary/
Authorization: Bearer <access_token>
```

Example response:

```json
{
    "base_currency": "USD",
    "categories": [
        {
            "category": "Travel",
            "total": "129.60",
            "currency_details": {
                "EUR": {
                    "amount": "120.00",
                    "rate": "1.08",
                    "as_of": "2026-06-10"
                }
            }
        }
    ]
}
```

*Note: Example responses are illustrative.*

---

## 🔔 Telegram Budget Alerts

The application integrates with the Telegram Bot API to notify users when their monthly spending exceeds a category's configured budget.

**How it works:**

1. Configure a monthly spending limit for a category.
2. Create or update an expense belonging to that category.
3. The application calculates the category's month-to-date spending.
4. If the spending exceeds the configured limit, a Telegram notification is triggered.
5. The notification is processed in a background thread.

Example notification:

```text
⚠️ Budget alert: "Dining" is over its monthly limit.

Spent 215.00 / 200.00 USD for June 2026.
```

---

## 🧪 API Testing

The repository includes an API collection that can be imported into **Postman**.

To test the API:

1. Start the Django development server.
2. Open Postman.
3. Import `Expense Tracker API.json`.
4. Configure the `base_url` variable as:

   `http://127.0.0.1:8000`

5. Register a user and obtain JWT tokens.
6. Include the access token in the Authorization header:

   `Authorization: Bearer <access_token>`

7. Test the available endpoints.

---

## 🐛 Bug Fixes & Improvements

During development, several issues in the initial codebase were identified and resolved:

- **Missing ORM aggregation import:** Fixed an error caused by the missing Django `Sum` aggregation import in the expense summary view.
- **URL routing conflict:** Corrected URL pattern ordering to ensure the expense summary endpoint is resolved correctly.
- **Missing database fields:** Added the required currency field to the Expense model and monthly budget field to the Category model.
- **Serializer updates:** Updated model serializers to support the newly introduced fields.
- **Spelling errors:** Corrected spelling mistakes responsible for server-side errors.

---

## 🔮 Future Enhancements

Potential improvements include:

- CSV and Excel expense exports.
- Interactive spending analytics and visualizations.
- Recurring expense management.
- Advanced expense search and filtering.
- Monthly and yearly financial reports.
- Docker-based deployment.
- Automated testing and CI/CD integration.

---
---

⭐ If you find this project useful, consider giving it a star!
