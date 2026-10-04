# Troubleshooting

## A Remote Does Not Load

Confirm the remote servers are running:

```text
Catalog: http://localhost:5001
Cart:    http://localhost:5002
```

Open the remote entries directly:

```text
http://localhost:5001/assets/remoteEntry.js
http://localhost:5002/assets/remoteEntry.js
```

In production, check the deployed remote entry URLs and browser Network panel.

## Invalid Hook Call or Missing Redux Context

This usually indicates duplicate or incompatible React, React DOM, or React Redux instances.

Verify that these dependencies are shared as Module Federation singletons:

```text
react
react-dom
react-redux
@reduxjs/toolkit
@mfe/shared
```

The exposed remote components should consume the Host Provider instead of creating their own production Provider.

## Add to Cart Increments Twice

The Catalog must dispatch `addToCart` exactly once.

The `cart:item-added` listener is notification-only and must not dispatch another cart action.

## Cart Is Empty After Refresh

Inspect:

```text
localStorage["mfe:cart"]
```

Make sure you are inspecting the Host origin. Storage from standalone port `5001` or `5002` is separate from port `5000`.

Malformed cart data intentionally falls back to an empty cart.

## Product Detail Returns a 404 After Refresh

Verify the deployed site includes:

```text
/*  /index.html  200
```

in its `_redirects` file.

## Remote Entry Is Blocked by CORS

Verify the remote deployment returns:

```text
Access-Control-Allow-Origin: *
```

for `/assets/*`.

## Recently Viewed Products Are Missing

Check:

```text
sessionStorage["mfe:recently-viewed"]
```

Session storage is scoped to the current origin and browser tab.

## Currency Does Not Update

Inspect the `mfe_currency` cookie and confirm:

```text
Path=/
SameSite=Lax
```

A mounted Cart also listens for the `currency:changed` event.

## Port Already in Use

Stop the existing process using ports 5000–5002 before restarting:

```bash
npm run dev
```

## Tests Pass but Production Fails

Component tests do not execute the complete production remote-loading process.

Run:

```bash
npm run build
npm run preview
```

Then verify both generated `remoteEntry.js` files and exercise the composed Host in a browser.

## Unsupported Node.js Version

Use:

```text
Node.js ^20.19.0 or >=22.12.0
```

Recent Netlify CLI versions may require Node.js 22.