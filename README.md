# E-commerce Platform

A full-featured storefront and admin interface project. The source includes customer-facing product/category sections, search and chat UI, protected admin routes, product/order management and a Razorpay payment component.

## Features / application areas

Product catalogue and categories; featured products and search; customer-facing storefront; protected admin area; product create/edit screens; order management and overview; Razorpay payment integration component. Payment credentials and server-side verification must be configured securely before live use.

## Technology stack

React, TypeScript, Vite, Supabase, React Query, Razorpay integration component, Tailwind CSS, Radix UI.

## Getting started

### Prerequisites

- Node.js 20 or later
- npm
- Git

### Installation

```bash
git clone https://github.com/Dev-raj3868/E-commerce-Platform.git
cd E-commerce-Platform
npm install
```

### Development server

```bash
npm run dev
```

### Production build

```bash
npm run build
```

Available scripts and exact dependency versions are defined in [package.json](./package.json).

## Environment and deployment

- Configure required service URLs and public client keys using local environment variables and your deployment provider's secret settings.
- Never commit .env files containing real credentials.
- Payment, authentication and customer data workflows must be validated server-side before production use.
- Replace demo content and placeholder contact information before launch.

## License

All rights are reserved. See [LICENSE](./LICENSE) for viewing and evaluation restrictions.

## Author

**Dev Raj** · [GitHub](https://github.com/Dev-raj3868)
