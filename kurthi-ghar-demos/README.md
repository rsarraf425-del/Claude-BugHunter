# Kurthi Ghar: two website demos

Both demos are single, self-contained `index.html` files. Open one in a browser; no build step is needed.

| Demo | Folder | How orders work |
|---|---|---|
| 1. Classic | `demo-1-whatsapp/` | The customer picks sizes, fills in name, phone and address, and the order opens in WhatsApp as a ready-to-send message. |
| 2. Premium | `demo-2-premium/` | A 3-step checkout on the website (details, delivery, payment: COD, eSewa, Khalti or bank). The customer gets an order number and can track the order. The shop sees orders in **Menu → Store orders**. |

Both include: an opening logo animation, a top-right nav (Order, About us, Location, Contact), a side drawer menu, products with size options and NPR prices, a comfort-white background, and a 3D map (MapLibre + OpenFreeMap) with a **Get directions** button that opens Google Maps.

## Before showing to the client, replace the placeholders
At the top of the `<script>` in each file:
- `STORE.whatsapp` / `STORE.phone`: the real number (WhatsApp format is `977XXXXXXXXXX`, with no `+`)
- `STORE.lat`, `STORE.lng`: the shop's real coordinates (currently a New Road, Kathmandu placeholder)
- `PRODUCTS`: names, prices, sizes and sold-out sizes. The garments are drawn illustrations; swap in real product photos from TikTok.

In demo 2, orders are saved in the browser (localStorage) for the demo. A live site would need a backend (e.g. Supabase) so the shop sees orders from every customer.
