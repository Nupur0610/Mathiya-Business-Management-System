# Mathiya Business Management System

A full-stack MERN web application built to manage the day-to-day operations of a real, running business: orders, deliveries, payments, returns and balances for shops and distributors, all in one place and usable on both desktop and mobile.

**Live use:** the app is deployed and used daily for the business. It sits behind a login, so no public demo is linked here.

## Why I Built This

My father's business involves daily orders, deliveries, payments and returns across many shops and distributors. Tracking everything manually made balances and dues hard to see at a glance, and small mistakes were easy to make. This system replaces that manual record keeping.

## Screenshots

> Add 3-4 screenshots here (blur real names and amounts).

| Dashboard | Reports | Mobile View |
|-----------|---------|-------------|
| ![Dashboard](screenshots/dashboard.png) | ![Reports](screenshots/reports.png) | ![Mobile](screenshots/mobile.png) |

## Features

- **Login protected:** the app opens only after signing in with a password
- **Orders and deliveries**
  - Multi-product orders for a shop in a single entry
  - Delivery entries list the order's products with the delivered quantity for each
- **Purchases from distributors**
- **Payments**
  - Shop receipts and distributor payments tracked separately
  - Advance payments handled separately from dues
- **Returns, stock and daily balance**
  - Day-wise balance that uses the expected amount when the actual amount is left blank
  - Stock adjustments and opening balances
- **Reports**
  - Shop-wise report: orders, deliveries, payments, returns and balance, including product-wise quantity delivered minus returned
  - Distributor-wise report: purchases, payments and balance
  - Date filter and print option
- **Totals:** total purchase per distributor, total sale per shop, and overall purchase and sale
- **Usability**
  - Searchable dropdowns and search boxes on lists
  - Edit and delete on entries
  - Latest entries shown first
  - Mobile-friendly navigation
  - Can be added to a phone's home screen and used like an app
- **Multiple units:** kilograms and packets handled as separate, real units
- **Backup script:** `backup-database.sh` takes a database backup before each release

## Tech Stack

| Layer | Technology |
|-------|------------|
| Database | MongoDB (Atlas), Mongoose |
| Backend | Node.js, Express |
| Frontend | React, Vite, React Router, Axios, Bootstrap |
| Deployment | Render (the backend serves the built frontend as a single service) |

## Project Structure

```
Mathiya-Business-Management-System/
├── backend/            # Express API (routes, controllers, models, services)
├── frontend/           # React app (pages, components, layouts)
├── backup-database.sh  # Database backup helper
├── DEPLOY.md           # Free deployment guide (Atlas + Render + GitHub)
└── package.json        # Root scripts used for deployment
```

## Getting Started (Local Development)

### Prerequisites

- Node.js 20 or later
- A MongoDB database (local, or a free MongoDB Atlas cluster)

### 1. Clone the repository

```bash
git clone https://github.com/Nupur0610/Mathiya-Business-Management-System.git
cd Mathiya-Business-Management-System
```

### 2. Set up the backend

```bash
cd backend
npm install
```

Create a `backend/.env` file (use `backend/.env.example` as a guide):

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
APP_PASSWORD=the_password_used_to_log_in
AUTH_SECRET=any_long_random_string
```

Start the backend:

```bash
npm run dev
```

### 3. Set up the frontend

In a new terminal:

```bash
cd frontend
npm install
```

Create a `frontend/.env.local` file:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

Open the local address shown in the terminal and sign in with the `APP_PASSWORD` you set.

## Production Build

From the project root:

```bash
npm run build
npm start
```

The build installs both apps and builds the frontend, and `npm start` runs the backend, which also serves the built frontend.

## Deployment

The app runs as a single free web service on Render with the database on MongoDB Atlas. See [DEPLOY.md](DEPLOY.md) for the full step-by-step guide. A `/healthz` route is available for uptime monitoring.

## What I Learned

- Designing a database around real business workflows
- Handling practical edge cases such as advances vs. dues and kg vs. packets
- Taking a database backup before every release
- Improving a product through continuous feedback from a real user

## Author

**Nupur**
B.Tech Computer Science and Technology
LJ Institute of Engineering and Technology, Ahmedabad

- LinkedIn: [https://www.linkedin.com/in/nupur-thakkar-cst]
- GitHub: [github.com/Nupur0610](https://github.com/Nupur0610)

## Feedback

This project is still evolving. Suggestions and feedback are always welcome.
