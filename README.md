# Tokyo Bay Carry Express website

One-page static site for https://tokyobay.dorzas.com
Booking form opens WhatsApp (wa.me/818090946384) with prefilled booking details.

Deploy pattern (same as nihongo.dorzas.com):
1. Public GitHub repo mahadihassan98/tokyobay-website, index.html at repo root, branch main.
2. Coolify: new project/app, Static build pack, domain https://tokyobay.dorzas.com.
3. DNS: Spaceship wildcard * already points to VPS 72.62.76.193 (verified 2026-12-17 via dns.google), no new record needed.
4. Deploy, wait for Let's Encrypt cert, verify https://tokyobay.dorzas.com loads and form opens WhatsApp.
Do not touch other Coolify apps (dorzas.com, cargo, stock, cosin, nihongo).
