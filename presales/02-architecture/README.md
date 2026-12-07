# Architecture (Phase 2)

Run `/architecture` — a six-step orchestrated workflow — then have the solution architect
review. Each step can also be run on its own; the minimum spine is 01→02→04 (steps 03, 05, 06
can be skipped for a fast/lightweight deal). `/propose-architecture` is step 04.

**Step 01 — styles & patterns**
- `architecture-styles.md` — chosen architecture style(s) + design patterns, each traced to
  the NFRs that drive them, with anti-patterns explicitly avoided.

**Step 02 — Well-Architected review (AWS + Azure)**
- `well-architected-review.md` — NFR inventory; AWS 6-pillar + Azure 5-pillar assessment of
  the recommended stack on both clouds; service shortlist per NFR category; target-region
  availability; **indicative** cost comparison (authoritative cost comes later, in `/estimate`).

**Step 03 — tech stack (user-chosen)**
- `tech-stack.md` — 2–3 candidate application stacks scored against the NFRs; the **user-chosen**
  stack recorded with per-layer rationale and cross-cutting cautions (headless: top-scored,
  tagged `[ASSUMPTION]`).

**Step 04 — propose (existing `/propose-architecture`)**
- `architecture.md` — high-level design, mermaid component diagram, requirement-coverage map
  (including NFR → Well-Architected pillar).
- `tech-decisions.md` — style/stack choices as lightweight decision records, each citing the
  driving NFR, the relevant Well-Architected finding, and the chosen stack.

**Step 05 — cloud-native components (both clouds)**
- `cloud-native-components.md` — deep cloud-native infra for both clouds: networking (VPC/VNet,
  subnets, AZs), multi-region topology, edge/DNS, monitoring, IaC, CI/CD, secrets/keys, backup/DR,
  platform identity — with target-region + any data-residency-partition availability.

**Step 06 — draw.io diagrams**
- `diagrams/*.drawio` (+ PNG/SVG exports) — editable draw.io diagrams via the `drawio-skill`:
  a non-technical overview, logical components, cloud network topology, and multi-region topology.

Inputs: `01-analysis/requirements.md` (+ tech-how addendum) and this deal's `CLAUDE.md`
(target region, mandated cloud, compliance, scale targets, preferred stack).

Downstream: `architecture.md` feeds `/build-prototype`, `/estimate`, `/assemble-proposal`;
`tech-stack.md` feeds `/build-prototype` + `/estimate`; `cloud-native-components.md` feeds
`/estimate` (infra line items); `diagrams/*.drawio` feed `/assemble-proposal`.
