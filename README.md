# Quickeee. Hisaab

The last five screens before "order placed": listing, bag, coupons, checkout, success.
Store concept: **Hisaab**, a small Indian stationery shop. The UI borrows from the khata (ledger book) and the printed shop bill, so the bag is a bill, coupons are perforated tickets and success is a rubber stamp.

## Stack
Vite + plain JavaScript (ES modules) + hand-written CSS. No framework and no runtime dependencies, so every line is easy to explain. State is one object persisted to `localStorage`. No backend; payments are mocked.

## Run
```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # output in dist/
npm run preview
```
Deploy: import the repo in Vercel or Netlify (build `npm run build`, output `dist`).

## Structure
- `src/data.js`: products, coupons, addresses, banks and the business constants
- `src/main.js`: state, pricing, validation, screens and events
- `src/styles.css`: design tokens (CSS variables) and styles

## Rules
- Money is stored as integer rupees and formatted with `toLocaleString('en-IN')`.
- Delivery is free when the total selling price is above ₹999, otherwise ₹49. The check is made before the coupon discount.
- One coupon at a time. A percentage coupon is capped by its maximum; a coupon never takes the payable below zero. If the bag changes and the coupon's minimum is no longer met, it is removed with a notice.
- COD is available only when the payable amount is under ₹5,000.
- Card details are kept only in memory and never saved.

## Mock test data
- UPI `fail@upi` fails; any `name@bank` passes.
- Card `4000 0000 0000 0002` fails; `4242 4242 4242 4242` (Visa) passes. Use any future expiry, any 3-digit CVV.

## Known limitations
No unit tests yet, no search, wishlist, undo or receipt download, and product images are drawn placeholders (swap in Unsplash photos).
