
<!--
<p align="center">
  <img src="https://movinin.github.io/content/movinin.drawio.png" alt="Movin' In Overview Diagram" width="380" />
</p>
-->

# Movin' In Software Architecture

This section provides a comprehensive overview of the **Movin' In platform architecture**, covering:

- ✅ Backend (Backend server)
- 💻 Frontend (Customer Web App)
- 🛠️ Admin Panel (Admin & Agency Dashboard)
- 📱Mobile App (iOS & Android)

BookCars is a modular, full-stack property rental platform built with modern web and mobile technologies. It emphasizes TypeScript, code reuse, and scalability, with a clean monorepo layout and shared packages across all apps.

## Technologies Overview

| Component      | Technologies Used                                              |
|----------------|----------------------------------------------------------------|
| **Backend**    | Node.js, Express.js, MongoDB, JWT, Stripe SDK, PayPal SDK      |
| **Frontend**   | React, MUI, Stripe, PayPal, Vite                          |
| **Admin Panel**| React, MUI, Vite                                          |
| **Mobile App** | React Native, Expo, Expo Push Notifications, Firebase, Stripe  |
| **Shared**     | TypeScript, ESLint, Husky                                      |

## TypeScript Across the Stack

All core components of Movin' In are written in TypeScript, including backend APIs, web apps, and the mobile app. Shared types and interfaces live in a centralized package to maintain consistency between the different apps.

### Shared Types

- Shared types are defined in: `./packages/movinin-types`
- Ensures consistent request/response models across all clients

## Backend
<!--
<p align="center">
  <img src="https://movinin.github.io/content/movinin-architecture.drawio.png?raw=true" alt="Movin' In API Architecture" width="500" />
</p>
-->

The Movin' In Backend is a modular, scalable REST API built using Node.js, Express, and MongoDB, following the Model-View-Controller (MVC) architectural pattern. It serves as the central data and business logic layer for all platform clients, including the customer-facing frontend web app, the admin panel, and the mobile app.

This unified API architecture ensures consistent data handling, centralized security, and maintainable code across the ecosystem. The backend is designed to be:

- **Modular:** Clean folder structure and reusable components (controllers, models, middlewares)
- **Extensible:** Easy to add new features, such as additional payment providers or modules
- **Secure:** JWT-based authentication, middleware-based authorization, and robust request validation
- **Scalable:** Supports high concurrency and real-time updates with efficient MongoDB queries and indexing

In addition to core CRUD operations, the backend also handles:

- User authentication and authorization
- Payment processing via Stripe and PayPal
- Booking availability and scheduling
- Location-based search and filtering
- Push notification triggers
- Multi-language support through dynamic i18n content

The backend also includes setup scripts for data seeding, environment configuration, and test coverage to streamline development, testing, and deployment.

### Security

- Uses JWT for user authentication (access & refresh tokens)
- Public and private routes protected via middleware
- Input validation, sanitization, and error handling via middlewares

### Core Entry Points

- `src/index.ts`: Entry point and server bootstrap
- `src/app.ts`: Express app creation, middleware registration
- `src/payment/stripe.ts`: Stripe integration (checkout, webhooks)
- `src/payment/paypal.ts`: PayPal integration

### Structure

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

The Frontend Web App is built with React and MUI, offering a smooth car rental experience for customers.

### Features

- Live property search with date/time/location filters
- Property details view with availability and pricing
- Secure checkout with Stripe or PayPal
- User account management, booking history

## Structure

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

## Admin Panel

The Admin Panel provides management tools for both platform admins and agencies, also built with React and MUI for fast loading and rich interactions.

### Admin Capabilities

- Manage all users, properties, locations, and bookings
- View global booking statistics
- Invite and manage agencies

### Agency Capabilities

- Manage only their own locations, properties and bookings
- Restricted access compared to platform admins

### Structure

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

## Mobile App

The Mobile App is built using React Native and Expo, with full support for iOS and Android platforms.

### Features

- Search, filter, and book properties
- Checkout using Stripe
- View/manage bookings
- Receive booking status updates via push notifications

### Notifications

- Uses Expo Push and Firebase Cloud Messaging (FCM)
- Notifications triggered via backend events (booking updates, cancellations)

### Structure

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
