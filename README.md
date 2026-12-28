# Foodics POS — Cashier App (clickable screenshot walkthrough)

A clickable mock of the Foodics point-of-sale (Cashier App, the "Foodics 5 Cashier" iPad app), built from screenshots published in Foodics' own documentation.

**Open it:** https://wasla-demo.github.io/foodics-pos-mock/ — or open `index.html` locally.

## How it works

The left column lists the 34 screens in the order a cashier actually works: sign in, open the shift and the till, take an order, tables and courses, pay, then orders, reports and end of day.

Each screen is the real screenshot. The green boxes are the control the documentation names for that step — click one to open the screen it leads to. Back, Previous, Next, Screen list, and the arrow keys all move through the flow. Every screen is also reachable from the list, so no screen is a dead end.

## The 34 screens

**Install and sign in** — Activate the Cashier App · Enter the cashier PIN · Clock in / Access Register

**Shift and till** — Home (products and categories) · Home menu · Open till (cash in the drawer) · Close till (confirm) · Close till (counted cash) · Till summary report

**Take an order** — New order, choose products · Order panel with items and total · Item options (person, discount) · Discount dialog · Discount applied · Delivery order type · Hold products (hold and fire) · Void a product or order · Return an order

**Tables and courses** — Tables page · Courses in a dine-in order · Hold a course

**Pay** — Payment methods · Tip suggestions

**Orders and reports** — Orders history · Filtering orders · Product availability · Product availability (toggle) · Reports menu · Orders Summary (pick a date) · Orders Summary report · Products Mix report · End of Day · Diagnostics / sync status · Drawer operations

## Gaps (not captured)

- Modifiers popup — no clear screenshot published.
- Split payment across methods, and paying without closing the order.
- Kitchen display / KDS and its bump screen.
- Customer display screen, waiter app.
- Sync Data — no dedicated screen exists in the docs, only the menu item.
- Saudi Cuisine and language-change flows — only low-resolution images (565×411 and 623×451).
- Foodics Black — Foodics documents a second, newer cashier app under that name. Left out on purpose so this mock stays one consistent app.

Lowest resolution in the set: void and orders history (720×540). The till and Orders Summary reports are long printed receipts, so they scroll.

## Sources

Screens were taken from Foodics' own documentation only. No screen was redrawn or approximated.

1. help.foodics.com — Cashier Application (English), 44 articles
2. help.foodics.com — Cashier Application (Arabic), 44 articles — used for higher-resolution and Arabic-UI variants
3. help.foodics.com — Foodics Cashier Device, 7 articles (reviewed, excluded: device setup, not the POS)
4. help.foodics.com — Menu category, combos and modifiers reflected in the cashier
5. help.foodics.com — Foodics Black, article list reviewed, screens not used
6. Apple App Store (iTunes API) — Foodics 5 Cashier, Foodics 5 KDS, Foodics 5 Display, My Foodics, Foodics AI
7. Google Play — com.foodics.my, .kds, .waiter.gms, .supply.prod, .bi.prd, .admin_android, .driverandroid
8. foodics.com — product and blog pages
9. nabeelabbas.com — the designer's Foodics cashier case study

484 images were collected and reduced to 291 distinct screens by perceptual hash; one clean copy of each screen is used.

## Caveat

A few hotspot boxes sit slightly off their control — the Home menu list and the Reports submenu in particular. They still open the right screen.

## Second opinion (Muse, 28 Dec 2026)

Asked to review the screen list for gaps and duplicates. It answered with "existence in the app unknown" caveats, which is the right posture.

Flagged as possibly missing (not captured, and not verified to exist):
split bill across methods or guests · refund of a payment (a return is not the same thing) · manager approval or override PIN for voids and discounts · table transfer, merge and seat assignment · reprint receipt and receipt options (email/SMS) · customer selection, loyalty and house-account charging · printer or KDS failure and offline-order recovery · paid-in/paid-out beyond drawer operations.

Flagged as near-duplicates (kept on purpose as before/after states):
modifiers before and after choosing · discount dialog and applied · product availability and its toggle · order type and delivery · close-till steps · courses and hold-course · Orders Summary date picker and report.

## Resolution note

Every screen here is 800 to 1680 pixels wide. Seven screens come from Foodics' own F5 cashier tutorial videos, which are published at 480p only - checked against the player's own list of available qualities on four separate videos from that series. The other 37 come from the help centre's own images, which are sharper.
