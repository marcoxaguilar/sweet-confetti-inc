# Sweet Confetti Personalized Gifts — Website

Production-ready flat-file site for Sweet Confetti Personalized Gifts (Gurnee, IL).
Built to deploy directly on **Netlify** via GitHub — no build step required.

## File Structure (all flat, no subfolders)

```
index.html           — Homepage
menu.html            — Full menu / pricing
gallery.html         — Visual portfolio
about.html           — Brand story + service area
contact.html         — Order form + FAQ (FormSubmit-powered)
thank-you.html       — Form confirmation page
styles.css           — All styles (single sheet)
favicon.svg          — Site favicon
sitemap.xml          — XML sitemap for Google
robots.txt           — Crawler directives
netlify.toml         — Netlify config (clean URLs, headers)
README.md            — This file
```

## Deploy Steps

1. Create a new GitHub repo (e.g. `sweetconfetti-site`).
2. Drag-and-drop **all files in this folder** to the repo root (do NOT create subfolders).
3. In Netlify → **Add new site → Import an existing project** → connect the repo.
4. Build settings: leave blank (publish directory `.`), no build command.
5. Deploy. Done.
6. Connect custom domain: **sweetconfettigifts.com** (or whatever domain Marco buys) under Netlify → Domain Management.

## SEO Checklist (already done)

- ✅ Per-page `<title>` and `<meta description>` (locally targeted to Gurnee + Lake County)
- ✅ Canonical URLs on every page
- ✅ Open Graph + Twitter Card tags
- ✅ JSON-LD schema: `LocalBusiness` (Bakery), `Menu`, `FAQPage`
- ✅ Semantic HTML5, heading hierarchy
- ✅ `sitemap.xml` and `robots.txt`
- ✅ Sitemap referenced in robots.txt
- ✅ ARIA labels on icons / nav
- ✅ Image-free architecture (uses CSS art) → fast load, no broken-image risk
- ✅ Mobile-responsive (single, double, triple breakpoints)
- ✅ Clean URLs via `netlify.toml` redirects

## Form Submission

The order form on `contact.html` is wired to **FormSubmit.co** at:
`hello@sweetconfettigifts.com`

**Important:** the first time anyone submits the form, FormSubmit will email a one-time activation link to that address. Click it once and submissions will start flowing.

To change the recipient email later, edit `contact.html`:
```html
<form ... action="https://formsubmit.co/YOUR-EMAIL@example.com" method="POST">
```

## Post-Launch Recommendations

1. **Google Business Profile** — claim/verify the Gurnee, IL listing.
2. **Google Search Console** — add the domain and submit `sitemap.xml`.
3. **Replace placeholder copy** with real testimonials and any specific phone number/email.
4. **Replace CSS art with photos** as the brand grows — drop them in flat (e.g. `hero-bouquet.jpg`) and swap the CSS class for an `<img>` tag.
5. **Add a Google Reviews badge** once the GBP listing has a few reviews.

## Brand Colors

| Token         | Hex       | Use                          |
|---------------|-----------|------------------------------|
| Cream         | `#faf3eb` | Body background              |
| Blush         | `#f5d6dc` | Accents, soft fills          |
| Rose          | `#c66988` | Italic display text          |
| Wine          | `#5c2535` | Buttons, dark sections       |
| Gold          | `#c39444` | Highlights, kickers          |
| Ink           | `#2a1a1f` | Body text                    |

## Fonts

- **Playfair Display** — display headings, italics
- **Cormorant Garamond** — body prose
- **Outfit** — UI / nav / labels

All loaded from Google Fonts with `preconnect` for fast initial paint.
