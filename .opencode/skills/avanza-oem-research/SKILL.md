---
name: avanza-oem-research
description: Research and document source-backed OEM part numbers and variant-specific fitment for 2004 Toyota Avanza catalog diagrams.
---

# Avanza 2004 OEM parts research

Use this skill for systematic OEM-catalog research on 2004 Toyota Avanza parts. Work from the existing root tracker `progress-pemetaan-avanza-2004.md`; inspect its criteria and current checkpoint before researching. Update that tracker as real work is completed. Never invent missing data or silently normalize source wording, dates, quantities, or codes.

## Fitment discipline

- Keep each variant and complete catalog model/configuration separate. At minimum, track E, G K3DE/5MT, G K3VE/4AT, and S as distinct scopes whenever those configurations are in scope.
- A diagram, row, or matching part number seen for one variant is not evidence for another. No cross-variant inference, even when descriptions or codes appear identical.
- Scope each extracted row to its actual source page, model/header, application period, and any engine, transmission, market, body, steering, or option qualifiers shown. Preserve ambiguities and conflicts verbatim and mark them unresolved.
- For S, require explicit Indonesia-specific catalog/code evidence before assigning S fitment. A generic S label or a code from another market/variant is insufficient; leave S unverified until supported.
- Distinguish discovery, page/text access, row extraction, and fitment validation. A row is not fitment-validated merely because it appears on a diagram page.

## Required record fields

For every source page and every part row, capture:

- **Source:** source name and exact URL.
- **Page:** diagram/category identifier, page number or pagination suffix, and total pages when shown.
- **Application:** exact application period/range and qualifiers from that page.
- **Variant/model:** explicit variant and complete model/header/configuration evidence, or `unverified`.
- **Part:** exact OEM part number as displayed; record `N/A` or blank faithfully rather than supplying a guess.
- **Description:** exact source description.
- **Options:** marks, grade, size, position, option codes, or other qualifiers; explicitly record none only when none are shown.
- **Qty:** exact displayed quantity/value; preserve blank, `X`, and `N/A` distinctly.
- **Extraction status:** one of `not found`, `diagram found`, `opened/text captured`, or `part rows extracted`, with a note for partial extraction.
- **Fitment status:** `unverified` or `validated`, scoped to the exact variant/model and backed by evidence from that page. Explain unresolved or conflicting evidence.

Do not omit fields just because the source is sparse; use an explicit blank/unknown marker and preserve the source's actual blank state.

## Diagram and pagination workflow

1. Read the root tracker and resume only from its last genuinely completed checkpoint. Preserve existing evidence; do not assume its entries establish anything beyond their stated scope.
2. Inventory every relevant diagram for every in-scope model/variant, across Engine/Fuel, Powertrain/Chassis, Body, and Electrical. Record each diagram separately.
3. Open and record every page of every diagram. Capture exact page URLs, page sequence/count, application/header evidence, and all rows on each page. Never treat page 1 as the whole diagram when pagination exists.
4. Extract the required fields above directly from each page. Keep source distinctions, duplicate rows, options, blank quantities, and N/A values.
5. Validate fitment only against explicit evidence scoped to that exact variant/model. If the evidence is insufficient, keep the status unverified and state what is missing.
6. Update `progress-pemetaan-avanza-2004.md` with per-diagram/per-variant discovery, extraction, and fitment states, exact sources/pages, and the last item actually completed. Do not edit unrelated configuration or files for this workflow.

## CAPTCHA and completion

Stop immediately when a CAPTCHA appears. Do not solve, bypass, automate, or retry it. Report the blocked source/page and wait for the user to resolve it manually before continuing.

Do not mark the research complete until every required entry on every page of every inventoried diagram has been extracted and fitment-scoped for each in-scope variant, with source evidence recorded. Missing diagrams, inaccessible pages, partial extraction, unresolved fitment, or unverified S evidence mean the work remains incomplete; report those gaps clearly.
