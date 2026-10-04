# Architecture

## Runtime Architecture

```mermaid
flowchart TB
    Browser --> Host[Host / Shell]
    Host --> Router[React Router]
    Host --> Provider[Redux Provider]
    Provider --> Store[Shared Redux Store]

    Router --> Home["/"]
    Router --> CatalogRoute["/catalog"]
    Router --> CartRoute["/cart"]

    Home --> Catalog[Catalog MFE]
    Home --> Cart[Cart MFE]
    CatalogRoute --> Catalog
    CartRoute --> Cart

    Catalog -->|dispatch addToCart| Store
    Cart -->|selectors and actions| Store
    Host -->|selectTotalItems| Store

    Store --> LocalStorage["localStorage: mfe:cart"]
    Catalog -->|cart:item-added| Window[Browser window]
    Window -->|notification| Cart
```

## Project Structure

```text
.
├── host/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   ├── remotes.ts
│   │   └── store.ts
│   └── vite.config.ts
├── catalog-mfe/
│   ├── src/
│   │   ├── assets/
│   │   ├── CatalogApp.tsx
│   │   └── products.ts
│   └── vite.config.ts
├── cart-mfe/
│   ├── src/
│   │   └── CartApp.tsx
│   └── vite.config.ts
├── shared/
│   └── src/
│       ├── cartSlice.ts
│       ├── store.ts
│       ├── cartStorage.ts
│       ├── cartEvents.ts
│       ├── currencyCookie.ts
│       ├── productQuery.ts
│       └── recentProductStorage.ts
├── test/
├── docs/screenshots/
└── package.json
```

## Module Federation

The Catalog and Cart are separate Vite applications that expose React components:

- Catalog exposes `./CatalogApp`
- Cart exposes `./CartApp`

Their production federation entry is:

```text
/assets/remoteEntry.js
```

The Host loads them lazily:

```typescript
export const CatalogApp = lazy(() => import("catalog/CatalogApp"));
export const CartApp = lazy(() => import("cart/CartApp"));
```

The Host reads remote URLs from:

```text
VITE_CATALOG_REMOTE_URL
VITE_CART_REMOTE_URL
```

Development fallbacks are:

```text
http://localhost:5001/assets/remoteEntry.js
http://localhost:5002/assets/remoteEntry.js
```

## Shared Dependencies

The following packages are configured as Module Federation singletons:

- `react`
- `react-dom`
- `react-redux`
- `@reduxjs/toolkit`
- `react-router`
- `react-router-dom`
- `@mfe/shared`

This prevents duplicate React or React Redux contexts and allows both remotes to consume the Host's Provider and store.

## Redux Ownership

The Host creates the authoritative runtime store:

```typescript
export const store = createAppStore();
```

The Host places the entire application under one Redux Provider. The federated Catalog and Cart components consume that Provider.

When a remote runs independently, its standalone `main.tsx` creates a local development store. Standalone stores are intentionally isolated and are not the shared production runtime.

## Routes

| Route | Purpose |
|---|---|
| `/` | Catalog and compact Cart rendered together |
| `/catalog` | Full product catalog |
| `/catalog?productId=<id>` | Bookmarkable product detail |
| `/cart` | Full cart management page |

The `/` route is the best place to demonstrate Custom Events and shared Redux because both remotes are mounted simultaneously.

## Error Isolation

Each remote is rendered through a loading and error boundary. If one remote cannot load, the Host remains available and displays an actionable fallback instead of crashing the entire application.