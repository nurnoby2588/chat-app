# Chat App

A full-stack, real-time chat application built with **Next.js**, **Express**, **MongoDB**, and **Socket.IO**.

![Next.js](https://img.shields.io/badge/Next.js-16.3.6-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19.2.8-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5%20%2F%207-3178C6?logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-5.x-000000?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%209-47A248?logo=mongodb&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4.x-010101?logo=socketdotio)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

> **Project status: early development (scaffolding stage).**
> The repository currently contains the frontend scaffold on `main` and the initial backend setup on the `server/forder` branch. Chat, authentication, and database features are planned and **not implemented yet**. This README reflects the actual state of the repository and will be updated as development progresses.

---

## Table of Contents

- [Overview](#overview)
- [Screenshot](#screenshot)
- [Project Structure](#project-structure)
- [Architecture](#architecture)
- [Main Technologies](#main-technologies)
- [Features](#features)
- [Dependencies](#dependencies)
- [How to Run Locally](#how-to-run-locally)
- [Environment Variables](#environment-variables)
- [Why These Technologies](#why-these-technologies)
- [Challenges Faced and Solved](#challenges-faced-and-solved)
- [Roadmap](#roadmap)
- [Live Links and Relevant Links](#live-links-and-relevant-links)
- [Author and License](#author-and-license)

---

## Overview

**Chat App** is a monorepo-style project that separates the client and the API server into two independently runnable applications:

- **`apps/web`** — The client application, bootstrapped with Next.js (App Router), React, TypeScript, Tailwind CSS v4, and a modern client-side data/state stack (TanStack Query, Zustand, React Hook Form, Zod, Axios, Socket.IO Client).
- **`apps/server`** — The backend API, bootstrapped with Express 5, TypeScript, Mongoose, and Socket.IO. It includes security/logging middleware, Zod-based environment validation, and a modular folder structure for the upcoming `user` module (model, service, controller, route, validation).

The goal is to build a real-time messaging platform with secure cookie/JWT authentication, persistent conversations in MongoDB, and live updates over WebSockets.

---

## Screenshot

> **Screenshot not available yet.**
> The frontend currently renders the default Next.js starter page. A product screenshot will be added here once the chat interface is implemented.

---

## Project Structure

```text
chat-app/
├── package.json                  # Root package metadata (no workspaces configured)
├── README.md
└── apps/
    ├── web/                      # Next.js client
    │   ├── next.config.ts        # React Compiler enabled
    │   ├── postcss.config.mjs
    │   ├── eslint.config.mjs
    │   ├── tsconfig.json
    │   ├── public/               # Static assets (default Next.js assets)
    │   └── src/
    │       └── app/
    │           ├── layout.tsx    # Root layout + Geist fonts
    │           ├── page.tsx      # Default Next.js starter page
    │           └── globals.css   # Tailwind CSS v4 imports and theme
    └── server/                   # Express API (initial setup on server/forder branch)
        ├── tsconfig.json         # Strict TypeScript config
        └── src/
            ├── index.ts          # Server entry point (port 5000)
            ├── app.ts            # Express app + middleware + root route
            ├── config/
            │   ├── env.ts        # Zod-validated environment variables
            │   └── db.ts         # Database connection (placeholder)
            ├── middleware/
            │   ├── auth.middleware.ts
            │   └── error.middleware.ts
            ├── routes/
            │   └── index.ts
            └── modules/
                └── user/         # Planned user module structure
                    ├── user.model.ts
                    ├── user.interface.ts
                    ├── user.service.ts
                    ├── user.controller.ts
                    ├── user.route.ts
                    └── user.validation.ts
```

> Note: The server `src/` files (except the initial `index.ts`, `app.ts`, and `config/env.ts`) are currently empty placeholders on the `server/forder` branch.

---

## Architecture

```mermaid
flowchart LR
    subgraph Client["apps/web (Next.js 16 + React 19)"]
        UI["App Router UI"]
        RQ["TanStack Query"]
        ZS["Zustand Store"]
        RHF["React Hook Form + Zod"]
        SIO_C["Socket.IO Client"]
        AX["Axios"]
    end

    subgraph Server["apps/server (Express 5 + TypeScript)"]
        MW["Helmet / CORS / Morgan / Rate Limit"]
        API["REST API Routes"]
        SOCK["Socket.IO Server"]
        AUTH["Auth Middleware (planned)"]
    end

    DB[("MongoDB / Mongoose")]

    UI --> RQ --> AX --> API
    UI --> ZS
    UI --> RHF
    AX --> MW --> AUTH --> API
    API --> DB
    UI <-->|"WebSocket"| SIO_C <--> SOCK
    SOCK --> DB
```

---

## Main Technologies

| Layer | Technology | Version | Role |
| --- | --- | --- | --- |
| Frontend framework | Next.js (App Router) | 16.3.6 | Routing, rendering, build tooling |
| UI library | React / React DOM | 19.2.8 | Component-based user interface |
| Styling | Tailwind CSS v4 + `@tailwindcss/postcss` | ^4 | Utility-first styling |
| Language | TypeScript | ^5 (web), ^7.0.2 (server) | Static typing |
| Server runtime | Node.js + Express | Express ^5.2.1 | REST API server |
| Database | MongoDB + Mongoose | Mongoose ^9.10.2 | Data persistence and modeling |
| Real-time | Socket.IO / Socket.IO Client | ^4.8.4 | Bidirectional real-time events |
| Authentication | `jsonwebtoken`, `bcryptjs`, `cookie-parser` | ^9.0.3 / ^3.0.3 / ^1.4.7 | JWT auth, password hashing, cookie handling |
| Validation | Zod | ^4.6.5 | Environment and request validation |
| Client data fetching | TanStack React Query + Axios | ^5.104.0 / ^1.20.0 | Server-state management and HTTP client |
| Client state | Zustand | ^5.0.15 | Lightweight global state |
| Forms | React Hook Form | ^7.89.0 | Form state and validation |
| Security | Helmet, CORS, express-rate-limit | ^8.3.0 / ^2.8.6 / ^8.7.0 | HTTP headers, cross-origin policy, rate limiting |
| Logging | Morgan + `dotenv` | ^1.12.1 / ^18.0.4 | Request logs and environment loading |
| Dev tooling | `tsx`, ESLint, Prettier, React Compiler | — | Hot reload, linting, formatting, compile optimization |

---

## Features

### Currently Implemented

- [x] Monorepo folder structure with separate `apps/web` and `apps/server` applications
- [x] Next.js frontend scaffold with App Router, TypeScript, Tailwind CSS v4, and Geist fonts
- [x] React Compiler enabled in `next.config.ts`
- [x] Client-side libraries installed and ready to use (React Query, Zustand, React Hook Form, Zod, Axios, Socket.IO Client)
- [x] Initial Express 5 backend bootstrap on the `server/forder` branch
- [x] Security middleware: Helmet, CORS, and request parsing
- [x] Environment-aware logging with Morgan (plus a development request logger)
- [x] Zod-based environment variable validation (`NODE_ENV`)
- [x] Base `GET /` route returning a simple response on port `5000`
- [x] Modular server folder layout for config, middleware, routes, and the user module
- [x] Helper scripts for the server (`dev`, `build`, `start`) on `server/forder`

### Planned Features (Not Implemented Yet)

- [ ] User registration, login, logout, and secure cookie/JWT authentication
- [ ] Password hashing with bcrypt and protected routes via auth middleware
- [ ] User profiles and contact/conversation list
- [ ] One-to-one and group conversations
- [ ] Real-time messaging with Socket.IO
- [ ] Online/offline presence and typing indicators
- [ ] Message read receipts and delivery states
- [ ] Persistent message history in MongoDB
- [ ] Rate limiting on sensitive endpoints
- [ ] Responsive, polished chat UI
- [ ] Global error handling middleware and API validation
- [ ] Automated tests and CI/CD

> The UI is still the default Next.js starter page (`apps/web/src/app/page.tsx`).

---

## Dependencies

### Frontend (`apps/web`)

**Runtime dependencies**

| Package | Version | Purpose |
| --- | --- | --- |
| `next` | 16.3.6 | React framework with App Router |
| `react` | 19.2.8 | UI library |
| `react-dom` | 19.2.8 | DOM renderer for React |
| `@tanstack/react-query` | ^5.104.0 | Server-state fetching and caching |
| `@tanstack/react-query-devtools` | ^5.104.0 | React Query debugging tools |
| `axios` | ^1.20.0 | HTTP client for API requests |
| `react-hook-form` | ^7.89.0 | Form handling and validation |
| `socket.io-client` | ^4.8.4 | Real-time WebSocket client |
| `zod` | ^4.6.5 | Schema validation |
| `zustand` | ^5.0.15 | Global client state management |

**Development dependencies**

| Package | Version | Purpose |
| --- | --- | --- |
| `tailwindcss` | ^4 | Utility-first CSS framework |
| `@tailwindcss/postcss` | ^4 | Tailwind PostCSS integration |
| `typescript` | ^5 | TypeScript compiler |
| `@types/node` | ^20 | Node.js type definitions |
| `@types/react` | ^19 | React type definitions |
| `@types/react-dom` | ^19 | React DOM type definitions |
| `eslint` | ^9 | Linting |
| `eslint-config-next` | 16.3.6 | Next.js ESLint rules |
| `babel-plugin-react-compiler` | 1.0.0 | React Compiler support |

### Backend (`apps/server`, `server/forder` branch)

**Runtime dependencies**

| Package | Version | Purpose |
| --- | --- | --- |
| `express` | ^5.2.1 | Web framework for the REST API |
| `mongoose` | ^9.10.2 | MongoDB ODM |
| `socket.io` | ^4.8.4 | Real-time WebSocket server |
| `bcryptjs` | ^3.0.3 | Password hashing |
| `jsonwebtoken` | ^9.0.3 | JWT creation and verification |
| `cookie-parser` | ^1.4.7 | Cookie parsing middleware |
| `zod` | ^4.6.5 | Environment and request validation |
| `dotenv` | ^18.0.4 | Loads `.env` variables |
| `helmet` | ^8.3.0 | Secure HTTP headers |
| `cors` | ^2.8.6 | Cross-Origin Resource Sharing |
| `express-rate-limit` | ^8.7.0 | Rate limiting |
| `morgan` | ^1.12.1 | HTTP request logging |

**Development dependencies**

| Package | Version | Purpose |
| --- | --- | --- |
| `typescript` | ^7.0.2 | TypeScript compiler |
| `tsx` | ^4.23.15 | TypeScript execution and watch mode |
| `eslint` | ^10.11.0 | Linting |
| `prettier` | ^3.9.9 | Code formatting |
| `@types/node` | ^26.6.3 | Node.js types |
| `@types/express` | ^5.0.6 | Express types |
| `@types/cors` | ^2.8.19 | CORS types |
| `@types/cookie-parser` | ^1.4.10 | Cookie parser types |
| `@types/jsonwebtoken` | ^9.0.10 | JWT types |
| `@types/morgan` | ^1.9.10 | Morgan types (added on `server/forder`) |

> The root `package.json` does not define npm workspaces or shared scripts, so each app must be installed and run from its own directory.

---

## How to Run Locally

### Prerequisites

- **Node.js** 20+ (Node 22 LTS recommended for Next.js 16)
- **npm** (comes with Node.js)
- **Git**
- **MongoDB** (local server or MongoDB Atlas) — required once the database connection is implemented

### 1. Clone the Repository

```bash
git clone https://github.com/nurnoby2588/chat-app.git
cd chat-app
```

### 2. Run the Frontend

The frontend scaffold is available on `main`:

```bash
cd apps/web
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

Other frontend scripts:

```bash
npm run build   # Production build
npm run start   # Start production server
npm run lint    # Run ESLint
```

### 3. Run the Backend

The initial backend setup is currently on the **`server/forder` branch** and has not been merged into `main` yet.

```bash
# From the repository root
git checkout server/forder

cd apps/server
npm install
npm run dev
```

The server listens on [http://localhost:5000](http://localhost:5000). A `GET /` request currently returns `Hello World!`.

Other backend scripts (available on `server/forder`):

```bash
npm run build   # Compile TypeScript to dist/
npm run start   # Run compiled server (node dist/index.js)
```

### 4. Run Both Apps Together

Checkout the branch that contains the backend setup, then open two terminals:

```bash
# Terminal 1 — frontend
cd apps/web
npm install
npm run dev

# Terminal 2 — backend
cd apps/server
npm install
npm run dev
```

> Once the backend work is merged into `main`, the branch checkout step will no longer be required.

### 5. MongoDB Setup (When Implemented)

The Mongoose dependency is installed, but `src/config/db.ts` is currently an empty placeholder. When the database connection is added, start MongoDB locally or create an Atlas cluster and set `MONGO_URI` in `apps/server/.env`.

---

## Environment Variables

Create `apps/server/.env` from the example below. The current Zod schema only validates `NODE_ENV`; the database and JWT variables are reserved (commented out) in `src/config/env.ts` and will be required once those modules are implemented.

```env
NODE_ENV=development

# Reserved — enable in config/env.ts when DB and auth are implemented
# MONGO_URI=mongodb://127.0.0.1:27017/chat-app
# JWT_SECRET=replace-with-a-strong-secret
# JWT_EXPIRES_IN=7d
```

> Do not commit real secrets. Keep `.env` files out of version control.

---

## Why These Technologies

- **Next.js 16 + React 19** — Modern App Router, server/client component model, built-in optimizations, and strong TypeScript support. React Compiler is enabled to reduce manual memoization.
- **Tailwind CSS v4** — Fast, consistent utility-first styling without maintaining separate CSS files for every component.
- **TypeScript on both apps** — End-to-end type safety between client and server, catching errors at compile time.
- **Express 5** — Lightweight, well-understood framework for building the REST API and integrating middleware.
- **MongoDB + Mongoose** — Flexible document model that fits chat messages, conversations, and users, with schema validation through Mongoose.
- **Socket.IO** — Reliable real-time bidirectional communication with automatic reconnection and rooms, ideal for chat messaging and presence.
- **TanStack Query + Axios** — Clean separation of server state (caching, refetching, mutations) from UI state, with a configurable HTTP client.
- **Zustand** — Minimal global state management for client-only concerns such as UI state or active conversation.
- **React Hook Form + Zod** — Performant form handling with schema validation that can be shared in spirit with backend Zod schemas.
- **JWT + bcryptjs + httpOnly cookies** — Stateless authentication with securely hashed passwords and cookie-based token storage to reduce XSS exposure.
- **Helmet, CORS, express-rate-limit, Morgan, dotenv** — Production-oriented baseline for security headers, controlled cross-origin access, abuse protection, logging, and configuration.
- **tsx + ESLint + Prettier** — Fast TypeScript development loop with consistent code quality.

---

## Challenges Faced and Solved

The project is still in its early stages, so the challenges solved so far are primarily architectural and tooling-related:

| Challenge | How it was solved |
| --- | --- |
| Structuring a full-stack app in one repository without a monorepo tool | Split the project into `apps/web` and `apps/server`, each with its own `package.json`, dependencies, and TypeScript config. |
| Modern Next.js 16 / React 19 setup | Used `create-next-app` with the App Router, Tailwind CSS v4, Geist fonts, and enabled React Compiler in `next.config.ts`. |
| TypeScript module compatibility on the server | Converted the backend to ESM (`"type": "module"`) with `module`/`moduleResolution` set to `NodeNext`, using `.js` extensions in relative imports so compiled output runs correctly on Node. |
| Strict TypeScript settings | Enabled `strict`, `noUncheckedIndexedAccess`, `noImplicitReturns`, `noFallthroughCasesInSwitch`, `noUnusedLocals`, `noUnusedParameters`, and `isolatedModules` for safer server code. |
| Validating environment configuration early | Added a Zod `envSchema` that validates `NODE_ENV` with a safe default and fails fast on invalid values; reserved typed slots for `MONGO_URI`, `JWT_SECRET`, and `JWT_EXPIRES_IN`. |
| Security and observability baseline | Added Helmet, CORS, JSON parsing, Morgan logging (environment-aware), and a development request logger for method/URL/body visibility. |
| Keeping backend setup isolated while the frontend scaffold is stable | Developed the initial backend on the `server/forder` branch instead of mixing it with the `main` scaffold commit. |
| Preparing for feature work | Created a modular server folder structure (`config`, `middleware`, `routes`, `modules/user`) and installed the full client/server stack ahead of implementation. |

### Upcoming Challenges (Not Solved Yet)

- Designing secure authentication with JWT refresh/rotation and cookie settings in a cross-origin dev setup.
- Preventing message loss and race conditions in Socket.IO rooms and reconnection flows.
- Scaling real-time events and keeping MongoDB queries efficient for conversation history.
- Handling validation consistently across REST and Socket.IO events.
- Testing real-time behavior end to end and deploying both apps reliably.

---

## Roadmap

1. Implement MongoDB connection and environment validation for all required variables.
2. Build the `user` module (model, validation, service, controller, routes) with registration/login.
3. Add auth middleware, cookie-based JWT handling, and rate limiting on auth endpoints.
4. Implement conversations and messages models plus REST endpoints.
5. Integrate Socket.IO server and client for live messaging and presence.
6. Build the chat UI in `apps/web` with TanStack Query, Zustand, React Hook Form, and Tailwind CSS.
7. Add error middleware, tests, CI/CD, and a live deployment link + screenshots.

---

## Live Links and Relevant Links

| Resource | Link |
| --- | --- |
| **Live application** | _Not deployed yet — no live URL exists in the repository._ |
| **GitHub repository** | [github.com/nurnoby2588/chat-app](https://github.com/nurnoby2588/chat-app) |
| Frontend source (`main`) | [apps/web](https://github.com/nurnoby2588/chat-app/tree/main/apps/web) |
| Backend initial setup branch | [server/forder](https://github.com/nurnoby2588/chat-app/tree/server/forder) |
| Local frontend | [http://localhost:3000](http://localhost:3000) |
| Local backend | [http://localhost:5000](http://localhost:5000) |
| Next.js docs | [nextjs.org/docs](https://nextjs.org/docs) |
| React docs | [react.dev](https://react.dev) |
| Tailwind CSS docs | [tailwindcss.com/docs](https://tailwindcss.com/docs) |
| Express docs | [expressjs.com](https://expressjs.com) |
| Mongoose docs | [mongoosejs.com/docs](https://mongoosejs.com/docs) |
| Socket.IO docs | [socket.io/docs](https://socket.io/docs/v4/) |
| TanStack Query docs | [tanstack.com/query](https://tanstack.com/query/latest) |
| Zustand docs | [zustand.docs.pmnd.rs](https://zustand.docs.pmnd.rs) |
| Zod docs | [zod.dev](https://zod.dev) |

---

## Author and License

- **Author:** [nurnoby2588](https://github.com/nurnoby2588)
- **License:** ISC (as declared in `package.json`)

---

_Last updated: December 18, 2026. This README documents the repository as it exists today; update the Screenshot, Features, and Live Links sections as the application is completed and deployed._
