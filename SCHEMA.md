# Schema — one use case, one page

Each researched use case is `catalog/<id>.md`. Until a page exists, the use case is only a row in `catalog/INDEX.md` (id + name, empty counts).

Honesty labels:

| Label | Meaning |
| --- | --- |
| **Public** | A cited source states it (vendor docs, published benchmarks, company-disclosed ranges that are *not* tied to one unnamed customer as if they were universal). |
| **Unknown** | No public source. Leave empty. |
| **Plausible-not-claimed** | Reasonable engineering judgment. No numbers. |

---

## Index row (`catalog/INDEX.md`)

| Column | Notes |
| --- | --- |
| id | kebab-case, stable (e.g. `contact-center-assist`) |
| name | Short calculator label |
| modality | `text` \| `vision` \| `speech` \| `code` \| `embedding` — empty until sourced |
| latency_class | `realtime` \| `interactive` \| `batch` — empty until sourced |
| pages | Link to `catalog/<id>.md` when it exists; otherwise `—` |
| notes | One line, no numbers unless sourced |

Do not put calls/day, tokens, or prices in the index until a page exists *and* those fields are labeled.

---

## Use-case page (`catalog/<id>.md`)

Copy `_template.md`. Fields:

| Field | Type | Notes |
| --- | --- | --- |
| id | string | Same as filename |
| name | string | Calculator label |
| summary | 1–3 sentences | What the model is asked to do |
| where_in_stack | string | contact center, IDE, KYC ops, ranker, IVR, … |
| modality | `text` \| `vision` \| `speech` \| `code` \| `embedding` | Primary. Secondary in notes. |
| latency_class | `realtime` \| `interactive` \| `batch` | How it is served |
| tokens_in_typical | number range or empty | Only if sourced or explicitly modeled |
| tokens_out_typical | number range or empty | Same rule |
| tokens_basis | `sourced` \| `modeled` \| `empty` | |
| calls_per_day_range | range or empty | Cross-company, only if sourced. **Never invent.** |
| calls_basis | `sourced` \| `modeled` \| `empty` | |
| gpu_fit | string[] | Hardware that fits the shape (memory, latency class). Empty until justified. |
| calculator_inputs | list | Which calculator fields this use case fills — see `calculator/fields.md` |
| sources | list | URLs, dated |

A range without a source is not a range. Write **Unknown**.

---

## Vertical pointers (`by-vertical/`)

Optional markdown files that list use-case ids common in a vertical. No extra numbers. No company profiles.

---

## Relationship to company-profiles

| This repo | `company-profiles` |
| --- | --- |
| Workload shape | Did this firm deploy it? |
| Typical tokens / latency class when sourced | This firm's tokens if *they* published them |
| Cross-company calls/day *range* when sourced | This firm's `calls_per_day` or `null` |

Never copy a catalog typical into a firm's `CALCULATOR.json` as if it were measured.
