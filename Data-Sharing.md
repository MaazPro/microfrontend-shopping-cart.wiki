# Data-Sharing Mechanisms

The application deliberately uses six mechanisms for different responsibilities. No single mechanism is suitable for every cross-MFE communication requirement.

## Summary

| Mechanism | Project Use | Lifetime | Coupling |
|---|---|---|---|
| localStorage | Persist the cart | Until cleared | Low |
| sessionStorage | Recently viewed products | Current tab/session | Low |
| Cookies | Currency preference | 30 days | Low |
| Query parameters | Selected product detail | Lifetime of URL | Low |
| Custom Events | Add-to-cart notification | Current dispatch only | Low |
| Shared Redux | Authoritative live cart state | Current runtime | Higher |

## localStorage

Key:

```text
mfe:cart
```

The shared store subscribes to Redux changes and serializes the cart to local storage. When a new store is created, it hydrates its initial state from this key.

Stored state includes:

```typescript
{
  items: CartItem[];
  totalItems: number;
  totalPrice: number;
}
```

Invalid or malformed storage values safely fall back to an empty cart.

Local storage is useful because it survives refreshes and browser restarts. It must not contain secrets because browser JavaScript can read it.

## sessionStorage

Key:

```text
mfe:recently-viewed
```

The Catalog stores up to five recently viewed products. This information survives a refresh in the same tab but is not intended as long-term user data.

Session storage is appropriate for temporary browsing context. It is not used as the persistent cart source.

## Cookies

Cookie name:

```text
mfe_currency
```

Supported values:

```text
USD
EUR
GBP
```

The cookie is configured with:

```text
Max-Age=2592000
Path=/
SameSite=Lax
```

The Catalog writes the preference, while the Cart reads it to format prices.

This is a client-readable preference cookie. Authentication tokens and sensitive information should use secure server-managed solutions, including `HttpOnly`, `Secure`, and an appropriate `SameSite` policy.

## Query Parameters

Product details use:

```text
/catalog?productId=aurora-headphones
```

The URL can be copied, bookmarked, refreshed, and shared. Unknown product IDs produce a controlled Product Not Found state.

Query parameters are visible in browser history, logs, screenshots, and copied URLs. They must not contain passwords, tokens, payment details, or other sensitive information.

## Custom Events

Event name:

```text
cart:item-added
```

Example payload:

```typescript
{
  productId: "aurora-headphones",
  productName: "Aurora Headphones",
  quantity: 1
}
```

The Catalog dispatches the event after adding a product. When the Cart is mounted, it displays a temporary notification.

The event is notification-only. It must not dispatch another Redux add action, or one click would add the product twice.

Custom Events are loosely coupled but have no persistence, replay, or queue. If the Cart is not mounted when the event is dispatched, the notification is lost.

The application also uses:

```text
currency:changed
```

This allows a mounted Cart to update its displayed currency immediately.

## Shared Redux State

Redux is the authoritative source of live cart state.

Available actions include:

```text
addToCart
incrementItem
decrementItem
removeItem
clearCart
```

Selectors include:

```text
selectCart
selectCartItems
selectTotalItems
selectTotalPrice
```
The Catalog dispatches `addToCart`. The Cart reads and modifies the same state. The Host reads `selectTotalItems` for its navigation badge.

Cart totals are derived from product prices and quantities instead of being hardcoded.

## Origin Considerations

When remotes are loaded inside the Host, their code executes in the Host page. Browser storage and cookies therefore use the Host origin.

Standalone applications run on different origins or ports and have separate storage buckets. For example:

```text
localhost:5000
localhost:5001
localhost:5002
```

These are different Web Storage origins even though they use the same hostname.