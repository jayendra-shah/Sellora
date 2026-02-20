# Sellora

Sellora is a full-stack e-commerce platform with a customer-facing web app, an admin dashboard, and a Node/Express API.

## Highlights

- Authentication with user-specific data isolation
- Shopping cart, orders, saved addresses, and preferences
- Modern React UI with Tailwind CSS
- Separate admin dashboard

## Apps

- `web/`: Customer web storefront (React + Vite)
- `admin/`: Admin dashboard (React + Vite)
- `backend/`: API server (Node.js + Express + MongoDB)

## Tech Stack

- **Frontend:** React 19, React Router, Redux Toolkit, Vite, Tailwind CSS
- **Backend:** Node.js, Express.js, MongoDB (Mongoose)
- **Auth:** JWT + bcryptjs

## Project Structure

```
Sellora/
├── admin/                # Admin dashboard (Vite + React)
├── backend/              # API server
├── web/                  # Customer web app (Vite + React)
├── setup.sh              # Quick start script (backend + web)
└── README.md
```

## Prerequisites

- Node.js 18+
- npm 9+
- MongoDB (local or Atlas)

## Environment Setup

### Backend

Copy the backend example env and update values as needed:

```bash
cp backend/.env.example backend/.env
```

### Web

Copy the web example env and point it at the API:

```bash
cp web/.env.example web/.env
```

## Quick Start (Backend + Web)

```bash
./setup.sh
```

## Manual Setup

### Backend

```bash
cd backend
npm install
npm run dev
```

API runs at `http://localhost:5000`.

### Web

```bash
cd web
npm install
npm run dev
```

Web app runs at `http://localhost:5173`.

### Admin

```bash
cd admin
npm install
npm run dev
```

Admin app runs at `http://localhost:5174` by default (or the next available port).

## Scripts

### Web

- `npm run dev`
- `npm run build`
- `npm run preview`
- `npm run lint`

### Admin

- `npm run dev`
- `npm run build`
- `npm run preview`

### Backend

- `npm run dev`
- `npm start`

## License

ISC
