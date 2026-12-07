# Risk register — early (presales)

Status: DRAFT. L = likelihood, I = impact (H/M/L).

| ID | Risk | Type | L | I | Impact | Mitigation / resolution |
|---|---|---|---|---|---|---|
| R-1 | The customer expects the stack named in the earlier quote (Angular 21 + .NET 8) and the pixel-exact admin mockups. | Commercial / ambiguity | M | H | Rework or a contract dispute at acceptance | Present both options with estimates. Get written sign-off on Next.js + Strapi and on function-based acceptance (Q-4). |
| R-2 | Trilingual content: EN/FR copy arrives late or not at all. | Dependency | H | M | EN/FR launch slips, or pages stay hidden | Launch VI first and enable EN/FR per item as translations arrive. Content owner named in the contract (Q-2). |
| R-3 | Content supply (copy, photos, prices, logos) is late or incomplete. | Dependency | H | M | Migration milestone slips | Content checklist plus a dated hand-over. Migration is a separate milestone from the build. |
| R-4 | Migration volume is larger than quoted (26 tours in the catalogue vs 20 items quoted; itineraries of 8–14 days each). | Scope | M | M | Extra effort | Fix the count (Q-1). Price extra items per unit. |
| R-5 | Single freelance tech lead working part-time (bus factor = 1). Calendar time stretches. | Delivery | M | H | Missed dates, no backup | Range-based timeline with part-time capacity stated. Runbook and docs kept current. Milestone-based payments. |
| R-6 | Transactional emails land in spam (new domain, no SPF/DKIM). | Technical | M | M | Customers miss confirmations | DNS access early (Q-8). Use a reputable EU provider. Test with mail-tester before go-live. |
| R-7 | Spam or bot submissions through public forms. | Security | M | L | Polluted lead list, email quota used up | Turnstile, rate limiting, honeypot. |
| R-8 | GDPR gaps (no privacy policy, no retention rule, consent wording missing). | Compliance | M | M | Legal exposure for the customer | Privacy notice and retention rule supplied by Defavico (Q-7). Data hosted in the EU. Export/delete procedure documented. |
| R-9 | CMS limits versus the spec: column pinning, `.xlsx` export, dashboard charts are not native in Strapi. | Technical | M | L | Small custom work or a descope | Budgeted as small custom tasks (export endpoint, dashboard widget). Pinning descoped (Q-4). |
| R-10 | Framework upgrades (Next.js / Strapi major versions) during or after the project. | Technical | L | M | Upgrade effort | Pin versions. Upgrades are out of the phase-1 scope. Offer a maintenance retainer. |
| R-11 | Wix URL slugs (Vietnamese diacritics) mapped incorrectly, losing SEO. | Technical | L | L | Ranking drop | Crawl the Wix sitemap and keep a redirect table checked by a test. |
| R-12 | The customer's UAT takes longer than planned or adds new requests. | Delivery | M | M | Timeline slip | Fixed UAT window with one consolidated feedback round (A-8). Change requests priced separately. |
