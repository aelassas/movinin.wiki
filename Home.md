Movin' In is an open-source and cross-platform Rental Property Management Platform with an admin panel for managing properties, customers and bookings, a frontend and a mobile app for renting properties.
<!--
Movin' In is designed for startups looking to launch a single-agency property rental business, companies that need a multi-agency rental solution, developers who want to study a full-stack codebase for learning, and anyone looking for a solid foundation to build a custom property rental platform.

This project emerged from a desire to build without boundaries – a fully customizable and operational property rental platform where every aspect is within your control:

- **Own the UI/UX**: Design unique customer experiences without fighting against template limitations
- **Control the Backend**: Implement custom business logic and data structures that perfectly match the requirements
- **Master DevOps**: Deploy, scale, and monitor the application with preferred tools and workflows
- **Extend Freely**: Add new features and integrations without platform constraints or additional fees

You can deploy Movin' In with minimal effort and cost using the [Docker-based setup](https://github.com/aelassas/movinin/wiki/Installing-(Docker)). The platform runs efficiently on a 1GB RAM droplet, making it a great choice for both single-agency and multi-agency operations. Hosting can cost around $5/month on cloud providers like [Hetzner](https://www.hetzner.com/cloud/) or [DigitalOcean](https://www.digitalocean.com/pricing/droplets).
-->
Movin' In supports both single-agency and multi-agency modes. Agencies have access to an admin panel to manage their properties, customers, and bookings. Each newly created agency receives an email prompting them to register and access the system.

The admin panel allows admins to manage agencies, properties, countries, locations, customers, bookings and payments.

Customers can sign up via the frontend or mobile app, browse available properties based on location and date, and complete the booking and payment process seamlessly.

> [!TIP]
> Use the sidebar to browse installation guides, configuration options, and more.

## Features

### Agency & Property Management
* Agency management
* Ready for single or multiple agencies
* Property management
* [Flexible Time-Based Property Availability](https://github.com/aelassas/movinin/wiki/FAQ#how-to-automatically-prevent-a-property-from-being-booked-multiple-times-when-its-already-booked)
* Booking management
* [Property scheduler](https://movin-in.github.io/content/screenshots/v4.5/backend-scheduler.png?raw=true)
* [Auto-Notification System](https://github.com/aelassas/movinin/wiki/Auto%E2%80%90Notification-System)

### Pricing & Payments
* Payment management
* [Multiple payment gateways supported (Stripe, PayPal)](https://github.com/aelassas/movinin/wiki/Payment-Gateways)
* Multiple payment methods: Credit Card, PayPal, Google Pay, Apple Pay, Link, Pay Later

### Locations & Mapping
* [Hierarchical locations with country and map integration](https://github.com/aelassas/movinin/wiki/Locations)
* Location-based search with nested location support
* Map display for locations

### User Experience
* Customer management
* [Multiple login options](https://github.com/aelassas/movinin/wiki/Social-Login-Setup): Google, Facebook, Apple, Email
* Multiple language support: English, French, German, Spanish, Portuguese (european), Italian, Chinese (simplified), Japanese
* [Multiple currencies support](https://github.com/aelassas/movinin/wiki/Add-New-Currency)
* Multiple pagination styles: classic (next/previous), infinite scroll
* Push notifications

### Security & Performance
* Secure against XSS, XST, CSRF, MITM, and DDoS attacks
* Responsive admin panel and frontend
* Native mobile app for Android and iOS (single codebase)
* [Docker](https://www.docker.com/) support for easy deployment and a better developer experience
* Error monitoring and performance tracing with [Sentry](https://github.com/aelassas/movinin/wiki/Setup-Sentry)

### Supported Platforms
* iOS
* Android
* Web
* Docker

<!--
## Agency-Oriented

Movin' In is agency-oriented. This means that there are three types of users:

* Admin: He has full access to the backend. He can do everything.
* Agency: It has restricted access to the backend. It can only manage its properties, customers and bookings.
* User: He has only access to the frontend and the mobile app. He cannot access the backend.

Movin' In is designed to work with multiple agencies. Each agency can manage its properties and bookings from the backend. Movin' In can also work with only one agency as well.

From the backend, admins can create and manage agencies, properties, locations, users and bookings.

When new agencies are created, they receive an email prompting them to create their account in order to access the backend and manage their properties, customers and bookings.
-->
