<img src="docs/portfolio-cover.webp" alt="Concept illustration for Lâl Jewelry" width="180" align="right" />

# Lâl Jewelry

A jewelry shopping experience that connects product discovery, customer accounts, checkout and order tracking.

**React · TypeScript · Vite · Express · MongoDB**

<br clear="all" />

## Experience

- Browse jewelry collections, product details and featured products.
- Manage a cart and proceed through shipping and checkout screens.
- Sign in through local accounts or Google authentication.
- Review order history, delivery information and returns workflows.
- Responsive pages with Framer Motion transitions.

## Architecture

The React application in `client/` calls the Express API in `server/`. MongoDB stores products, users and orders. The API includes authentication, product, order, payment, shipping and return route modules.

## Local development

Install Node.js, npm and MongoDB, then clone the repository.

```sh
git clone https://github.com/cgtygrss/lal-jewelry.git
cd lal-jewelry
npm install --prefix server
npm install --prefix client
```

Create `server/.env` with your `MONGODB_URI`, `JWT_SECRET`, optional `GOOGLE_CLIENT_ID` and `PORT`. The API defaults to port 5001. Set `VITE_API_URL` in `client/.env.local` when your API origin differs from the default. The client reads this value in [client/src/services/api.ts](client/src/services/api.ts).

Start the TypeScript API and the storefront in separate terminals.

```sh
npm run dev --prefix server
```

```sh
npm run dev --prefix client
```

Use the URL printed by Vite for the storefront. Production server startup uses compiled output, so run `npm run build --prefix server` before `npm start --prefix server`.

## Repository guide

| Path | Responsibility |
| --- | --- |
| [client/src/pages/](client/src/pages/) | Shopping, account and order pages |
| [client/src/components/](client/src/components/) | Shared storefront components |
| [client/src/context/](client/src/context/) | Authentication and cart state |
| [server/routes/](server/routes/) | API route modules |
| [server/models/](server/models/) | MongoDB schemas |
| [server/README.md](server/README.md) | Existing API reference |

## Sample data and checks

The optional `npm run seed --prefix server` command runs the TypeScript seed script. Review it and use a development database. Frontend validation is available through `npm run type-check --prefix client`, `npm run lint --prefix client` and `npm run build --prefix client`.
