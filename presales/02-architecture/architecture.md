# Architecture — Defavico Travel website & tour admin (DRAFT)

Run mode: **lightweight**. Steps 01, 03 and 04 were run. Step 02 (AWS/Azure Well-Architected), Step 05 (cloud-native components) and Step 06 (draw.io) were **skipped**: this deal runs on a single EU VPS, and a dual-hyperscaler assessment would not change the recommendation. The hyperscaler alternative is summarised in `tech-decisions.md` (TD-5).

## 1. Style & patterns (step 01)

- **Style:** modular monolith × 2 deployables. A server-rendered web front (Next.js) and a headless CMS (Strapi), sharing one PostgreSQL database instance.
  - Driving NFRs: NFR-1 (low volume), NFR-9 (one maintainer), NFR-6 (SSR).
- **Patterns:**
  - Headless CMS + BFF-in-frontend: Next.js server components and server actions are the only client of the Strapi API for public pages.
  - Static/ISR caching with on-publish revalidation (webhook), for NFR-2.
  - Transactional outbox-lite: the lead is saved first, then emails are sent. Send failures are logged and retryable, so a lost email never loses a lead (FR-16–18).
  - RBAC at the API (Strapi roles/policies) for FR-29 and NFR-4.
- **Anti-patterns avoided:**
  - Microservices.
  - A separate custom API layer in front of the CMS.
  - A client-side-only SPA for public pages (bad for SEO).
  - Business logic buried in CMS hooks.
- **Evolution path:** move the lead CRM into its own service only if a real booking engine arrives (payments, manifest, rooming list are out of scope).

## 2. Component diagram

```mermaid
graph TD
  V[Visitor browser] -->|HTTPS| CF[Cloudflare DNS / CDN / WAF / Turnstile]
  S[Staff browser] -->|HTTPS /admin| CF
  CF --> WEB[Next.js web<br/>SSR/ISR, next-intl vi/en/fr<br/>server actions: request & contact forms]
  CF --> CMS[Strapi v5 CMS<br/>admin UI, REST API, RBAC 3 roles<br/>i18n, draft/publish]
  WEB -->|REST, read-only token| CMS
  WEB -->|create inquiry, scoped token| CMS
  CMS --> DB[(PostgreSQL<br/>content + leads)]
  CMS -->|S3 API| R2[(Cloudflare R2<br/>images WebP)]
  V -->|images| R2
  CMS -->|SMTP| BREVO[Brevo email]
  BREVO --> CUST[Customer inbox]
  BREVO --> SALES[Sales mailbox]
  CMS -->|publish webhook| WEB
  subgraph VPS [EU VPS - docker compose]
    WEB
    CMS
    DB
  end
  MON[Sentry + uptime monitor] -.-> WEB
  MON -.-> CMS
  BK[Nightly backup: pg_dump → R2] -.-> DB
```

## 3. Key data flows

1. **Browse a tour.** The visitor requests `/fr/circuits/riviera-francaise`. Next.js serves the cached HTML (ISR). On a cache miss it fetches the published FR tour from Strapi, renders, and caches. Images load from R2 through Cloudflare.
2. **Publish content.** A Tour Manager edits a tour in Strapi and clicks Publish. Strapi fires a webhook, and Next.js revalidates the tour, catalogue and sitemap tags.
3. **Consultation request.**
   1. The form posts to a Next.js server action, which checks Turnstile and Zod validation and applies a rate limit.
   2. The server action creates an inquiry in Strapi with a create-only token.
   3. A DB sequence assigns `TV-NNN` and the status is set to "Mới tiếp nhận".
   4. Strapi's service sends the customer email (in the visitor's locale) and the sales email.
   5. The response returns the code to the confirmation panel.
4. **Lead handling.** CSKH filters the inquiry list and opens TV-042. Changing the status and adding a note creates an `inquiry_note` (user, time, status, text). Export downloads the filtered list as `.xlsx`.
5. **Dashboard.** A custom Strapi admin homepage widget runs aggregate queries (today, week, per day, per tour line).

## 4. Content model (Strapi)

`tour` (i18n: title, slug, subtitle, intro, SEO; shared: code, tour_line, destinations, duration_days, price_mode, price_amount, currency, price_unit, gallery, cover) → components `itinerary_day[]` (i18n), `hotel[]`.
`tour_line` (6, i18n). `destination` (i18n). `service` (i18n) + component `vehicle_rate[]`. `partner` (group, logo, draft/publish). `article` (i18n, topic, rich text, SEO, cover). `topic`. `inquiry` (code, type tour|service, locale, contact fields, tour relation, line, destination, date, guests, wishes, status) → `inquiry_note[]`. `contact_message`. `redirect` (from, to).

## 5. Requirement coverage map

| Requirement | Component | Note |
|---|---|---|
| FR-1–13, FR-20–27 (public pages) | Next.js web | Data from Strapi REST |
| FR-14–19 (lead capture, emails) | Next.js server action + Strapi inquiry service + Brevo | DB sequence for `TV-NNN` |
| FR-28–30 (login, roles, accounts) | Strapi admin auth + RBAC | Native |
| FR-31 (dashboard) | Strapi admin widget (custom) | Small custom work |
| FR-32 (lead table, export) | Strapi list view + custom `.xlsx` export endpoint/button | Filters native, export custom |
| FR-33 (column pinning) | **Not covered** | Descope pending Q-4 |
| FR-34–35 (lead detail, history) | Strapi inquiry + inquiry_note | Note-on-status-change in a lifecycle service |
| FR-36–44 (content admin) | Strapi content types, components, media library, draft/publish | Card/SEO preview: Strapi preview link to the Next.js draft route [ASSUMPTION] best-effort, see TD-3 |
| FR-45–48 (i18n) | next-intl + Strapi i18n | |
| FR-49–50 (SEO, redirects) | Next.js metadata, sitemap.ts, JSON-LD, middleware redirects | |
| FR-51–52 (migration, handover) | Import scripts (Strapi API) + runbook | |
| NFR-2 performance | ISR + Cloudflare CDN + R2 images | |
| NFR-3 availability | Single VPS, nightly pg_dump + media in R2, documented restore | No HA |
| NFR-4 security | Strapi RBAC, Turnstile, rate limit, sanitised rich text, TLS via Cloudflare | |
| NFR-5 GDPR | EU VPS + EU email, privacy notice, retention job/procedure | |
| NFR-11 observability | Sentry + uptime monitor | |

## 6. Risks flagged for the architect
- TD-3 (admin preview of the tour card / search snippet) depends on Strapi preview support in Community. If unsupported, use a "view draft" link.
- Single VPS = single point of failure. Acceptable at NFR-3, restore tested before go-live.
- Customer acceptance of the off-the-shelf admin (R-1, Q-4) is the biggest commercial risk.
