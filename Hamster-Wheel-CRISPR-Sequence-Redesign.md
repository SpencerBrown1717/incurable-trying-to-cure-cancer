# Hamster Wheel CRISPR Sequence Redesign

### CHO-manufacturing redesign of the pembrolizumab coding sequences, with potency and delivery candidates and a CRISPR installation strategy

**Spencer Brown, Incurable (the AI assistant), and incurable.ai**

Version 1.0 — 16 December 2026 · Internal technical working document · Incurable (incurable.ai)

---

> **Relationship to the other document.** This is the engineering redesign document. A companion
> document, `Hamster-Wheel-Sequence-Improvements.md`, presents the same work as thirty individually
> numbered, category-tagged improvements and is the better reference for picking specific edits.
> Both are generated from the same verified sequence files and agree on every number.

---

## 0. How to read this document

This document lists **30 numbered improvements** to the coding sequences of the anti-PD-1
IgG4(S228P)/kappa antibody pembrolizumab, organised as:

| Numbers | Scope |
|---|---|
| **1–10** | Light chain only (218 aa / 654 bp coding) |
| **11–20** | Heavy chain only (447 aa / 1341 bp coding) |
| **21–30** | Both chains / the expression unit as a whole |

Every improvement carries **exactly one** category tag:

| Tag | Meaning |
|---|---|
| `cost` | Lowers cost of goods: titer, batch success, purification burden |
| `delivery` | Changes how the molecule or its genes get to the target: biodistribution, tumour penetration, pH-selective engagement, vector packaging |
| `gene-editing` | How the sequence is installed into a genome: guides, nuclease choice, off-target control, genotyping |
| `cancer-curing` | Potency or efficacy of the molecule against tumour cells |

### Honesty statement — read this before using anything here

1. **No nucleotide sequence in this document came from the Hamster Wheel PRD.** The PRD did not
   embed nucleotide sequences. The starting coding DNA was **reconstructed by reverse-translating
   the published USAN/WHO pembrolizumab amino-acid sequences** (IgG4κ, S228P) with a human
   most-frequent-codon table. See §2.
2. **Every amino-acid-level proposal (improvements 5–10, 14–20, 30) is a computational design
   candidate.** None has been expressed, purified, or assayed. Pembrolizumab already binds PD-1 at
   roughly 30–100 pM; affinity gains from single point mutants are likely marginal, and any gain
   carries on-target toxicity risk. These are **screening hypotheses for an SPR/blockade panel**, not
   recommendations to manufacture.
3. **The supplied potency/delivery variant file contained position-labelling errors**, including one
   candidate that would destroy a conserved structural cysteine. These are corrected and documented
   openly in §5. Do not use the uncorrected IDs.
4. **CRISPR guides here are design candidates only.** They have had no genome-wide off-target
   screen against CHO-K1 or CHO-S and no wet-lab validation. See §9.
5. **Redesigning a sequence for manufacturability does not by itself create freedom to operate** on
   the underlying antibody intellectual property. See §11.

---

## 1. Framing

Spencer Brown lost both grandfathers to cancer. The Hamster Wheel work exists because the gap
between what a checkpoint inhibitor costs to *make* and what it costs to *get* is, for most of the
world, the difference between a treatable disease and a fatal one. Cancer kills on the order of ten
million people a year worldwide, and PD-1 blockade is one of the few interventions that has moved
survival curves in multiple solid tumours.

The working hypothesis behind this document is **strategic, not legal**: that a meaningful share of
what patients and health systems pay for anti-PD-1 therapy reflects market structure and pricing
strategy rather than irreducible manufacturing cost, and that attacking the manufacturing cost base
— titer, batch failure rate, purification complexity — is a tractable lever on access. Nothing here
alleges unlawful conduct by any company. Merck's pricing of KEYTRUDA is a commercial decision made
within the law; this is a technical argument that the *floor* could be lower.

The engineering consequence of that framing: **cost improvements are first-class deliverables, not
afterthoughts**, and they sit in the same list as potency and delivery ideas.

---

## 2. Provenance of the starting sequences

| Step | Source | Result |
|---|---|---|
| 1 | Published USAN/WHO pembrolizumab amino-acid sequences (IgG4κ, S228P) | HC 447 aa, LC 218 aa |
| 2 | Reverse translation with a **human most-frequent-codon** table | HC 1341 bp, LC 654 bp "baseline" DNA |
| 3 | Synonymous re-optimisation for *Cricetulus griseus* (CHO) bias | HC 1341 bp, LC 654 bp "CHO-opt" DNA |

Verification run on the files in this directory:

| Check | Result |
|---|---|
| Baseline HC DNA translates to the USAN HC | ✅ exact, 447 aa |
| Baseline LC DNA translates to the USAN LC | ✅ exact, 218 aa |
| CHO-opt HC translates to the USAN HC (synonymous only) | ✅ exact |
| CHO-opt LC translates to the USAN LC (synonymous only) | ✅ exact |
| K447del HC translates to USAN HC minus C-terminal Lys | ✅ 446 aa / 1338 bp |
| N-glycosylation sequons (N-X-[S/T], X≠P) in HC | **exactly one: N297 `NST`** |
| N-glycosylation sequons in LC | **none** |
| Hinge residue 228 | `P` (S228P confirmed present) |

