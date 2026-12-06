# SABLE Checkout UI

A polished, interactive checkout / payment page UI inspired by the InfiWeb Craft Facebook Reel demo of a "SABLE CHECKOUT" page.

**Live:** https://mdsaifullislam.github.io/sable-checkout-ui/

## Features
- **3D credit card** — tilts and shines with your pointer, and flips over when the CVC field is focused (CVC on the back, like a real card)
- **Live preview + real validation** — card brand auto-detection (Visa / Mastercard / Amex / Discover), Luhn check, future-date expiry check, per-field green ticks and shake-on-error; Amex gets 4-6-5 number formatting and a 4-digit CVC
- **Order summary matching the Reel:** Reserve Membership $1,180 · Priority delivery included · Estimated tax $68 · **Total $1,248.00**
- **Working promo code** — `SABLE10` takes 10% off and updates the total and Pay button live
- **Staged pay flow** — Encrypting → Contacting your bank → "Authorizing with your bank" (progress bar over the card) → success screen with confetti, order number and a Review step summary
- **Payment method tabs** — Card, PayPal and Apple Pay, plus a clickable Shipping step
- **Live code panels** — the three editor panels shown under the mockup in the Reel (`checkout.tsx`, `CardPreview.tsx`, `totals.ts`), synced in real time with what you type, each with a Copy button

Single self-contained `index.html` — no build step, no dependencies. Demo only: no real payment is processed (try demo cards `4242…` Visa, `5555…` Mastercard, `3782…` Amex).
