# Mcquendie Portfolio SPA

A modern portfolio single-page application built with React and Vite for Mcquendie Obodos.

## What this project includes

- Full single-page portfolio layout with sections for:
  - Hero
  - About
  - Services
  - Work / Projects
  - Tech stack
  - Contact
  - Privacy Policy
- Responsive navigation
  - desktop nav links
  - mobile hamburger menu
  - footer navigation
- Smooth anchor scrolling for section links
- Visible `Privacy` section linked from nav, mobile menu, and footer
- Tech carousel implemented with `embla-carousel-react`
- Resume download button wired to a local PDF asset
- SEO and social metadata in `index.html`
- Security-focused meta headers and CSP settings
- Google site verification support via meta tag and public asset

## Key project files

- `src/App.jsx` — main React component tree, sections, mobile nav, and privacy policy
- `src/App.css` — app-specific styling, responsive layout, mobile menu, carousel, and privacy styles
- `src/index.css` — base CSS, font import, theme variables, and global utilities
- `vite.config.js` — Vite React plugin configuration
- `package.json` — React + Vite dependencies and scripts
- `vercel.json` — Vercel deployment target for the nested app
- `public/google85c92a4cdf0a7fd1.html` — Google Search Console verification file

## Dependencies

- `react` / `react-dom`
- `@vitejs/plugin-react`
- `embla-carousel`
- `embla-carousel-react`
- `react-icons`
- `@vercel/analytics`

## Development

From the `mcquendie` app folder:

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
```

## Deployment

This project is configured for Vercel with `vercel.json` targeting the nested `mcquendie` app directory and outputting to `mcquendie/dist`.

## Notes

- The site uses a dedicated `#privacy` section and visible privacy links for transparency.
- The Google verification file is served from `public/` so it can be validated by Search Console.
- Mobile menu transparency was improved so nav text remains readable.
- The `@import` rule for Google Fonts is placed at the top of `src/index.css` to satisfy CSS ordering requirements.

## Domain, Hosting & Email Setup (Dec 2026)

### Domain
- Registered **mcquendie.com** on Namecheap (1 year, free WHOIS privacy, auto-renew on).
- Registrant email verified to prevent suspension.
- Renewal is about $15.98/yr, so fund the payment card before the renewal date.

### Hosting
- Site is hosted on **Vercel**.
- `www.mcquendie.com` is the primary domain; `mcquendie.com` redirects to it (308).
- `mcquendie.vercel.app` is kept as a backup and redirects to the main domain.
- SSL is issued automatically by Vercel.

### DNS (managed on Cloudflare, free plan)
- Nameservers moved from Namecheap BasicDNS to Cloudflare.
- Records (proxy set to **DNS only** so Vercel can verify and issue SSL):
  - `A` @ → Vercel IP
  - `CNAME` www → Vercel DNS target
  - `MX` ×3 → Cloudflare Email Routing
  - `TXT` DKIM, SPF, and DMARC (`v=DMARC1; p=none;`)
- Old Namecheap parking and email-forwarding records were removed to avoid conflicts.

### Email
- `hello@mcquendie.com` receives mail through **Cloudflare Email Routing**, forwarded to Gmail (free).
- Replies are sent from the same address using Gmail "Send mail as" (smtp.gmail.com, port 587, Google app password).
- Only one SPF record exists: `v=spf1 include:_spf.mx.cloudflare.net include:_spf.google.com ~all`.
- mail-tester score: 5.7/10. Mail sent through Gmail is not signed with the domain's own DKIM, so DMARC alignment fails. This is fine for replies and warm conversations.
- Planned upgrade: a paid mailbox (for example Zoho Mail Lite) that signs with mcquendie.com before any cold email outreach.

### SEO
- Canonical domain changed to `https://www.mcquendie.com`.
- Updated canonical tag, Open Graph and Twitter tags, JSON-LD, sitemap.xml, and robots.txt to the new domain.
- Next: add the Domain property in Google Search Console and submit the sitemap.

### Outreach notes
- Cold email stays low-volume, plain-text, and personalized, with a 2 to 3 week warm-up first.
- LinkedIn, Upwork, Contra, and communities are the main channels until email authentication is upgraded.