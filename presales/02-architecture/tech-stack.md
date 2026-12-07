# Tech stack — DRAFT

Step 03 of `/architecture`. Stack chosen by the tech lead during discovery (`00-inputs/notes/2026-12-05-discovery-decisions.md`) and pinned in `CLAUDE.md`. Recorded here with the candidates that were compared.

## Candidates scored against the NFRs (1 = poor, 5 = best)

| Criterion (NFR) | **A. Next.js + Strapi v5 (chosen)** | B. Next.js + Payload 3 | C. Angular 21 SSR + .NET 10 (customer doc) |
|---|---|---|---|
| SEO / SSR (NFR-6) | 5 | 5 | 4 |
| Admin delivered off the shelf (FR-28–44) | 4: CMS admin, RBAC, i18n, draft/publish | 4 | 1: all 12 screens hand-built |
| Lead CRM fit (FR-31–35) | 3: custom hooks, export, dashboard widget | 3 | 4: built exactly to spec |
| Trilingual content (NFR-8) | 5: i18n plugin | 5 | 3: hand-built |
| Security surface to own (NFR-4) | 4: auth/RBAC from the CMS | 4 | 2: Identity/JWT/authZ hand-wired |
| Maintainability, longevity, hiring (NFR-9) | 5: most-used OSS headless CMS, MIT, ~10 yrs | 3: younger, Figma-owned | 4 |
| Team fit: 1 part-time tech lead, AI-assisted | 5: one language (TS) | 5 | 2: two languages, two codebases |
| Run cost (one small VPS) | 5 | 5 | 4 |
| Pixel-match to the admin mockups | 2 | 3 | 5 |
| **Total** | **38** | **37** | **29** |

## Chosen stack (A), per layer

| Layer | Choice | Why |
|---|---|---|
| Public web | Next.js (App Router, RSC, ISR) + next-intl | SSR/SEO, locale routing, largest ecosystem |
| UI | Tailwind CSS + shadcn/ui | Owned components, fast match to the public mockups |
| Forms | react-hook-form + Zod | Validation rules from D p.7. One schema shared by client and server |
| CMS / admin / CRM | Strapi v5 Community (TypeScript) | Admin, RBAC, i18n, draft/publish, media out of the box. MIT |
| Database | PostgreSQL | Relational content + leads |
| Media | Strapi upload → Cloudflare R2 (S3 provider), responsive formats | Matches D p.27, zero egress |
| Email | Brevo SMTP via Strapi email provider | EU provider, free tier fits the volume |
| Anti-spam | Cloudflare Turnstile + Strapi/Next rate limits | Public forms (NFR-4) |
| Hosting | 1 EU VPS, docker compose (web, cms, db), Cloudflare in front (DNS/CDN/TLS) | Lowest run cost, data stays in the EU (NFR-5) |
| Observability | Sentry (free tier) + uptime monitor | NFR-11 |
| Testing | Playwright e2e on the D p.26 checklist, Vitest for logic | NFR-9 |

## Cross-cutting cautions
- Pin Strapi and Next.js versions. Major upgrades (Strapi v4→v5 was painful) are out of scope.
- Keep business logic (lead code, emails, export) in Strapi services, not inline in lifecycle hooks.
- Strapi Community has no content history, preview or audit log (paid tiers). Accepted for phase 1.
- Column pinning in the lead list is not native. Descoped pending Q-4.
