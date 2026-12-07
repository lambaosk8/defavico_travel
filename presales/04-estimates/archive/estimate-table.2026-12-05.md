[DRAFT] 33 stories, 81 tasks; estimated hours

| Story | Name | Hours |
|---|---|---:|
| **Epic 1 Alignment & foundations** | | |
| 1.1 | Kickoff & scope sign-off | 7.0 |
| 1.1.kickoff |   Kickoff meeting, walk the design doc | 2.0 |
| 1.1.answers |   Process Q-1..Q-15 answers, update scope | 3.0 |
| 1.1.checklist |   Content checklist & hand-over dates | 2.0 |
| 1.2 | Repo, dev environment & CI | 8.0 |
| 1.2.repo |   Monorepo (web/, cms/), docker compose dev | 4.0 |
| 1.2.ci |   CI: lint, typecheck, tests, build | 3.0 |
| 1.2.docs |   CLAUDE.md conventions, README | 1.0 |
| 1.3 | Design system & layout | 16.0 |
| 1.3.tokens |   Tokens from mockups: colour, type, spacing | 4.0 |
| 1.3.shell |   Header/nav (tour mega-menu), footer, mobile menu | 8.0 |
| 1.3.comps |   Shared components: cards, tags, breadcrumbs, buttons | 4.0 |
| 1.4 | i18n foundation (vi/en/fr) | 9.0 |
| 1.4.routing |   next-intl locale routing, detection, switcher | 4.0 |
| 1.4.msgs |   Message catalogues vi/en/fr, formatting | 3.0 |
| 1.4.strapi |   Strapi locales + fallback/hide rule | 2.0 |
| **Epic 2 CMS & content model** | | |
| 2.1 | Strapi platform setup | 12.0 |
| 2.1.base |   Strapi v5 + Postgres, config, API tokens | 3.0 |
| 2.1.media |   R2 upload provider, WebP formats | 3.0 |
| 2.1.email |   Brevo email provider | 2.0 |
| 2.1.rbac |   3 roles & permissions (Admin/Tour/CSKH) | 4.0 |
| 2.2 | Content types & admin layouts | 16.0 |
| 2.2.tour |   Tour + itinerary/hotel components, lines, destinations | 6.0 |
| 2.2.other |   Service+rates, partner, article+topic, inquiry+note, contact, redirect | 6.0 |
| 2.2.layout |   Admin edit/list layouts, VI labels | 4.0 |
| 2.3 | Synthetic seed data & publish webhook | 7.0 |
| 2.3.seed |   Seed script, synthetic tours/articles (no PII) | 3.0 |
| 2.3.hook |   Publish webhook → Next revalidate tags | 4.0 |
| **Epic 3 Public pages** | | |
| 3.1 | Home page | 10.0 |
| 3.1.build |   Hero, 6 tour-line grid, CMS-driven | 8.0 |
| 3.1.check |   Responsive + locale check | 2.0 |
| 3.2 | Tour catalogue & filters | 20.0 |
| 3.2.list |   Cards, price modes, line tabs | 6.0 |
| 3.2.filters |   Keyword/destination/duration/price filters, URL state | 8.0 |
| 3.2.mobile |   Mobile filter sheet, empty state, clear | 4.0 |
| 3.2.test |   Filter tests | 2.0 |
| 3.3 | Tour detail & itinerary | 16.0 |
| 3.3.detail |   Gallery, summary, sections, hotels | 8.0 |
| 3.3.itin |   Itinerary timeline (desktop + mobile) | 6.0 |
| 3.3.cta |   Consult CTA with prefill | 2.0 |
| 3.4 | Support services pages | 10.0 |
| 3.4.build |   Services list/detail, car-rental table | 8.0 |
| 3.4.cta |   Service request entry | 2.0 |
| 3.5 | Travel guide (Cẩm nang) | 12.0 |
| 3.5.list |   Article list with topic filter | 5.0 |
| 3.5.detail |   Article detail, rich text, related | 7.0 |
| 3.6 | About & contact | 9.0 |
| 3.6.about |   About, partner logos, office + map | 5.0 |
| 3.6.form |   Contact form → contact_message + email | 4.0 |
| 3.7 | Responsive & accessibility pass | 11.0 |
| 3.7.pass |   Phone/tablet pass across all pages | 8.0 |
| 3.7.a11y |   Labels, contrast, keyboard basics | 3.0 |
| **Epic 4 Lead capture & emails** | | |
| 4.1 | Consultation request form | 10.0 |
| 4.1.form |   Form fields, prefill, Zod validation, keep data | 6.0 |
| 4.1.confirm |   Success panel with TV code | 2.0 |
| 4.1.service |   Service-request variant | 2.0 |
| 4.2 | Lead creation pipeline | 9.0 |
| 4.2.action |   Server action → Strapi create (scoped token) | 3.0 |
| 4.2.code |   TV-NNN sequence, status, initial note | 3.0 |
| 4.2.spam |   Turnstile, rate limit, honeypot | 3.0 |
| 4.3 | Transactional emails | 11.0 |
| 4.3.tpl |   Customer email x3 locales + sales email | 6.0 |
| 4.3.send |   Send after commit, failure log/retry | 3.0 |
| 4.3.dns |   SPF/DKIM/DMARC with customer, deliverability test | 2.0 |
| **Epic 5 Admin CRM customisation** | | |
| 5.1 | Lead handling in admin | 11.0 |
| 5.1.list |   Inquiry list columns, filters, search | 3.0 |
| 5.1.history |   Status change → auto note, history view | 6.0 |
| 5.1.perm |   CSKH permissions, deep link from email | 2.0 |
| 5.2 | Excel export of filtered leads | 9.0 |
| 5.2.endpoint |   Export endpoint honouring filters | 5.0 |
| 5.2.button |   Admin action button | 4.0 |
| 5.3 | Lead dashboard | 12.0 |
| 5.3.api |   Aggregate queries (today, week, per day, per line) | 4.0 |
| 5.3.widget |   Admin homepage widget with 3 KPIs + 2 charts | 8.0 |
| 5.4 | Previews, SEO fields & admin branding | 8.0 |
| 5.4.preview |   Draft preview routes for tour/article | 6.0 |
| 5.4.brand |   Admin logo/colours, staff accounts | 2.0 |
| **Epic 6 SEO & redirects** | | |
| 6.1 | SEO technical | 9.0 |
| 6.1.meta |   Metadata, OG, canonical, hreflang | 4.0 |
| 6.1.sitemap |   Sitemap (all locales), robots, JSON-LD | 5.0 |
| 6.2 | Wix URL redirects | 4.0 |
| 6.2.map |   Crawl Wix sitemap, build redirect table | 2.0 |
| 6.2.mw |   Redirect middleware + test | 2.0 |
| **Epic 7 Content migration** | | |
| 7.1 | Import tooling | 10.0 |
| 7.1.sheet |   Import template (tour + days + hotels) | 3.0 |
| 7.1.script |   Import script via Strapi API + media upload | 7.0 |
| 7.2 | Load initial content (20 items, VI) | 20.0 |
| 7.2.extract |   Extract catalogue tours into sheet (AI-assisted) | 8.0 |
| 7.2.load |   Load, attach images, fix formatting | 8.0 |
| 7.2.review |   Visual check of every item, logos, rates | 4.0 |
| **Epic 8 Quality & security** | | |
| 8.1 | End-to-end tests (acceptance checklist) | 16.0 |
| 8.1.e2e |   Playwright: 7 groups of D p.26 | 10.0 |
| 8.1.fix |   Fix defects found | 6.0 |
| 8.2 | Security & GDPR review | 8.0 |
| 8.2.authz |   Role-by-role authorisation check, API exposure | 3.0 |
| 8.2.web |   Headers, uploads, rich text, rate limits | 3.0 |
| 8.2.gdpr |   Privacy notice wiring, retention procedure | 2.0 |
| 8.3 | Performance pass | 4.0 |
| 8.3.perf |   Lighthouse, image sizes, caching | 4.0 |
| **Epic 9 Launch & handover** | | |
| 9.1 | Production environment | 12.0 |
| 9.1.vps |   VPS, docker compose prod, Cloudflare, TLS | 5.0 |
| 9.1.backup |   Nightly pg_dump → R2 + restore test | 4.0 |
| 9.1.mon |   Sentry, uptime alerts, deploy script | 3.0 |
| 9.2 | UAT support & fixes | 14.0 |
| 9.2.fix |   Fix consolidated UAT feedback | 12.0 |
| 9.2.retest |   Re-run e2e, confirm with customer | 2.0 |
| 9.3 | Go-live | 4.0 |
| 9.3.cutover |   DNS cutover, smoke tests, redirects check | 4.0 |
| 9.4 | Handover & training | 12.0 |
| 9.4.runbook |   Runbook: deploy, backup/restore, upgrade | 3.0 |
| 9.4.guide |   Admin user guide (VI) with screenshots | 5.0 |
| 9.4.train |   2 training sessions (content, leads) | 4.0 |
| **Epic 10 Project coordination** | | |
| 10.1 | Project coordination (whole project) | 16.0 |
| 10.1.status |   Weekly status, demos, change control | 16.0 |

| Phase | Hours |
|---|---:|
| P0 P0 Kickoff & foundations | 40.0 |
| P1 P1 CMS & content model | 35.0 |
| P2 P2 Public site & lead capture | 118.0 |
| P3 P3 Admin CRM | 40.0 |
| P4 P4 SEO & content migration | 43.0 |
| P5 P5 QA, launch & handover | 86.0 |
| **Total** | **362.0** |

Total 362.0 h = about 90.5 person-days at 4 h/day
