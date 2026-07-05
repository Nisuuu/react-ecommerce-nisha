# React E-Commerce Store

A modern e-commerce UI built with React, Vite, Tailwind CSS, and React Router.

## Project Overview

This app simulates an online store where users can:
- browse featured products
- filter by category
- search products by name or description
- view product details
- add items to a cart
- manage cart quantities
- complete a checkout flow

The project uses client-side state for cart management and sample product data from `src/data/product.js`.

## Key Features

- Product list with category and search filters
- Responsive grid layout using Tailwind CSS
- Shopping cart with quantity updates and total price
- Toast notifications for cart actions
- Routing for home, product detail, cart, and checkout pages

## Getting Started

### Install dependencies

```bash
npm install
```

### Run the dev server

```bash
npm run dev
```

Open the URL shown in the terminal, usually `http://localhost:5173`.

### Build for production

```bash
npm run build
```

### Preview the production build

```bash
npm run preview
```

## Project Structure

- `src/App.jsx` — application routes and layout
- `src/context/CartContext.jsx` — cart state management
- `src/data/product.js` — sample product data
- `src/pages/ProductList.jsx` — product browsing page
- `src/pages/ProductDetail.jsx` — product detail page
- `src/pages/Cart.jsx` — cart page
- `src/pages/Checkout.jsx` — checkout page
- `src/components/` — reusable UI components

## Dependencies

- React
- React DOM
- React Router DOM
- React Toastify
- Tailwind CSS
- Vite

## Notes

This project is intended as a front-end demo app. It does not include a real backend or payment gateway integration.
