# Addendum — tech-how (feeds architecture)

Implementation detail kept out of `requirements.md`.

## From the customer design doc (D p.27)
- Named stack: Angular 21 (SSR) + .NET 8 Web API, Angular Material for admin, AG Grid for the lead table, ASP.NET Identity + JWT/refresh token.
- Media: resize + WebP on upload; storage Amazon S3 or Cloudflare R2.
- SSR public pages, auto sitemap.xml, Open Graph per tour, JSON-LD.
- Content migration from Wix Studio.

## From the tech lead's discovery (N1)
- Recommended stack: Next.js (App Router, next-intl, Tailwind, shadcn/ui) + Strapi v5 Community (MIT) + PostgreSQL + Cloudflare R2 + Brevo SMTP + Cloudflare Turnstile; one EU VPS with docker compose behind Cloudflare.
- Comparison option to estimate: Angular 21 SSR + .NET 10 (.NET 8 is out of support since 10 Nov 2026).
- Strapi mapping notes:
  - i18n plugin for VI/EN/FR.
  - Draft & Publish for tours, articles and partners.
  - Lead code `TV-NNN` from a Postgres sequence. Emails sent from a lifecycle hook to Strapi's email provider (Brevo).
  - Care history stored as an `inquiry_notes` collection.
  - Excel export via a plugin or a small custom endpoint.
  - Dashboard built as an admin homepage widget or plugin.
  - Column pinning is not native to the Strapi list view.
- Content model: tours (+ itinerary_days component, hotels component, gallery media), tour_lines (6), destinations, services (+ vehicle_rates), partners, articles (+ topics), inquiries (+ inquiry_notes), contact_messages, redirects.
