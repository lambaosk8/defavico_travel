# Infrastructure cost — DRAFT

> REDUCED CONFIDENCE: Phase-2 steps 02/05 were not run. VPS prices come from secondary sources after Hetzner's 15 Jun 2026 price change and are marked UNVERIFIED. Confirm on hetzner.com before the proposal goes out.
> Recurring cost, paid by Defavico. It is never blended with the one-time delivery cost.

| Line item | Minimum (build/staging) | Expected (prod) | High (prod ceiling) | Source |
|---|---|---|---|---|
| VPS Hetzner (CX23 staging / CX33 prod, + IPv4) | €5.99 | €8.99 | €17.98 (2 × CX33) | UNVERIFIED: secondary sources, Dec 2026 |
| Cloudflare R2 (10 GB free, $0.015/GB after that) | €0 | €0 | ~€0.45 | developers.cloudflare.com/r2/pricing |
| Cloudflare DNS/CDN/TLS/Turnstile | €0 | €0 | €0 | Free plan (UNVERIFIED limits) |
| Brevo email (free, 300/day) | €0 | €0 | €0 | help.brevo.com |
| Sentry + uptime monitor | €0 | €0 | €0 | Free tiers (UNVERIFIED) |
| **Monthly** | **~€6** | **~€9** | **~€18.4** | |
| **Annual** | ~€72 | ~€108 | ~€221 | |

**Drivers:** the VPS is the whole bill. Every other service sits inside a free tier at the expected load.

**Runner-up (AWS/Azure managed):** not priced (TD-5). Only price it if the customer mandates a hyperscaler.

**Not included:** the domain (owned by Defavico), and Hetzner automated backups (a lever that adds cost).

**Sensitivities:**
- Hetzner changes its price list again, or the CX line is unavailable: costs go up.
- The customer mandates AWS/Azure: costs go up materially.

Workbook: `infra-cost.xlsx`, generated from `infra-cost.yaml`. All totals are formulas.
