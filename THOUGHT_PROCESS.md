# Thought process

(Rewrite this in your own words before submitting.)

**Direction.** A stationery shop whose interface is a ledger: bill-style price breakdown with dotted leaders and a double rule, ticket-shaped coupons, a stamp on success. Colours are ledger-paper green-grey, ink navy and one red used for discounts and errors.

**Decisions.** One pricing function feeds every screen so totals cannot drift. Coupons re-validate whenever the bag changes. Plain JS and no dependencies keep the code small and explainable.

**Trade-offs.** One large `main.js` instead of components, to finish all must-haves in time.

**With more time.** Split `main.js` into modules, add Vitest tests for pricing and validators, add search and wishlist, real product photos, and a delivery slot picker.
