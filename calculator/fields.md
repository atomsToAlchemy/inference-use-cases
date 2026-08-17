# Calculator fields (plain language)

What the Inferencelabs calculator asks for and what it should show. This is the contract between the two research repos and the product. Numbers in the product still require a source or an explicit model; this page does not supply defaults.

## Inputs the user (or a profile) provides

| Input | Meaning | Where it can come from |
| --- | --- | --- |
| Company | Which firm, if any | `company-profiles` slug, or none (use-case-only mode) |
| Use case | Which workload shape | `catalog/INDEX.md` id |
| GPU candidate | Chip the workload could run on | use-case `gpu_fit` and/or firm `calculator.gpu_candidates` |
| Calls per day | Volume | Firm `inference.calls_per_day` if sourced/modeled; otherwise the user types it; catalog range is a hint only when sourced — never auto-filled as fact |
| Tokens in / out (avg) | Workload size per call | Firm inference fields, or catalog typicals if labeled, or user entry |
| Latency class | realtime / interactive / batch | use case or firm |
| Modality | text / vision / speech / code / embedding | use case or firm |
| Baseline provider | Public API used as the "what they pay today" comparison | firm `calculator.baseline_provider` or user pick |
| Baseline price | USD per 1M tokens at that API | dated public price page |
| Our price | USD per 1M tokens on the Inferencelabs path | documented Inferencelabs assumption, not a guess in a research file |
| Baseline latency | End-to-end ms today | published or user-measured |
| Our latency | End-to-end ms on the Inferencelabs path | documented assumption or measurement |

Empty is allowed on every numeric input. The calculator should refuse to show a precise savings figure when the required inputs are empty, rather than silently substituting a fake typical.

## Outputs the calculator should show

| Output | Meaning |
| --- | --- |
| Cost / day (baseline) | `calls_per_day × (tokens_in + tokens_out) / 1e6 × baseline_cost_per_1m` when all parts exist |
| Cost / day (ours) | Same with `our_cost_per_1m` |
| Cost lag | Baseline minus ours (what they leave on the table), only if both costs exist |
| Latency (baseline vs ours) | The two ms figures, side by side |
| Latency savings | Difference in ms, only if both latencies exist |
| GPU fit note | Whether the chosen GPU is in `gpu_candidates` / `gpu_fit` |
| Receipts | Source list from the firm profile and/or the use-case page |

## Honesty in the UI

- Label every number `sourced`, `modeled`, or `user-entered`.
- If `calls_basis` is `empty`, do not imply the volume is researched.
- Do not display catalog typicals as if they were that company's volume.
- Product public name: **Inferencelabs**.
