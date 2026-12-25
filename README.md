# Zain Boutique Static Multi-Page Website

**Production Domain:** `https://zainboutique.com`  
**Primary Market:** Kerala, India (serving clients across India and internationally)

---

## 1. Project Overview

Zain Boutique is a production-ready, static multi-page digital marketing agency website built with semantic HTML5, modern CSS3, Vanilla ES6+ JavaScript, Bootstrap 5, and Bootstrap Icons. Each core and service page is a standalone HTML document with unique content, SEO metadata, canonical URLs, and Schema.org structured data.

## 2. Technology Stack

- **Markup:** HTML5 (semantic landmarks, ARIA attributes, JSON-LD structured data)
- **Styling:** CSS3 (`assets/css/style.css`) + Bootstrap `5.3.9` CSS
- **Scripting:** Vanilla ES6+ JavaScript (`assets/js/main.js`, `assets/js/form-validation.js`) + Bootstrap `5.3.9` Bundle JS (includes Popper)
- **Icons:** Bootstrap Icons `1.13.2` (sole icon library)
- **Typography:** Google Fonts (`Plus Jakarta Sans` and `Inter` with `display=swap`)
- **Frameworks Prohibited & Excluded:** Zero React, Angular, Vue, Next.js, Nuxt, Svelte, jQuery, or build bundlers.

## 3. Folder Structure

```text
zainboutique/
├── index.html
├── about.html
├── services.html
├── contact.html
├── privacy-policy.html
├── terms-and-conditions.html
├── 404.html
├── services/
│   ├── brand-digital-presence.html
│   ├── social-media-marketing.html
│   ├── seo-organic-growth.html
│   ├── performance-marketing.html
│   └── sales-customer-retention.html
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   ├── main.js
│   │   └── form-validation.js
│   └── images/
│       ├── favicon.ico
│       ├── favicon.svg
│       ├── apple-touch-icon.png
│       ├── manifest.webmanifest
│       ├── og-zainboutique.png
│       └── *.webp (600w and 1200w responsive variants)
├── robots.txt
├── sitemap.xml
├── .htaccess
├── _headers
├── _redirects
└── README.md
```

**Strict File Count Compliance:** Exactly **1** custom CSS file (`assets/css/style.css`) and **2** custom JavaScript files (`assets/js/main.js` and `assets/js/form-validation.js`).

## 4. Local Preview Instructions

Because the site uses root-relative clean URLs (`/about`, `/services/seo-organic-growth`, etc.) and root-relative asset paths (`/assets/...`), preview it over HTTP rather than `file://`.

- **Cloudflare Pages / Netlify CLI:** `npx wrangler pages dev .` or `netlify dev` (automatically supports clean URLs, `_headers`, `_redirects`, and `404.html`).
- **Apache / Laragon / XAMPP:** Point the virtual host document root to `zainboutique/` with `mod_rewrite` and `mod_headers` enabled.
- **VS Code Live Server / Static Server:** Ensure clean URL resolution (`try_files $uri $uri.html $uri/ =404;` on Nginx).

## 5. Static Hosting Requirements

- HTTPS with valid TLS certificate
- HTTP-to-HTTPS and `www.zainboutique.com` → `zainboutique.com` 301 redirects
- Clean URL resolution (`/page` → `/page.html`) and `.html` → clean URL canonicalization
- Custom HTTP `404` status serving `/404.html`
- Custom HTTP response header support (CSP, HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy)
- Gzip or Brotli compression

## 6. Deployment Instructions

- **Apache:** Upload all files to `public_html/`. `.htaccess` handles redirects, clean URLs, 404, caching, compression, and security headers.
- **Cloudflare Pages / Netlify:** Deploy the `zainboutique/` directory directly. Clean URLs and `404.html` work natively; `_headers` and `_redirects` configure headers and canonical domain redirects.
- **Nginx:** Add `error_page 404 /404.html;`, `try_files $uri $uri.html $uri/ =404;`, HTTPS/non-www server block redirects, and the same security headers listed in Section 15.

## 7. Bootstrap & CDNJS Dependencies

All external libraries are pinned to exact versions on `https://cdnjs.cloudflare.com` with verified SHA-512 Subresource Integrity (SRI) and `crossorigin="anonymous"`:

- Bootstrap CSS `5.3.9`: `https://cdnjs.cloudflare.com/ajax/libs/bootstrap/5.3.9/css/bootstrap.min.css`
- Bootstrap Bundle JS `5.3.9`: `https://cdnjs.cloudflare.com/ajax/libs/bootstrap/5.3.9/js/bootstrap.bundle.min.js`
- Bootstrap Icons CSS `1.13.2`: `https://cdnjs.cloudflare.com/ajax/libs/bootstrap-icons/1.13.2/font/bootstrap-icons.min.css`

