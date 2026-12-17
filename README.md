# WhereIsIt — Lost & Found Frontend

React 19 + Vite single-page application for the **WhereIsIt** lost-and-found platform, featuring Firebase authentication, lost/found item reporting and search, recovery claim tracking, and Firebase Hosting deployment.

## Table of Contents

- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Application Routes](#application-routes)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [Deployment](#deployment)

## Key Features

- **Lost & Found Catalog**: Browse and filter lost/found items (`/lost-found-items`), inspect item details (`/inventory/:id`), and view recovered items (`/recovered-items`).
- **Firebase Authentication (`src/contexts/AuthContext/AuthProvider.jsx`)**: Email/password and Google Sign-In (`signInWithPopup`) synced to the Express backend (`POST /users/firebase-login` and `POST /users/logout`) with HTTP-only JWT cookies (`withCredentials: true`).
- **Protected User Workflows (`PrivateRoute`)**: Report lost/found items (`/add-item`), manage personal listings (`/my-items`, `/update-item/:id`), track recovery claims (`/my-recovered-items`), and view user profile (`/my-profile`).
- **Content Pages**: Home showcase (`/`) with Lottie/Framer Motion animations, Blog (`/blog`), and Contact (`/contact`).

## Technology Stack

| Layer | Technology |
| --- | --- |
| **Framework & Build** | React 19, Vite 6, React Router 7 |
| **Styling & UI** | Tailwind CSS 4, DaisyUI 5, Framer Motion, Lottie React, Lucide React, Sonner |
| **Data & Auth** | TanStack React Query 5, Axios, Firebase Auth (`firebase@11`) |
| **Code Quality** | ESLint 9 |
| **Hosting** | Firebase Hosting (`firebase.json`, `.firebaserc`) |

## Application Routes

Defined in `src/routes/router.jsx`:

- **Public (`RootLayout`)**: `/`, `/lost-found-items`, `/inventory/:id`, `/recovered-items`, `/blog`, `/contact`
- **Protected (`PrivateRoute`)**: `/add-item`, `/my-items`, `/my-recovered-items`, `/my-profile`, `/update-item/:id`
- **Auth (`AuthLayout`)**: `/register`, `/sign-in`

## Prerequisites

- **Node.js** `20+`
- Running instance of [`whereisit-backend`](https://github.com/mrshanshuvo/whereisit-backend)

## Installation & Setup

```bash
git clone https://github.com/mrshanshuvo/whereisit-frontend.git
cd whereisit-frontend
npm install
```

Create a `.env.local` file in the project root with the environment variables below, then start the development server:

```bash
npm run dev
```

## Environment Variables

(No `.env.example` file is currently committed; the following `VITE_*` variables are read in `src/api/api.js` and `src/firebase/firebase.config.js`.)

| Variable | Description |
| --- | --- |
| `VITE_API_BASE_URL` | Base URL of the WhereIsIt backend API |
| `VITE_API_KEY` | Firebase Web API key |
| `VITE_AUTH_DOMAIN` | Firebase Auth domain |
| `VITE_PROJECT_ID` | Firebase project ID |
| `VITE_STORAGE_BUCKET` | Firebase storage bucket |
| `VITE_MESSAGING_SENDER_ID` | Firebase messaging sender ID |
| `VITE_APP_ID` | Firebase app ID |

## Available Scripts

| Script | Command | Description |
| --- | --- | --- |
| `dev` | `vite` | Start Vite development server |
| `build` | `vite build` | Build production bundle to `dist/` |
| `preview` | `vite preview` | Preview production build locally |
| `lint` | `eslint .` | Run ESLint |

## Deployment

Configured for Firebase Hosting (`firebase.json`). GitHub Actions (`.github/workflows/ci.yml`) runs `npm run build` on pushes and pull requests.
