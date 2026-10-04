# Deployment

The Host, Catalog, and Cart are independently deployed to Netlify.

## Production Sites

| Application | Site name | URL |
|---|---|---|
| Host | `northstar-market-maaz-2025` | https://northstar-market-maaz-2025.netlify.app |
| Catalog | `northstar-catalog-maaz-2025` | https://northstar-catalog-maaz-2025.netlify.app |
| Cart | `northstar-cart-maaz-2025` | https://northstar-cart-maaz-2025.netlify.app |

## Production Remote Entries

```text
https://northstar-catalog-maaz-2025.netlify.app/assets/remoteEntry.js
https://northstar-cart-maaz-2025.netlify.app/assets/remoteEntry.js
```

## Required Deployment Order

The remotes must be deployed before building the Host:

1. Build and deploy Catalog.
2. Build and deploy Cart.
3. Build the Host using the production remote URLs.
4. Deploy the Host.
5. Verify the complete production flow.

## Build the Remotes

```bash
npm run build:catalog
npm run build:cart
```

## Build the Host

```bash
VITE_CATALOG_REMOTE_URL=https://northstar-catalog-maaz-2025.netlify.app/assets/remoteEntry.js \
VITE_CART_REMOTE_URL=https://northstar-cart-maaz-2025.netlify.app/assets/remoteEntry.js \
npm run build:host
```

The generated Host bundle should not contain:

```text
localhost:5001
localhost:5002
```

## Netlify Configuration Files

SPA fallback files:

```text
host/public/_redirects
catalog-mfe/public/_redirects
cart-mfe/public/_redirects
```

Their rule is:

```text
/*  /index.html  200
```

This allows React Router routes such as `/catalog` and `/cart` to work after a direct load or refresh.

The remote applications also contain `_headers` files that:

- Allow cross-origin loading for `/assets/*`
- Prevent stale caching of `/assets/remoteEntry.js`

Example:

```text
/assets/*
  Access-Control-Allow-Origin: *

/assets/remoteEntry.js
  Cache-Control: public, max-age=0, must-revalidate
```

## Deployment Verification

Check each remote entry:

```bash
curl -I https://northstar-catalog-maaz-2025.netlify.app/assets/remoteEntry.js
curl -I https://northstar-cart-maaz-2025.netlify.app/assets/remoteEntry.js
```

Expected results:

```text
HTTP 200
Access-Control-Allow-Origin: *
```

Then test:

- Host homepage
- Add to Cart
- Cart badge and notification
- `/catalog?productId=aurora-headphones`
- Direct refresh of `/catalog`
- Direct refresh of `/cart`
- Cart persistence after refresh

## Continuous Deployment

The current Netlify sites were deployed manually using the Netlify CLI. They are not currently connected to Git-based continuous deployment.

A future improvement would connect each Netlify site to the same repository with different package directories and build settings.