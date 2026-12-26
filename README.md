# Extreme-Machine
# Extreme Machine — Official Website (`cottonwicksmachine.in`)

Official static showcase website for **Extreme Machine**, a direct manufacturer and Pan-India supplier of Automatic, Semi-Automatic, Round Cotton Wick (*Diya Batti*), and Cotton Cutter Machines based in Patna City, Bihar, India.

Built as a lightweight, zero-framework HTML/CSS/JavaScript website deployed on **Cloudflare Pages** with GitHub continuous deployment, structured local/national SEO, AI crawler readiness (`llms.txt`, `robots.txt`), and inquiry-led lead generation (no public prices displayed).

> **Live Website:** [https://cottonwicksmachine.in](https://cottonwicksmachine.in)  
> **Primary Market:** Patna, Bihar & Pan-India  
> **Sales / Inquiry Model:** Direct Factory Call & WhatsApp (no public pricing on site)

---

## Table of Contents

1. [Company & Compliance Profile](#company--compliance-profile)
2. [Product Catalog & Routes](#product-catalog--routes)
3. [Repository Architecture](#repository-architecture)
4. [Technology Stack & Infrastructure](#technology-stack--infrastructure)
5. [Deployment & Request Flow](#deployment--request-flow)
6. [SEO, Schema & AI Discoverability](#seo-schema--ai-discoverability)
7. [HTTP Headers & Caching Policy](#http-headers--caching-policy)
8. [Content & Compliance Guidelines](#content--compliance-guidelines)
9. [Local Development & Git Workflow](#local-development--git-workflow)
10. [Post-Deploy Verification Checklist](#post-deploy-verification-checklist)
11. [Maintenance Roadmap](#maintenance-roadmap)
12. [Ownership & License](#ownership--license)

---

## Company & Compliance Profile

| Field | Details |
| :--- | :--- |
| **Brand Name** | Extreme Machine |
| **CEO / Founder** | Mr. Dhiraj Kumar |
| **Factory Address** | Bahari Begampur Sidhe Bazar, Begampur, Near Chocolate Factory, Patna City, Patna, Bihar 800009, India |
| **Phone / WhatsApp** | `+91 9905064364` |
| **Official Email** | `extrememachinepatna@gmail.com` |
| **Website** | `https://cottonwicksmachine.in` |
| **GSTIN** | `10AKAPJ0623J2ZV` |
| **MSME / Udyam Reg. No.** | `UDYAM-BR-26-0259556` |
| **Service Area** | Patna, Bihar & Pan-India |

> **Compliance Notice (Updated December 2026):** All legacy `ISO 9001:2015` claims and certificate numbers have been intentionally removed from the site metadata, schema, headers, footers, product specs, and support files. Trust signals are standardized on verified government registrations (**GST** & **MSME / Udyam**), **Direct Factory Support**, and **Pan-India Delivery**.

---

## Product Catalog & Routes

The site uses clean, folder-based static routing so every product resolves cleanly with a trailing slash (without exposing `.html` in the URL).

| Route | Product Name | Key Verified Highlights | Target Use Case |
| :--- | :--- | :--- | :--- |
| `/` | **Homepage** | Brand overview, product showcase, trust badges, factory details, `LocalBusiness` JSON-LD | Brand, local (Patna/Bihar) & Pan-India discovery |
| `/fully-automatic-long-wick/` | **Fully Automatic Long Cotton Wick Machine** | 2-in-1 Making & Sealing (inbuilt sealer), `110W–125W`, high-speed automated long wick (*Lambi Batti*) | Commercial-scale production |
| `/semi-automatic-long-wick/` | **Semi-Automatic Long Cotton Wick Machine** | `60W` induction motor, `30kg` solid steel body, inbuilt pouch sealer, 1-year warranty | Small businesses & home startups |
| `/cotton-cutter-machine/` | **Automatic Cotton Cutter Machine** | Standard & Lot Production PLC models, `24W` low power draw, precision cutting | Cotton cutting & prep workflows |
| `/round-cotton-wick/` | **Semi-Automatic Round Cotton Wick Machine with Feeder** | *Gol / Phool Diya Batti*, automatic feeder, `24W` low power, `7kg` portable build, 1-year free warranty, protective carton box packing | Startups & domestic/commercial round wick units |

---

## Repository Architecture

```text
/
├── index.html                        # Root landing page (SEO meta, JSON-LD, header/footer)
├── fully-automatic-long-wick/
│   └── index.html                    # Product page: Fully Automatic Long Wick Machine
├── semi-automatic-long-wick/
│   └── index.html                    # Product page: Semi-Automatic Long Wick Machine
├── cotton-cutter-machine/
│   └── index.html                    # Product page: Automatic Cotton Cutter Machine
├── round-cotton-wick/
│   └── index.html                    # Product page: Round Cotton Wick Machine with Feeder
├── images/
│   ├── logo.png                      # Brand logo used in header and schema
│   └── ...                           # Product photos and visual assets
├── style.css                         # Core stylesheet (verify exact filename/path if changed)
├── script.js                         # Client-side interactions (verify exact filename/path if changed)
├── robots.txt                        # Search engine & AI crawler permissions + sitemap link
├── sitemap.xml                       # Canonical XML sitemap (5 indexed URLs + lastmod)
├── llms.txt                          # Structured Markdown company summary for AI systems
├── _headers                          # Cloudflare Pages HTTP security & caching rules
└── README.md                         # Project documentation & operational guide
```

---

## Technology Stack & Infrastructure

| Layer | Technology / Service | Role |
| :--- | :--- | :--- |
| **Markup & Styling** | Static HTML5, CSS3, Vanilla JS | Fast, dependency-free pages with zero build step |
| **Version Control** | Git & GitHub | Source tracking, change history, and deploy trigger |
| **Hosting & Edge CDN** | Cloudflare Pages | Global edge hosting, SSL/TLS, and auto-deploy from GitHub |
| **Domain Registrar** | GoDaddy | Domain ownership (`cottonwicksmachine.in`) |
| **DNS & Redirects** | Cloudflare DNS & Rules | Nameservers managed via Cloudflare; `www` → root `301` redirect |
| **Video Embeds** | `youtube-nocookie.com` | Privacy-enhanced product demo videos |
| **Search & Diagnostics** | Google Search Console, PageSpeed Insights | Indexing verification, sitemap status, and Core Web Vitals tracking |

---

## Deployment & Request Flow

```text
[ Local Editing in VS Code ]
             │
             ▼
    [ GitHub Repository ]
             │ (Auto-Deploy on git push)
             ▼
   [ Cloudflare Pages Build ]
   (Static files + _headers applied)
             │
             ▼
[ GoDaddy Domain -> Cloudflare DNS ]
   (www.cottonwicksmachine.in ──301──► cottonwicksmachine.in)
             │
             ▼
 [ [https://cottonwicksmachine.in](https://cottonwicksmachine.in) ]
```

* **Zero build command required:** Files are served directly as static assets.
* **Canonical URL Enforcement:** Always reference `https://cottonwicksmachine.in/...` (HTTPS, non-`www`, trailing slash on folder routes).

---

## SEO, Schema & AI Discoverability

### 1. On-Page Metadata Standards
* **Homepage `<title>`:** Optimized for early keyword + geo visibility within search snippet truncation limits:
  ```html
  <title>Cotton Wick Machine Manufacturer, Patna, Bihar &amp; India | Extreme Machine</title>
  ```
* **`<meta name="description">`:** Kept within ~155–160 visible characters (using HTML entities like `&amp;` where applicable), front-loading machine names, core specs, `Patna, Bihar`, `GST & MSME registered`, `Pan-India delivery`, and inquiry intent (`Specs & price.` / `Get price.`).
* **Open Graph (`og:title`, `og:description`):** Mirrors brand, location, registrations, and Pan-India delivery for clean WhatsApp, Facebook, and LinkedIn link previews.
* **Existing Geo & Technical Tags:** Preserves `canonical`, `hreflang`, `geo.region`, `og:type`, `og:image`, and `og:url` tags across pages.

### 2. Structured Data (`LocalBusiness` JSON-LD)
The homepage includes a `LocalBusiness` schema block containing verified brand details (`name`, `image`, `telephone`, `email`, `address`, `founder`, and `taxID`). The deprecated `"award"` field has been replaced with:

```json
"areaServed": ["Patna", "Bihar", "India"]
```

*(Note: Keep valid JSON formatting—ensure the `"taxID"` line retains its trailing comma `,` and the last property before `}` does not have a trailing comma.)*

### 3. Crawler & AI Support Files
* **`robots.txt`:** Explicitly allows `*`, `GPTBot`, `Google-Extended`, and `PerplexityBot` with `Allow: /`, and links to `https://cottonwicksmachine.in/sitemap.xml`. Avoid adding non-standard directives or `Crawl-delay`.
  * *Important RFC note:* If any `Disallow:` rule is ever added under `User-agent: *`, duplicate it under each explicitly listed bot block because named groups do not inherit `*` rules.
* **`sitemap.xml`:** Lists all 5 canonical URLs (non-`www`, trailing `/`) with `<lastmod>YYYY-MM-DD</lastmod>` dates. Legacy `<priority>` and `<changefreq>` tags have been removed because modern search engines generally ignore them.
  * *Maintenance rule:* Only update `<lastmod>` on URLs whose content actually changed.
* **`llms.txt`:** Plain Markdown summary listing company profile, official contact details, registrations, and product URLs so compatible AI systems can parse accurate, current business facts without HTML clutter.

---

## HTTP Headers & Caching Policy

Configured in `_headers` for Cloudflare Pages (must remain named `_headers` with no file extension):

| Path Pattern | Applied Headers | Rationale |
| :--- | :--- | :--- |
| `/*` | `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Frame-Options: SAMEORIGIN` | Basic security without breaking `youtube-nocookie.com` embeds |
| `/`, `/*.html`, all 4 product routes | `Cache-Control: public, max-age=0, must-revalidate` | Ensures updates propagate quickly while preserving bfcache behavior |
| `/images/*` | `Cache-Control: public, max-age=604800` | 7-day caching; avoids `immutable` so compressed image replacements refresh cleanly |
| `/*.css`, `/*.js` | `Cache-Control: public, max-age=86400` | 1-day caching for repeat visitors (use `Ctrl + F5` locally to preview changes immediately) |

* **Intentionally omitted:** Overly strict `Content-Security-Policy (CSP)` rules are avoided unless thoroughly tested, as they can block embedded YouTube videos, fonts, or scripts. `Cache-Control` is intentionally excluded from `/*` to prevent conflicting header rules.

---

## Content & Compliance Guidelines

Maintain consistency across the website and all external business listings (Google Business Profile, IndiaMART, TradeIndia, YouTube, Instagram, WhatsApp Business, and brochures):

1. **No ISO Claims:** Do not reintroduce `ISO 9001:2015` badges, text, or certificate numbers unless a verified active certification is renewed and maintained.
2. **No Public Prices:** Never display exact machine prices in HTML, meta tags, `llms.txt`, or JSON-LD. Use call-to-action phrasing such as *Get price* or *Contact for factory price*.
3. **Standardized UI Trust Signals:**
   * **Header tagline:** `Patna Factory • All-India Delivery` *(fallback on narrow screens if wrapping occurs: `Patna Factory • Pan-India`)*
   * **Footer trust badges:** `Pan-India Delivery & Support`, `GST: 10AKAPJ0623J2ZV`, `UAM: UDYAM-BR-26-0259556`
   * **Product page status pill (blue):** `GST & MSME Registered`
   * **Round Cotton Wick packing cell:** `Protective Carton Box Packing • Pan-India Safe Delivery`
4. **NAP Consistency:** Keep **Name** (`Extreme Machine`), **Address**, **Phone** (`+91 9905064364`), **Email**, **GSTIN**, and **Udyam** identical everywhere.
5. **Security Hygiene:** Never commit passwords, API keys, DNS tokens, or private registrar/account credentials to this repository.

---

## Local Development & Git Workflow

### Safe Editing in VS Code
* **Find across project:** `Ctrl + Shift + F` (useful for auditing text or links across all pages at once).
* **Find & replace exact HTML tags:** `Ctrl + Shift + H` (match full HTML tags like `<span class="status-pill pill-blue">...</span>` rather than bare words to prevent accidental edits in plain-text files).
* **Save all modified files:** Press `Ctrl + K`, release, then press `S`.
* **Local preview:** Prefer a local HTTP server (e.g., VS Code Live Server extension) over double-clicking HTML files so root-relative paths (`/images/...`) behave closely to production.

### Standard Deployment Commands

```bash
# 1. Inspect modified files before staging
git status

# 2. Stage all reviewed changes
git add .

# 3. Commit with a clear, descriptive message
git commit -m "Update site metadata, headers, sitemap, and remove deprecated ISO claims"

# 4. Push to GitHub (triggers Cloudflare Pages deployment)
git push
```

---

## Post-Deploy Verification Checklist

After pushing updates to GitHub and allowing Cloudflare Pages to finish deploying:

- [ ] Confirm `https://cottonwicksmachine.in/` loads cleanly on desktop and mobile.
- [ ] Confirm `https://www.cottonwicksmachine.in/` redirects (`301`) to `https://cottonwicksmachine.in/`.
- [ ] Verify all 4 product routes load without layout issues, broken images, or broken `youtube-nocookie.com` embeds.
- [ ] Inspect raw endpoints in browser:
  - `https://cottonwicksmachine.in/robots.txt`
  - `https://cottonwicksmachine.in/sitemap.xml`
  - `https://cottonwicksmachine.in/llms.txt`
- [ ] Confirm Cloudflare dashboard settings are not inadvertently blocking major search or AI crawlers.
- [ ] In **Google Search Console → Sitemaps**, verify `https://cottonwicksmachine.in/sitemap.xml` shows **Success** and **5 discovered pages**.
- [ ] Test key pages in **Google PageSpeed Insights** (mobile & desktop).

---

## Maintenance Roadmap

* **Image Optimization:** Compress heavy assets in `/images/` (or convert to WebP while updating matching `<img src>` tags) to improve mobile PageSpeed scores; consider raising `/images/*` cache `max-age` to `2592000` (30 days) once asset filenames and sizes are finalized.
* **AI Context Enhancement:** Keep `llms.txt` enriched with full address, official email, per-machine specifications, target customer use cases, and the inquiry-only pricing note.
* **External Listing Sync:** Periodically audit Google Business Profile, YouTube descriptions, WhatsApp Business, directories, and PDF brochures so they match the site's current registrations and product list.
* **Product Schema Check:** Optionally review product pages for `Product` JSON-LD (without `price` offers, unless quoting publicly) if expanding rich-result clarity.

---

## Ownership & License

© 2026 **Extreme Machine**, Patna City, Bihar, India. All rights reserved.  
All website copy, product specifications, media, and brand assets belong to Extreme Machine and may not be redistributed or reused without permission.