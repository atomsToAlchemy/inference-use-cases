# Researcher rules — inference-use-cases

This repo is public. The public product name is **Inferencelabs**. Do not write Orbit, Keel client-pack, or other internal names here.

## Sources

- Public sources only. Vendor docs, published model cards, pricing pages, academic or industry benchmarks, company disclosures that describe a *class* of workload.
- Cite URLs with dates on the use-case page.
- keel-arch is architecture context, not proof of volume or of a use case being live.
- `company-profiles` is the place for named-firm claims. Do not duplicate firm files here.

## Numbers

- Do not invent calls/day, token averages, or prices.
- Empty / **Unknown** is the default.
- A "typical" range needs a source or a written model (`sourced` / `modeled`). Industry folklore is **Plausible-not-claimed** and carries no number.
- Do not back-solve volume from market size or employee counts unless every input is public and the formula is on the page.

## Calculator

- INDEX rows are what the calculator will offer. Keep ids stable.
- `calculator/fields.md` is the plain-language contract. If you add a field to a use-case page, it must map to that list or you update the list in the same change.
- Do not store invented cost-lag or latency-savings results in this repo.

## Do not

- Do not add secrets or non-public customer volumes.
- Do not copy keel-arch or company-profiles content.
- Do not fill INDEX with fake counts to look complete.

## Starting a use case

1. Confirm the id is already a row in `catalog/INDEX.md` (or add the row with empty counts).
2. Copy `catalog/_template.md` to `catalog/<id>.md`.
3. Fill name / summary / where_in_stack. Leave numeric fields Unknown until cited.
4. Link the page from INDEX.
