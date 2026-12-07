# Requirements register — Defavico Travel website & tour admin, phase 1

Status: DRAFT (presales). Authored by hand: `bmad-prd` was not invoked in this session, so this
file follows its conventions (stable IDs, separate NFR section, Spine, `[ASSUMPTION]`, addendum split).

Sources:
- `D` = `00-inputs/docs/Thiet_ke_website_Defavico_Travel.pdf`, cited as `D p.N`
- `C` = `00-inputs/docs/Defavico_Travel_Catalogue_Bia_Gioi_thieu_Cac_dong_tour-4.pdf`, cited as `C p.N`
- `N1` = `00-inputs/notes/2026-12-05-discovery-decisions.md`
- `W` = `00-inputs/notes/wix-current-site.md`

Actors: **Visitor** (public site), **Admin**, **Tour Manager** (content), **CSKH** (customer care / sales), **System**.

---

## Essential Spine (must ship)

1. Public tour catalogue covering 6 tour lines, with combined filters, tour detail and day-by-day itinerary.
2. Consultation request form → lead with code `TV-xxx` → confirmation email to the customer and notification email to sales.
3. Lead tracking: list with filters and export, status changes with care history, dashboard.
4. Self-managed content: tours (info, itinerary, pricing mode, gallery), services and car-rental rates, partners, guide articles with SEO.
5. Staff accounts with 3 roles enforced on the server.
6. Trilingual site (VI/EN/FR). SEO basics (SSR, sitemap, OG, JSON-LD). Responsive.
7. Migration of initial content from the catalogue and Wix, plus production launch.

## Adapt-In clusters carried by this deal

- **Cross-cutting quality (NFR):** included, see the NFR section.
- **Compliance:** GDPR (leads hold personal data; French company).
- **Internationalisation:** VI/EN/FR content and UI (added by N1, not in D).
- **Integrations:** transactional email, object storage, Google Maps embed. No payment or ERP.

---

## Functional requirements

### F-A. Public site — navigation & home
- **FR-1** Global header nav: Trang chủ, Tour châu Âu, Dịch vụ hỗ trợ, Cẩm nang, Giới thiệu, Liên hệ, plus a "Yêu cầu tư vấn" CTA. The Tour menu opens the 6 tour lines, each linking to the catalogue pre-filtered. source: D p.3–4
- **FR-2** Home page: hero (cover image, brand intro, "Khám phá các tour" CTA) and a 6-card tour-line grid linking to the filtered catalogue. source: D p.3
- **FR-3** Global footer with company contact details (address, phone, email). source: D p.12, W

### F-B. Tour catalogue & search
- **FR-4** Catalogue lists published tours as cards: tour line, title, destinations, duration, price label. source: D p.4
- **FR-5** Tour-line tabs (All + 6 lines) combined with filters: keyword (tour name), destination, duration band, price band. The "Tìm hành trình" button applies them. source: D p.4
- **FR-6** Empty state with a "clear filters" action. source: D p.4, p.26
- **FR-7** Two price display modes: reference price ("Từ X / khách", amount + currency + unit) or the label "Báo giá theo yêu cầu". The same label appears on the card and the detail page. source: D p.4, p.21, p.26
- **FR-8** Breadcrumbs on catalogue, detail and itinerary pages. source: D p.4–6

### F-C. Tour detail & itinerary
- **FR-9** Tour detail page: image gallery (large image + thumbnails / carousel), tour line, title, subtitle, short intro, duration, destinations, price label, and a "Yêu cầu tư vấn tour" CTA. source: D p.5
- **FR-10** In-page sections: Overview, Itinerary (N days), Recommended hotels. source: D p.5
- **FR-11** Day-by-day itinerary timeline, in order: day number, title/stops, main activities, optional image per day. Vertical timeline on mobile. source: D p.6, p.13
- **FR-12** Recommended hotels list per tour. source: D p.5–6
- **FR-13** The consult CTA carries the tour name and tour line into the request form, so the visitor does not retype them. source: D p.5

### F-D. Consultation request (lead capture)
- **FR-14** Request form fields: full name*, email*, phone, tour line*, destination*, expected departure date, number of guests* (≥1), special requests. Prefilled when opened from a tour. source: D p.7
- **FR-15** Inline validation that keeps entered data on error. Example message: "Vui lòng nhập địa chỉ email hợp lệ". source: D p.7, p.26
- **FR-16** On success the System creates a lead with a unique sequential code `TV-NNN` and status "Mới tiếp nhận", then shows a confirmation panel (code, tour, date, the email address the confirmation goes to). source: D p.7
- **FR-17** Confirmation email to the customer: subject `[TV-NNN] Xác nhận yêu cầu tư vấn <tour>`, with a summary (code, tour + line, departure + guests, wishes). The customer can reply while keeping the code in the subject. Sent in the visitor's site language. source: D p.8, N1
- **FR-18** Notification email to the sales mailbox: subject `[TV-NNN] Có yêu cầu tư vấn mới từ website`, with a summary and an "Open TV-NNN" link. The link requires login and permission. source: D p.8
- **FR-19** Single-service request: from a service page, the visitor sends a request tied to that service type (visa, car rental, tickets…). It creates a lead like FR-16. source: D p.9 [ASSUMPTION] same lead pipeline and code series as tour requests