## 8. Contact Form Configuration

`contact.html` uses `assets/js/form-validation.js` for client-side validation (`fullName`, `businessEmail`, `mobileNumber` with Indian 10-digit/+91 rules, optional `businessName`, required `serviceInterested`, `message` 10–1000 chars), honeypot (`websiteUrl`), minimum submission time, and duplicate-submit protection.

To connect live form delivery:
1. Set `data-form-endpoint="https://your-endpoint.example/submit"` on `#contactForm` in `contact.html`.
2. Add your endpoint origin to `connect-src` in your Content Security Policy header.

Currently `data-form-endpoint=""` is empty, so the form honestly informs users that automated delivery is not yet connected and directs them to `hello@zainboutique.com` or WhatsApp.

## 9. Backend Requirements

A static website cannot securely store secrets or send emails directly. Configure a server-side endpoint (e.g., Cloudflare Worker, Netlify Function, Formspree, or custom API) that:
- Accepts HTTPS `POST` JSON payloads from `https://zainboutique.com`
- Validates and sanitizes all fields server-side
- Rejects non-empty honeypot submissions
- Enforces IP/session rate limiting and CSRF/origin verification
- Verifies Turnstile tokens server-side before emailing or storing leads

## 10. CAPTCHA / Cloudflare Turnstile Configuration

1. Create a Turnstile widget in Cloudflare for `zainboutique.com` and obtain the **public sitekey** (keep the secret key strictly on your backend).
2. Set `data-turnstile-sitekey="YOUR_PUBLIC_SITEKEY"` on `#contactForm` in `contact.html`.
3. Include the Turnstile script (`https://challenges.cloudflare.com/turnstile/v0/api.js`) with `defer` and render `<div class="cf-turnstile" data-sitekey="..."></div>` inside `#contactForm`.
4. Allow `https://challenges.cloudflare.com` in `script-src` and `frame-src` of your CSP.

## 11. Content & Image Updates

- WebP images are stored locally in `assets/images/` in `600w` and `1200w` variants sourced from Unsplash (free commercial use under the Unsplash License).
- Update `srcset`, `sizes`, `width`, `height`, and descriptive `alt` text when replacing images.
- Keep hero images without `loading="lazy"`, and keep below-the-fold images lazy-loaded where used.

## 12. SEO Configuration

- Every indexable page includes unique `<title>`, `<meta name="description">`, `<link rel="canonical">`, Open Graph tags, Twitter Card tags, and Schema.org JSON-LD (`Organization`, `WebSite`, `Service`, `BreadcrumbList`).
- `404.html` includes `<meta name="robots" content="noindex, nofollow">`.

## 13. Domain Configuration

- Canonical production domain is `https://zainboutique.com` (non-www, HTTPS).
- Zero `zainboutique.in` or `localhost` references exist in production HTML, `sitemap.xml`, or `robots.txt`.

## 14. Sitemap & Robots Configuration

- `robots.txt` allows crawling of all public assets/pages and points to `https://zainboutique.com/sitemap.xml`.
- `sitemap.xml` lists all 11 indexable canonical URLs (excluding `404.html`).

## 15. Security Headers

Configured in `.htaccess` and `_headers`:
- `Strict-Transport-Security: max-age=31536000; includeSubDomains`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()`
- `Content-Security-Policy` restricting `default-src`, `script-src`, `style-src`, `font-src`, `img-src`, `connect-src`, `form-action`, and `frame-ancestors 'none'`.

## 16. External Services

- **CDNJS (`cdnjs.cloudflare.com`):** Bootstrap 5.3.9 and Bootstrap Icons 1.13.2
- **Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`):** `Plus Jakarta Sans` and `Inter`
- **WhatsApp (`wa.me`):** Click-to-chat destination (`918078076812`)

## 17. Owner Configuration Requirements

Before going live, the site owner should confirm/configure:
1. Official SVG/PNG logo if replacing the current `Zain Boutique` monogram mark
2. Genuine social profile URLs (if any should be added to footer & Organization `sameAs`)
3. Physical office address (if publication is desired)
4. Exact service deliverables per tier/package
5. Genuine case studies/testimonials (only when verified)
6. Live contact form backend endpoint & Cloudflare Turnstile keys
7. Google Analytics 4 / Google Search Console verification (and update CSP + Privacy Policy if added)
8. Legal counsel review of `privacy-policy.html` and `terms-and-conditions.html` sections marked `[Requires Owner / Legal Review]`

## 18. Outstanding Launch Requirements

- Connect `data-form-endpoint` and Turnstile on `contact.html`
- Deploy to production HTTPS host and verify live HTTP security headers (`securityheaders.com`)
- Submit `https://zainboutique.com/sitemap.xml` in Google Search Console
- Run production Lighthouse audit on deployed `https://zainboutique.com` URLs