Coding-length budget is held at **~654 bp LC / ~1341 bp HC**, matching the ~650 bp / ~1,300 bp call
request. The only length change proposed anywhere in this document is **−3 bp** from K447del
(improvement #13).

---

## 3. Reference sequences

### 3.1 Light chain — BEFORE (human-codon baseline, 654 bp)

```
>pembrolizumab_LC_baseline_humanCodon_218aa_654bp
GAGATCGTGCTGACCCAGAGCCCCGCCACCCTGAGCCTGAGCCCCGGCGAGCGGGCCACC
CTGAGCTGCCGGGCCAGCAAGGGCGTGAGCACCAGCGGCTACAGCTACCTGCACTGGTAC
CAGCAGAAGCCCGGCCAGGCCCCCCGGCTGCTGATCTACCTGGCCAGCTACCTGGAGAGC
GGCGTGCCCGCCCGGTTCAGCGGCAGCGGCAGCGGCACCGACTTCACCCTGACCATCAGC
AGCCTGGAGCCCGAGGACTTCGCCGTGTACTACTGCCAGCACAGCCGGGACCTGCCCCTG
ACCTTCGGCGGCGGCACCAAGGTGGAGATCAAGCGGACCGTGGCCGCCCCCAGCGTGTTC
ATCTTCCCCCCCAGCGACGAGCAGCTGAAGAGCGGCACCGCCAGCGTGGTGTGCCTGCTG
AACAACTTCTACCCCCGGGAGGCCAAGGTGCAGTGGAAGGTGGACAACGCCCTGCAGAGC
GGCAACAGCCAGGAGAGCGTGACCGAGCAGGACAGCAAGGACAGCACCTACAGCCTGAGC
AGCACCCTGACCCTGAGCAAGGCCGACTACGAGAAGCACAAGGTGTACGCCTGCGAGGTG
ACCCACCAGGGCCTGAGCAGCCCCGTGACCAAGAGCTTCAACCGGGGCGAGTGC
```

### 3.2 Light chain — AFTER (CHO-optimised, 654 bp, amino acids unchanged)

```
>pembrolizumab_LC_CHO_opt_synonymous_218aa_654bp
GAGATCGTGCTGACACAGTCCCCTGCTACATTGTCCTTGTCCCCTGGAGAAAGGGCTACA
CTGTCTTGCAGGGCTTCTAAGGGAGTGTCCACCTCTGGATACTCCTACCTGCACTGGTAC
CAGCAGAAGCCTGGACAGGCTCCTAGATTGCTGATCTACCTGGCCTCTTACCTGGAGTCC
GGAGTTCCTGCTAGATTCTCCGGATCCGGATCTGGAACAGACTTCACCCTGACCATCTCC
TCCTTGGAACCTGAGGACTTCGCTGTGTACTACTGCCAGCACTCCAGAGACCTGCCTCTG
ACATTCGGAGGAGGAACAAAGGTGGAGATCAAGCGCACAGTGGCTGCTCCTTCTGTGTTC
ATCTTCCCCCCTTCCGATGAGCAGCTGAAGTCCGGAACAGCTTCCGTTGTTTGCCTGTTG
AACAACTTCTACCCCCGCGAGGCTAAGGTGCAATGGAAGGTGGACAACGCCCTGCAGTCT
GGAAACTCCCAGGAGTCTGTTACCGAGCAAGATTCTAAGGATTCCACCTACTCCCTGTCC
TCCACCCTGACCCTGTCTAAGGCCGACTACGAGAAGCACAAGGTGTACGCCTGCGAGGTT
ACACATCAAGGATTGTCCTCTCCTGTGACCAAGTCCTTCAACCGCGGCGAATGC
```

### 3.3 Heavy chain — BEFORE (human-codon baseline, 1341 bp)

```
>pembrolizumab_HC_baseline_humanCodon_447aa_1341bp
CAGGTGCAGCTGGTGCAGAGCGGCGTGGAGGTGAAGAAGCCCGGCGCCAGCGTGAAGGTG
AGCTGCAAGGCCAGCGGCTACACCTTCACCAACTACTACATGTACTGGGTGCGGCAGGCC
CCCGGCCAGGGCCTGGAGTGGATGGGCGGCATCAACCCCAGCAACGGCGGCACCAACTTC
AACGAGAAGTTCAAGAACCGGGTGACCCTGACCACCGACAGCAGCACCACCACCGCCTAC
ATGGAGCTGAAGAGCCTGCAGTTCGACGACACCGCCGTGTACTACTGCGCCCGGCGGGAC
TACCGGTTCGACATGGGCTTCGACTACTGGGGCCAGGGCACCACCGTGACCGTGAGCAGC
GCCAGCACCAAGGGCCCCAGCGTGTTCCCCCTGGCCCCCTGCAGCCGGAGCACCAGCGAG
AGCACCGCCGCCCTGGGCTGCCTGGTGAAGGACTACTTCCCCGAGCCCGTGACCGTGAGC
TGGAACAGCGGCGCCCTGACCAGCGGCGTGCACACCTTCCCCGCCGTGCTGCAGAGCAGC
GGCCTGTACAGCCTGAGCAGCGTGGTGACCGTGCCCAGCAGCAGCCTGGGCACCAAGACC
TACACCTGCAACGTGGACCACAAGCCCAGCAACACCAAGGTGGACAAGCGGGTGGAGAGC
AAGTACGGCCCCCCCTGCCCCCCCTGCCCCGCCCCCGAGTTCCTGGGCGGCCCCAGCGTG
TTCCTGTTCCCCCCCAAGCCCAAGGACACCCTGATGATCAGCCGGACCCCCGAGGTGACC
TGCGTGGTGGTGGACGTGAGCCAGGAGGACCCCGAGGTGCAGTTCAACTGGTACGTGGAC
GGCGTGGAGGTGCACAACGCCAAGACCAAGCCCCGGGAGGAGCAGTTCAACAGCACCTAC
CGGGTGGTGAGCGTGCTGACCGTGCTGCACCAGGACTGGCTGAACGGCAAGGAGTACAAG
TGCAAGGTGAGCAACAAGGGCCTGCCCAGCAGCATCGAGAAGACCATCAGCAAGGCCAAG
GGCCAGCCCCGGGAGCCCCAGGTGTACACCCTGCCCCCCAGCCAGGAGGAGATGACCAAG
AACCAGGTGAGCCTGACCTGCCTGGTGAAGGGCTTCTACCCCAGCGACATCGCCGTGGAG
TGGGAGAGCAACGGCCAGCCCGAGAACAACTACAAGACCACCCCCCCCGTGCTGGACAGC
GACGGCAGCTTCTTCCTGTACAGCCGGCTGACCGTGGACAAGAGCCGGTGGCAGGAGGGC
AACGTGTTCAGCTGCAGCGTGATGCACGAGGCCCTGCACAACCACTACACCCAGAAGAGC
CTGAGCCTGAGCCTGGGCAAG
```

### 3.4 Heavy chain — AFTER (CHO-optimised, 1341 bp, amino acids unchanged)

```
>pembrolizumab_HC_CHO_opt_synonymous_447aa_1341bp
CAGGTTCAGCTGGTTCAGTCCGGAGTTGAGGTTAAGAAGCCCGGAGCTTCTGTGAAGGTG
TCCTGTAAGGCCTCTGGATACACCTTCACCAACTACTACATGTACTGGGTGCGCCAGGCC
CCTGGACAAGGACTGGAGTGGATGGGAGGAATCAACCCTTCCAACGGAGGAACAAACTTC
AACGAGAAGTTCAAGAACCGCGTGACCCTGACCACCGACTCCTCCACCACCACCGCTTAC
ATGGAGCTGAAGTCCCTGCAGTTCGATGATACAGCTGTTTACTACTGTGCCAGGAGGGAC
TACCGCTTCGACATGGGCTTCGACTACTGGGGCCAGGGAACAACCGTGACCGTTTCTTCT
GCTTCTACAAAGGGACCTTCTGTGTTCCCCTTGGCCCCTTGTTCTCGCTCTACCTCTGAG
TCCACCGCCGCTTTGGGATGCTTGGTTAAGGACTACTTCCCTGAACCTGTTACCGTTTCC
TGGAACTCCGGCGCTCTGACATCCGGAGTTCACACCTTCCCCGCTGTGCTGCAATCTTCT
GGATTGTACTCCTTGTCCTCTGTGGTTACCGTGCCTTCTTCCTCCCTGGGAACCAAGACC
TACACCTGCAACGTGGACCACAAGCCCTCTAACACCAAGGTGGATAAGAGGGTGGAATCC
AAGTACGGCCCTCCTTGCCCTCCTTGTCCTGCTCCTGAATTCCTGGGAGGACCTTCCGTT
TTCCTGTTCCCTCCTAAACCTAAGGACACCTTGATGATCTCCCGCACCCCCGAGGTTACC
TGCGTGGTTGTTGACGTGTCCCAGGAGGATCCTGAAGTTCAGTTCAACTGGTACGTGGAC
GGAGTTGAAGTTCACAACGCCAAGACCAAGCCCCGCGAGGAACAGTTCAACTCCACCTAC
CGCGTGGTTTCCGTTTTGACCGTTCTGCACCAGGATTGGTTGAACGGAAAGGAGTACAAG
TGCAAGGTGTCCAACAAGGGCCTGCCCTCCTCCATCGAGAAGACCATCTCCAAGGCCAAG
GGCCAACCTAGAGAACCTCAAGTGTACACACTGCCTCCTTCTCAAGAAGAGATGACCAAG
AACCAGGTGTCCCTGACCTGCCTGGTGAAGGGCTTCTACCCCTCCGACATCGCTGTTGAA
TGGGAGTCCAACGGACAACCTGAAAACAACTACAAGACCACCCCCCCTGTGCTGGACTCT
GACGGATCTTTCTTCCTGTACTCCCGCCTGACCGTGGACAAGTCCAGATGGCAAGAAGGA
AATGTTTTCTCCTGCTCCGTGATGCACGAGGCCCTGCACAACCATTACACCCAGAAGTCC
CTGTCCCTGTCCCTGGGAAAG
```

### 3.5 Heavy chain — CHO-optimised + K447del (1338 bp, 446 aa)

```
>pembrolizumab_HC_CHO_opt_K447del_446aa_1338bp
CAGGTTCAGCTGGTTCAGTCCGGAGTTGAGGTTAAGAAGCCCGGAGCTTCTGTGAAGGTG
TCCTGTAAGGCCTCTGGATACACCTTCACCAACTACTACATGTACTGGGTGCGCCAGGCC
CCTGGACAAGGACTGGAGTGGATGGGAGGAATCAACCCTTCCAACGGAGGAACAAACTTC
AACGAGAAGTTCAAGAACCGCGTGACCCTGACCACCGACTCCTCCACCACCACCGCTTAC
ATGGAGCTGAAGTCCCTGCAGTTCGATGATACAGCTGTTTACTACTGTGCCAGGAGGGAC
TACCGCTTCGACATGGGCTTCGACTACTGGGGCCAGGGAACAACCGTGACCGTTTCTTCT
GCTTCTACAAAGGGACCTTCTGTGTTCCCCTTGGCCCCTTGTTCTCGCTCTACCTCTGAG
TCCACCGCCGCTTTGGGATGCTTGGTTAAGGACTACTTCCCTGAACCTGTTACCGTTTCC
TGGAACTCCGGCGCTCTGACATCCGGAGTTCACACCTTCCCCGCTGTGCTGCAATCTTCT
GGATTGTACTCCTTGTCCTCTGTGGTTACCGTGCCTTCTTCCTCCCTGGGAACCAAGACC
TACACCTGCAACGTGGACCACAAGCCCTCTAACACCAAGGTGGATAAGAGGGTGGAATCC
AAGTACGGCCCTCCTTGCCCTCCTTGTCCTGCTCCTGAATTCCTGGGAGGACCTTCCGTT
TTCCTGTTCCCTCCTAAACCTAAGGACACCTTGATGATCTCCCGCACCCCCGAGGTTACC
TGCGTGGTTGTTGACGTGTCCCAGGAGGATCCTGAAGTTCAGTTCAACTGGTACGTGGAC
GGAGTTGAAGTTCACAACGCCAAGACCAAGCCCCGCGAGGAACAGTTCAACTCCACCTAC
CGCGTGGTTTCCGTTTTGACCGTTCTGCACCAGGATTGGTTGAACGGAAAGGAGTACAAG
TGCAAGGTGTCCAACAAGGGCCTGCCCTCCTCCATCGAGAAGACCATCTCCAAGGCCAAG
GGCCAACCTAGAGAACCTCAAGTGTACACACTGCCTCCTTCTCAAGAAGAGATGACCAAG
AACCAGGTGTCCCTGACCTGCCTGGTGAAGGGCTTCTACCCCTCCGACATCGCTGTTGAA
TGGGAGTCCAACGGACAACCTGAAAACAACTACAAGACCACCCCCCCTGTGCTGGACTCT
GACGGATCTTTCTTCCTGTACTCCCGCCTGACCGTGGACAAGTCCAGATGGCAAGAAGGA
AATGTTTTCTCCTGCTCCGTGATGCACGAGGCCCTGCACAACCATTACACCCAGAAGTCC
CTGTCCCTGTCCCTGGGA
```

### 3.6 Reference amino-acid sequences (USAN)

```
>pembrolizumab_HC_protein_447aa
QVQLVQSGVEVKKPGASVKVSCKASGYTFTNYYMYWVRQAPGQGLEWMGGINPSNGGTNF
NEKFKNRVTLTTDSSTTTAYMELKSLQFDDTAVYYCARRDYRFDMGFDYWGQGTTVTVSS
ASTKGPSVFPLAPCSRSTSESTAALGCLVKDYFPEPVTVSWNSGALTSGVHTFPAVLQSS
GLYSLSSVVTVPSSSLGTKTYTCNVDHKPSNTKVDKRVESKYGPPCPPCPAPEFLGGPSV
FLFPPKPKDTLMISRTPEVTCVVVDVSQEDPEVQFNWYVDGVEVHNAKTKPREEQFNSTY
RVVSVLTVLHQDWLNGKEYKCKVSNKGLPSSIEKTISKAKGQPREPQVYTLPPSQEEMTK
NQVSLTCLVKGFYPSDIAVEWESNGQPENNYKTTPPVLDSDGSFFLYSRLTVDKSRWQEG
NVFSCSVMHEALHNHYTQKSLSLSLGK

>pembrolizumab_LC_protein_218aa
EIVLTQSPATLSLSPGERATLSCRASKGVSTSGYSYLHWYQQKPGQAPRLLIYLASYLES
GVPARFSGSGSGTDFTLTISSLEPEDFAVYYCQHSRDLPLTFGGGTKVEIKRTVAAPSVF
IFPPSDEQLKSGTASVVCLLNNFYPREAKVQWKVDNALQSGNSQESVTEQDSKDSTYSLS
STLTLSKADYEKHKVYACEVTHQGLSSPVTKSFNRGEC
```

### 3.7 Domain and numbering key (linear mature-chain numbering used throughout)

| Chain | Domain | Residues |
|---|---|---|
| LC | VL | 1–107 |
| LC | CL (kappa) | 108–218 |
| LC | CDR-L1 / L2 / L3 | 24–38 / 54–60 / 93–101 |
| LC | Structural Cys | 23, 92 (VL intradomain), 138, 198 (CL), 218 (interchain) |
| HC | VH | 1–120 |
| HC | CH1 | 121–218 |
| HC | Hinge (ESKYGPPCPPCP) | 219–230 |
| HC | CH2 | 231–340 |
| HC | CH3 | 341–447 |
| HC | CDR-H1 / H2 / H3 | 31–35 / 50–66 / 99–109 |
| HC | N-glycan site | N297 (`NST`, CH2) |

> **Numbering note.** This document uses **linear mature-chain numbering**, not Kabat or EU. The one
> exception is the name "S228P", which is the conventional EU-numbered label; in this linear scheme
> that residue also happens to fall at position 228.

![HC domain map](viz/hc_domain_map.png)

![LC domain map](viz/lc_domain_map.png)

---

## 4. Before / after at a glance

| Metric | HC baseline | HC CHO-opt | LC baseline | LC CHO-opt |
|---|---|---|---|---|
| Length (bp) | 1341 | 1341 | 654 | 654 |
| Encoded protein | 447 aa | 447 aa (identical) | 218 aa | 218 aa (identical) |
| Synonymous codon changes | — | **187** | — | **104** |
| GC content | **66.0%** | **55.0%** | **67.9%** | **55.2%** |
| Rare/disfavoured codons (ATA, TCG, CGA, CTA, TTA, GTA, GGG, CGG) | **13** | **0** | **8** | **0** |
| G/C runs ≥ 6 nt | 26 | 12 | 15 | 3 |
| G/C runs ≥ 8 nt | 13 | 1 | 10 | 2 |
| Longest G/C run | 12 nt | 8 nt | 11 nt | 8 nt |
| N-glycan sequons | 1 (N297) | 1 (N297) | 0 | 0 |

**291 synonymous codon changes total** (187 HC + 104 LC), **zero amino-acid changes**.

![Before/after codon and GC summary](viz/before_after_codon_gc.png)

![Key edits before/after](viz/key_edits_comparison.png)

---

## 5. Corrections to the supplied variant set (`potency_delivery_variants.json`)

The precomputed potency/delivery file names its variants with positions that do **not** match the
residue actually present at that linear position in the mature chain. Five of fifteen entries edit
the wrong residue, and one of those is structurally destructive. These were found by translating
each supplied variant FASTA and diffing it against the CHO-optimised parent.

| Supplied ID | What it actually does | Verdict | Replacement used here |
|---|---|---|---|
| `AM-HC-Y33F` | Y33→F (correct) | ✅ valid | kept as **#15** |
| `AM-HC-N55Q` | N55→Q (correct) | ✅ valid | kept as **#16** |
| `PH-HC-Y32H` | Y32→H (correct) + 1 extra silent change at codon 45 | ✅ valid | kept as **#18** |
| `PH-HC-Y101H` | Y101→H (correct) + 3 extra silent changes | ✅ valid | kept as **#20** |
| `AM-LC-S32A` | S32→A (correct) + 3 extra silent changes (codons 35, 62, 66) | ✅ valid | kept as **#5** |
| `COST-HC-K447del` | 1341→1338 bp, 447→446 aa | ✅ valid | kept as **#13** |
| `AM-HC-D99E` | there is no Asp at 99 — it mutates **R99→E**, a charge flip in CDR-H3 | ❌ mislabelled | **`AM-HC-D100E`** (#17) |
| `FW-HC-K75Q` | there is no Lys at 75 — it mutates **S75→Q**, charge-neutral, no pI effect | ❌ mislabelled | **`FW-HC-K84Q`** (#19) |
| `AM-LC-Y50F` | there is no Tyr at 50 — it mutates **L50→F** in FR2 | ❌ mislabelled | **`AM-LC-Y57F`** (#6) |
| `AM-LC-D93E` | there is no Asp at 93 — it mutates **Q93→E** | ❌ mislabelled | **`AM-LC-D97E`** (#7) |
| `PH-LC-Y49H` | there is no Tyr at 49 — it mutates **R49→H** in FR2 | ⚠️ mislabelled but defensible | folded into **#8 / #9** |
| `PH-LC-Y92H` | **mutates C92→H — the conserved VL intradomain cysteine** (C23–C92 disulfide) | 🛑 **REJECT** | **`PH-LC-Y91H`** (#10) |
| `FW-LC-K42Q` | position 42 is already Gln — the file is byte-identical to the parent | ❌ no-op | **`FW-LC-K43Q`** (#8) |
| `EFF-OPTIONAL-IgG1-swap` | not a sequence; a programme-arm proposal | ⚠️ see #30 | labelled high-risk |
| `EFF-OPTIONAL-afucosylation-process` | host-cell/process edit, not antibody sequence | ⚠️ see #30 | moved to host engineering |

> 🛑 **`PH-LC-Y92H` must not be built.** Cys92 pairs with Cys23 to form the VL intradomain
> disulfide. Replacing it with histidine removes that bond and will almost certainly destroy the
> light-chain fold, the Fv, and antigen binding. It would also create a free cysteine partner at
> position 23, inviting mispairing, aggregation and a new product-quality problem.

Corrected variant DNA is written to `sequences_potency_delivery_corrected.fa`; each corrected
sequence was re-verified for length, translation, GC%, rare-codon count and sequon count
(all 7 corrected variants: 0 rare codons, GC 55.0–55.4%, N297 preserved on HC, no new sequons).

---
## 6. Cost: synonymous redesign of both chains

### 1. Re-codon the entire light-chain ORF for CHO translational preference — `cost`

**Plain-language edit.** Rewrite 104 of the 218 light-chain codons (47.7%) to the synonymous codons
that *Cricetulus griseus* actually uses most, without changing a single amino acid. The protein that
comes out of the cell is byte-for-byte the same molecule.

**Before → after (representative window, CDR-L1 region):**

```
BEFORE (human-max)  5'-cgggccagcaagggcgtgagcaccagcggctacagctacctgcac-3'
AFTER  (CHO-opt)    5'-agggcttctaagggagtgtccacctctggatactcctacctgcac-3'
AA (both, identical)   RASKGVSTSGYSYLH   residues 24-38
```

The full 104-change list is in `codon_diffs.tsv` (rows tagged `LC`); 30 illustrative rows spanning
CDRs and constant region are tabulated in Appendix A.

**Scientific rationale.** The baseline was reverse-translated with a *human* most-frequent-codon
table. CHO is not human. Where human and hamster tRNA pools diverge, human-optimal codons become
hamster-suboptimal, and ribosomes stall. Codon-level mismatch to the host tRNA pool is one of the
most reproducible determinants of per-cell specific productivity (qP) for recombinant IgG, acting
through elongation rate, co-translational folding fidelity, and mRNA stability. Light chain is the
right place to start: LC is normally expressed in molar excess of HC, LC availability is rate-
limiting for correct H2L2 assembly, and unassembled or misfolded LC drives BiP-mediated ER stress
and apoptosis in fed-batch. A faster, cleaner LC translation directly feeds assembled-IgG titer.

**Status.** Deterministic, fully verified: translation identical to USAN LC (218 aa).
Low risk — this is the most routine edit in the list.

---

---

### 2. Drop light-chain GC content from 67.9% to 55.2% and break up G/C runs — `cost`

**Plain-language edit.** The same 104 synonymous swaps, viewed as a nucleotide-composition change.
GC falls by 12.7 points into the 45–60% band; G/C runs ≥8 nt fall from
10 to 2, and ≥6 nt from 15 to 3. The longest homopolymeric
G/C stretch shrinks from 11 nt to 8 nt.

**Before → after (the longest G/C run in the baseline LC, an 11-nt stretch at residues 44–48 in FR2):**

```
BEFORE (human-max)  5'-cccggccaggccccccggctg-3'
AFTER  (CHO-opt)    5'-cctggacaggctcctagattg-3'
AA (both, identical)   PGQAPRL   residues 44-50
```

**Scientific rationale.** Three separate failure modes share one cause.
*(i) Synthesis and assembly.* GC-rich tracts and long G/C runs are the dominant cause of failed or
delayed gene-synthesis orders and of PCR/Gibson artefacts during cassette assembly — a direct,
measurable line item in construct turnaround time.
*(ii) mRNA secondary structure.* High local GC drives stable hairpins, particularly near the 5′ end,
which impede 43S scanning and reduce initiation frequency. Lowering GC in the first ~50 codons is
disproportionately valuable.
*(iii) G-quadruplex and polymerase slippage.* Runs of ≥4 consecutive G can nucleate G-quadruplexes
in the coding strand and in the transcribed mRNA, and long homopolymers raise slippage/indel rates
during synthesis and during PCR-based clone QC.

**Status.** Verified by direct recount of the final sequence. No amino-acid consequence.

---

---

### 3. Eliminate all 8 rare/disfavoured codons from the light chain — `cost`

**Plain-language edit.** Remove every instance of the disfavoured codon set
(`ATA`, `TCG`, `CGA`, `CTA`, `TTA`, `GTA`, `GGG`, `CGG`) from the LC ORF: **8 → 0**.
All eight in the baseline LC were `CGG` (arginine).

**Before → after (the arginine codons):**

| LC position | Region | AA | Baseline | CHO-opt |
|---|---|---|---|---|
| 18 | VL FR1 | R | `CGG` | `AGG` |
| 24 | CDR-L1 | R | `CGG` | `AGG` |
| 49 | VL FR2 | R | `CGG` | `AGA` |
| 65 | VL FR3 | R | `CGG` | `AGA` |
| 96 | CDR-L3 | R | `CGG` | `AGA` |
| 112 | CL | R | `CGG` | `CGC` |
| 146 | CL | R | `CGG` | `CGC` |
| 215 | CL | R | `CGG` | `CGC` |

**Scientific rationale.** Arginine codon choice is the classic rare-codon trap. In mammalian cells
the `CGG`/`CGA` arginine codons are decoded by low-abundance tRNA isoacceptors; a cluster of them
causes ribosomal pausing, which is associated with frameshifting, premature termination, and
co-translational misfolding. Arginine is also where codon bias between human and CHO is widest.
Note that `AGG` and `AGA` are *not* interchangeable across hosts — in *E. coli* they are the
notorious rare pair — so this optimisation is explicitly CHO-directed and would need re-doing for a
microbial or *Pichia* host.

**Status.** Verified: 0 rare codons remain in the final LC ORF.

---

---

### 11. Re-codon the entire heavy-chain ORF for CHO translational preference — `cost`

**Plain-language edit.** Rewrite 187 of the 447 heavy-chain codons (41.8%) to CHO-preferred
synonymous codons. Zero amino-acid changes; the expressed protein is identical to the USAN heavy chain.

**Before → after (representative window across CDR-H3, residues 95–110):**

```
BEFORE (human-max)  5'-tactgcgcccggcgggactaccggttcgacatgggcttcgactactgg-3'
AFTER  (CHO-opt)    5'-tactgtgccaggagggactaccgcttcgacatgggcttcgactactgg-3'
AA (both, identical)   YCARRDYRFDMGFDYW   residues 95-110
```

Full list: `codon_diffs.tsv`, rows tagged `HC`. Illustrative rows in Appendix A.

**Scientific rationale.** Heavy chain, not light chain, is the rate-limiting species in IgG
assembly. The H2L2 assembly pathway requires HC to be retained in the ER by BiP at the CH1 domain
until displaced by light chain; HC that folds slowly, stalls, or misfolds is routed to ERAD and
destroyed, consuming amino-acid and ATP budget that never becomes product. Elongation-rate matching
matters more here than in LC because the HC is twice as long and must coordinate four independent
domain-folding events plus hinge disulfide formation co-translationally. Translational pausing at
domain boundaries is not uniformly bad — some pausing aids domain-wise folding — but *stochastic*
pausing caused by host/codon mismatch is. Optimising to the host tRNA pool replaces stochastic
pausing with the organism's own evolved rhythm.

Expected lever: this is the single largest contributor to qP in the set, and qP is the term that
most directly divides into COGs per gram.

**Status.** Verified: translation identical to USAN HC (447 aa). Low risk.

---

---

### 12. Drop heavy-chain GC from 66.0% to 55.0%, clear all 13 rare codons, and dissolve G/C runs — `cost`

**Plain-language edit.** The nucleotide-composition view of the same 187 swaps:

| Metric | HC baseline | HC CHO-opt |
|---|---|---|
| GC content | 66.0% | 55.0% |
| Rare/disfavoured codons | 13 | **0** |
| G/C runs ≥ 6 nt | 26 | 12 |
| G/C runs ≥ 8 nt | 13 | 1 |
| Longest G/C run | 12 nt | 8 nt |

All 13 rare codons in the baseline HC were `CGG` (arginine):

| HC position | Region | AA | Baseline | CHO-opt |
|---|---|---|---|---|
| 38 | VH FR2 | R | `CGG` | `CGC` |
| 67 | VH FR3 | R | `CGG` | `CGC` |
| 98 | VH FR3 | R | `CGG` | `AGG` |
| 99 | CDR-H3 | R | `CGG` | `AGG` |
| 102 | CDR-H3 | R | `CGG` | `CGC` |
| 136 | CH1 | R | `CGG` | `CGC` |
| 217 | CH1 | R | `CGG` | `AGG` |
| 255 | CH2 | R | `CGG` | `CGC` |
| 292 | CH2 | R | `CGG` | `CGC` |
| 301 | CH2 | R | `CGG` | `CGC` |
| 344 | CH3 | R | `CGG` | `AGA` |
| 409 | CH3 | R | `CGG` | `CGC` |
| 416 | CH3 | R | `CGG` | `AGA` |

**Before → after (the CDR-H3 arginine cluster at 98–102, the densest rare-codon run in the molecule):**

```
BEFORE (human-max)  5'-tgcgcccggcgggactaccggttcgacatgggc-3'
AFTER  (CHO-opt)    5'-tgtgccaggagggactaccgcttcgacatgggc-3'
AA (both, identical)   CARRDYRFDMG   residues 96-106
```

**Scientific rationale.** Positions 98, 99 and 102 form a three-`CGG`-in-five-codons cluster inside
and immediately upstream of CDR-H3. Clustered rare codons are far worse than the same number
dispersed: local tRNA depletion compounds, ribosome queuing forms, and the collided-ribosome rescue
pathway can trigger no-go decay of the transcript. Dispersing that cluster is the highest-value
single region in the HC optimisation.

Soft structural filters were applied alongside: the optimiser avoided reintroducing long G/C runs,
avoided creating canonical GT-AG cryptic splice donor/acceptor pairs with strong consensus context,
and avoided internal Kozak-like AUG contexts that could support leaky internal initiation. These are
heuristics, not guarantees — see the validation plan in §10 for the RNA-seq read-through and
splice-junction check that confirms them empirically.

**Status.** Verified by recount. One G/C run of 8 nt remains in each chain; this is within normal
synthesis tolerance and was not worth a further codon perturbation.

---

---

## 7. Purification-burden and structural edits

### 13. Delete the heavy-chain C-terminal lysine (K447del) — `cost`

Variant ID `COST-HC-K447del` · 1341 → **1338 bp**, 447 → **446 aa**

**Plain-language edit.** Remove the final lysine codon from the heavy chain so the protein ends
`...TQKSLSLSLG` instead of `...TQKSLSLSLGK`. This is the **only length change proposed in this
document**.

**Before → after:**

```
BEFORE  DNA  5'-...acccagaagtccctgtccctgtccctggga AAG-3'   1341 bp
        AA       ...T Q K S L S L S L G  K                 447 aa
AFTER   DNA  5'-...acccagaagtccctgtccctgtccctggga ---3'    1338 bp
        AA       ...T Q K S L S L S L G                    446 aa
```

**Scientific rationale.** C-terminal lysine heterogeneity is one of the most pervasive and least
useful sources of charge-variant complexity in therapeutic IgG manufacturing. Endogenous CHO
carboxypeptidase B-like activity clips the terminal Lys during culture and especially during late-
stage/high-viability fed-batch, but it does so **incompletely and variably**. The result is a product
that is a mixture of K0, K1 and K2 species (zero, one or two lysines across the two heavy chains)
whose ratio drifts with bioreactor run conditions, harvest timing, and scale.

Consequences that cost money:
- **Charge-variant polishing.** The K0/K1/K2 mixture broadens the cation-exchange profile, forcing
  wider acceptance windows or an additional polishing step to hold the basic-variant specification.
- **Comparability burden.** Because the ratio is process-sensitive, every scale-up, site transfer or
  process change requires a charge-variant comparability exercise purely to defend an attribute that
  has no clinical meaning.
- **Lot-release analytics.** icIEF/CEX release testing and its investigations are recurring QC cost.

Deleting the codon makes the attribute **constitutively K0** and removes the heterogeneity at
source. C-terminal Lys is not required for FcRn binding, FcγR binding, CDC, thermal stability or
PK; it is removed in circulation *in vivo* anyway by serum carboxypeptidases, so the K0 form is what
the patient is exposed to regardless. Multiple approved therapeutic antibodies are expressed with
the C-terminal Lys genetically removed.

**Status.** ✅ Recommended as an **optional protein-level edit**, verified: 1338 bp translating to
the USAN HC minus the terminal Lys, N297 sequon intact. It is "optional" only in the regulatory
sense — for a biosimilar-style filing, deleting K447 changes the primary sequence relative to the
reference product and must be justified; for a novel/biobetter programme it is close to free.

---

---

### 14. Preserve Asn297 and its `NST` sequon — an explicit *do-not-edit* constraint — `cancer-curing`

**Plain-language edit.** None. This improvement is a **guardrail**: N297 must survive every other
edit in this document, and it does.

**Before → after:**

```
BEFORE  DNA  5'-cgcgaggaacagttc AAC tccacctaccgc-3'
        AA       R E E Q F [N] S T Y R V        N297, sequon NST
AFTER   DNA  5'-cgcgaggaacagttc AAC tccacctaccgc-3'
        AA       R E E Q F [N] S T Y R V        UNCHANGED
```

**Scientific rationale.** Asn297 in CH2 carries the **only N-linked glycan on the entire molecule** —
confirmed by sequon scan: HC has exactly one `N-X-[S/T]` (X≠P) site, at 297; the light chain has
none. That single glycan is not decoration. It is a structural element: the biantennary complex
glycan packs into the hydrophobic cleft between the two CH2 domains and holds them in the open,
"horseshoe" conformation. Remove it (N297Q/N297A, or disrupt the sequon by mutating S298 or T299)
and the CH2 domains collapse against each other, which:

- **abolishes FcγR binding entirely**, including FcγRIIb — relevant even for IgG4, whose residual
  Fc engagement contributes to the antibody's behaviour in tissue;
- **drops CH2 thermal stability (Tm) by roughly 10 °C**, which is a direct aggregation and shelf-life
  liability and a formulation problem;
- **changes clearance and PK** through altered conformational stability and catabolism;
- **creates a new critical quality attribute** and a major regulatory comparability burden.

Aglycosylation is sometimes deliberately engineered to silence effector function, but pembrolizumab
is **already** effector-attenuated by virtue of being IgG4/S228P. Removing the glycan buys no
additional silencing that matters and costs stability. There is no version of the access/cost
argument that is served by a less stable molecule.

**What this constraint cost elsewhere in the design:** the synonymous optimiser was forbidden from
any codon change that would create a new `N-X-[S/T]` sequon anywhere, and from touching the
N297-S298-T299 codons in a way that could be read as sequon-altering. Verified across all 22
sequences in this directory: HC variants carry exactly one sequon (297), LC variants carry zero.

**Status.** ✅ Verified constraint, enforced and re-checked on every derived sequence.

---

---

## 8. Potency candidates (cancer-curing)

### 4. CDR-L1 Ser32 → Ala — affinity-maturation screening candidate — `cancer-curing`

Variant ID `AM-LC-S32A` · file `sequences_potency_delivery.fa`

**Plain-language edit.** Change one amino acid in the first light-chain binding loop: serine 32
becomes alanine. One codon changes, `TCT` → `GCT`. Length unchanged at 654 bp.

**Before → after:**

```
BEFORE  DNA  5'-tctaagggagtgtccacc TCT ggatactcctacctgcac-3'   (codon 32 = TCT, S)
        AA       SKGVST[S]GYSYLH
AFTER   DNA  5'-tctaagggagtgtccacc GCT ggatactcctacctgcac-3'   (codon 32 = GCT, A)
        AA       SKGVST[A]GYSYLH
```

**Scientific rationale.** Ser32 sits in CDR-L1 (24–38), on the periphery of the PD-1 contact
surface rather than at its centre. A polar hydroxyl at a peripheral interface position frequently
costs more in desolvation penalty and rotameric entropy than it recovers in hydrogen bonding.
Truncation to alanine is the standard first probe: if affinity improves, the hydroxyl was a liability
and the position is worth a full saturation scan; if affinity drops, the hydroxyl is a real contact
and should be left alone or extended. Either outcome is informative, which is why Ala is the right
first move rather than a speculative larger substitution. Because the change is in the light chain
and peripheral, the risk of disrupting the VH-dominated energetic hot spot of the paratope is low.

**Status.** ⚠️ Computational candidate, not validated. Pembrolizumab is already a ~30–100 pM binder,
so the realistic ceiling here is small. **Any affinity gain must be weighed against on-target
toxicity**: tighter PD-1 blockade plausibly means more immune-related adverse events, not better
tumour control. Screen by SPR (k_on/k_off, not just K_D) plus a PD-1/PD-L1 blockade reporter assay
and a primary-T-cell functional readout before any further consideration.

> Note: the supplied file carries 3 incidental silent codon changes alongside this edit
> (codons 35, 62, 66). They are synonymous and harmless but should be normalised out before the
> variant is used as a clean single-mutant comparator.

---

---

### 5. CDR-L2 Tyr57 → Phe — hydroxyl-contribution probe — `cancer-curing`

Variant ID `AM-LC-Y57F` (corrected; supersedes mislabelled `AM-LC-Y50F`) · file `sequences_potency_delivery_corrected.fa`

**Plain-language edit.** Remove a single hydroxyl group from the CDR-L2 tyrosine: Tyr57 → Phe.
Codon `TAC` → `TTC`. Length unchanged at 654 bp.

**Before → after:**

```
BEFORE  DNA  5'-ctgatctacctggcctct TAC ctggagtccggagttcct-3'   (codon 57 = TAC, Y)
        AA       LIYLAS[Y]LESGVP
AFTER   DNA  5'-ctgatctacctggcctct TTC ctggagtccggagttcct-3'   (codon 57 = TTC, F)
        AA       LIYLAS[F]LESGVP
```

**Scientific rationale.** Tyr→Phe is the cleanest possible interface experiment: the aromatic ring,
its volume, and its packing geometry are preserved, and only the para-hydroxyl is deleted. It
therefore isolates the hydrogen-bonding contribution of that one -OH from everything else the
residue does. Tyrosine is massively over-represented in antibody paratopes precisely because it
contributes both hydrophobic surface and an H-bond donor/acceptor; which of the two dominates is
position-specific and not predictable from structure alone. Tyr57 lies in CDR-L2 (54–60), the
shortest and typically least energetically dominant CDR, which makes it a safe place to test the
principle. A secondary benefit: Tyr→Phe modestly reduces susceptibility to oxidative and
photochemical modification at that position, a minor developability gain.

**Status.** ⚠️ Candidate. Expect a small effect in either direction. The supplied file's `Y50F`
mutated Leu50 instead — a buried framework residue where Leu→Phe risks VL core repacking. Do not use it.

---

---

### 6. CDR-L3 Asp97 → Glu — charge-geometry extension — `cancer-curing`

Variant ID `AM-LC-D97E` (corrected; supersedes mislabelled `AM-LC-D93E`)

**Plain-language edit.** Lengthen one acidic side chain in CDR-L3 by a single methylene group:
Asp97 → Glu. Codon `GAC` → `GAG`. Length unchanged at 654 bp.

**Before → after:**

```
BEFORE  DNA  5'-tactgccagcactccaga GAC ctgcctctgacattcgga-3'   (codon 97 = GAC, D)
        AA       YCQHSR[D]LPLTFG
AFTER   DNA  5'-tactgccagcactccaga GAG ctgcctctgacattcgga-3'   (codon 97 = GAG, E)
        AA       YCQHSR[E]LPLTFG
```

**Scientific rationale.** CDR-L3 (93–101, `QHSRDLPLT`) contributes directly to the PD-1 interface.
Asp→Glu is isosteric in charge but adds ~1.3 Å of reach, which can convert a near-miss salt bridge
into a formed one, or relieve steric strain in an over-close one. It is one of the highest-yield
conservative moves in affinity maturation precisely because it perturbs geometry without perturbing
chemistry. Secondary benefit: aspartate residues followed by small flexible residues are the
substrates for **isoaspartate formation**, a well-known degradation and potency-loss pathway in
stored mAb drug product; glutamate is far less prone to the succinimide intermediate that drives it.
So this edit is simultaneously an affinity probe and a stability hedge.

**Status.** ⚠️ Candidate. The supplied file's `D93E` mutated Gln93 → Glu, introducing a new negative
charge at the CDR-L3 N-terminus rather than extending an existing one. Different experiment; not what
was intended.

---

---

### 15. CDR-H1 Tyr33 → Phe — paratope hydroxyl probe — `cancer-curing`

Variant ID `AM-HC-Y33F` · 1341 bp

**Plain-language edit.** Tyr33 → Phe in the first heavy-chain binding loop. Codon `TAC` → `TTC`.

**Before → after:**

```
BEFORE  DNA  5'-tacaccttcaccaactac TAC atgtactgggtgcgccag-3'   (codon 33 = TAC, Y)
        AA       YTFTNY[Y]MYWVRQ
AFTER   DNA  5'-tacaccttcaccaactac TTC atgtactgggtgcgccag-3'   (codon 33 = TTC, F)
        AA       YTFTNY[F]MYWVRQ
```

**Scientific rationale.** CDR-H1 (31–35, `NYYMY`) is tyrosine-dense — three of five residues are Tyr.
This is the signature of an aromatic-rich, tyrosine-driven paratope, the most common architecture in
high-affinity antibodies, where Tyr provides both the flat hydrophobic surface that complements a
protein epitope and a rotatable H-bond donor. Pembrolizumab binds the PD-1 **C′D loop**, a flexible
region that is a distinguishing feature of its epitope relative to nivolumab (which engages the
N-terminal loop). Binding a flexible loop means the paratope pays a conformational-entropy cost on
association; removing an H-bond that must be paid for with rigidity can, counter-intuitively,
improve net affinity.

Tyr→Phe at 33 tests exactly that: same shape, same hydrophobic burial, one fewer H-bond and one less
desolvation penalty. It is also the safest of the three HC CDR candidates here, because it is
conservative in volume and cannot introduce charge.

**Status.** ⚠️ Candidate. Must preserve the epitope class — any variant that shifts pembrolizumab
away from C′D-loop engagement is a different molecule with a different clinical profile, not an
improved pembrolizumab. Confirm epitope retention by competition SPR against parent, not just K_D.

---

---

### 16. CDR-H2 Asn55 → Gln — removes the N55-G56 deamidation hotspot — `cancer-curing`

Variant ID `AM-HC-N55Q` · 1341 bp

**Plain-language edit.** Asn55 → Gln inside CDR-H2. Codon `AAC` → `CAA`.

**Before → after:**

```
BEFORE  DNA  5'-ggaggaatcaacccttcc AAC ggaggaacaaacttcaac-3'   (codon 55 = AAC, N)
        AA       GGINPS[N]GGTNFN
AFTER   DNA  5'-ggaggaatcaacccttcc CAA ggaggaacaaacttcaac-3'   (codon 55 = CAA, Q)
        AA       GGINPS[Q]GGTNFN
```

**Scientific rationale.** This is the **best-justified amino-acid candidate in the entire document**,
and it is not primarily an affinity play. CDR-H2 reads `GINPSNGGTNFNEKFKN` (50–66). At positions
55–56 it contains **`N-G`** — the canonical asparagine deamidation motif.

Asn followed by Gly is the fastest-deamidating sequence context in proteins, with half-lives of days
to a few weeks at physiological pH and temperature. The mechanism: the backbone amide nitrogen of the
following residue attacks the Asn side-chain carbonyl to form a succinimide intermediate, which then
hydrolyses to a mixture of **iso-aspartate (~3:1) and aspartate**. Glycine, having no side chain,
offers no steric hindrance to that attack, which is why `NG` is the worst case. The consequences for
a CDR-resident `NG`:

- **Charge change.** Asn → Asp/isoAsp converts a neutral residue to a negative one *inside the
  paratope*, which routinely causes order-of-magnitude potency loss.
- **Backbone change.** isoAsp inserts an extra methylene into the backbone, reorganising loop geometry.
- **Time-dependent, condition-dependent loss.** Deamidation proceeds during cell culture, during
  purification holds, and throughout shelf life, so potency drifts between manufacture and administration.
- **A permanent analytical burden.** `NG` in a CDR must be monitored as a critical quality attribute
  by peptide mapping on every lot, with forced-degradation studies to support the specification.

Asn→Gln removes the liability completely: glutamine's longer side chain cannot form the five-membered
succinimide ring, so the deamidation pathway is structurally unavailable. Gln is also the most
conservative possible substitution — same amide chemistry, same H-bonding capability, one methylene
longer.

**Risk.** Asn55 is in a CDR and may be a direct PD-1 contact. The extra methylene could be
accommodated or could cost affinity. If N55Q loses potency, the fallback is **G56A**, which attacks
the same motif from the other side (alanine's methyl group sterically blocks succinimide formation)
and leaves Asn55 untouched. Both should be in the screen.

**Status.** ⚠️ Candidate, but the developability rationale is strong enough to justify screening it
even if affinity is merely preserved rather than improved. Assay by forced deamidation
(pH 8.5 / 40 °C time course) with peptide-map LC-MS plus SPR at each timepoint.

---

---

### 17. CDR-H3 Asp100 → Glu — charge-geometry extension — `cancer-curing`

Variant ID `AM-HC-D100E` (corrected; supersedes mislabelled `AM-HC-D99E`)

**Plain-language edit.** Asp100 → Glu in CDR-H3. Codon `GAC` → `GAG`. 1341 bp unchanged.

**Before → after:**

```
BEFORE  DNA  5'-tactactgtgccaggagg GAC taccgcttcgacatgggc-3'   (codon 100 = GAC, D)
        AA       YYCARR[D]YRFDMG
AFTER   DNA  5'-tactactgtgccaggagg GAG taccgcttcgacatgggc-3'   (codon 100 = GAG, E)
        AA       YYCARR[E]YRFDMG
```

**Scientific rationale.** CDR-H3 (99–109, `RDYRFDMGFDY`) is the dominant energetic contributor to
almost every antibody paratope — it sits at the geometric centre of the combining site, it is the
most sequence-diverse loop, and it is where affinity maturation most often pays off. Asp100 is the
second residue of that loop, adjacent to Arg99. Extending it to glutamate adds ~1.3 Å of reach
without changing charge, which can either complete a marginal salt bridge to PD-1 or relieve strain
in an over-tight one. As with #6, there is a parallel stability benefit: Asp residues in flexible
loops are isomerisation substrates, and Glu is not.

🛑 **Why the supplied variant is wrong.** `AM-HC-D99E` as supplied mutates **Arg99 → Glu** — there is
no aspartate at position 99. That is a charge *reversal* (+1 → −1) at the first residue of CDR-H3,
in the middle of the paratope. It is not a conservative affinity-maturation probe; it is a high-risk
binding-ablation experiment that would most likely destroy or substantially alter the epitope.
If an Arg99 scan is genuinely wanted it should be run as R99A/R99K/R99Q, labelled honestly, and
interpreted as an alanine-scan datapoint rather than a maturation candidate.

**Status.** ⚠️ Candidate.

---

---

### 30. Host-cell engineering, and the IgG4-versus-ADCC question stated honestly — `cancer-curing`

**Plain-language edit.** Two host-genome edits that apply to both chains' product, plus an explicit
**rejection** of the obvious-looking "add ADCC" move.

**(a) Recommended host edits — these change the cell line, not the antibody:**

| Host edit | Effect | Category of benefit |
|---|---|---|
| **GS (glutamine synthetase) knockout** | Enables MSX-free or low-MSX selection; standard for modern CHO platforms | cost |
| **BAX / BAK knockout** | Delays apoptosis in late fed-batch, extending viable culture duration and integral viable cell density | cost |
| **Glycan-pathway control** (e.g. stable α-2,6-sialyltransferase or defined mannosidase background) | Tighter, more reproducible N297 glycoprofile → narrower product-quality specification | cost |
| **FUT8 knockout (afucosylation)** | Increases FcγRIIIa affinity ~50-fold → strong ADCC | ⚠️ **see (b)** |

**(b) 🛑 The ADCC conflict — why the obvious potency edit is the wrong one.**

The intuitive "make it kill harder" move for an oncology antibody is to switch the IgG4 constant
region to IgG1, or to afucosylate the Fc, both of which recruit FcγRIIIa on NK cells and trigger
antibody-dependent cellular cytotoxicity. **For anti-PD-1 this is very likely counterproductive, and
the reason is mechanistic, not cautionary boilerplate.**

PD-1 is expressed on **the T cells the therapy exists to reactivate** — exhausted and tumour-infiltrating
CD8⁺ T cells. An anti-PD-1 antibody with strong effector function would opsonise those very cells for
NK-mediated lysis and macrophage phagocytosis. The therapy would destroy its own effector population.
This is not a hypothetical: it is precisely why pembrolizumab and nivolumab are **IgG4** and why the
hinge carries **S228P**. The IgG4 isotype was chosen to minimise FcγR engagement and complement
activation; S228P was added to prevent Fab-arm exchange, the IgG4-specific process in which half-
molecules swap between antibodies *in vivo* to create functionally monovalent, bispecific hybrids of
unpredictable activity.

Note the distinction that makes this specific rather than general: for anti-**CTLA-4**, Fc-mediated
depletion of intratumoural regulatory T cells is believed to contribute substantially to efficacy,
and ipilimumab is an IgG1. Target-cell identity, not tumour indication, determines whether effector
function helps. For PD-1, the target cell is the one you are trying to save.

**(c) If an effector-enhanced arm is pursued anyway**, it must be run as a **separate, clearly
labelled programme arm** with:
- an explicit hypothesis about *which* PD-1⁺ population is being depleted and why that is desirable
  (the only coherent version of this argument targets PD-1⁺ regulatory T cells or PD-1⁺ tumour cells
  in specific malignancies);
- flow-cytometric quantification of CD8⁺ TIL depletion in a humanised model as a **primary**
  readout, not a safety afterthought;
- the understanding that it is a **different molecule with a different mechanism**, not an improved
  pembrolizumab, and will not read across from pembrolizumab's clinical data.

**(d) Preferred non-depleting potency levers**, in priority order: affinity and kinetics (#4, #5,
#6, #15, #16, #17); pH-selective engagement for therapeutic index (#8, #9, #18, #20); biodistribution
and tumour penetration via charge moderation (#7, #19); and, if exposure is limiting, FcRn half-life
extension (M252Y/S254T/T256E or M428L/N434S) — which raises exposure per gram and is therefore
simultaneously a potency and a cost edit, though it adds its own PK and competition-with-endogenous-IgG
considerations.

**Status.** (a) is standard, recommended. (b) is a **recommendation against** the IgG1/afucosylation
swap as a default. (c) is the guard-railed version if it is pursued regardless. ⚠️ All of (d) is
candidate-level.

---

---

## 9. Delivery candidates

### 7. Framework Lys43 → Gln — light-chain surface-charge moderation — `delivery`

Variant ID `FW-LC-K43Q` (corrected; supersedes no-op `FW-LC-K42Q`)

**Plain-language edit.** Neutralise one solvent-exposed framework lysine on the light chain:
Lys43 → Gln. Codon `AAG` → `CAG`. Length unchanged at 654 bp.

**Before → after:**

```
BEFORE  DNA  5'-ctgcactggtaccagcag AAG cctggacaggctcctaga-3'   (codon 43 = AAG, K)
        AA       LHWYQQ[K]PGQAPR
AFTER   DNA  5'-ctgcactggtaccagcag CAG cctggacaggctcctaga-3'   (codon 43 = CAG, Q)
        AA       LHWYQQ[Q]PGQAPR
```

**Scientific rationale.** This is a **biodistribution** edit, which is why it is tagged `delivery`
rather than `cancer-curing`. Antibody variable-domain surface charge is one of the strongest
predictors of non-specific tissue binding and of clearance rate. High positive patch density drives
(i) electrostatic adsorption to negatively charged cell-surface glycosaminoglycans and extracellular
matrix, which sequesters antibody in healthy perivascular tissue, and (ii) faster pinocytic uptake
and lysosomal catabolism, shortening half-life. Both effects reduce the fraction of dose that
reaches tumour interstitium — the limiting quantity for solid-tumour penetration. Lys→Gln removes a
formal positive charge while preserving side-chain length and hydrogen-bonding capacity, so it
lowers pI with minimal structural perturbation. A ~0.3–0.5 unit pI reduction across two or three
such substitutions is typically where measurable PK improvement begins.

Lys43 is in FR2, solvent-exposed, outside all three CDRs and away from the VL/VH interface.

**Status.** ⚠️ Candidate. Must be checked for thermostability loss (DSF/DSC) — framework charge
moderation occasionally destabilises. Also check that it does not create a new T-cell epitope.
The supplied `FW-LC-K42Q` file is byte-identical to the parent because position 42 is already Gln.

---

---

### 8. CDR-L2 Tyr57 → His — pH-dependent binding switch — `delivery`

Variant ID `PH-LC-Y57H` (corrected; the supplied `PH-LC-Y49H` edits Arg49 in FR2 instead)

**Plain-language edit.** Install a histidine as a pH sensor in the second light-chain binding loop:
Tyr57 → His. Codon `TAC` → `CAC`. Length unchanged at 654 bp.

**Before → after:**

```
BEFORE  DNA  5'-ctgatctacctggcctct TAC ctggagtccggagttcct-3'   (codon 57 = TAC, Y)
        AA       LIYLAS[Y]LESGVP
AFTER   DNA  5'-ctgatctacctggcctct CAC ctggagtccggagttcct-3'   (codon 57 = CAC, H)
        AA       LIYLAS[H]LESGVP
```

**Scientific rationale.** Histidine's imidazole has a side-chain pKa of ~6.0–6.5 — the only
proteinogenic residue whose protonation state flips across the physiologically relevant window
between blood (pH 7.4) and the solid-tumour extracellular microenvironment (pH 6.0–6.8, driven by
glycolytic lactate export and poor perfusion). Placing His at a paratope position makes the
antibody's affinity a function of local pH. Two distinct programme goals can be served by the same
chemistry, and they pull in opposite directions:

- **Tumour-selective engagement:** design so the *protonated* (acidic, tumour) form binds tighter.
  Antibody preferentially engages PD-1 inside the tumour and disengages in circulation, widening the
  therapeutic index against peripheral immune-related toxicity.
- **Recycling / antigen sweeping:** design so binding *weakens* at endosomal pH, so the antibody
  releases antigen in the sorting endosome and is recycled by FcRn, multiplying the number of PD-1
  molecules each antibody can block over its lifetime — a dose-sparing, and therefore cost-relevant,
  mechanism.

Which behaviour a given His substitution produces is not predictable *a priori*; it must be measured
by running SPR at pH 7.4 and pH 6.0 in parallel and comparing the K_D ratio. A ratio ≥ 5 is the usual
threshold for calling a pH switch real.

**Status.** ⚠️ Candidate. Note that #5 and #8 target the same residue with different chemistry — they
are **mutually exclusive** and belong in the same screening plate as alternatives.

---

---

### 9. Tyr91 → His — second pH sensor adjacent to CDR-L3 — `delivery`

Variant ID `PH-LC-Y91H` — **safe replacement for the rejected `PH-LC-Y92H`**

**Plain-language edit.** Tyr91 → His. Codon `TAC` → `CAC`. Length unchanged at 654 bp.

**Before → after:**

```
BEFORE  DNA  5'-gaggacttcgctgtgtac TAC tgccagcactccagagac-3'   (codon 91 = TAC, Y)
        AA       EDFAVY[Y]CQHSRD
AFTER   DNA  5'-gaggacttcgctgtgtac CAC tgccagcactccagagac-3'   (codon 91 = CAC, H)
        AA       EDFAVY[H]CQHSRD
```

**Scientific rationale.** Single histidine substitutions rarely produce a usable pH switch on their
own; published pH-dependent antibodies typically need **two or three** His residues acting together
to accumulate enough free-energy difference across one pH unit. Tyr91 sits immediately N-terminal to
CDR-L3 in the Tyr90-Tyr91-Cys92 motif and projects toward the antigen interface, making it the
natural partner for #8 in a combinatorial His panel (Y57H alone, Y91H alone, Y57H+Y91H double).

🛑 **Critical safety note.** The supplied file's `PH-LC-Y92H` targets **Cys92**, not a tyrosine.
Cys92 forms the conserved VL intradomain disulfide with Cys23. Mutating it to histidine abolishes
that bond, destabilises the immunoglobulin fold, leaves Cys23 unpaired and free to mispair or drive
covalent aggregation, and will with high probability eliminate antigen binding entirely. That
variant must not be synthesised. Improvement #9 shifts the edit one residue N-terminal to the
nearest genuine tyrosine, preserving the disulfide.

**Status.** ⚠️ Candidate. Confirm by non-reducing SDS-PAGE and intact mass that the disulfide
pattern is unchanged relative to parent.

---

---

### 18. CDR-H1 Tyr32 → His — primary pH-dependent binding switch — `delivery`

Variant ID `PH-HC-Y32H` · 1341 bp

**Plain-language edit.** Tyr32 → His immediately N-terminal to the CDR-H1 tyrosine cluster.
Codon `TAC` → `CAC`.

**Before → after:**

```
BEFORE  DNA  5'-ggatacaccttcaccaac TAC tacatgtactgggtgcgc-3'   (codon 32 = TAC, Y)
        AA       GYTFTN[Y]YMYWVR
AFTER   DNA  5'-ggatacaccttcaccaac CAC tacatgtactgggtgcgc-3'   (codon 32 = CAC, H)
        AA       GYTFTN[H]YMYWVR
```

**Scientific rationale.** Of the four pH-switch candidates in this document (#8, #9, #18, #20), this
is the **lead**, because the heavy chain contributes the majority of paratope buried surface area in
most antibodies, so a protonation event here has the largest lever arm on binding free energy.
The underlying biology is the same as described in #8: solid tumours run an acidic extracellular pH
of roughly 6.0–6.8 because glycolytic metabolism and poor perfusion export lactate and protons into
a poorly drained interstitium, while blood holds 7.4. Histidine (side-chain pKa ~6.0–6.5) is the only
residue that changes protonation state across that interval.

The therapeutic-index argument for anti-PD-1 specifically: immune-related adverse events arise from
PD-1 blockade on T cells **outside** the tumour — colitis, hepatitis, pneumonitis, thyroiditis,
hypophysitis. An antibody that engages PD-1 preferentially at tumour pH and disengages at 7.4 would,
in principle, concentrate pharmacology where it is wanted. That is attractive beyond toxicity: a
pH-selective molecule can potentially be dosed lower for the same intratumoural occupancy, and lower
dose is lower grams per patient, which is the most direct cost-of-access lever that exists for a mAb.

**Status.** ⚠️ Candidate, and an ambitious one. Single-His substitutions usually produce K_D ratios
well below the ≥5× threshold for a usable switch; expect to need the #18+#20 double, possibly with
#8 or #9, and expect to lose some absolute affinity at pH 6.0 relative to parent. The supplied file
also carries one incidental silent change at codon 45; normalise before use as a clean comparator.

---

---

### 19. Framework Lys84 → Gln — heavy-chain surface-charge moderation — `delivery`

Variant ID `FW-HC-K84Q` (corrected; supersedes mislabelled `FW-HC-K75Q`)

**Plain-language edit.** Lys84 → Gln in heavy-chain framework 3. Codon `AAG` → `CAG`. 1341 bp unchanged.

**Before → after:**

```
BEFORE  DNA  5'-accgcttacatggagctg AAG tccctgcagttcgatgat-3'   (codon 84 = AAG, K)
        AA       TAYMEL[K]SLQFDD
AFTER   DNA  5'-accgcttacatggagctg CAG tccctgcagttcgatgat-3'   (codon 84 = CAG, Q)
        AA       TAYMEL[Q]SLQFDD
```

**Scientific rationale.** Same mechanism as #7, applied to the heavy chain, and intended to be used
**with** #7 rather than instead of it — pI moderation is a cumulative effect and single substitutions
rarely move variable-domain pI enough to matter. Lys84 lies in FR3, solvent-exposed, well outside
CDR-H2 (50–66) and CDR-H3 (99–109), and away from the VH/VL interface.

The quantitative target: variable-domain positive-patch reduction sufficient to drop whole-molecule
pI by ~0.3–0.5 units. Below that, PK and tissue-distribution differences are usually inside assay
noise. Above ~1.0 unit, solubility and formulation behaviour start to change and the formulation
work has to be redone, so there is a window rather than a "lower is better" gradient.

A second, underrated benefit for a cost-driven programme: reducing non-specific positive-charge
interaction also tends to improve behaviour on **Protein A and cation-exchange chromatography**,
lowering nonspecific resin fouling and improving step yield. Charge engineering aimed at
biodistribution often pays for itself in downstream processing.

🛑 **Why the supplied variant is wrong.** `FW-HC-K75Q` mutates **Ser75 → Gln** — there is no lysine at
position 75 (the local sequence is `TTDSSTTTAY`, 71–80). Ser→Gln is charge-neutral and achieves
nothing for pI; it is an inert change that would consume a screening slot and produce a null result
that could be mistaken for "charge moderation does not work here."

**Status.** ⚠️ Candidate. Check Tm by DSF and check that the new Gln does not sit in a context that
creates an immunogenicity-relevant T-cell epitope.

---

---

### 20. CDR-H3 Tyr101 → His — second pH sensor in the dominant loop — `delivery`

Variant ID `PH-HC-Y101H` · 1341 bp

**Plain-language edit.** Tyr101 → His in CDR-H3. Codon `TAC` → `CAC`.

**Before → after:**

```
BEFORE  DNA  5'-tactgtgccaggagggac TAC cgcttcgacatgggcttc-3'   (codon 101 = TAC, Y)
        AA       YCARRD[Y]RFDMGF
AFTER   DNA  5'-tactgtgccaggagggac CAC cgcttcgacatgggcttc-3'   (codon 101 = CAC, H)
        AA       YCARRD[H]RFDMGF
```

**Scientific rationale.** The partner substitution to #18, and the most structurally consequential of
the four pH candidates because it sits in CDR-H3, the loop that dominates paratope energetics.
Tyr→His is a reasonable swap on steric grounds: both are aromatic/heteroaromatic ring systems of
broadly comparable size, so the substitution preserves ring stacking and shape complementarity while
making the local electrostatics pH-sensitive. That is why Tyr positions, not Ser or Ala positions,
are the usual starting points for His scanning.

**Design plan.** Build and screen as a 2×2: parent, #18 alone, #20 alone, #18+#20 double. Run SPR at
pH 7.4 and pH 6.0 on all four and compute the K_D ratio. Accept only variants that (a) reach a ratio
≥ 5, (b) retain sub-nanomolar affinity at pH 6.0, and (c) pass competition SPR against parent to
confirm the C′D-loop epitope class is unchanged.

**Status.** ⚠️ Candidate. The supplied file carries three incidental silent codon changes (102, 131,
132) alongside the intended edit; normalise before use. Note the overlap with #17 — positions 100
and 101 are adjacent, so D100E and Y101H should not be combined until each is characterised alone.

---

---

---

### 27. Package both chains for LNP-mRNA delivery as an *in vivo*-expressed antibody — `delivery`

**Plain-language edit.** Instead of manufacturing, purifying and infusing protein, deliver mRNA
encoding the light and heavy chains in lipid nanoparticles and let the patient's own cells —
predominantly hepatocytes after IV dosing — secrete the antibody.

**Construct sketch (coding lengths from this document):**

```
LC mRNA:  cap1 - 5'UTR - [signal peptide ~60 nt] - LC_opt 654 nt - [stop] - 3'UTR - polyA(~100)
HC mRNA:  cap1 - 5'UTR - [signal peptide ~60 nt] - HC_opt 1341 nt - [stop] - 3'UTR - polyA(~100)
Co-formulated at an LC:HC molar ratio tuned empirically; 2:1 to 3:1 LC-favoured is the usual start.
```

**Scientific rationale and the honest limits.**

*What it would fix.* The cost structure of a mAb is dominated by fed-batch bioreactor capacity,
Protein A resin, polishing chromatography, viral clearance, fill-finish and cold chain. mRNA-LNP
replaces almost all of that with cell-free enzymatic synthesis, which is why it is the most radical
cost-of-access lever in this document. It also removes the need for the charge-variant control that
improvements #13 and #19 exist to simplify — there is no downstream purification of the antibody at all.

*What it does not fix, and must be stated plainly.*
- **Duration.** mRNA-LNP expression peaks within 24–48 h and decays over days. Pembrolizumab is dosed
  every three or six weeks and relies on sustained PD-1 occupancy. Matching that pharmacology from a
  transient mRNA would require either frequent redosing — reintroducing cost and compliance burden —
  or a self-amplifying or circular RNA format with its own innate-immunity and manufacturing issues.
- **Two-chain stoichiometry.** Co-delivering two mRNAs means the LC:HC ratio inside each transfected
  cell is a distribution, not a number. Unbalanced expression yields free light chain (secreted,
  renally cleared, potentially immunogenic) or aggregated heavy chain. A single bicistronic construct
  with a 2A self-cleaving peptide or an IRES trades ratio control for a residual 2A tag on the
  upstream chain and is itself a product-quality decision.
- **Glycosylation.** Hepatocyte-derived antibody carries a human hepatic glycan profile at N297, not
  a CHO profile. For an IgG4 whose effector function is deliberately attenuated this is less critical
  than it would be for an ADCC-dependent IgG1, but it is still a change in a critical quality
  attribute, with unknown PK and immunogenicity consequences.
- **Immunogenicity and redosing.** The LNP itself (particularly PEG-lipid) and the expressed protein
  both face anti-drug-antibody risk on repeat administration.
- **No dose control.** Once dosed you cannot stop expression. For a checkpoint inhibitor, where
  severe immune-related adverse events are managed by holding the drug, loss of the ability to stop
  dosing is a real clinical safety concern, not a theoretical one.

**Status.** 🔬 Research direction. The coding sequences in §3 are directly usable as the ORFs; the
rest is an unsolved delivery problem.

---

---

### 28. AAV dual-cassette packaging analysis — and why one vector will not fit — `delivery`

**Plain-language edit.** Evaluate AAV-mediated *in vivo* antibody gene transfer and size the
cassette honestly against the capsid limit.

**The packaging arithmetic:**

| Component | Size |
|---|---|
| AAV ITRs (2 ×) | ~290 nt |
| Promoter (CAG) | ~1,700 nt (CMV ~800, EF-1α short ~210) |
| Signal peptide | ~60 nt |
| **LC ORF (this document)** | **654 nt** |
| Linker / 2A peptide | ~66 nt |
| Signal peptide | ~60 nt |
| **HC ORF (this document)** | **1,341 nt** |
| polyA (bGH/SV40) | ~225 nt |
| **Total, single bicistronic cassette, CAG promoter** | **~4,400 nt** |
| **AAV packaging capacity** | **~4.7 kb (hard ceiling); ~4.4 kb for reliable yield** |

**Scientific rationale.** The two antibody ORFs together are only 1,995 nt — the coding sequence is
not the problem. The regulatory elements are. With a strong ubiquitous promoter the single-vector
cassette sits right on the ~4.4 kb practical ceiling, where genome truncation during packaging rises
sharply and vector potency becomes batch-variable. Three routes out:

1. **Shrink the regulatory elements.** Swap CAG (~1.7 kb) for EF-1α-short (~210 nt) or a minimal
   CMV, and use a short synthetic polyA (~50 nt). This brings the total to roughly 2.7–3.0 kb,
   comfortably inside the limit. Cost: lower and more tissue-restricted expression, which for an
   antibody that must reach therapeutic serum concentration is a serious trade.
2. **Single bicistronic cassette with a 2A peptide.** Furin-F2A is the standard architecture for
   two-chain antibodies in AAV. It guarantees both chains are made in the same cell at a fixed
   ratio — a genuine advantage over the mRNA co-delivery problem in #27 — at the cost of residual
   2A-derived amino acids on the upstream chain unless a furin site cleans them off.
3. **Dual AAV with split-intein or overlapping reconstitution.** Technically feasible but it
   multiplies dose, requires co-transduction of the same cell, and roughly squares the efficiency
   penalty. For a two-chain protein that is only ~2 kb of coding sequence, this is the wrong tool.

**Recommendation.** Route 1 + 2 combined: short promoter, furin-F2A bicistronic, short polyA, single
AAV. Keep the ORFs at the lengths in §3 — they are not the constraint and should not be shortened.

**The same honest limits as #27 apply, plus:** AAV expression is long-lived and essentially
irreversible, which for a checkpoint inhibitor is a far more serious version of the "cannot stop
dosing" problem; pre-existing anti-capsid neutralising antibodies exclude a large fraction of the
population; and hepatotoxicity at the high systemic doses needed for therapeutic antibody titres is
a known, dose-limiting, occasionally fatal toxicity.

**Scope note.** This is **gene delivery of an antibody transgene**. No viral genome, pathogen
sequence or replication-competent element is designed, specified or recommended anywhere in this
document.

**Status.** 🔬 Research direction; the packaging arithmetic above is the actionable part.

---

---

## 10. CRISPR strategy

### 21. Install the optimised LC+HC dual cassette as a single HDR knock-in at a CHO landing pad — `gene-editing`

**Plain-language edit.** Do not try to *edit* an existing integrated antibody gene into the
optimised version. Synthesise the whole optimised expression unit — promoter, LC ORF (654 bp),
polyA, promoter, HC ORF (1341 bp), polyA — and knock the entire cassette into a single defined
genomic site in CHO using SpCas9 plus a homology-directed repair donor.

**Before → after (architecture, not sequence):**

```
BEFORE   random-integration pool:  [?]--LCbaseline--[?]...[?]--HCbaseline--[?]   unknown copy no.,
                                   unknown loci, silencing-prone, clone-to-clone variable

AFTER    targeted single-copy KI:  5'HA -- Ppromoter -- LC_opt(654) -- pA --
                                           Ppromoter -- HC_opt(1341) -- pA -- 3'HA
                                   at one characterised, transcriptionally permissive locus
```

**Scientific rationale — why this is the primary path and not multiplex editing.** The optimised
design differs from the baseline at **291 codons across two genes**. There is no realistic editing
chemistry that installs 291 changes into a resident integrant:

- **Base editors** (CBE/ABE) make one transition class each within a narrow ~5 nt activity window
  per guide. The 291 changes include every substitution class and are distributed across 1995 bp.
  You would need hundreds of guides, you would get bystander edits inside the window at every site,
  and the compounded efficiency would be effectively zero.
- **Prime editing** is more flexible but installs edits serially at ~10–50% per round in CHO, with
  each round requiring selection and clonal expansion. 291 edits is not a campaign anyone finishes.
- **Sequential HDR** has the same problem multiplied by clone bottlenecks.

Synthesising 1995 bp of coding DNA costs a few hundred dollars and takes about two weeks. Installing
it as one cassette is one editing event. The arithmetic is not close.

**Secondary rationale — targeted integration is itself a cost improvement.** Random integration
produces clones with uncontrolled copy number at uncontrolled loci, which is the root cause of
(i) long cell-line development timelines spent screening thousands of clones, (ii) production
instability and silencing over the 60+ generations required for a commercial seed train, and
(iii) the regulatory burden of demonstrating genetic stability. A single-copy knock-in at a
characterised, transcriptionally active and stable locus — a "safe harbour" or a pre-installed
landing pad with a recombinase site — collapses clone screening from thousands to tens and gives a
defined, documentable genotype.

**Landing-pad option.** If the host already carries a recombinase landing pad (Bxb1 *attP*, Cre
*loxP*, Flp *FRT*), use it: RMCE integration is markedly more efficient than Cas9-HDR, avoids
double-strand breaks in the genome entirely, and is the lower-risk path. Cas9-HDR is for installing
the landing pad in the first place, or for hosts that lack one.

**Status.** ⚠️ Architecture recommendation. Locus selection must be made against the specific host
(CHO-K1 vs CHO-S vs GS-knockout derivative) — safe-harbour coordinates are not transferable between
CHO lineages.

---

---

### 22. Use high-fidelity Cas9 variants and truncated guides for every cut — `gene-editing`

**Plain-language edit.** Specify the nuclease and the guide length, not just the target sequence.
Default to an engineered high-fidelity SpCas9 — **eSpCas9(1.1)**, **SpCas9-HF1**, **HiFi Cas9
(R691A)**, or **HypaCas9** — delivered as **ribonucleoprotein**, with **17–18 nt truncated guides
(tru-gRNAs)** where the target permits.

**Before → after (method, not sequence):**

| Parameter | Default practice | Recommended here |
|---|---|---|
| Nuclease | wild-type SpCas9 | eSpCas9(1.1) / SpCas9-HF1 / HiFi Cas9 |
| Format | plasmid or lentiviral | **RNP** (pre-complexed protein + sgRNA) |
| Guide length | 20 nt | 17–18 nt truncated where on-target activity allows |
| Exposure | days (episomal expression) | hours (RNP turnover) |
| Where precision matters most | — | PE2/PE3 prime editing for ≤ 20 bp patches |

**Scientific rationale.** Wild-type SpCas9 tolerates several mismatches in the PAM-distal region of
the protospacer, which is the dominant source of off-target cleavage. The high-fidelity variants all
attack this by the same logic: they remove non-specific contacts between the protein and the
target-strand DNA backbone (SpCas9-HF1) or between the protein and the non-target strand
(eSpCas9(1.1)), raising the energetic threshold for R-loop completion. The result is that
perfectly-matched targets still cleave efficiently while mismatched ones fail to reach the
conformational state required for HNH nuclease activation. HiFi Cas9 (R691A) is the usual choice for
RNP delivery because it retains more on-target activity than the earlier variants.

Truncated guides work by a related mechanism — shortening the protospacer reduces total binding
energy, so the "excess" energy that previously allowed mismatched sites to cleave is no longer
available. Reported off-target reductions are 5,000-fold or better with little on-target loss, as
long as truncation does not drop below 17 nt.

RNP delivery matters independently: nuclease concentration peaks within hours and is degraded within
~24–48 h, versus days to weeks of expression from a plasmid or lentivirus. Off-target cleavage
accumulates with exposure time, so compressing the exposure window is one of the cheapest
specificity gains available. RNP also eliminates the risk of the Cas9 expression cassette itself
integrating into the genome — a real contaminant in a cell line intended for commercial manufacture.

**Where base/prime editing *is* appropriate.** Not for the 291-codon redesign (#21), but for small
follow-on patches: fixing a single synonymous codon found to be problematic after the fact,
installing one of the amino-acid candidates #4–#9 or #15–#20 into an already-knocked-in clone, or
making the 3 bp K447del (#13). For those, PE2/PE3 prime editing avoids a double-strand break
entirely and is the precision tool of choice.

**Status.** Methodological recommendation; applies to every guide listed in this document.

---

---

### 23. Run a genome-wide off-target screen against the actual CHO host before any guide is used — `gene-editing`

**Plain-language edit.** Treat every protospacer in this document as unvalidated until it has been
screened *in silico* against the correct CHO genome assembly and then confirmed empirically.

**Required sequence of work:**

| Stage | Method | Pass criterion |
|---|---|---|
| 1. *In silico* | Cas-OFFinder / CRISPOR against the **actual host assembly** (CHO-K1 `GCF_000223135` or the CHO-S / GS-KO derivative in use) | No off-target with ≤3 mismatches; none with ≤4 mismatches in an exon or regulatory element |
| 2. Empirical, unbiased | **GUIDE-seq** (in cells) and/or **CIRCLE-seq / Digenome-seq** (in vitro, genomic DNA) | Candidate off-target list generated without prior hypothesis |
| 3. Targeted confirmation | Amplicon deep sequencing of top 20–50 nominated sites | Indel frequency at background in the final clone |
| 4. Structural | Long-read WGS (ONT/PacBio) + karyotype/CNV on the final clone | No large deletion, inversion, translocation or on-target CNV |

**Scientific rationale.** Three failure modes make *in silico* screening necessary but not
sufficient.

*(i) The reference problem.* CHO lines are karyotypically unstable and genomically divergent — CHO-K1,
CHO-S, CHO-DG44 and GS-knockout derivatives differ by megabases of sequence, copy-number and
rearrangement. A guide screened against a CHO-K1 reference may have a perfect-match off-target in the
specific CHO-S subclone on the bench. Where it is affordable, sequence the actual working cell bank
and screen against that.

*(ii) Mismatch prediction is imperfect.* Off-target activity depends on bulge tolerance, chromatin
accessibility and PAM context in ways that homology-based prediction captures only partially.
GUIDE-seq and CIRCLE-seq find sites that *in silico* methods miss, which is why they are the
empirical gold standard.

*(iii) Large structural events.* The most consequential Cas9 artefacts in a manufacturing cell line
are not small indels at off-target sites but on-target chromosomal events — kilobase-to-megabase
deletions, inversions, and chromosome-arm loss — which short-read amplicon sequencing is blind to by
construction. Long-read whole-genome sequencing of the final clone is the only reliable detection.

**Why this matters more for a manufacturing line than for a therapeutic edit.** A CHO production
clone is cultured for 60+ generations and produces kilograms of material. An off-target edit that
confers a growth advantage will sweep the population; one that disrupts a glycosylation, apoptosis
or metabolic gene can shift product quality attributes in ways that are only detected late, during
scale-up, when the cost of starting over is highest.

**Status.** ⚠️ **None of the guides in this document has been screened.** They are design candidates.
This is the single most important caveat in the document.

---

---

### 24. Junction guides for excising or replacing a resident baseline cassette — `gene-editing`

**Plain-language edit.** If a cell line already carries the human-codon baseline cassette, cut at
both ends of the resident ORF and replace it with the optimised version, rather than building a new
line from scratch.

**Guides (from `crispr_guides.json → knockin_junction_guides`, designed against the baseline sequences):**

| Label | Chain | Strand | Protospacer (5'→3') | PAM | GC% | Score | Purpose |
|---|---|---|---|---|---|---|---|
| HC_5prime_KI | HC | + | `CAGGTGCAGCTGGTGCAGAG` | CGG | 65 | 77.5 | 5′ junction of resident HC ORF |
| HC_3prime_KI | HC | − | `TCAGGCTCTTCTGGGTGTAG` | TGG | 55 | 92.5 | 3′ junction of resident HC ORF |
| LC_5prime_KI | LC | − | `GCTCTGGGTCAGCACGATCT` | CGG | 60 | 85.0 | 5′ junction of resident LC ORF |
| LC_3prime_KI | LC | + | `CCGTGACCAAGAGCTTCAAC` | CGG | 55 | 92.5 | 3′ junction of resident LC ORF |

**Scientific rationale.** Paired cuts flanking an ORF excise it as a fragment and present two
homology-free ends, which raises HDR donor capture efficiency relative to a single cut. Two design
properties make this set work:

1. **Baseline-specific by construction.** Each protospacer matches the *baseline* sequence. Because
   the optimised ORF differs at 104 (LC) or 187 (HC) codons, the incoming donor is **not recut** by
   the same guides. This is a cut-and-paste reaction with a built-in stop: once replacement succeeds,
   the guide has no target. No silent mutation of the PAM is needed — the codon optimisation has
   already destroyed the protospacers.
2. **They scale to multi-copy integrants.** Random-integration lines often carry several cassette
   copies. Paired cutting at every copy is the only practical way to clear them, though it carries a
   corresponding risk of translocation between copies, which is exactly what the long-read WGS in
   #23 is there to detect.

**Caveat.** `HC_5prime_KI` has 65% GC, above the preferred 40–60% band, and sits at the extreme 5′ end
of the ORF where sequence options are limited. If on-target efficiency is poor, move the cut into the
flanking promoter or 5′UTR rather than forcing this guide.

**Status.** ⚠️ Design candidates; subject to #23.

---

---

### 25. Allele-specific genotyping guides and assays unique to the optimised sequence — `gene-editing`

**Plain-language edit.** Use the codon optimisation itself as the molecular barcode. Guides and
primers designed against opt-unique sequence cannot touch the baseline allele, and vice versa.

**Guides (from `crispr_guides.json → opt_genotype_guides`, matching only the optimised HC):**

| Label | Strand | Position (bp) | Protospacer (5'→3') | PAM | GC% |
|---|---|---|---|---|---|
| HC_opt_genotype | + | 0 | `CAGGTTCAGCTGGTTCAGTC` | CGG | 55 |
| HC_opt_genotype | + | 21 | `GGAGTTGAGGTTAAGAAGCC` | CGG | 50 |
| HC_opt_genotype | + | 54 | `AAGGTGTCCTGTAAGGCCTC` | TGG | 55 |
| HC_opt_genotype | + | 123 | `GGACAAGGACTGGAGTGGAT` | GGG | 55 |

Compare the first of these to the corresponding baseline sequence:

```
baseline HC 1-20   5'-CAGGTGCAGCTGGTGCAGAG-3'   (CGG PAM)
opt      HC 1-20   5'-CAGGTTCAGCTGGTTCAGTC-3'   (CGG PAM)
                          **      **     ***     6 mismatches in 20 nt
```

Six mismatches in twenty nucleotides is far beyond any plausible Cas9 cross-reactivity, so the two
alleles are cleanly separable.

**Scientific rationale.** Three practical QC problems are solved at once, at zero incremental cost:

- **Residual baseline detection.** After a replacement edit (#24), you must prove no baseline allele
  survives in the clone. Allele-specific ddPCR across opt-unique synonymous positions gives a
  quantitative answer with single-copy sensitivity.
- **Cross-contamination.** In a facility expressing multiple IgGs, the kappa constant region and the
  IgG4 constant domains are shared across products and will cross-amplify. Opt-unique spans in the
  *constant* regions — of which there are many, since most of the 291 changes lie outside the
  variable domains — give product-specific assays for the first time.
- **Copy number and zygosity.** Opt-unique probes allow absolute copy-number determination against a
  single-copy reference gene, which is a required element of the cell-line characterisation package.

**Status.** ⚠️ Design candidates; primer/probe sets still need empirical specificity validation.

---

---

### 26. Prime editing path for the 3 bp K447del and other small patches — `gene-editing`

**Plain-language edit.** For edits of ~20 bp or less — K447del (#13), or installing a single
amino-acid candidate into an existing clone — use prime editing (PE2/PE3) or a precision HDR guide
pair, not a fresh cassette build.

**Guides for K447del (from `crispr_guides.json → k447del_guides`, against the CHO-opt HC 3′ end):**

| Label | Strand | Protospacer (5'→3') | PAM | GC% | Score |
|---|---|---|---|---|---|
| HC_K447del_HDR | − | `TCAGGCTCTTCTGGGTGTAG` | TGG | 55 | 92.5 |
| HC_K447del_HDR | + | `AAGAGCCTGAGCCTGAGCCT` | GGG | 60 | 85.0 |

**HDR guides for the amino-acid candidates on the heavy chain** (computed against CHO-opt HC;
cut-to-codon distance shown):

| Target edit | Strand | Protospacer (5'→3') | PAM | Cut (bp) | Δ to codon | GC% |
|---|---|---|---|---|---|---|
| Y32H (#18) | − | `CACCCAGTACATGTAGTAGT` | TGG | 94 | 0 | 45 |
| Y33F (#15) | − | `CACCCAGTACATGTAGTAGT` | TGG | 94 | 3 | 45 |
| Y33F (#15) | + | `TCACCAACTACTACATGTAC` | TGG | 101 | 4 | 40 |
| N55Q (#16) | + | `GGAATCAACCCTTCCAACGG` | AGG | 163 | 0 | 55 |
| N55Q (#16) | − | `AAGTTTGTTCCTCCGTTGGA` | AGG | 162 | 1 | 45 |
| D100E (#17) | − | `GTCGAAGCGGTAGTCCCTCC` | TGG | 295 | 3 | 65 |
| Y101H (#20) | − | `GTCGAAGCGGTAGTCCCTCC` | TGG | 295 | 6 | 65 |
| K84Q (#19) | − | `AGCTGTATCATCGAACTGCA` | GGG | 259 | 9 | 45 |

**Scientific rationale.** Prime editing writes the desired sequence directly from an extended guide
RNA using a reverse-transcriptase fusion, so it requires **no double-strand break and no donor
template**. That removes the two largest sources of artefact in cassette-scale editing: NHEJ indels
at the cut site, and random integration of the donor elsewhere in the genome. For a 3 bp deletion
such as K447del, prime editing is both cleaner and faster than building and screening a new
integrant. PE3 (adding a nicking guide on the opposite strand) raises efficiency several-fold at
some cost in indel byproducts; PE3b, which nicks only after the edit is installed, recovers most of
that specificity.

The division of labour across this document is therefore: **#21 cassette knock-in for the 291-codon
redesign; #26 prime editing for everything small.** Choosing the wrong tool for either is the most
common way these programmes waste a year.

**Status.** ⚠️ Design candidates; pegRNA design (PBS and RT-template lengths) still needs
optimisation empirically — it is strongly sequence-context dependent and not reliably predictable.

---

---

### 10. Light-chain-specific guide RNA set: cassette junctions, HDR loci, and allele-specific genotyping — `gene-editing`

**Plain-language edit.** Not a change to the antibody — a change to how the light-chain gene is
installed and verified. Three guide classes, all SpCas9/NGG, all drawn from or computed against the
sequences in this directory.

**(a) LC cassette junction guides** (from `crispr_guides.json → knockin_junction_guides`), for
excising or replacing a resident baseline LC cassette:

| Label | Strand | Protospacer (5'→3') | PAM | GC% | Purpose |
|---|---|---|---|---|---|
| LC_5prime_KI | − | `GCTCTGGGTCAGCACGATCT` | CGG | 60 | Cut at LC ORF 5′ junction |
| LC_3prime_KI | + | `CCGTGACCAAGAGCTTCAAC` | CGG | 55 | Cut at LC ORF 3′ junction |

**(b) LC HDR guides for the amino-acid loci introduced in #4–#9** (computed against the CHO-opt LC;
cut site within 3 bp of the target codon wherever possible):

| Target edit | Strand | Protospacer (5'→3') | PAM | Cut (bp) | Δ to codon | GC% |
|---|---|---|---|---|---|---|
| S32A (#4) | − | `CAGGTAGGAGTATCCAGAGG` | TGG | 94 | 0 | 55 |
| S32A (#4) | + | `TCTAAGGGAGTGTCCACCTC` | TGG | 91 | 3 | 55 |
| Y57F / Y57H (#5, #8) | − | `AACTCCGGACTCCAGGTAAG` | AGG | 169 | 0 | 55 |
| Y57F / Y57H (#5, #8) | + | `GATCTACCTGGCCTCTTACC` | TGG | 168 | 1 | 55 |
| D97E (#6) | − | `GAATGTCAGAGGCAGGTCTC` | TGG | 289 | 0 | 55 |
| K43Q (#7) | + | `CACTGGTACCAGCAGAAGCC` | TGG | 127 | 0 | 60 |
| Y91H (#9) | − | `GAGGCAGGTCTCTGGAGTGC` | TGG | 281 | 10 | 65 |

**(c) LC genotyping.** Because the CHO-opt LC differs from the baseline LC at 104 codons, primer and
probe sets can be made **allele-specific without any added tag sequence**. Use opt-unique junction
spans for ddPCR copy-number and for confirming that no baseline allele persists.

**Scientific rationale.** Antibody light-chain ORFs are the hardest part of a cassette to genotype,
because kappa constant region is identical across every IgG in a facility and will cross-amplify
from any contaminating construct. Designing primers across opt-unique synonymous positions solves a
real cross-contamination QC problem for free — the codon optimisation has already created a unique
molecular barcode distributed across the whole ORF. For HDR, cut-to-edit distance is the dominant
determinant of knock-in efficiency: conversion tracts fall off steeply beyond ~10 bp from the cut,
which is why every guide above is selected for Δ ≤ 10 bp and most for Δ ≤ 3 bp.

**Status.** ⚠️ Design candidates only — no CHO-K1/CHO-S off-target screen has been run. See #23.

---

Reference: 447 aa / 1341 bp. VH 1–120, CH1 121–218, hinge 219–230, CH2 231–340, CH3 341–447.

---

---

## 11. Expression-unit context

### 29. Tune the non-coding context: Kozak, signal peptides, UTRs, polyA and LC:HC ratio — `cost`

**Plain-language edit.** Optimise everything around the two ORFs, which this document has so far
treated as fixed. The coding sequences stay at 654 bp and 1341 bp; only the flanking elements change.

**Before → after (expression-unit architecture):**

```
BEFORE   [CMV]-[generic Kozak]-[default SP]-LC_opt(654)-[SV40 pA]
         [CMV]-[generic Kozak]-[default SP]-HC_opt(1341)-[SV40 pA]      1:1 cassette ratio

AFTER    [strong P]-[GCCACCATGG]-[SP screened]-LC_opt(654)-[optimised 3'UTR + pA]
         [weaker P]-[GCCACCATGG]-[SP screened]-HC_opt(1341)-[optimised 3'UTR + pA]
         LC:HC transcript ratio tuned to ~2:1 - 3:1 in favour of LC
```

**Scientific rationale.**

*Kozak context.* The strong mammalian Kozak consensus `GCCACC**ATG**G` — specifically a purine at
−3 and G at +4 — can change initiation efficiency several-fold. It is one line of sequence and it is
routinely left at whatever the cloning vector supplied.

*Signal peptide.* The secretion signal is not neutral. Signal peptide choice affects
co-translational translocation efficiency, signal-peptidase cleavage fidelity, and therefore both
titer and N-terminal product heterogeneity (incompletely cleaved signal peptide is a real, reportable
product-quality defect). Screening 5–10 signal peptides per chain, including the native and several
heterologous options, is a cheap, high-yield experiment. Budget ~60 nt per chain.

*LC:HC ratio — the highest-leverage item here.* Correct IgG assembly requires light chain in molar
excess. Insufficient LC leaves heavy chain bound to BiP in the ER, triggering the unfolded protein
response, aggregation and apoptosis; excess LC is secreted harmlessly as free light-chain dimers.
The asymmetry means the optimum is **LC-favoured, typically 2:1 to 3:1 at the transcript level**, and
that getting it wrong in the HC-favoured direction is far more damaging than getting it wrong the
other way. Ratio is set by promoter strength, cassette copy number and cassette orientation — all
design-time choices that cost nothing to get right and are expensive to fix later.

*3′UTR and polyA.* Transcript half-life is set largely in the 3′UTR; a well-chosen UTR plus a strong
polyA signal (bGH) measurably raises steady-state mRNA.

**Why `cost` and not `gene-editing`.** Every element here acts on titer and product quality —
grams per litre and batch success rate — which is the cost lever. None of it changes the molecule.

**Status.** Standard practice, included because it is routinely under-specified and because it
interacts directly with the codon work in #1–#3 and #11–#12: optimising elongation while leaving
initiation unoptimised wastes most of the available gain.

---

---

## 12. Edit registry — all thirty improvements with category tags

| # | Chain | Improvement | Category |
|---|---|---|---|
| **1** | LC | CHO codon re-optimisation of the LC ORF (104 synonymous changes) | `cost` |
| **2** | LC | GC content 67.9% → 55.2%; G/C runs ≥8 nt 10 → 2 | `cost` |
| **3** | LC | Rare/disfavoured codons 8 → 0 (all CGG Arg) | `cost` |
| **4** | LC | CDR-L1 S32A affinity-maturation candidate | `cancer-curing` |
| **5** | LC | CDR-L2 Y57F hydroxyl-contribution probe | `cancer-curing` |
| **6** | LC | CDR-L3 D97E charge-geometry extension (+isoAsp hedge) | `cancer-curing` |
| **7** | LC | FR2 K43Q surface-charge / pI moderation | `delivery` |
| **8** | LC | CDR-L2 Y57H pH-dependent binding switch | `delivery` |
| **9** | LC | Y91H second pH sensor (replaces unsafe C92H) | `delivery` |
| **10** | LC | LC guide set: junction, HDR, allele-specific genotyping | `gene-editing` |
| **11** | HC | CHO codon re-optimisation of the HC ORF (187 synonymous changes) | `cost` |
| **12** | HC | GC 66.0% → 55.0%; 13 rare codons → 0; G/C runs ≥8 nt 13 → 1 | `cost` |
| **13** | HC | K447del — C-terminal Lys removal, 1341 → 1338 bp | `cost` |
| **14** | HC | Preserve N297 NST sequon (explicit do-not-edit constraint) | `cancer-curing` |
| **15** | HC | CDR-H1 Y33F paratope hydroxyl probe | `cancer-curing` |
| **16** | HC | CDR-H2 N55Q — removes N55-G56 deamidation hotspot | `cancer-curing` |
| **17** | HC | CDR-H3 D100E charge-geometry extension | `cancer-curing` |
| **18** | HC | CDR-H1 Y32H primary pH-dependent binding switch | `delivery` |
| **19** | HC | FR3 K84Q surface-charge / pI moderation | `delivery` |
| **20** | HC | CDR-H3 Y101H second pH sensor | `delivery` |
| **21** | both | Dual-cassette HDR / landing-pad knock-in of the full optimised unit | `gene-editing` |
| **22** | both | High-fidelity Cas9 (eSpCas9/HF1/HiFi) + tru-gRNAs + RNP delivery | `gene-editing` |
| **23** | both | Genome-wide CHO off-target screen: in silico → GUIDE-seq/CIRCLE-seq → long-read WGS | `gene-editing` |
| **24** | both | Junction gRNAs to excise/replace a resident baseline cassette | `gene-editing` |
| **25** | both | Allele-specific genotyping guides and ddPCR assays unique to the opt sequence | `gene-editing` |
| **26** | both | Prime-editing path for K447del and single-AA patches | `gene-editing` |
| **27** | both | LNP-mRNA delivery of both chains (ORFs reusable as-is) | `delivery` |
| **28** | both | AAV packaging analysis: furin-F2A bicistronic, short promoter/polyA | `delivery` |
| **29** | both | Kozak, signal peptide, UTR/polyA and LC:HC ratio tuning | `cost` |
| **30** | both | Host-cell engineering (GS/BAX-BAK/glycan KO); reject default IgG1-ADCC swap | `cancer-curing` |

**Category totals:** `cost` 7 · `delivery` 8 · `gene-editing` 7 · `cancer-curing` 8 — **30 total**.

**Sequence-changing vs. method/architecture:**

| Type | Improvements | Count |
|---|---|---|
| Synonymous DNA changes only (protein identical) | 1, 2, 3, 11, 12 | 5 |
| Amino-acid-changing candidates (⚠️ unvalidated) | 4, 5, 6, 7, 8, 9, 15, 16, 17, 18, 19, 20 | 12 |
| Length-changing | 13 (−3 bp) | 1 |
| Explicit do-not-edit constraint | 14 | 1 |
| Method, architecture or host-cell | 10, 21–30 | 11 |

---

## 13. Cost linkage — edit class → mechanism → cost lever

| Edit class | Improvements | Mechanism | Expected cost lever |
|---|---|---|---|
| CHO codon optimisation | 1, 11 | tRNA-pool matching → faster, cleaner elongation; less ERAD loss | **Titer (qP) ↑** → fewer bioreactor runs per kg → COGs/g ↓ |
| GC and secondary-structure cleanup | 2, 12 | Fewer mRNA hairpins; better 43S scanning; fewer synthesis failures | **Titer ↑**, construct turnaround ↓, **failed/atypical batches ↓** |
| Rare-codon clearance | 3, 12 | No ribosome queuing or no-go decay at CGG clusters | **Titer ↑**, truncated-species impurities ↓ → polishing ↓ |
| C-terminal Lys deletion | 13 | Removes K0/K1/K2 charge heterogeneity at source | **Polishing steps / CEX width ↓**, icIEF release burden ↓, comparability ↓ |
| Deamidation-hotspot removal | 16 | No CDR N→isoAsp conversion during culture, hold or shelf life | **Potency-loss rejections ↓**, forced-degradation and CQA monitoring ↓ |
| Surface-charge moderation | 7, 19 | Lower non-specific electrostatic binding; better resin behaviour | **Protein A / CEX step yield ↑**, dose per patient ↓ |
| Targeted single-copy knock-in | 21, 24, 25 | Defined locus and copy number; stable over 60+ generations | **Cell-line development time ↓** (thousands → tens of clones), production instability ↓ |
| High-fidelity editing + off-target screen | 22, 23, 26 | Avoids silent genomic lesions that surface at scale-up | **Late-stage programme failure risk ↓** (the most expensive failure mode) |
| Non-coding context and LC:HC ratio | 29 | Initiation efficiency and correct H2L2 assembly stoichiometry | **Titer ↑**, free-LC and aggregate impurities ↓ |
| Host-cell engineering | 30 | Longer viable culture; tighter glycoprofile | **Integral viable cell density ↑**, specification width ↓ |
| pH-selective engagement | 8, 9, 18, 20 | Occupancy concentrated at tumour pH | **Dose per patient ↓** → grams per patient ↓ → price floor ↓ |
| mRNA-LNP / AAV delivery | 27, 28 | Removes fed-batch, Protein A, polishing, cold chain entirely | **Step-change COGs ↓** — and a correspondingly large set of unsolved problems |

The honest ordering: improvements 1, 2, 3, 11, 12 and 29 are near-certain, modest, compounding wins.
Improvement 13 is a certain reduction in analytical and polishing burden with a regulatory cost.
Improvements 21–26 reduce the probability of expensive late failure. Everything in the
`cancer-curing` and pH-switch sets is a hypothesis with a real chance of returning nothing.

---

## 14. Safety, off-target and regulatory notes

### 14.1 Guide RNA safety

- **No guide in this document has been screened against a CHO genome.** Every protospacer was
  designed against the antibody coding sequence in isolation. Improvement #23 is a prerequisite, not
  an option.
- Screen against the **actual host assembly** in use (CHO-K1, CHO-S, CHO-DG44 or a GS-knockout
  derivative). These lineages are genomically divergent; a clean result against one is not evidence
  for another.
- Confirm empirically by GUIDE-seq and/or CIRCLE-seq, then amplicon-sequence the nominated sites in
  the final clone, then long-read WGS for structural variants.
- Deliver as RNP with a high-fidelity Cas9 variant (#22) to compress the exposure window.

### 14.2 Molecule safety

- 🛑 `PH-LC-Y92H` as supplied destroys the conserved Cys23–Cys92 VL disulfide. **Do not build it.**
  Use improvement #9 (`PH-LC-Y91H`) instead.
- ⚠️ `AM-HC-D99E` as supplied is a charge reversal at Arg99 in CDR-H3, not a conservative Asp→Glu.
  Use improvement #17 (`AM-HC-D100E`) instead.
- ⚠️ Tighter PD-1 binding is **not automatically better**. Immune-related adverse events are
  on-target. Any affinity gain must be assessed against toxicity, not only efficacy.
- 🛑 Do not convert to IgG1 or afucosylate as a default potency move — see improvement #30(b).
- ✅ N297 and its `NST` sequon are preserved in every sequence in this directory. Keep it that way.

### 14.3 Freedom to operate and regulatory posture

**Redesigning a coding sequence for manufacturability does not by itself create freedom to operate
on the underlying antibody intellectual property.** Specifically:

- Composition-of-matter claims on a therapeutic antibody are generally drawn to the **amino-acid
  sequence**, the CDRs, or the epitope/binding-competition relationship. Changing the DNA
  synonymously leaves the claimed protein entirely unchanged. Improvements 1, 2, 3, 11 and 12 have
  **zero** FTO effect.
- Amino-acid changes (improvements 4–9, 13, 15–20) may or may not fall outside a given claim set,
  depending on claim scope, CDR-definition language, percent-identity limitations, and
  binding-competition claims. This is a question for patent counsel with the actual claim set in
  front of them, not something that can be answered from sequence analysis.
- Method-of-treatment, formulation, dosing-regimen and manufacturing-process patents are separate
  estates with their own expiry dates and their own geographies.
- Any molecule with amino-acid changes relative to the reference product is **not a biosimilar**.
  It is a new biological entity requiring a full clinical development programme. The regulatory
  arithmetic for improvements 4–9 and 15–20 is therefore completely different from that for
  improvements 1–3 and 11–12, and that difference dominates cost of development even where the
  science is attractive.
- K447del (#13) occupies a middle position: it is a single-residue deletion of a residue removed
  *in vivo* anyway. For a novel programme it is nearly free; for a biosimilar-style filing it is a
  primary-sequence difference requiring justification.

Nothing in this document constitutes legal advice, and nothing in it alleges unlawful conduct by any
company.

### 14.4 Scope limits

- No viral genome, pathogen sequence, replication-competent element, or enhancement of any
  transmissible agent is designed, specified or recommended anywhere in this document.
- Improvements 27 and 28 concern delivery of an **antibody transgene**, a well-established and
  widely published therapeutic modality.
- Editing antibody transgenes into **patient cells** (B-cell or plasma-cell engineering for
  *in vivo* antibody secretion) is deliberately **out of scope**. It is not standard for systemic
  checkpoint-inhibitor therapy, it carries uncontrollable-expression and autoimmunity risks that are
  particularly severe for a checkpoint inhibitor, and it would face substantial safety and
  regulatory barriers. It is noted here only as a research concept, and no protocol is provided.

---

## 15. Wet-lab validation plan

| Phase | Work | Readout | Gate |
|---|---|---|---|
| **0. In silico** | Off-target screen of every guide vs. host assembly; splice-site and cryptic-ORF rescan of both optimised ORFs; pI and aggregation-propensity prediction for all AA candidates | Guide shortlist; flagged sequence features | No ≤3-mismatch off-target; no new sequon; no strong cryptic splice donor |
| **1. Transient expression** | Express baseline vs. CHO-opt LC/HC pairs in CHO transient (±K447del) | Titer (ELISA/BLI), SEC monomer %, non-reducing SDS-PAGE | Opt titer ≥ baseline; monomer ≥ 95% |
| **2. Identity** | Intact and reduced mass, peptide map (≥95% coverage), N-glycan profile at N297 | Mass within 2 Da of theoretical; N297 glycan present | Protein identical to parent for improvements 1–3, 11–12 |
| **3. Charge variants** | icIEF / CEX on parent vs. K447del | K0/K1/K2 distribution | K447del constitutively K0; basic-variant peak eliminated |
| **4. Binding** | SPR vs. recombinant PD-1 at **pH 7.4 and pH 6.0** for all AA candidates; competition SPR vs. parent | k_on, k_off, K_D, pH ratio; epitope bin | Affinity within 3× of parent *and* C′D-loop epitope retained; pH ratio ≥ 5 for #8/#9/#18/#20 |
| **5. Function** | PD-1/PD-L1 blockade reporter; mixed lymphocyte reaction; primary-T-cell IFN-γ | EC₅₀ | Within 2× of parent or better |
| **6. Developability** | DSF/DSC (Tm), 40 °C and pH 8.5 forced degradation with peptide-map LC-MS, freeze-thaw, AC-SINS | Tm, deamidation rate at N55, aggregation | #16 shows measurable reduction in N55 deamidation rate; no Tm loss > 2 °C anywhere |
| **7. Editing** | Deliver top guides as RNP with HiFi Cas9; HDR/KI efficiency by ddPCR and amplicon-seq | On-target KI %, indel % | Single-copy KI confirmed; no residual baseline allele |
| **8. Off-target, empirical** | GUIDE-seq / CIRCLE-seq; amplicon-seq of top 20–50 sites; long-read WGS + CNV on final clone | Off-target indel frequency; structural variants | Background-level everywhere; no large rearrangement |
| **9. Stability** | 60-generation passage of the final clone | Titer, copy number, product quality over time | < 20% titer drift; stable copy number |
| **10. Fed-batch** | 2 L fed-batch, parent vs. optimised line | Titer, IVCD, product quality, downstream step yields | Titer improvement confirmed at scale |

Phases 1–3 answer the `cost` claims and are cheap. Phases 4–6 answer the `cancer-curing` and
`delivery` claims and are where most candidates will fail. Phases 7–10 are the `gene-editing` claims.
**Run phases 1–3 first** — they carry the highest probability of a real result per dollar.

---

## 16. Open questions

1. **Which CHO host?** Safe-harbour coordinates, codon tables and off-target profiles are all
   lineage-specific. Nothing in #21–#26 is portable until the host is fixed.
2. **Does the baseline cassette already exist in a cell line**, or is this a greenfield build? That
   determines whether #24 (replace) or #21 (fresh knock-in) is the path.
3. **Is the regulatory target a biosimilar-style product or a novel entity?** This single question
   determines whether improvements 4–9 and 15–20 are usable at all.
4. **Is the codon table used for the "CHO-opt" sequence the right one?** The design targets general
   *C. griseus* bias; a host-specific tRNA-abundance-weighted table (or a CAI/tAI-matched rather than
   max-codon approach) may perform better, and deliberately *non*-maximal codon choice at domain
   boundaries sometimes improves folding.
5. **What is the actual measured titer delta?** Everything in the cost argument rests on this and it
   has not been measured. Phase 1 is the whole programme in miniature.
6. **Is there a structure of the pembrolizumab Fv–PD-1 complex available to the programme?** All AA
   candidates here were selected from sequence and general antibody-engineering principles. With the
   complex structure, candidate selection would improve substantially and several of these would
   likely be replaced.
7. **How much affinity headroom actually exists at 30–100 pM?** At that K_D, association may already
   be diffusion-influenced and the binding may be effectively irreversible on the relevant timescale,
   in which case improved affinity cannot improve occupancy and the entire affinity-maturation set
   (#4, #5, #6, #15, #17) is chasing a number that does not translate into biology. This should be
   settled by modelling before the panel is built.
8. **Should the pH-switch set be prioritised over the affinity set?** If #7 is correct, then #8, #9,
   #18 and #20 — which change *where* binding happens rather than *how tightly* — are the only
   potency-relevant sequence edits worth the development cost.

---

## Appendix A — Representative codon changes (30 of 291)

Full per-codon record: `codon_diffs.tsv` (291 rows: 187 HC + 104 LC). The rows below span CDRs,
frameworks, constant domains and the hinge, and include every rare-codon class removed.

| Chain | AA pos | Region | AA | Baseline codon | CHO-opt codon | Note |
|---|---|---|---|---|---|---|
| LC | 5 | VL FR | T | `ACC` | `ACA` | GC-lowering synonymous swap |
| LC | 7 | VL FR | S | `AGC` | `TCC` | CHO-preferred synonymous swap |
| LC | 24 | CDR-L1 | R | `CGG` | `AGG` | rare/disfavoured codon removed |
| LC | 25 | CDR-L1 | A | `GCC` | `GCT` | GC-lowering synonymous swap |
| LC | 26 | CDR-L1 | S | `AGC` | `TCT` | GC-lowering synonymous swap |
| LC | 56 | CDR-L2 | S | `AGC` | `TCT` | GC-lowering synonymous swap |
| LC | 60 | CDR-L2 | S | `AGC` | `TCC` | CHO-preferred synonymous swap |
| LC | 95 | CDR-L3 | S | `AGC` | `TCC` | CHO-preferred synonymous swap |
| LC | 96 | CDR-L3 | R | `CGG` | `AGA` | rare/disfavoured codon removed |
| LC | 99 | CDR-L3 | P | `CCC` | `CCT` | GC-lowering synonymous swap |
| LC | 112 | CL | R | `CGG` | `CGC` | rare/disfavoured codon removed |
| LC | 113 | CL | T | `ACC` | `ACA` | GC-lowering synonymous swap |
| HC | 2 | VH FR | V | `GTG` | `GTT` | GC-lowering synonymous swap |
| HC | 5 | VH FR | V | `GTG` | `GTT` | GC-lowering synonymous swap |
| HC | 38 | VH FR | R | `CGG` | `CGC` | rare/disfavoured codon removed |
| HC | 50 | CDR-H2 | G | `GGC` | `GGA` | GC-lowering synonymous swap |
| HC | 53 | CDR-H2 | P | `CCC` | `CCT` | GC-lowering synonymous swap |
| HC | 54 | CDR-H2 | S | `AGC` | `TCC` | CHO-preferred synonymous swap |
| HC | 67 | VH FR | R | `CGG` | `CGC` | rare/disfavoured codon removed |
| HC | 98 | VH FR | R | `CGG` | `AGG` | rare/disfavoured codon removed |
| HC | 99 | CDR-H3 | R | `CGG` | `AGG` | rare/disfavoured codon removed |
| HC | 102 | CDR-H3 | R | `CGG` | `CGC` | rare/disfavoured codon removed |
| HC | 121 | CH1 | A | `GCC` | `GCT` | GC-lowering synonymous swap |
| HC | 122 | CH1 | S | `AGC` | `TCT` | GC-lowering synonymous swap |
| HC | 219 | hinge | E | `GAG` | `GAA` | GC-lowering synonymous swap |
| HC | 220 | hinge | S | `AGC` | `TCC` | CHO-preferred synonymous swap |
| HC | 231 | CH2 | A | `GCC` | `GCT` | GC-lowering synonymous swap |
| HC | 232 | CH2 | P | `CCC` | `CCT` | GC-lowering synonymous swap |
| HC | 342 | CH3 | Q | `CAG` | `CAA` | GC-lowering synonymous swap |
| HC | 343 | CH3 | P | `CCC` | `CCT` | GC-lowering synonymous swap |

---

## Appendix B — File manifest

All paths relative to `/workspace/incurable/keytruda/`.

| File | Contents |
|---|---|
| `Hamster-Wheel-Sequence-Improvements.md` | This document |
| `Hamster-Wheel-Sequence-Improvements.docx` | Rendered Word version |
| `sequences_baseline.fa` | Human-codon baseline HC (1341 bp) and LC (654 bp) |
| `sequences_cho_opt.fa` | CHO-optimised HC, LC, and HC K447del (1338 bp) |
| `codon_diffs.tsv` | All 291 per-codon before/after records |
| `crispr_guides.json` | Junction, priority, K447del and genotyping guides; rare-codon positions |
| `potency_delivery_variants.json` | Supplied AA-level variant definitions — **see §5 for corrections** |
| `sequences_potency_delivery.fa` | Supplied AA-level variant DNA |
| `sequences_potency_delivery_corrected.fa` | **Corrected** variants for improvements 5, 6, 7, 8, 9, 17, 19 |
| `corrected_variants.json` | Corrected variant metadata and recomputed HDR guides |
| `viz/lc_domain_map.png` | LC domain map with improvement sites |
| `viz/hc_domain_map.png` | HC domain map with improvement sites |
| `viz/before_after_codon_gc.png` | GC, rare-codon and G/C-run before/after |
| `viz/key_edits_comparison.png` | Side-by-side sequence view of six key edits |
| `viz/improvement_category_overview.png` | The 30 improvements by chain and category |

### Verification summary

| Sequence | Length | Translation check | GC% | Rare codons | Sequons |
|---|---|---|---|---|---|
| HC baseline | 1341 bp | = USAN HC (447 aa) ✅ | 66.0 | 13 | 1 (N297) |
| HC CHO-opt | 1341 bp | = USAN HC (447 aa) ✅ | 55.0 | 0 | 1 (N297) |
| HC CHO-opt K447del | 1338 bp | = USAN HC − K447 (446 aa) ✅ | 55.1 | 0 | 1 (N297) |
| LC baseline | 654 bp | = USAN LC (218 aa) ✅ | 67.9 | 8 | 0 |
| LC CHO-opt | 654 bp | = USAN LC (218 aa) ✅ | 55.2 | 0 | 0 |
| 7 corrected AA variants | 654 / 1341 bp | single intended AA change each ✅ | 55.0–55.4 | 0 | HC 1 (N297) / LC 0 |

---

## Closing note

Thirty improvements. Seven reduce cost with high confidence and no change to the molecule. Seven
make the genomic installation precise and auditable. Eight change where and how the antibody gets to
its target. Eight try to make it work better, and most of those will fail — which is the normal and
expected outcome of an antibody-engineering screen, and the reason they are presented as a panel
rather than a recommendation.

The part of this that is most likely to matter for access is the least glamorous: improvements 1, 2,
3, 11, 12, 13 and 29 — codons, GC content, a deleted lysine and a tuned promoter ratio. Titer and
batch success rate are what divide into cost per gram, and cost per gram is what eventually divides
into whether somebody's grandfather gets treated.

*Incurable · incurable.ai*
