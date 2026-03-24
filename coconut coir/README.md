# Coconut Coir E-Commerce (Dark UI Prototype)

Fully responsive, dark-themed e-commerce website prototype for coconut coir products.

## Pages

- `index.html` — Home (hero, featured products, testimonials)
- `storefront.html` — Catalog (search, category filter, sorting)
- `product.html` — Product details (via `?id=cc-001`, etc.)
- `cart.html` — Cart summary + quantity controls
- `checkout.html` — Checkout (payment + pickup/delivery + order summary)
- `login.html` — Login (includes placeholder social login)
- `register.html` — Registration (includes placeholder social login)
- `profile.html` — User profile + recent orders + sign out
- `transactions.html` — Transaction history (orders list + receipt details)

## How to run

Because the site uses ES modules (`type="module"`), open it via a local server (recommended).

### Option A: Python (if installed)

```bash
python -m http.server 5173
```

Then visit `http://localhost:5173/index.html`.

### Option B: VS Code / Cursor “Live Server”

Right-click `index.html` → **Open with Live Server**.

## Data + persistence (prototype behavior)

- **Products**: Placeholder catalog in `scripts/data.js` with generated SVG images (no heavy assets).
- **Cart**: Saved in `localStorage` key `cc_cart`.
- **User session**: Saved in `localStorage` key `cc_user`.
- **Orders**: Saved in `localStorage` key `cc_orders` (shown in Transaction History / Profile).

## Customization

- **Accent gradients & UI system**: `styles.css` (`--gradA`, `--gradB`, surfaces, buttons).
- **Catalog rules**: `scripts/app.js` (`mountCatalogGrid`).
- **Product list**: `scripts/data.js` (`PRODUCTS` array).

## Disclaimer

This is a student project prototype. No real payments are processed.

