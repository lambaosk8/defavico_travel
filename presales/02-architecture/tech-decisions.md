# Tech decisions — DRAFT (lightweight decision records)

| ID | Decision | Driving requirement | Rationale | Alternatives | Risk |
|---|---|---|---|---|---|
| TD-1 | Headless CMS **Strapi v5 Community** for admin + content + lead CRM | FR-28–44, NFR-9, team of one | Admin, RBAC, i18n, media and draft/publish come for free. MIT. Most widely used OSS headless CMS. | Payload 3 (younger), Directus (MSCL licence: conditional free use + licence key), custom admin (largest security surface), Angular+.NET per the customer doc (~2× effort) | **Medium**: customer acceptance of a non-pixel-matched admin (Q-4) |
| TD-2 | **Next.js App Router** public site with ISR + on-publish revalidation | NFR-2, NFR-6, FR-49 | SSR SEO, CDN-friendly, dominant in travel-industry scan (A&K, Kuoni, G Adventures, Trafalgar) | Angular SSR, Nuxt, Astro | Low |
| TD-3 | Admin preview = Strapi preview link to a Next.js draft route | FR-37, FR-44 (card / search previews) | Avoids building preview widgets inside the CMS | Custom preview panels in admin | **Medium**: verify that Strapi Community preview covers it, else a plain "open draft" link |
| TD-4 | Lead code via a **PostgreSQL sequence** (`TV-` + zero-padded); emails sent after commit, failures logged | FR-16–18 | Race-free numbering. A lead is never lost to an email error | App-side counter | Low |
| TD-5 | **Single EU VPS** (docker compose) + Cloudflare + R2 + Brevo instead of AWS/Azure managed services | NFR-1, NFR-3, NFR-5, budget | Estimated €10–20/month vs hyperscaler managed DB + app hosting at several times that. Volume is tiny. HA not required | AWS (Lightsail/ECS + RDS), Azure (App Service + Azure DB for PostgreSQL) | Medium: SPOF, mitigated by backups + documented restore |
| TD-6 | **i18n**: Strapi i18n plugin + next-intl, locale-prefixed URLs, missing translation = hidden | FR-45–48 | Native in both tools | Separate sites per language | Low (pending Q-3) |
| TD-7 | Lead export: custom admin action → `.xlsx` of the current filter | FR-32 | Strapi has no native filtered `.xlsx` export | CSV-only plugin | Low |
| TD-8 | Column pinning in the lead list **descoped** | FR-33 | Not native, low value vs custom list layout cost | Custom admin list page with AG Grid (~2–3 days) | Low (pending Q-4) |
| TD-9 | Dashboard as a custom Strapi admin homepage widget (React + chart lib) | FR-31 | Small custom work, stays inside the admin | External BI tool | Low |
| TD-10 | Comparison option priced: **Angular 21 SSR + .NET 10** (customer doc stack, .NET 8 EOL Nov 2026) | Customer quote baseline | Lets the customer see the cost of the original stack | — | — |
