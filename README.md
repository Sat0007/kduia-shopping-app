# The Good Find — Shopping App

A responsive React storefront for thoughtfully curated everyday essentials.

## Features
- Responsive editorial storefront for desktop and mobile
- Product catalogue with category filters, live search and sorting
- Product cards with ratings, sale pricing and quick add-to-bag
- Shopping bag drawer with quantity controls, remove actions and subtotal
- Wishlist toggles and newsletter signup interaction
- Accessible labels and keyboard focus states

## Run locally
```bash
npm install
npm start
```
Open http://localhost:3000.

## Production build
```bash
npm run build
```

## Notes
Product imagery is loaded from Unsplash. Checkout is a demo interaction; connect a payment provider and backend before accepting real orders. Cart and wishlist state are held in React memory and reset on refresh.
