# Inventra — Inventory & Order Management System

A full-stack, production-ready Inventory & Order Management System built with React, FastAPI, and PostgreSQL. Fully containerized with Docker and deployed on free hosting platforms.

---

## 🔗 Live Links

| Service | URL |
|---|---|
| Frontend | https://inventory-ethara.netlify.app |
| Backend API | https://inventory-backend-3v9q.onrender.com |
| API Docs | https://inventory-backend-3v9q.onrender.com/docs |
| GitHub | https://github.com/PrankitBajpai/Inventory_Ethara |
| Docker Hub | https://hub.docker.com/r/prankitbajpai/inventory-backend |

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React (Vite) |
| Backend | Python, FastAPI |
| Database | PostgreSQL 15 |
| Containerization | Docker, Docker Compose |
| Frontend Hosting | Netlify |
| Backend Hosting | Render |

---

## ✨ Features

- **Product Management** — Add, view, update, and delete products with SKU, price, and stock tracking
- **Customer Management** — Manage customers with unique email enforcement
- **Order Management** — Create orders with automatic stock deduction and total calculation
- **Dashboard** — Summary view with total products, customers, orders, and low-stock alerts
- **Business Logic** — Prevents overselling, enforces unique SKUs and emails, auto-calculates order totals
- **Responsive UI** — Works on desktop and mobile
- **REST API** — Full CRUD with proper HTTP status codes and error handling

---

## 📁 Project Structure

```
inventra/
├── backend/
│   ├── app/
│   │   ├── main.py          # FastAPI app, CORS, startup
│   │   ├── database.py      # SQLAlchemy engine & session
│   │   ├── models.py        # DB models
│   │   ├── schemas.py       # Pydantic schemas
│   │   └── routers/
│   │       ├── products.py
│   │       ├── customers.py
│   │       └── orders.py
│   ├── Dockerfile
│   ├── requirements.txt
│   └── .env
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   └── main.jsx
│   ├── Dockerfile
│   └── .env
├── docker-compose.yml
└── README.md
```

---

## 🚀 Running Locally with Docker

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/PrankitBajpai/Inventory_Ethara.git
cd inventra

# 2. Copy environment files
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# 3. Start all services
docker-compose up --build
```

| Service | Local URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:8000 |
| API Docs | http://localhost:8000/docs |

### Stop services
```bash
docker-compose down
```

### Stop and remove volumes (wipes database)
```bash
docker-compose down -v
```

---

## ⚙️ Environment Variables

### Backend (`backend/.env`)

```env
DATABASE_URL=postgresql+psycopg2://inventra_user:supersecretpassword@db:5432/inventra_db
ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000,https://inventory-ethara.netlify.app
```

### Frontend (`frontend/.env`)

```env
VITE_API_URL=http://localhost:8000
```

> ⚠️ Never commit `.env` files with real credentials to version control.

---

## 📡 API Reference

### Products

| Method | Endpoint | Description |
|---|---|---|
| GET | `/products` | List all products |
| POST | `/products` | Create a product |
| GET | `/products/{id}` | Get product by ID |
| PUT | `/products/{id}` | Update a product |
| DELETE | `/products/{id}` | Delete a product |

### Customers

| Method | Endpoint | Description |
|---|---|---|
| GET | `/customers` | List all customers |
| POST | `/customers` | Create a customer |
| GET | `/customers/{id}` | Get customer by ID |
| DELETE | `/customers/{id}` | Delete a customer |

### Orders

| Method | Endpoint | Description |
|---|---|---|
| GET | `/orders` | List all orders |
| POST | `/orders` | Create an order |
| GET | `/orders/{id}` | Get order by ID |
| DELETE | `/orders/{id}` | Cancel/delete an order |

Full interactive API docs available at `/docs` (Swagger UI).

---

## 🐳 Docker Hub

Backend image: `docker pull prankitbajpai/inventory-backend`

---

## 🏗️ Deployment

### Backend — Render
1. Connect GitHub repo to Render
2. Set environment variables in the **Environment** tab:
   - `DATABASE_URL` — from Render PostgreSQL service
   - `ALLOWED_ORIGINS` — include your Netlify URL
3. Deploy as a **Web Service**

### Frontend — Netlify
1. Connect GitHub repo to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `dist`
4. Add environment variable:
   - `VITE_API_URL` — your Render backend URL

---

## 📋 Business Rules

- Product SKU must be unique
- Customer email must be unique
- Product quantity cannot go negative
- Orders are rejected if stock is insufficient
- Stock is automatically reduced when an order is placed
- Order total is calculated automatically by the backend

---

## 📄 License

MIT
