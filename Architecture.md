
<!--
<p align="center">
  <img src="https://movinin.github.io/content/movinin.drawio.png" alt="Movin' In Overview Diagram" width="380" />
</p>
-->

## Movin' In Software Architecture

This section provides a comprehensive overview of the **Movin' In platform architecture**, covering:

- ✅ Backend (Backend server)
- 💻 Frontend (Customer Web App)
- 🛠️ Admin Panel (Admin & Supplier Dashboard)
- 📱 Mobile App (iOS & Android)

Movin' In is built using modern technologies with a strong emphasis on **TypeScript**, scalability, modularity, and developer experience.

### Technologies Overview

| Component      | Technologies Used                                              |
|----------------|----------------------------------------------------------------|
| **Backend**    | Node.js, Express.js, MongoDB, JWT, Stripe SDK, PayPal SDK      |
| **Frontend**   | React, MUI, Stripe, PayPal, Vite                          |
| **Admin Panel**| React, MUI, Vite                                          |
| **Mobile App** | React Native, Expo, Expo Push Notifications, Firebase, Stripe  |
| **Shared**     | TypeScript, ESLint, Husky                                      |

### TypeScript Across the Stack

Movin' In uses **TypeScript** for all backend and frontend codebases for the following reasons:

- Provides strong static typing
- Enhances code readability and maintainability
- Enables better developer tooling and autocomplete
- Improves reliability and testability

Shared types are stored in a dedicated package: `./packages/movinin-types`

## Backend
<!--
<p align="center">
  <img src="https://movinin.github.io/content/movinin-architecture.drawio.png?raw=true" alt="Movin' In API Architecture" width="500" />
</p>
-->

The **Movin' In Backend** is built using **Node.js**, **Express**, and **MongoDB**. It follows the **MVC architecture** and serves as the backend for the admin panel, frontend, and mobile app.

**Security:**  
Uses **JWT** for authentication with public and private routes. Middlewares are used for validating requests and enforcing authentication.

**Main Entry Points:**

- `./backend/src/index.ts`: Main backend entry point
- `./backend/src/app.ts`: Express app and middleware setup
- `./backend/src/stripe.ts`: Stripe payment integration
- `./backend/src/paypal.ts`: PayPal integration

**Structure:**

```
/backend
├── src/
│   ├── common/           # common utilities
│   ├── config/           # Environment configs
│   ├── controllers/      # Business logic
│   ├── lang/             # i18n translations
│   ├── middlewares/      # Auth, error handling, etc.
│   ├── models/           # Mongoose models
│   ├── payment/          # Stripe, PayPal, and payment integration handlers
│   ├── routes/           # Express route handlers
│   ├── setup/            # Setup and reset scripts
│   ├── app.ts            # App instance
│   └── index.ts          # API bootstrap
├── __tests__/            # Jest unit tests
```

## Frontend

The **frontend web app** is built with **React** and **MUI**. It allows users to search for available properties, view details, and complete bookings via Stripe or PayPal.

**Key Features:**

- Live search with filters (location, date, time)
- Real-time availability and pricing
- Secure Stripe & PayPal checkout
- User account management

**Structure:**

```
/frontend
├── src/
│   ├── assets/           # CSS and images
│   ├── common/           # Common utilities
│   ├── components/       # Reusable UI components
│   ├── config/           # Environment configs
│   ├── context/          # React contexts
│   ├── hooks/            # Custom hooks
│   ├── lang/             # Translations
│   ├── models/           # Zod schemas for forms
│   ├── pages/            # Route-level pages
│   ├── services/         # API clients (Axios)
│   ├── App.tsx           # App and routes
│   └── index.tsx         # Entry point
```

Type definitions are shared from: `./packages/movinin-types`

## Admin Panel

The **admin panel** is also built with **React** and **MUI**. It provides tools for both platform admins and agencies.

**Admin Capabilities:**

- Manage agencies, properties, users, locations, bookings
- Invite agencies with email-based registration
- View platform-wide bookings and stats

**Supplier Capabilities:**

- Manage their own properties and bookings only
- Limited access compared to platform admins

**Structure:**

```
/admin
├── src/
│   ├── assets/           # CSS and images
│   ├── common/           # Common utilities
│   ├── components/       # Reusable UI components
│   ├── config/           # Environment configs
│   ├── context/          # React contexts
│   ├── hooks/            # Custom hooks
│   ├── lang/             # Translations
│   ├── models/           # Zod schemas for forms
│   ├── pages/            # Route-level pages
│   ├── services/         # API clients (Axios)
│   ├── App.tsx           # App and routes
│   └── index.tsx         # Entry point
```

Type definitions are shared from: `./packages/movinin-types`

## Mobile App

The **mobile app** is a native-like application built with **React Native** and **Expo**. Available on Android and iOS, it enables users to perform the same actions as the frontend.

**Features:**

- Browse, search, and book properties
- View and manage bookings
- Stripe & PayPal payments
- Push notifications for updates

**Notifications:**

- Implemented using **Expo Push** and **Firebase Cloud Messaging**
- Triggered by the backend for important events like booking updates

**Structure:**

```
/mobile
├── assets/               # App images
├── common/               # Common utilities
├── config/               # Environment config
├── context/              # React contexts
├── lang/                 # i18n translations
├── plugins/              # Custom Expo plugins
├── screens/              # Pages like Home, Search, Bookings
├── components/           # Reusable UI
├── services/             # API clients
├── types/
│   ├── index.d.ts        # Global types
│   ├── env.d.ts          # Environment types
├── miscellaneous/
│   └── bookcarsTypes.ts  # Extra mobile types
├── App.tsx               # App and navigation
```

## Shared Packages

Movin' In uses a monorepo layout with shared packages:
```
/packages
├── movinin-types/          # Shared TypeScript interfaces and models
├── movinin-helper/         # Common utilities (dates, formatting, etc.)
├── currency-converter/     # Currency converter
├── disable-react-devtools/ # Disable react dev tools utility
├── reactjs-social-login/   # Social login utility (Google, Apple, Facebook, etc.)
```

These packages are used across backend, frontend, admin panel, and mobile app for consistency.

## Architecture Principles

- ✅ Modularity: Each component is cleanly separated and easy to maintain.
- 🧠 Type-Safety: Powered by TypeScript, with shared types and validation.
- 🔁 Reusability: Core logic is abstracted into shared packages.
- 🌍 Internationalization: Supports multiple languages with i18n.
- 🔒 Security: Enforced via JWT, role-based access, and validation layers.