### F-E. Support services
- **FR-20** Services page lists support services (D: visa support, visa-free travel, international licence conversion, VIP car rental 8–52 seats, attraction tickets), each with detail content and a request CTA. source: D p.9
- **FR-21** Car-rental price table by vehicle type (type, unit, unit price) shown when prices exist. Empty prices are hidden. source: D p.9, p.22

### F-F. Travel guide (Cẩm nang)
- **FR-22** Guide listing with topic filter (All, Destinations, Experiences, Trip preparation). Cards show image, topic and title. source: D p.10
- **FR-23** Article detail: cover image, rich body (headings, paragraphs, inline images, links), related articles from the same topic. source: D p.11
- **FR-24** Per-article SEO title and meta description. source: D p.11, p.24

### F-G. About & contact
- **FR-25** About section: company intro and partner logos grouped by accommodation / transport. source: D p.12
- **FR-26** Contact form (name*, email*, message*) with validation. Messages are stored and visible to staff. source: D p.12 [ASSUMPTION] contact messages are stored as leads or in their own inbox list, and notify by email
- **FR-27** Office address and a Google Maps embed/link. source: D p.12

### F-H. Admin — access
- **FR-28** Staff login with work email + password. Error message on wrong credentials. Re-login when the session expires. source: D p.14
- **FR-29** Three roles: **Admin** (system + accounts), **Tour Manager** (content), **CSKH** (leads). Permission checks run on the server, both when a feature is opened and when data is saved. source: D p.14, p.25
- **FR-30** Admin manages staff accounts: create, view, edit (display name, email, role), delete. source: D p.25

### F-I. Admin — leads (CRM)
- **FR-31** Dashboard: requests received today, this week, and the most-requested tour line. Chart of requests per day (7 days) and requests per tour line in the period. Each successful submission counts once, on its received date. source: D p.15
- **FR-32** Lead table: search by code or customer name. Multi-column filters (code, customer, tour line, destination/tour, received date, status). Sort by received date. Configure columns. Export the filtered result to Excel. source: D p.16, p.26
- **FR-33** Column pinning (code column) in the lead table. source: D p.16. Note: may be descoped depending on stack, see A-6
- **FR-34** Lead detail: contact info, tour line, destination/tour, departure date, group size, special requests. source: D p.17
- **FR-35** Update the lead status (Mới tiếp nhận → Đang tư vấn → Đã chốt / Hủy) and add a note. Each save appends a history entry (timestamp, handler, status, note). History is shown in chronological order and includes the initial "received from website form" entry. source: D p.16–17

### F-J. Admin — tour content
- **FR-36** Tour list: search by name or destination, filter by tour line. Columns: name/destinations, line, duration, price mode, actions. Add, edit, delete (confirmation dialog names the tour). source: D p.18
- **FR-37** Tour editor, "General" tab: name, tour line (1 of 6), destinations, journey subtitle, duration, short intro, card preview. Save draft vs Publish. source: D p.19
- **FR-38** Itinerary tab: ordered list of days. Add, edit, reorder days. Each day has a title, main activities and an image. The public timeline reflects the published version. source: D p.20, p.26
- **FR-39** Pricing tab: choose a mode (reference price → amount, currency, unit; or on-request label). Customer-facing preview. source: D p.21
- **FR-40** Gallery tab: drag-drop multi-upload. The first image is the cover. Images are resized and converted to WebP on upload. source: D p.21, p.27
- **FR-41** Recommended hotels editable per tour. source: D p.5–6 [ASSUMPTION] editable list on the tour, not shown in the D admin mockups

### F-K. Admin — services, partners, guide
- **FR-42** Services CRUD: name, short description, detail content, and car-rental rate rows (vehicle type, unit, price; add/remove rows). source: D p.22
- **FR-43** Partners CRUD: name, group (accommodation / transport), logo upload with preview, draft/published. Published partners appear on About. source: D p.23
- **FR-44** Guide article editor: title, topic, rich text (format, links, upload/reuse images), SEO title/description, search-result preview, save draft / publish, delete. source: D p.24

