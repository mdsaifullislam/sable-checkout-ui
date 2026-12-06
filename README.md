# SABLE Checkout UI

A polished checkout / payment page UI inspired by the InfiWeb Craft Facebook Reel demo of a "SABLE CHECKOUT" page.

**Live:** https://mdsaifullislam.github.io/sable-checkout-ui/

## Features
- Live credit-card preview that updates as you type (name, number, expiry, CVC)
- Card number / expiry auto-formatting and basic validation
- Order summary matching the Reel: Reserve Membership $1,180 · Priority delivery included · Estimated tax $68 · **Total $1,248.00**
- Pay flow: processing state → "Authorizing with your bank" overlay on the card → payment successful screen with order number
- Checkout steps (Shipping → Payment → Review), promo code box (try `SABLE10`), fully responsive, reduced-motion support

Single self-contained `index.html` — no build step, no dependencies. Demo only: no real payment is processed (demo card `4242 4242 4242 4242`).
