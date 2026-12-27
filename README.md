# Remarket — C2C Secondhand Marketplace (Frontend)

[![Frontend CI](https://github.com/daohuynh05/remarket-frontend/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/daohuynh05/remarket-frontend/actions/workflows/ci-cd.yml)
![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite 7](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS-v4-38BDF8?logo=tailwindcss&logoColor=white)

A modern minimalist C2C secondhand marketplace web application built with **React 19, Vite, Redux Toolkit, Tailwind CSS v4**, and **Socket.IO**.

- **Live Demo:** https://remarket-webapp.vercel.app
- **Backend API Repo:** [daohuynh05/beremarket](https://github.com/daohuynh05/beremarket) *(Node.js, Express, MongoDB, Socket.IO, JWT/RBAC, Jest & Supertest)*

---

## Screenshots

### 1. Landing Page (`/`)
![Landing Page Remarket](./docs/screenshots/landing-page.png)

### 2. Buyer Marketplace (`/marketplace`)
![Buyer Marketplace Remarket](./docs/screenshots/marketplace.png)

### 3. Seller Center (`/seller`)
![Seller Center Remarket](./docs/screenshots/seller-dashboard.png)

---

## Key Features

- **Landing Page (`/`):** Editorial minimalist layout with featured carousel, category grid, curated listings, 3-step buying/selling guide, and seller onboarding CTA.
- **Buyer Marketplace (`/marketplace`, `/product/:id`, `/favorites`, `/messages`, `/profile`):**
  - Multi-facet search and filtering (keyword, category, city/province, price range, sort) powered by the REST API.
  - Product details with buy/offer requests (`POST /v1/orders`), favorites management, and real-time buyer–seller chat with embedded product cards.
- **6-Module Seller Center (`/seller/*`):**
  - Guarded by role-based access control (`SellerRouteGuard`): redirects guests and prompts `client` accounts to activate `seller` access.
  - Connected end-to-end to MongoDB: **Dashboard Overview**, **Listing Management (Create/Edit/Status)**, **Order & Offer Management**, **Real-Time Buyer Messages**, **Reviews & Replies**, and **Shop Profile Settings**.
- **Real-Time Messaging (Socket.IO):** JWT-authenticated WebSocket connection with instant message sync, typing indicators (`typing` / `stopTyping`), product card attachments, and read receipts.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Core** | React 19, Vite 7, React Router v7 |
| **State & Data** | Redux Toolkit, `redux-persist`, Axios (auto refresh-token interceptor on `410 GONE`) |
| **UI & Styling** | Tailwind CSS v4, Material UI, DaisyUI, Lucide React, Framer Motion, Sonner |
| **Real-Time & Auth** | `socket.io-client`, Google OAuth (`@react-oauth/google`), Firebase |
| **Deployment & CI/CD** | Vercel (`vercel.json` SPA rewrites), GitHub Actions (`.github/workflows/ci-cd.yml`) |

---

## Local Setup

### 1. Install dependencies
```bash
npm install
```

### 2. Configure environment variables
Copy `.env.example` to `.env`:
```env
VITE_API_URL=http://localhost:8017/v1
VITE_API_ROOT=http://localhost:8017
```

### 3. Run the development server
```bash
npm run dev
```
Open `http://localhost:5173`. (Run [daohuynh05/beremarket](https://github.com/daohuynh05/beremarket) locally on port `8017` or point `VITE_API_URL` to your deployed backend.)

---

## Demo Accounts

Seeded by `npm run seed` in the backend repo (`daohuynh05/beremarket`).

| Role | Email | Password |
| :--- | :--- | :--- |
| **Seller** | `seller@remarket.vn` | `Remarket@123` |
| **Buyer (`client`)** | `buyer@remarket.vn` | `Remarket@123` |
| **Admin** | `admin@remarket.vn` | `Remarket@123` |

---

## Deployment (Vercel)

1. Import this repository into **Vercel** (`Framework Preset: Vite`, `Build Command: npm run build`, `Output Directory: dist`).
2. Add environment variables:
   - `VITE_API_URL=https://<backend-domain>/v1`
   - `VITE_API_ROOT=https://<backend-domain>`
3. SPA routing is pre-configured in `vercel.json`, and GitHub Actions automatically verifies the production build on every push and pull request.
