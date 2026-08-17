# Inferencelabs — inference use-case catalog

Cross-company catalog of inference use cases for the **Inferencelabs** calculator.

A use case here is a *workload shape*, not a company: contact-center assist, code completion, KYC document extract, recs ranking, voice IVR, and so on. Each entry records typical tokens, latency class, GPU fit, and calls/day **ranges** — and only when those ranges are sourced.

Company-specific facts (did *this* bank turn it on, what did *they* publish) live in [`atomsToAlchemy/company-profiles`](https://github.com/atomsToAlchemy/company-profiles). Architecture shape maps live in [keel-arch](https://github.com/kneel-factory/keel-arch). This repo does not copy either.

## What the calculator gets from this repo

The calculator offers the use cases in [`catalog/INDEX.md`](catalog/INDEX.md). For a selected use case it needs:

- modality and latency class
- typical tokens in / out (if sourced)
- GPU candidates that fit the shape
- a calls/day *range* only when a public source supports a range — otherwise empty

Cost lag and latency savings (baseline API vs. Inferencelabs path) are computed in the calculator, not stored as invented company numbers here. See [`calculator/fields.md`](calculator/fields.md).

## Honesty bar

- Public sources only.
- Label estimates. Empty if unknown.
- Never invent call volumes. A blank range is correct; a made-up "typical 2M calls/day" is not.
- Cross-company typicals must not be pasted onto a named firm in `company-profiles`.

## Layout

```
catalog/INDEX.md        # planned use cases the calculator will offer (rows, no fake numbers)
catalog/_template.md    # empty-but-labeled use-case page
catalog/<id>.md         # one page per use case, when researched
by-vertical/            # optional grouping (banking, media, …) — pointers only
calculator/fields.md    # calculator inputs and outputs in plain language
```

## Product name

The public product is **Inferencelabs**. Do not write Orbit, Keel client-pack, or other internal names into this repo.
