# Testing

The project uses:

- Vitest
- React Testing Library
- `@testing-library/user-event`
- jsdom
- V8 coverage

## Run Tests

```bash
npm test
```

Watch mode:

```bash
npm run test:watch
```

Coverage:

```bash
npm run test:coverage
```

Complete verification:

```bash
npm run verify
```

## Current Verification Result

At the time of production deployment:

```text
Test files: 6 passed
Tests:      28 passed
Lint:       Passed
Typecheck:  Passed
Builds:     Passed
```

## Test Coverage Areas

### Catalog MFE

- Renders the complete product collection
- Adds a product through Redux
- Dispatches `cart:item-added`
- Loads product details from `productId`
- Handles missing or invalid product IDs
- Updates recently viewed products

### Cart MFE

- Renders cart items
- Displays empty-cart state
- Increases item quantity
- Decreases item quantity
- Removes items
- Clears the cart
- Calculates totals
- Displays Custom Event notifications
- Cleans up event listeners

### Shared Package

- Cart reducer actions
- Total calculation
- Local-storage persistence and hydration
- Malformed storage fallback
- Session-storage behavior
- Currency cookie parsing
- Query-parameter helpers
- Custom Event validation and cleanup

### Shared-Store Integration

The integration test mounts the Host header, Catalog, and Cart under the exact same Redux store.

It proves that one Add to Cart click:

1. Dispatches once from Catalog.
2. Produces quantity `1`, not `2`.
3. Updates the Host cart badge.
4. Updates the Cart MFE.
5. Displays the notification event.

## Production Browser Verification

The deployed application was also tested with Playwright and headless Chrome.

Verified behavior:

- Both remote MFEs loaded through the Host.
- Add to Cart updated Redux state.
- The notification appeared.
- The cart remained populated after navigation and refresh.
- Bookmarkable product details survived direct loading and refresh.
- Mobile cart layout rendered correctly.
- No console errors, page errors, or failed requests were detected.