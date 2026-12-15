<div align="center">
  <img src="frontend/assets/content/images/logos/Furniro.ico" alt="Furniro" width="100" hight='150px'>
  <h1>Furniro</h1>
  <p>An online furniture and home decor store</p>
</div>

---

**Furniro** is an e-commerce project for discovering and shopping for furniture and home decor. It includes a storefront, product details, cart, checkout, account, and wishlist pages, supported by an Express API.

## Features

- Storefront, product details, cart, checkout, account, and wishlist pages
- Responsive interface with reusable components such as the header, navigation, product cards, and notifications
- API endpoints for products, categories, users, cart, orders, and newsletter subscriptions
- PostgreSQL support for server-side data storage
- Separate build tools for Sass, JavaScript, and Tailwind CSS

## Tech Stack

| Area | Technologies |
| --- | --- |
| Frontend | HTML, CSS, JavaScript, Sass, Tailwind CSS |
| Backend | Node.js, Express |
| Database | PostgreSQL |

## Getting Started

### Prerequisites

- Node.js and npm
- PostgreSQL (for the backend)
- A local static web server for serving the frontend

### Run the Backend

```bash
cd backend
npm install
```

Create a `.env` file in the `backend/` directory and configure your PostgreSQL connection:

```env
DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/furniro
PORT=3000
```

After creating the database, create the required tables:

```bash
psql "postgresql://USER:PASSWORD@localhost:5432/furniro" -f src/config/schema.sql
```

Replace `USER` and `PASSWORD` with your database credentials. Then start the development server:

```bash
npm run dev
```

The API is available at `http://localhost:3000` by default. Visit `/health` to check the server and database connection.

### Run the Frontend

```bash
cd frontend
npm install
```

Serve the `frontend/` directory using a local static web server (for example, the Live Server extension in VS Code). The main page is `frontend/index.html`. During development, the frontend requests the API from port `3000` on the current hostname, so run the backend as well to use server-backed features.

### Build Frontend Assets

Run these commands from the `frontend/` directory:

```bash
npm run build:scss
npm run build:js
npm run build:tailwind
```

Use `watch:scss`, `watch:js`, and `watch:tailwind` for watch mode.

## Project Structure

```text
.
├── backend/
│   └── src/                 # API, routes, controllers, and database configuration
└── frontend/
    ├── assets/              # Styles, scripts, images, and fonts
    ├── components/          # Shared HTML components
    ├── database/            # Sample data
    ├── index.html           # Homepage
    └── src/pages/           # Store pages
```

## Developer Guide

See the [Developer README](README.DEVELOPERS.md) for details about the internal project structure, reusable components, and development notes. When updating the homepage, review and replace the sample values and SEO metadata placeholders in `frontend/index.html`.

---

<div align="center">
  Built with a focus on a simple and enjoyable shopping experience.
</div>
