# ShopCart — Mini E-Commerce Cart System

A clean, production-ready React app with product listing and full cart functionality.

## Features

- **Product listing** — static catalog (easy to swap for a real API)
- **Category filter** — filter by Electronics, Kitchen, Accessories, etc.
- **Search** — real-time text search across product names and descriptions
- **Sort** — by featured / price low→high / price high→low / top rated
- **Add to cart** — click to add; button turns green with a count indicator
- **Cart sidebar** — slide-in drawer showing all cart items
- **Quantity management** — increase / decrease per item; hitting 0 removes the item
- **Remove items** — trash icon removes a product entirely
- **Clear cart** — remove all items at once
- **Price totals** — subtotal, shipping (free above ₹2,000), and grand total
- **Responsive** — works on mobile, tablet, and desktop

## Getting Started

```bash
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000) to view in browser.

## Project Structure

```
src/
  components/
    Header.jsx / Header.module.css   — sticky nav with cart badge
    ProductCard.jsx / ProductCard.module.css — product grid card
    Cart.jsx / Cart.module.css       — slide-in cart drawer
  hooks/
    useCart.js                       — all cart state logic
  data/
    products.js                      — product catalog (swap for API here)
  App.jsx / App.module.css           — main layout, filtering, sorting
  index.js / index.css               — entry point
```

## Swapping in a Real API

In `src/data/products.js`, replace the static array with a `useEffect` fetch in `App.jsx`:

```js
const [products, setProducts] = useState([]);

useEffect(() => {
  fetch('https://your-api.com/products')
    .then(r => r.json())
    .then(setProducts);
}, []);
```

## Build for Production

```bash
npm run build
```

Outputs a static bundle to the `build/` folder.
