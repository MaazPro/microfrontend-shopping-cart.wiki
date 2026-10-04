# Micro Frontend Shopping Cart

A cross-Micro Frontend e-commerce application built with React, TypeScript, Vite Module Federation, Redux Toolkit, and React Router.

The application demonstrates how independently developed Micro Frontends can share state and communicate using Redux, browser storage, cookies, URL parameters, and Custom Events.

## Live Applications

| Application | Production URL |
|---|---|
| Host / Storefront | [northstar-market-maaz-2025.netlify.app](https://northstar-market-maaz-2025.netlify.app) |
| Catalog MFE | [northstar-catalog-maaz-2025.netlify.app](https://northstar-catalog-maaz-2025.netlify.app) |
| Cart MFE | [northstar-cart-maaz-2025.netlify.app](https://northstar-cart-maaz-2025.netlify.app) |

## Main Features

- Independently deployable Catalog and Cart applications
- Runtime integration through Module Federation
- One shared Redux store in the composed Host application
- Product listing with eight products
- Bookmarkable product-detail URLs
- Add, increment, decrement, remove, and clear cart actions
- Derived cart item count and total price
- Cart persistence using `localStorage`
- Recently viewed products using `sessionStorage`
- Currency preference using cookies
- Cross-MFE notifications using Custom Events
- Loading and error boundaries for unavailable remotes
- Responsive desktop and mobile layouts

## Applications

| Workspace | Responsibility |
|---|---|
| `host` | Application shell, router, shared Redux Provider, navigation, cart badge, and remote loading |
| `catalog-mfe` | Product listing, product details, recently viewed products, currency selection, and Add to Cart |
| `cart-mfe` | Cart items, quantities, removal, totals, clearing, and add-to-cart notification |
| `shared` | Redux slice, store factory, selectors, browser-storage utilities, event contracts, and TypeScript types |

## Technology Stack

- React 19
- TypeScript
- Vite
- `@module-federation/vite`
- Redux Toolkit
- React Redux
- React Router
- Vitest
- React Testing Library
- Netlify

## Documentation

- [Architecture](Architecture)
- [Getting Started](Getting-Started)
- [Data Sharing](Data-Sharing)
- [Testing](Testing)
- [Deployment](Deployment)
- [Screenshots and Demo](Screenshots-and-Demo)
- [Troubleshooting](Troubleshooting)