### F-L. Internationalisation (added requirement)
- **FR-45** The public site is available in Vietnamese, English and French. URLs carry a locale prefix (`/vi`, `/en`, `/fr`), there is a language switcher that keeps the current page, and slugs are translated. source: N1
- **FR-46** All translatable content (tours, itinerary days, hotels, services, partners' display text, articles, SEO fields, static UI strings, emails) is editable per language in the admin. source: N1
- **FR-47** Content without a translation is hidden in that locale (no mixed-language pages). Default locale is vi, with browser-language detection on `/`. source: N1 [ASSUMPTION] pending customer confirmation (Q-3)
- **FR-48** Dates and prices are formatted per locale. source: N1

### F-M. SEO, migration, launch
- **FR-49** Public pages are server-rendered. Auto-generated `sitemap.xml` (all locales, hreflang). Open Graph tags per tour and article. JSON-LD structured data (TouristTrip / Article / Organization). source: D p.27
- **FR-50** 301 redirects from the current Wix URLs (`/about`, `/blog`, `/post/<slug>`) to the new pages. source: W, N1
- **FR-51** Initial content migration: load up to 20 tours/articles from approved content supplied by Defavico (catalogue + Wix), with images and partner logos. source: D p.27. The catalogue holds 26 tours (C p.4–33). See Q-1
- **FR-52** Handover: production deployment, source code, admin user guide, staff training (content updates + lead handling). source: D p.27

---

## Non-functional requirements

- **NFR-1 Scale/volume:** low traffic (small tour operator). [ASSUMPTION] ≤ 50k page views/month, ≤ 100 leads/week (mockup shows 32/week), ≤ 10 staff accounts, ~30–60 tours, ~100 articles in year 1. source: D p.15–16
- **NFR-2 Performance:** public pages served from cache/CDN. [ASSUMPTION] Core Web Vitals "good" on mobile (LCP < 2.5s on 4G) for home, catalogue and tour detail. Images served as responsive WebP.
- **NFR-3 Availability:** [ASSUMPTION] best effort, single VPS, target ~99.5% monthly. Daily backups of the database and media. Restore procedure documented. No HA requirement stated.
- **NFR-4 Security:** server-side authorization on every admin read/write (D p.25). Passwords hashed. Session expiry + re-login (D p.14). Public forms protected against spam/bots and rate-limited. Rich-text output sanitised. File uploads type/size-checked. HTTPS everywhere. The email deep link to a lead requires authentication (D p.8). Basic security testing before go-live (D p.27).
- **NFR-5 Privacy / compliance:** GDPR. Lead personal data is stored in the EU, with a privacy notice and consent wording on forms, a retention rule for leads, and the ability to export or delete a person's data on request. [ASSUMPTION] the customer defines the retention period (Q-7).
- **NFR-6 SEO:** SSR, sitemap, OG, JSON-LD, hreflang, canonical URLs, redirects (FR-49, FR-50).
- **NFR-7 Responsiveness / accessibility:** phone, tablet, desktop. On phone: collapsed menu, filter sheet, single-column forms, primary action in reach. On tablet: 2-column tour list. Forms keep input across resizes (D p.13, p.26). [ASSUMPTION] WCAG 2.1 AA basics (labels, contrast, keyboard).
- **NFR-8 Localisation:** 3 locales, UTF-8 Vietnamese diacritics, per-locale formatting (FR-45–48).
- **NFR-9 Maintainability:** content editable without developer help. Pinned dependency versions. Documented runbook (deploy, backup/restore, upgrade). Acceptance scenarios in D p.26 automated as end-to-end tests where feasible.
- **NFR-10 Integrations:** transactional email (deliverability: SPF/DKIM/DMARC on the sending domain), object storage for media, Google Maps embed. No payment or ERP in phase 1.
- **NFR-11 Observability:** [ASSUMPTION] error tracking and uptime monitoring with email alerting. Email-send failures are logged and visible.

---

## Out of scope (phase 1)

- Online payment, passenger manifest, rooming list, live group operations. source: D p.27
- Customer accounts / login on the public site. [ASSUMPTION]
- Native mobile app.
- Newsletter, testimonials and team section present on Wix but absent from D (W). Pending Q-5.
- Writing or translating marketing content. Defavico supplies approved VI/EN/FR text (Q-2).
- AI machine-translation helper in admin (later phase, N1).
- Interactive prototype (skipped, N1).
- Pixel-matching the admin mockups (acceptance by function per D p.26). [ASSUMPTION] see A-6.

## Assumptions

- **A-1** [ASSUMPTION] Defavico supplies all copy, translations (EN/FR), photos, prices to publish, partner logos and the car-rental price list. Delays shift the content-migration milestone.
- **A-2** [ASSUMPTION] Migration volume = 20 items per D p.27 (tours + articles), each in VI only. EN/FR versions of migrated items are entered by Defavico staff after training, or are a priced add-on (Q-1, Q-2).
- **A-3** [ASSUMPTION] Prices are stored in a single currency per tour (currency field as in D p.21). No FX conversion.
- **A-4** [ASSUMPTION] Defavico owns the domain and the DNS change at launch, plus a sales mailbox to receive notifications.
- **A-5** [ASSUMPTION] Hosting accounts (VPS, object storage, email provider) are opened in Defavico's name. Running costs are paid by Defavico.
- **A-6** [ASSUMPTION] The admin UI may be delivered on an off-the-shelf CMS admin (stack per N1). Acceptance is against the D p.26 functional checklist, not pixel-matching D p.14–25. Column pinning (FR-33) may be descoped.
- **A-7** [ASSUMPTION] One sequential lead-code series (`TV-NNN`) for tour, service and contact requests.
- **A-8** [ASSUMPTION] Customer UAT window ≤ 2 weeks, with a single consolidated feedback round.

## Addendum

Tech-how details moved to `01-analysis/addendum.md`.
