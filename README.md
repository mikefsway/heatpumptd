# Heat pump test drive

The heatpumptd.com website: the heat pump test drive home page, the plans page, and the pages for partner organisations. Plain static HTML, served by GitHub Pages.

- Each page is a folder with an `index.html` (`amacan/index.html` is `/amacan/`). Edit the HTML directly.
- Shared styles and fonts are in `assets/`. Images are in `assets/img/`.
- The contact forms open the visitor's email app with the message addressed to the organisation on that page (`data-mailto` on the `<form>`), because a static site has no server to post to.
- The 3D models people view in AR are in `assets/models/` (`.glb` for Android, `.usdz` for iPhone and iPad). Each has a page under `ar/`, and the QR codes in the pictures point at those pages on www.heatpumptd.com.

## Pointing heatpumptd.com here

1. Repository Settings, Pages, Custom domain: enter `www.heatpumptd.com` and save.
2. At the domain registrar: set `www` to a CNAME for `mikefsway.github.io`, and the bare domain to A records `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
3. Back in Settings, Pages: tick "Enforce HTTPS" once the certificate is ready.
