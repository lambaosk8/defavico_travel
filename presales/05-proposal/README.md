# Proposal (Phase 4.5-6)

- `consolidate.yaml` → `consolidate.xlsx` — the consolidated estimate workbook,
  compiled and rendered by `/consolidate` from every upstream artifact. The YAML
  is the reviewable source; never hand-edit the xlsx (edit the YAML, re-render).
  Branded outbound copy: `<Company>_<Client>_<Scope>_Estimate_Consolidated_v<n>.xlsx`.
- `proposal.md` — customer-facing doc assembled by `/assemble-proposal` from templates/proposal.<lang>.md
- `review.md` — QA findings from `/presales-review`

Requires sign-off (architect + delivery lead + sales) before sending.
