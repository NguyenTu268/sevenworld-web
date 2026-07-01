# Seven World

🌐 **Live site:** [sevenworld.net](https://sevenworld.net)

Corporate website for **Seven Company Ltd.** — an affiliate marketing & performance advertising company based in Đà Nẵng, Vietnam. Seven World runs the **ReviewKing** and **TsunamiHub** media networks and manages $10M+ in ad spend for brands across Southeast Asia.

> "The final destination is Freedom."

## About

Seven World presents the company's services, positioning, and contact information across a set of static pages:

- **Home** — brand introduction and overview
- **About** — company background
- **Services** — affiliate marketing, performance ads, owned media channels
- **Why Us** — value proposition
- **Contact** — contact details and inquiry channels
- **Privacy Policy / Terms of Service** — legal pages

## Tech Stack

Static, no-build website:

- Plain **HTML** pages with shared **partials** (`partials.js`) for header/footer
- **`site.config.js`** — single source of truth for branding, navigation, contact info, and social links (edit once, updates the whole site)
- **`styles.css`** / **`theme.css`** — styling
- **`main.js`** — site interactivity
- **`i18n.js`** / **`translations.js`** — multi-language support
- **`serve.py`** — local dev server with clean-URL support (mirrors production `.htaccess` behavior: `/about` instead of `/about.html`)

## Local Development

```bash
python serve.py        # defaults to http://localhost:8765
python serve.py 3000    # or specify a custom port
```

The dev server resolves extensionless URLs (`/about` → `about.html`) and redirects explicit `.html` URLs to their clean form, matching how the production server behaves.

## Deployment

Hosted on a CyberPanel/LiteSpeed server. Clean URLs are handled via a root `.htaccess` file; internal links intentionally reference the extensionless paths for consistency between local and production environments.

## Contact

- Email: contact@sevenworld.net
- Phone: +84 96 1583 777
- Address: 145 Le Van Duyet, Nai Hien Dong Ward, Son Tra District, Da Nang City, Vietnam

---

© Seven Company Ltd. All rights reserved.
