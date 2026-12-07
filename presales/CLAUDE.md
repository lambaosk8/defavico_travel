# Deal context — Defavico Travel / Website & tour admin, phase 1

This file pins context and guardrails for every Claude Code session in this deal folder.
Fill in the blanks before running the pipeline. Keep it short and factual.

## Language & brand
- Language: vi
- Brand: Bao & Co.

## Customer
- Client: Defavico Travel (CÔNG TY CỔ PHẦN DU LỊCH DEFAVICO), tour operator founded in France in 2018, office in Rungis
- Industry / domain: travel. Tailor-made and packaged European tours (6 tour lines) and ground services, mainly for Vietnamese-speaking customers
- Sponsor & stakeholders: <TBD>
- Existing systems to integrate / replace: replace the current Wix Studio site (see `00-inputs/notes/wix-current-site.md`). No other integrations known

## Opportunity
- What they're asking for: a new public website (tour catalogue with filters, tour detail and day-by-day itinerary, consultation request form with confirmation emails, support services, travel guide/blog, about/contact) plus an internal admin covering content (tours, itineraries, pricing, gallery, services, car-rental rates, partners, articles with SEO) and a small lead CRM (dashboard, lead table with filters and export, status and care history, staff accounts with 3 roles). Spec: `00-inputs/docs/Thiet_ke_website_Defavico_Travel.pdf` (23 screens + acceptance checklist p.26 + technical scope p.27). Content source: `00-inputs/docs/Defavico_Travel_Catalogue_*.pdf`. Text extracts sit next to each PDF (`.txt`)
- Additional requirement: UI and content in **Vietnamese, English and French**
- Why now / business driver: move off Wix to a site they own, with lead tracking and self-managed content
- Budget signal (if known): <TBD>. An earlier quote assumed Angular 21 + .NET 8
- Decision timeline: <TBD>

## Constraints & preferences
- Required tech / cloud (if any): none mandated by the tech lead. The design doc p.27 names Angular 21 + .NET 8 + Angular Material + AG Grid. **Recommended stack: Next.js + Strapi v5 Community + PostgreSQL + Cloudflare R2 + Brevo on one EU VPS (docker compose)**. Estimate Angular 21 + .NET 10 as a comparison option (.NET 8 is out of support since Nov 2026). Rationale: `00-inputs/notes/2026-12-05-discovery-decisions.md`
- Compliance / data residency: GDPR (French company, customer PII in leads). Host data in the EU
- Hard non-functional targets: SSR + sitemap + Open Graph + JSON-LD for SEO; responsive on mobile and tablet; WebP image pipeline; low traffic (small tour operator)
- Out of scope: online payment, passenger manifest, rooming list, live group operations, prototype build

## Company defaults (edit per deal)
- Preferred fast-prototype stack: Next.js + Postgres + shadcn/ui (prototype phase skipped for this deal)
- Blended day rate(s) by role: **single role: Tech Lead = 350,000 VND/hour (2,800,000 VND/day of 8h)**, set by the tech lead on 6 Dec 2026 (was ≈320,000 VND/h from a 60M VND/month salary). USD at 26,124 VND/USD (OFX live rate, 3 Dec 2026). [ASSUMPTION] the FX rate: re-check before the proposal. Freelance, one person covers architecture, build, QA and PM, so no overlay roles. Currency: VND, with USD shown alongside
- Team shape: 1 Tech Lead, part-time (side project), heavy AI-agent assistance
- Default contingency buffer: 20%

## Guardrails for Claude (DO NOT VIOLATE)
- Never present a cost or timeline figure as final — mark all as DRAFT, ranges only.
- Never invent cloud prices from memory — pull current pricing from an MCP/live source.
- State every assumption that, if wrong, changes an estimate.
- Do not put customer PII or secrets into prototype code or seed data.
- Anything customer-facing requires human sign-off (architect + delivery lead + sales).
