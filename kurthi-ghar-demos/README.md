# Kurthi Ghar: two website demos

Both demos are single, self-contained `index.html` files. Open one in a browser; no build step is needed.

| Demo | Folder | How orders work |
|---|---|---|
| 1. Classic | `demo-1-whatsapp/` | The customer picks sizes, fills in name, phone and address, and the order opens in WhatsApp as a ready-to-send message. |
| 2. Premium | `demo-2-premium/` | A 3-step checkout on the website (details, delivery, payment: COD, eSewa, Khalti or bank). The customer gets an order number and can track the order. The shop sees orders in **Menu → Store orders**. |

Both include: an opening logo animation, a top-right nav (Order, About us, Location, Contact), a side drawer menu, products with size options and NPR prices, a comfort-white background, and a 3D map (MapLibre + OpenFreeMap) with a **Get directions** button that opens Google Maps.

## Store details used
Found on the shop's public Facebook page and TikTok: **Kurthi Ghar, Panthi Galli, Pokhara 33700**, WhatsApp/phone **+977 985-6066615**, Facebook `100083927062857`, TikTok/Instagram `@kurthi_ghar1`.

## Still to confirm with the client
At the top of the `<script>` in each file:
- `STORE.lat`, `STORE.lng`: the exact map pin. It currently sits in central Pokhara near Chipledhunga. "Get directions" searches Google Maps for "Kurthi Ghar, Panthi Galli, Pokhara".
- Opening hours (guessed) and the about-us story text.

## Pickup and delivery
Customers choose one of three options:
- **Pick up from the shop:** free.
- **Home delivery in Pokhara:** by a delivery app rider (Pathao, inDrive). The customer pays the app's fare to the rider.
- **Outside Pokhara:** by courier. The shop confirms the courier charge.

Delivery charges are never added to the order total. In demo 2 the options are set in `STORE.shipping`.
- `PRODUCTS`: names, prices, sizes and sold-out sizes. The garments are drawn illustrations; swap in real product photos from TikTok.

In demo 2, orders are saved in the browser (localStorage) for the demo. A live site would need a backend (e.g. Supabase) so the shop sees orders from every customer.
