# Discovery decisions — 2026-12-05

Source: working session between the freelance tech lead and Claude while preparing this deal.
These are the tech lead's decisions. The customer has not yet confirmed them.

## Stack (decided by the tech lead)
- Public site: Next.js (App Router) + next-intl + Tailwind CSS + shadcn/ui, SSR/ISR.
- CMS + admin + small CRM: **Strapi v5 Community (MIT)**, self-hosted, separate codebase.
- DB: PostgreSQL. Images: Cloudflare R2 (S3 API) with resize/WebP. Email: Brevo (SMTP, EU).
- Anti-spam on public forms: Cloudflare Turnstile + rate limiting.
- Hosting: one EU VPS running docker compose (Next.js + Strapi + Postgres), behind Cloudflare.
- Rejected alternatives and why:
  - Angular 21 + .NET 8 (customer design doc p.27): about 2x the build effort, since all 12 admin
    screens, auth and the API are hand-built. .NET 8 support ended 10 Nov 2026. Kept as a
    **comparison option** in the estimate.
  - Payload CMS: MIT and works well, but younger. The tech lead prefers the most widely used,
    long-lived CMS.
  - Directus: v12 licence (MSCL) is free only under 50 staff and under $5M revenue, and it needs
    a license key. Rejected for licence risk.
  - Custom-built CMS: too much security review for a side project.
- Industry check (HTML signature scan of ~24 travel sites): Next.js dominates the frontend. The
  closest peer, Les Maisons du Voyage (FR, tailor-made), runs Nuxt + Strapi.

## Scope
- All 23 screens in the design doc (11 customer-facing, 12 admin) plus the acceptance checklist on p.26.
- **Trilingual UI and content: Vietnamese, English, French** (new requirement, not in the design doc).
  - Locale-prefixed URLs (/vi, /en, /fr), translated slugs, hreflang, per-locale sitemap.
  - Default locale vi. Content missing a translation is hidden in that locale.
  - Confirmation email sent in the customer's locale.
  - Machine-translation helper: later phase.
- Prices stored in one currency (EUR assumed; mockup shows VND as illustrative). Needs customer confirmation.
- Content migration: 20 tours/articles from Wix (design doc p.27). 301 redirects from old Wix URLs.
- Out of scope (per design doc p.27): online payment, passenger manifest, rooming list, live group operations.
- Strapi gaps accepted: no column pinning in the leads table, CSV/xlsx export via plugin or a small
  endpoint, admin UI is Strapi's own (acceptance is by function, not pixel-match to admin mockups).

## Team / commercial
- Freelance engagement: **a single role, Tech Lead** (the freelancer does architecture, build, QA, PM).
- Heavy AI-agent assistance for coding. Side project, part-time capacity.
- Day rate: not yet given (placeholder).
- Contingency: 20%.
- Prototype phase skipped: the design doc already has full mockups.
