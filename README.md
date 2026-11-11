# Paintylux

<img src="public/assets/logo-red.png" alt="Paintylux logo" width="240" />

A custom website for **Paintylux**, a paint manufacturer, combining a company landing page and product catalog with a simple ordering system and an admin dashboard.

Built in 2023 by **Oscar Jiro Harlison**.

## What it does

The site introduces the company and its products, then lets customers place orders without needing a separate storefront.

### For customers

- Browse paint types, available colors, and product sizes/categories.
- Choose a color, product category, and quantity, with prices calculated in the interface.
- Add items to an order, adjust quantities, and submit it after signing in.
- View submitted orders and their status from a personal account.
- Explore a gallery of projects using Paintylux products.
- Contact the company through a form or WhatsApp.

### For admins

- View order summaries and track ongoing versus completed orders.
- Review order details, quantities, weights, and totals; mark orders as completed.
- Manage paint types, categories, colors, and pricing.
- Add and manage project-gallery entries and images.
- Read and manage customer messages.
- Manage user accounts and admin access.

**Order flow:** Product selection → cart → customer sign-in → order confirmation → admin dashboard.

This is an **order-management website**, not a payment-processing storefront. Orders are recorded for the company to handle; there is no integrated online payment gateway.

## Built with

- **Backend:** PHP 8.1+, Laravel 10
- **Interactive components:** Livewire 3 and Volt
- **Frontend:** Laravel Blade, Tailwind CSS, Vite
- **Database:** MySQL / MariaDB
- **Authentication:** Laravel Breeze, with customer and admin roles

The customer-facing pages, forms, ordering workflow, and admin interface were custom built for this project.

## Project structure

| Path | Purpose |
| --- | --- |
| `routes/` | Customer, product, authentication, and admin routes |
| `resources/views/` | Landing page, catalog, checkout, account pages, and admin UI |
| `app/Models/` | Products, colors, orders, order details, projects, and users |
| `app/Livewire/Forms/` | Contact, login, and registration forms |
| `database/migrations/` | Database schema |
| `dump.sql` | Original local development database snapshot |

## Run locally

You'll need PHP, Composer, Node.js/npm, and a local MySQL or MariaDB database.

```bash
git clone https://github.com/oscarjiro/paintylux.git
cd paintylux
composer install
npm install
cp .env.example .env
php artisan key:generate
```

Create a local database, then update the `DB_*` settings in `.env` to match it.

You can set up the database using **either**:

- `php artisan migrate` for the schema alone (the Laravel seeder does not populate the product catalog), **or**
- Import `dump.sql` into an empty local database to restore the original sample records and schema. Don't run migrations first if you're importing the full dump.

Then link the public storage directory and start the development server:

```bash
php artisan storage:link
npm run dev
```

In a second terminal:

```bash
php artisan serve
```

Open `http://localhost:8000`.

**Local setup notes:** The SQL dump includes an example admin account and its password hash; don't reuse that account or its credentials for a public deployment. Product/project images referenced by the database may also need to be restored or re-uploaded if they aren't available in local storage.

## Project status

This repository preserves the original 2023 implementation. It hasn't been updated or verified against current dependency versions, so a fresh setup may need some adjustments.

---

Built by **Oscar Jiro Harlison**.
