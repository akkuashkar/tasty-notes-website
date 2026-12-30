# Tasty Notes Karama Website

Concept website design for Tasty Notes Restaurant, Al Karama, Dubai. Not the official website.

## QR table ordering

- `/table/N` (e.g. https://tastynotesuae.vercel.app/table/5) — menu-only page for table N: customer adds dishes, enters their name (required, saved on their phone), sends the order on WhatsApp with the table number. No login.
- Previous orders are saved on the customer's phone (localStorage `tn_orders`, last 20) and shown on the table page with a Reorder button. Name (`tn_name`) and cart (`tn_cart`) also persist on the phone.
- `/qr` — printable QR cards for tables 1–20. QR images live in `qr/table-N.png` / `.svg`.
