# Trying to cure cancer

Open engineering work on the coding sequences behind anti-PD-1 checkpoint therapy, published so that other researchers can read it, check it, and carry it forward.

The question driving this repository is narrow and practical: how much of what a checkpoint inhibitor costs to deliver is irreducible manufacturing cost, and how much is market structure? The work here attacks the manufacturing side — codon usage, GC content, rare codons, purification burden, and a CRISPR strategy for installing the redesigned cassettes in CHO cells — and documents every change in full so it can be criticised.

## Want to help?

If you want to contribute to this — sequence design, CHO process work, CRISPR delivery, formulation, regulatory, or simply a sharp pair of eyes on the biology — you are welcome here. Reach out through the **Contact Us** page at [incurable.ai](https://incurable.ai).

## What is in here

| File | What it is |
| --- | --- |
| `Hamster-Wheel-CRISPR-Sequence-Redesign.md` | The combined redesign: cost, delivery, gene editing and potency edits, with CRISPR installation strategy |
| `Hamster-Wheel-CRISPR-Sequence-Redesign-COST-ONLY.md` | The cost-reduction subset on its own |
| `viz/` | Annotated chain maps and before/after comparison figures |

The full 30-improvement document is being added shortly.

## Category legend

Every improvement carries exactly one tag, used consistently in the figures and the text.

- 🟩 **cost** — lowers the cost of making the molecule
- 🟦 **delivery** — how it gets to the tumour or into the patient
- 🟪 **gene editing** — precision and safety of the edits themselves
- 🟥 **cancer-curing** — potency against the disease

## Figures

Light chain, 218 aa / 654 bp, with improvements 1–10:

![Light chain domain map](viz/lc_domain_map.svg)

Heavy chain, IgG4 S228P, 447 aa / 1341 bp, with improvements 11–20:

![Heavy chain domain map](viz/hc_domain_map.svg)

Before and after, codon and GC metrics:

![Before and after](viz/before_after_codon_gc.svg)

Key edits side by side:

![Key edits](viz/key_edits_comparison.svg)

All 30 improvements by category:

![Category overview](viz/improvement_category_overview.svg)

## Honesty notes

- The baseline nucleotide sequences were reverse-translated from the published USAN pembrolizumab amino-acid sequences, because no DNA was published with them. This is stated in each document.
- Nothing here is wet-lab validated. Every amino-acid change is a design candidate, and no guide RNA has been screened against a CHO genome.
- The Asn297 N-glycosylation sequon is preserved and verified in every sequence.
- The critique of current pricing is a strategic hypothesis about market structure and access. It is not an allegation of unlawful conduct, and the foundational CRISPR science it builds on is Nobel-recognised work by others.

<sub>Spencer Brown · Incurable · incurable.ai</sub>
