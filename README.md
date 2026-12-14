# E-commerce Frontend

React storefront and administration interface for a full-stack e-commerce project, paired with the [Laravel backend](https://github.com/SaudipJana/ecommerce-backend).

![React](https://img.shields.io/badge/React-19-087EA4)
![Vite](https://img.shields.io/badge/Vite-7-646CFF)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3)

## Features

| Customer storefront | Administration interface |
| --- | --- |
| Home, product catalog and product details | Admin sign-in and dashboard |
| Category and brand filtering | Category and brand management |
| Shopping cart and checkout | Product creation and editing |
| Registration, login and profile | Order list and details |
| Order history and confirmation | Shipping settings |

The application uses React Router for navigation, separate customer and administrator authentication contexts, a cart context, form handling and toast notifications. Checkout integrates Stripe Elements; successful payment processing depends on the backend and appropriate test configuration.

## Technology

React 19, Vite 7, React Router, React Bootstrap, Bootstrap, SCSS, React Hook Form, React Toastify and Stripe.js.

## Getting started

Requires Node.js 20.19+ or 22.12+ and npm. Start the [backend API](https://github.com/SaudipJana/ecommerce-backend) first.

```bash
git clone https://github.com/SaudipJana/ecommerce-frontend.git
cd ecommerce-frontend
npm install
```

Review `src/components/common/http.jsx` and configure its API base URL to match your Laravel backend (normally `http://127.0.0.1:8000/api`). Use your own Stripe **test-mode publishable key** if exercising checkout. Never place a Stripe secret key in frontend code.

```bash
npm run dev
```

Open the URL printed by Vite.

```bash
npm run build
npm run lint
```

## Architecture

```text
React Router → Storefront / Admin pages → API requests → Laravel backend
                 Auth and Cart contexts
```

`src/App.jsx` defines routes, `src/main.jsx` initializes the providers, and `src/components/` contains customer and administration views. The API configuration lives in `src/components/common/http.jsx`.

## Status and limitations

This is a portfolio project under development, not a production store. Verify backend authorization, checkout, payment handling, CORS and configuration before deployment. Do not use real card data in development. No live payment success, deployment or verified build is claimed here.

[Backend repository](https://github.com/SaudipJana/ecommerce-backend) · [Developer profile](https://github.com/SaudipJana)
