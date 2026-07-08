# LUXE — Luxury Makeup Artist Website Template

## What's inside
```
luxe-mua/
├── index.html          Home
├── about.html
├── services.html
├── bridal-makeup.html   Example dedicated service page (duplicate for other services)
├── portfolio.html       Filterable masonry gallery + before/after slider
├── pricing.html         Pricing tiers + live calculator + FAQ
├── contact.html         Contact + booking form
├── privacy.html
├── terms.html
├── robots.txt
├── sitemap.xml
└── assets/
    ├── css/style.css    All design tokens + components
    ├── js/main.js       Nav, reveals, FAQ, slider, form handling
    └── img/             Drop client photos here
```

No build step, no npm install, no framework — just static files. Upload as-is to any host (Netlify, Vercel, GitHub Pages, cPanel, Hostinger) or open `index.html` directly to preview.

## Rebranding for a new client (typical ~30–45 min per site)

1. **Colors** — edit the `:root` variables at the top of `assets/css/style.css`. Six tokens control the whole palette: `--ivory`, `--warm-beige`, `--champagne`, `--soft-nude`, `--blush`, `--charcoal`.
2. **Fonts** — swap the Google Fonts `<link>` in each page `<head>` and the `--font-display` / `--font-body` variables if the client wants a different pairing.
3. **Find & replace** across all HTML files:
   - `Aanya Kapoor` → client's name/brand
   - `+91 98765 43210` → client's phone
   - `hello@aanyakapoor.com` → client's email
   - `Bandra West, Mumbai` → client's location
   - `aanyakapoor.com` → client's real domain (in canonical tags, OG tags, sitemap.xml, robots.txt)
   - Instagram/Facebook `#` hrefs → real profile links
4. **Photos** — every `.service-media`, `.split-media`, `.g-item`, `.hero-media`, and `.ba-slider` block is a placeholder gradient with a `.ph-label` text tag. Replace with `<img src="assets/img/xyz.jpg" alt="...">` inside those divs and remove the `.ph-label`. Always keep descriptive `alt` text for SEO.
5. **Prices & packages** — edit `services.html`, `pricing.html`, and the calculator checkboxes' `data-price` attributes.
6. **JSON-LD** — update the `LocalBusiness`, `Service`, and `FAQPage` schema blocks in `index.html`, `bridal-makeup.html`, and `pricing.html` with the client's real details before launch — this is what drives rich results in Google.

## Wiring up the booking/contact form
The form currently intercepts submit and shows a static success message (see `main.js`, `data-static-form`). To make it live, pick one:
- **Formspree / Getform**: change the `<form>` tag to `action="https://formspree.io/f/XXXXX" method="POST"` and remove the `data-static-form` attribute (or keep it and let their JS handle it via fetch).
- **Resend / custom backend**: point a fetch call at your own API route that sends a confirmation email.
- **Calendly embed**: for real calendar booking, replace the date/time fields with a Calendly inline widget.

## Deployment checklist before going live
- [ ] Replace all placeholder photos with real, optimized (WebP where possible) images
- [ ] Update every domain reference (canonical, OG, sitemap, robots)
- [ ] Wire the contact/booking form to a real backend
- [ ] Add a real Google Maps embed in `contact.html`
- [ ] Update JSON-LD schema with real business details
- [ ] Run Lighthouse and compress any large images
- [ ] Add a real favicon (`<link rel="icon">`)
- [ ] Submit sitemap.xml to Google Search Console

## Reselling notes
Because there's no build tooling, any client — or their next developer — can open these files and edit them directly. That's a selling point: no framework lock-in they'd need you for forever. Consider offering photo shoots, copywriting, and ongoing SEO as paid add-ons on top of the template itself.
