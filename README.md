# STRIDE — Sneaker E-Commerce Store (Demo Concept)

A bold streetwear-style sneaker store built as a **single HTML file** with embedded CSS and vanilla JavaScript. STRIDE is a fictional brand created for portfolio/demo purposes — no real orders or payments are processed.

## Features

- **Product grid** — 10 sneakers with names, ₹ pricing (with MRP strike-through and % off), categories, star ratings, review counts, and badges (Best Seller, Limited, New, Sale)
- **Filtering & discovery** — category pills (All / Running / Street / Court), live search, and sorting by price, rating, or name, with a live result count and empty state
- **Quick-view modal** — full product story, size selection (UK 6–12) with sold-out sizes disabled, wishlist toggle
- **Working cart drawer** — add/remove items, quantity +/−, size variants treated as separate lines, subtotal, delivery fee logic (₹199 flat, **free over ₹4,999**) with a free-shipping progress bar
- **Promo codes** — `RYU10` for 10% off, `STRIDE20` for 20% off, with validation feedback
- **Wishlist** — heart toggle on every card with a live count badge in the nav
- **Demo checkout** — order summary with generated order ID, line items, discounts, delivery estimate, and success state (no real payment)
- **Persistence** — cart and wishlist survive page reloads via `localStorage`
- **Extras** — live countdown timer to the next Friday drop, scrolling announcement marquee, toast notifications, cart badge bump animation, newsletter form, scroll-reveal animations
- **Responsive & accessible** — mobile menu, adaptive grid (4 → 3 → 2 columns), Escape-to-close drawer/modal, ARIA labels, `prefers-reduced-motion` support, image `onerror` fallbacks

## Tech

- HTML5, CSS3 (custom properties, grid, flexbox, keyframe animations)
- Vanilla JavaScript (no frameworks or libraries)
- Google Fonts (Archivo + Inter), Unsplash product photography

## Run it

Open `index.html` in any modern browser — no build step or server needed.

## Try this

1. Add a pair from the grid, then open the cart
2. Apply promo code **RYU10**
3. Push the subtotal over ₹4,999 and watch delivery turn free
4. Reload the page — your cart is still there
5. Checkout to see the demo order confirmation
