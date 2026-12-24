# نقش آذربایجان | Naghsh Azerbaijan

A responsive four-language embroidery portfolio and storefront.

## Pages
- Home, collection, fitting room, custom order, about, and contact.
- Languages: Persian, Azerbaijani, Turkish, and English.
- Product images are loaded from the repository's `images/` directory.

## Shopping bag
- Persistent browser-side cart using localStorage.
- Add/remove products and custom fitting-room designs, quantity controls, item count, drawer, and checkout details form.
- The fitting-room preview lets visitors choose body measurements, a suggested size, garment colour, and embroidery motif. It is an approximate visual guide, not a physical or 3D fitting simulation.
- Current T-shirt listings, including the women’s horse-and-flower design, are priced at 1,500,000 toman. Other items can remain quote-based.
- Prices are configured per product in `data.js`; update them there when the workshop changes prices.

## Important payment limitation
This GitHub Pages release is a static website. Checkout saves a draft only in the visitor's browser; it does not transmit an order to the workshop, create a server-side order, or accept payment. Real order processing and online payments require a secure backend/database and payment-provider integration. Do not treat browser drafts as received orders.

## Contact
Update the `CONTACT` object in `data.js` if public contact details change. Confirm the workshop address is intended for public display before publishing.
