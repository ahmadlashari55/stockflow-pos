# 🛒 StockFlow POS - Inventory & Point of Sale System

A complete, production-ready Point of Sale and Inventory Management System built with Laravel 12 and Bootstrap 5.

![Laravel](https://img.shields.io/badge/Laravel-12-red?style=flat-square&logo=laravel)
![PHP](https://img.shields.io/badge/PHP-8.2-blue?style=flat-square&logo=php)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-purple?style=flat-square&logo=bootstrap)
![MySQL](https://img.shields.io/badge/MySQL-Database-orange?style=flat-square&logo=mysql)

## 📸 Screenshots

### POS Terminal
![POS Screen](screenshots/pos.png)

### Dashboard & Analytics
![Dashboard](screenshots/dashboard.png)

### Business Reports
![Reports](screenshots/reports.png)

---

## 🚀 Key Features

- **Role-Based Access Control (RBAC):** Three distinct roles (Admin, Staff, Cashier) with specific permissions using Spatie Laravel-Permission.
- **Inventory Management:** Full CRUD for Categories, Units, Suppliers, and Products with image uploads.
- **Smart Stock Tracking:** Real-time stock deduction on sales and a dedicated "Stock Movement Ledger" for auditing.
- **Low Stock Alerts:** Visual alerts when product stock falls below the threshold.
- **Point of Sale (POS):** AJAX-powered cart system for fast billing without page reloads.
- **Invoicing & Receipts:** Auto-generated invoice numbers and printable, thermal-printer-friendly receipts.
- **Expense Tracker:** Keep track of daily shop expenses (bills, rent, etc.).
- **Business Reports:** Date-wise Sales, Expenses, and Net Profit calculation with **CSV Export**.

## 🛠️ Tech Stack

- **Backend:** Laravel 12 (PHP 8.2)
- **Database:** MySQL
- **Frontend:** Bootstrap 5, Vanilla JavaScript (AJAX Fetch API)
- **Libraries:** Spatie Laravel-Permission, Chart.js

## ⚙️ Installation & Setup

Requirements: PHP 8.2+, Composer, Node.js + npm. The default database in `.env.example` is SQLite; for MySQL, set `DB_CONNECTION=mysql` in `.env` and fill in the `DB_*` values.

1. Clone the repository:
   ```bash
   git clone https://github.com/ahmadlashari55/stockflow-pos.git
   cd stockflow-pos
   ```

2. Install dependencies and set up the app in one command (runs `composer install`, copies `.env.example` to `.env`, generates the app key, runs migrations, then `npm install && npm run build`):
   ```bash
   composer run setup
   ```

   Or run the steps manually:
   ```bash
   composer install
   cp .env.example .env
   php artisan key:generate
   php artisan migrate
   npm install
   npm run build
   ```

3. Seed demo data (roles and permissions, settings, sample catalog and demo users):
   ```bash
   php artisan db:seed
   ```

   Demo accounts (password for all: `password`):
   - Admin — `admin@stockflow.test`
   - Staff — `staff@stockflow.test`
   - Cashier — `cashier@stockflow.test`

4. Start the app:
   ```bash
   composer run dev
   ```

   Then open http://localhost:8000 in your browser.
