# Hamster Wheel Sequence Improvements

### Thirty engineered improvements to a pembrolizumab-class anti-PD-1 antibody (IgG4κ, S228P)

![all thirty improvements](viz/improvement_category_overview.svg)

This repository holds an open, reproducible sequence-engineering review of a pembrolizumab-class checkpoint antibody: **heavy chain 447 aa / 1,341 bp**, **light chain 218 aa / 654 bp**. Thirty improvements are proposed — ten to the light chain alone, ten to the heavy chain alone, ten to both chains, the shared construct, the production host or the process around them.

Every number here was computed from the sequence files in this repository and can be recomputed by anyone. Every CRISPR guide is quoted as supplied, with its caveats. Every speculative candidate carries an explicit kill criterion. Several supplied constructs were found to be mislabelled — one of them would have destroyed a structural disulfide — and those corrections are documented rather than quietly fixed.

---

## Come help

The point of publishing this is that more people can work on it than any one team. If you want to help — you run a protein engineering group, you have SPR or primary T-cell assay capacity, you know CHO cell-line development, you work on formulation or device human factors, or you simply want to check the arithmetic — please get in touch.

Reach us through the **Contact Us** page at **https://incurable.ai**. Criticism is as welcome as collaboration; if something here is wrong, we would rather know.

---

## Category legend

| | Category | Colour | Meaning |
|---|---|---|---|
| 🟢 | **cost** | green | Manufacturability, titre, yield, analytical burden — the lever on cost per gram |
| 🔵 | **delivery** | blue | How the drug reaches and engages its target, including route and formulation |
| 🟣 | **gene editing** | purple | CRISPR work on the host or construct, including enforced non-edits |
| 🔴 | **cancer-curing potency** | red | Aimed directly at therapeutic effect in the patient |

Counts across the thirty: 🟢 cost **15** · 🔵 delivery **4** · 🟣 gene editing **7** · 🔴 cancer-curing potency **4**.

---

## 🧬 Light chain — improvements 1–10

Kappa light chain, **218 aa / 654 bp**. Vκ spans residues 1–107, Cκ spans 108–218. The structural cysteines at 23, 92, 138, 198 and 218 are protected and are never edit targets.

![Light-chain domain map with the sites of improvements 1–10 marked.](viz/lc_domain_map.svg)

*Light-chain domain map with the sites of improvements 1–10 marked.*

| # | | Category | Improvement |
|---|---|---|---|
| **1** | 🟢 | cost | Rare-codon clearance (8 rare codons removed) |
| **2** | 🟢 | cost | GC content 67.9% -> 55.2% smoothing |
| **3** | 🟢 | cost | CTG/TCC Leu-Ser CHO codon harmonization |
| **4** | 🟢 | cost | GC-run / hairpin break in VL 5' region |
| **5** | 🟢 | cost | Kozak + signal-peptide junction optimization |
| **6** | 🟣 | gene editing | Cryptic splice-donor soft removal in CL |
| **7** | 🔴 | cancer-curing potency | S32A LCDR1 affinity-maturation candidate |
| **8** | 🔵 | delivery | Y57H pH-dependent binding switch (LCDR2) |
| **9** | 🔴 | cancer-curing potency | K43Q framework charge moderation |
| **10** | 🟣 | gene editing | Opt-unique genotyping protospacers for KI QC |

### 🟢 1. Rare-codon clearance (8 rare codons removed)

`cost` · residue **12**

Eight arginine codons in the light chain are spelled with a version the hamster cell is short of. Swap each to a version the cell keeps in stock. The arginines stay arginines.

```diff
- LC R18 CCC GGC GAG CGG GCC ACC CTG | LC R65 GTG CCC GCC CGG TTC AGC GGC | LC R215 AGC TTC AAC CGG GGC GAG TGC
+ LC R18 CCT GGA GAA AGG GCT ACA CTG | LC R65 GTT CCT GCT AGA TTC TCC GGA | LC R215 TCC TTC AAC CGC GGC GAA TGC
```

**Why.** CGG is a low-abundance arginine codon in rodent cells relative to AGA/AGG/CGC, and arginine is the amino acid with the most fragmented codon box (six codons across two boxes, served by distinct tRNA isoacceptor families).

### 🟢 2. GC content 67.9% -> 55.2% smoothing

`cost` · residue **60**

Re-spell all 218 light-chain codons in the dialect that Chinese hamster ovary ribosomes read fastest, without changing a single amino acid. The protein that comes out is byte-for-byte pembrolizumab light chain; only the DNA spelling changes.

```diff
- LC 1-36 GAGATCGTGCTGACCCAGAGCCCCGCCACCCTGAGC (E I V L T Q S P A T L S) -- global GC 67.89%, GC3 100.0%
+ LC 1-36 GAGATCGTGCTGACACAGTCCCCTGCTACATTGTCC (E I V L T Q S P A T L S) -- global GC 55.20%, GC3 66.97%
```

**Why.** The supplied baseline is a maximally GC3-biased human-style synthetic gene: every third-position base is G or C (GC3 = 100.0%).

### 🟢 3. CTG/TCC Leu-Ser CHO codon harmonization

`cost` · residue **100**

Two amino acids — leucine and serine — account for more of the light chain than any others, and the baseline spells both of them in a way that is GC-heavy and over-concentrated on single tRNA pools. Harmonise them across the whole chain.

```diff
- LC Leu codons: CTG throughout (16 positions in the ORF use CTG). LC Ser codons: AGC/TCA mixed, with AGC dominant.
+ LC Leu: CTG→TTG at the harmonisation positions. LC Ser: AGC→TCC (21 positions) and AGC→TCT (11 positions), distributed by local GC context.
```

**Why.** Serine and leucine are the two six-codon amino acids, and in both cases the codons are split across two distinct codon boxes served by different tRNA isoacceptor families — AGC/AGT versus TCN for serine, CTN versus TTA/TTG for leucine.

### 🟢 4. GC-run / hairpin break in VL 5' region

`cost` · residue **25**

Near the end of the light chain the DNA has long unbroken stretches of G's and C's. Break them up with silent spelling changes so the gene is easier to synthesise and the message is easier to read.

```diff
- LC 598-654 window: longest uninterrupted G/C run 11 bp; 4 runs >=10 bp; 15 runs >=6 bp across the ORF; GC3 100.0%
+ LC 598-654 window: longest uninterrupted G/C run 8 bp; 0 runs >=10 bp; 3 runs >=6 bp across the ORF; GC3 66.97%
```

**Why.** Long G/C homopolymeric and G/C-alternating runs are the dominant failure mode in solid-phase oligonucleotide synthesis and in the PCR/Gibson assembly of synthetic gene fragments; vendors routinely quote surcharges or decline synthesis above defined run-length thresholds.

### 🟢 5. Kozak + signal-peptide junction optimization

`cost` · residue **1**

Fix the few bases right before the start codon so ribosomes load cleanly, and deliberately keep the first handful of codons slightly slow so ribosomes space themselves out instead of jamming.

```diff
- Baseline construct: vendor-default Kozak, no engineered ramp; codons 1-10 optimised to maximum-speed codons alongside the rest of the ORF.
+ 5'-GCCGCCACCATGG-3' strong Kozak (-3 purine A/G, +4 G) immediately 5' of the signal-peptide ATG; codons 2-11 of the signal peptide held at intermediat
```

**Why.** Two separate mechanisms are being engineered.

### 🟣 6. Cryptic splice-donor soft removal in CL

`gene editing` · residue **150**

Scan the gene for accidental sequences that the cell might mistake for 'cut here' splicing instructions, and gently re-spell them so they stop looking like one.

```diff
- Baseline ORF screened against the standard motif panel: GGTGAG / GGTAAG donor-like, (Y)n-NCAG|G acceptor-like, and branch-point CTRAY motifs. The GC3=
+ Zero motifs scoring above the MaxEntScan donor threshold of 6.0 bits or acceptor threshold of 6.0 bits anywhere in the 654 bp ORF; every hit softened 
```

**Why.** A synthetic intronless ORF in a mammalian expression vector is still transcribed by Pol II and still passes through the spliceosome's surveillance.

### 🔴 7. S32A LCDR1 affinity-maturation candidate

`cancer-curing potency` · residue **32**

Replace one serine in the first light-chain binding loop with an alanine, removing a hydroxyl group that may be costing binding energy. A screening candidate for a maturation panel.

```diff
- LC 29-35 GTG AGC ACC AGC GGC TAC AGC (V S T S G Y S) -- position 32 = Ser (AGC)
+ LC 29-35 GTT TCC ACA GCT GGA TAC TCC (V S T A G Y S) -- position 32 = Ala (GCT)
```

**Why.** CDR-L1 residue 32 is a canonical antigen-contact position in kappa light chains.

### 🔵 8. Y57H pH-dependent binding switch (LCDR2)

`delivery` · residue **57**

Put a histidine into the second light-chain binding loop so the antibody grips PD-1 more tightly in the acidic environment inside a tumour than in healthy tissue at neutral pH. A screening candidate, not a finished design.

```diff
- LC 54-60 CTG GAG AGC GGC GTG CCC around position 57 = Tyr (TAC)
+ LC 57 TAC → CAC (Tyr → His), all other residues unchanged, 218 aa / 654 bp retained. Construct identifier **PH-LC-Y57H**.
```

**Why.** Histidine is the only proteinogenic residue whose side-chain pKa, around 6.0-6.5 in a typical protein microenvironment, falls between the pH of a solid-tumour interstitium — commonly measured in the range 6.0-6.9, driven by aerobic glycolysis and poor perfusion — and the pH of blood and healthy interstitium at 7.3-7.4.

### 🔴 9. K43Q framework charge moderation

`cancer-curing potency` · residue **43**

Swap one surface lysine on the light-chain framework for a neutral glutamine to reduce the antibody's stickiness to healthy tissue. Candidate only.

```diff
- LC 41-46 CAG CAG AAG CCC GGC CAG (Q Q K P G Q) -- position 43 = Lys (AAG)
+ LC 41-46 CAA CAA CAA CCT GGA CAA (Q Q Q P G Q) -- position 43 = Gln (CAA)
```

**Why.** Positively charged surface patches on an antibody variable domain are a well-documented driver of non-specific tissue binding, accelerated non-target clearance and shortened half-life.

> ⚠️ IMPORTANT FINDING. The supplied variant file FW-LC-K42Q_LC_cancer-curing_654bp is translationally IDENTICAL to the baseline light chain: diffing the two translations returns zero amino-acid differences. The supplied construct therefore does not implement the edit its name claims. Separately, sequential position 42 in the baseline is glutamine already (CAG), so 'K42Q' cannot be a real edit in sequential numbering. The …

### 🟣 10. Opt-unique genotyping protospacers for KI QC

`gene editing` · residue **200**

Design CRISPR guides that recognise only the old light-chain DNA spelling and not the new one, so you can cut and eliminate any cell still carrying the old version, and prove the new one is really there.

```diff
- Baseline-specific protospacer, LC: 5'-TGCTGAACAACTTCTACCCC-3' PAM CGG (+ strand, pos0 415)
+ In the CHO-optimised LC this 20-mer is destroyed by multiple synonymous changes in the corresponding window, so the guide no longer has a target. Opti
```

**Why.** The 104 synonymous substitutions in LC-1 are not only a manufacturability gain; they are a molecular barcode.

---

## 🧪 Heavy chain — improvements 11–20

IgG4 heavy chain with the S228P hinge substitution, **447 aa / 1,341 bp** (446 aa / 1,338 bp in the K447del form). VH 1–118, CH1 119–220, hinge ~221–235, CH2 236–340, CH3 341–447. The hinge is excluded from guide design entirely and a 15 bp exclusion zone surrounds the Asn297 codon.

![Heavy-chain domain map with the sites of improvements 11–20 marked.](viz/hc_domain_map.svg)

*Heavy-chain domain map with the sites of improvements 11–20 marked.*

| # | | Category | Improvement |
|---|---|---|---|
| **11** | 🟢 | cost | Rare-codon clearance (13 rare codons removed) |
| **12** | 🟢 | cost | GC content 66.0% -> 55.0% smoothing |
| **13** | 🟢 | cost | CGG->AGA Arg recoding across constant domains |
| **14** | 🟢 | cost | GC-run breaks at 4 hairpin-prone windows |
| **15** | 🟢 | cost | K447del C-terminal Lys removal |
| **16** | 🟢 | cost | Asn297 N-glycan sequon preserved (protected non-edit) |
| **17** | 🟢 | cost | S228P hinge stabilization retained (no Fab-arm exchange) |
| **18** | 🔵 | delivery | Y32H CDR1 pH-dependent binding switch |
| **19** | 🔴 | cancer-curing potency | Y33F / D100E affinity-maturation candidates |
| **20** | 🟣 | gene editing | Cassette-junction protospacers for HC knock-in |

### 🟢 11. Rare-codon clearance (13 rare codons removed)

`cost` · residue **37**

Thirteen positions in the heavy chain use codons the hamster cell is short of — all of them arginine. Replace each with a version the cell keeps in stock. Every arginine stays an arginine.

```diff
- Flagged positions from crispr_guides.json hc_rare_aa_positions: 38, 67, 98, 99, 102, 136, 217, 255, 292, 301, 344, 409, 416.
+ HC 97-103: GCC AGG AGG GAC TAC CGC TTC (A R98 R99 D Y R102 F)
```

**Why.** CGG is a low-abundance arginine codon in rodent cells, and arginine has the most fragmented codon box of any amino acid — six codons split across two boxes served by different isoacceptor families.

### 🟢 12. GC content 66.0% -> 55.0% smoothing

`cost` · residue **120**

Re-spell all 447 heavy-chain codons into the dialect hamster cells read fastest. The antibody that comes out is identical; only the DNA instructions change.

```diff
- HC 1-36 CAGGTGCAGCTGGTGCAGAGCGGCGTGGAGGTGAAG (Q V Q L V Q S G V E V K) -- global GC 66.00%, GC3 100.0%, CpG 61.1/kb
+ HC 1-36 CAGGTTCAGCTGGTTCAGTCCGGAGTTGAGGTTAAG (Q V Q L V Q S G V E V K) -- global GC 55.03%, GC3 70.02%, CpG 37.3/kb
```

**Why.** The heavy chain carries the same GC3=100% pathology as the light chain but over twice the length, so the absolute structural burden is larger: 26 G/C runs of >=6 bp, 13 of >=8 bp and 6 of >=10 bp, with a maximum run of 12 bp, plus 82 CpG dinucleotides.

### 🟢 13. CGG->AGA Arg recoding across constant domains

`cost` · residue **216**

Across the three constant domains the heavy chain repeatedly spells arginine the hard way. Recode those to the easy spelling, which also removes a string of CG pairs the cell treats as foreign.

```diff
- HC 342-348: GGC CAG CCC CGG GAG CCC CAG (G Q P R344 E P Q)
+ HC 342-348: GGC CAA CCT AGA GAA CCT CAA (G Q P R344 E P Q)
```

**Why.** This improvement is the constant-domain half of the arginine problem and is separated from improvement #11 because the mechanism of benefit is different.

### 🟢 14. GC-run breaks at 4 hairpin-prone windows

`cost` · residue **290**

Break up the longest sticky G/C stretches in the back half of the heavy chain, including a silent change at a histidine that is critical for the antibody's long half-life. The histidine stays a histidine.

```diff
- HC 433-439 CTG CAC AAC CAC TAC ACC CAG (L H N H Y T Q) -- position 435 = His (CAC); max G/C run across ORF 12 bp
+ HC 433-439 CTG CAC AAC CAT TAC ACC CAG (L H N H Y T Q) -- position 435 = His (CAT); max G/C run across ORF 8 bp
```

**Why.** His435 (EU numbering, and sequential position 435 in this construct, which is confirmed to be His by direct translation) is one of the two histidines - with His310 - that mediate the pH-dependent binding of IgG Fc to the neonatal Fc receptor.

### 🟢 15. K447del C-terminal Lys removal

`cost` · residue **447**

Remove the single last amino acid of the heavy chain, a lysine that the cell usually chops off anyway but inconsistently. Removing it up front makes every molecule the same.

```diff
- HC C-terminus ... L S L S L G K447 DNA 3' end ...CTGAGCCTGGGCAAG (447 aa, 1,341 bp)
+ HC C-terminus ... L S L S L G DNA 3' end ...TCCCTGTCCCTGGGA (446 aa, 1,338 bp)
```

**Why.** Recombinant IgG produced in CHO is heterogeneously processed at the heavy-chain C-terminus by endogenous carboxypeptidase B-like activity, which removes the terminal lysine from a variable and lot-dependent fraction of molecules.

### 🟢 16. Asn297 N-glycan sequon preserved (protected non-edit)

`cost` · residue **297**

The heavy chain carries exactly one sugar-attachment site, at position 297. It must not be touched by any edit, ever. We are writing that down as an enforced rule rather than relying on anyone remembering it.

```diff
- HC 294-300 GAG CAG TTC AAC AGC ACC TAC (E Q F N297 S298 T299 Y) -- sequon N-S-T intact
+ HC 294-300 GAA CAA TTC AAC TCC ACA TAC (E Q F N297 S298 T299 Y) -- sequon N-S-T intact; N297 codon AAC deliberately LEFT UNCHANGED while its neighbour
```

**Why.** A direct scan of the translated heavy chain finds exactly one N-X-S/T sequon in all 447 residues, at position 297 (N-S-T), and exactly zero in the light chain.

### 🟢 17. S228P hinge stabilization retained (no Fab-arm exchange)

`cost` · residue **228**

This IgG4 antibody already carries a single engineered change in its hinge that stops the two halves of the antibody swapping with other antibodies in the blood. Keep it, and lock the nearby cysteines so no edit can disturb them.

```diff
- HC 224-232 CCC TGC CCC CCC TGC CCC GCC ... (P C226 P P228 C229 P A) -- Pro at 228 already present in the supplied baseline
+ HC 224-232 CCT TGT CCT CCT TGT CCT GCT ... (P C226 P P228 C229 P A) -- identical amino acids; six synonymous codon changes; S228P retained
```

**Why.** Wild-type human IgG4 undergoes Fab-arm exchange: the core hinge sequence Cys-Pro-Ser-Cys (CPSC) permits the inter-heavy-chain disulfides to isomerise into intra-chain disulfides, the molecule dissociates into half-molecules, and those half-molecules re-associate with half-molecules of other, unrelated IgG4 antibodies circulating in the patient.

### 🔵 18. Y32H CDR1 pH-dependent binding switch

`delivery` · residue **32**

Put a histidine into two of the heavy chain's binding loops so the antibody binds PD-1 more strongly in the acidic conditions inside a tumour than in healthy tissue. Two independent screening candidates.

```diff
- HC 29-35 GGC TAC ACC TTC ACC AAC TAC ... position 32 = Tyr (TAC) | HC 98-104 CGG GAC TAC CGG TTC GAC ATG ... position 101 = Tyr (TAC)
+ PH-HC-Y32H: position 32 TAC -> CAT (Y -> H), all else unchanged, 447 aa / 1,341 bp | PH-HC-Y101H: position 101 TAC -> CAT (Y -> H), all else unchanged
```

**Why.** Tyrosine is the single most common antigen-contact residue in antibody CDRs, and Tyr->His is the canonical pH-switch substitution because it preserves an aromatic ring and a hydrogen-bond donor while adding a side chain whose protonation state changes across the pH range that separates tumour interstitium from blood.

### 🔴 19. Y33F / D100E affinity-maturation candidates

`cancer-curing potency` · residue **100**

Three small single-letter changes in the heavy-chain binding loops, each testing a specific idea about how the antibody grips PD-1. Screening candidates, and one of the three is mis-numbered in the source files.

```diff
- Y33 HC 31-35 AAC TAC TAC ATG TAC (N Y Y M Y) | N55 HC 53-57 AAC CCC AGC AAC GGC (N P S N G) | HC 97-103 GCC CGG CGG GAC TAC CGG TTC (A R R D Y R F)
+ AM-HC-Y33F: 33 TAC->TTC (Y->F) | AM-HC-N55Q: 55 AAC->CAA (N->Q) | Intended D->E edit: the Asp is at SEQUENTIAL position 100, so the correct construct 
```

**Why.** Three distinct hypotheses.

> ⚠️ IMPORTANT NUMBERING FINDING. The supplied variant AM-HC-D99E_HC_cancer-curing_1341bp is labelled as an Asp->Glu change at position 99. Translating the baseline heavy chain shows sequential position 99 is ARGININE and sequential position 100 is ASPARTATE (CDR-H3 reads ...A97 R98 R99 D100 Y101 R102 F103...). Diffing the supplied variant against baseline shows it actually changes position 99 from R to E - that is, it de …

### 🟣 20. Cassette-junction protospacers for HC knock-in

`gene editing` · residue **1**

Define exactly where the heavy-chain gene gets inserted into the hamster cell's genome, and the CRISPR guides that cut at those two boundaries, so every production cell has the gene in the same well-behaved place.

```diff
- Random integration by selection: a transfected pool integrates the cassette at unpredictable sites and copy numbers, then high producers are screened 
+ Targeted knock-in at a characterised locus using defined 5' and 3' junction guides, yielding single-copy, defined-orientation integration with a known
```

**Why.** Random integration is the historical default in CHO cell-line development and it is the root cause of three expensive problems: clone-to-clone variability that forces screening of hundreds or thousands of clones, copy-number instability that shows up as titre decay over the 60-70 generations required to support a commercial process, and position-effect silencing driven by heterochromatin spreading and by CpG methylation of the transgene, which is itself exacerbated by the high CpG density that LC-1 and HC-1 reduce.

---

## ⚙️ Both chains, construct, host and process — improvements 21–30

Shared expression construct, production host cell, editing reagents and evidence standards. These apply to both the 654 bp light-chain and the 1,341 bp heavy-chain cassettes together.

![All thirty improvements grouped by chain and colour-coded by category.](viz/improvement_category_overview.svg)

*All thirty improvements grouped by chain and colour-coded by category.*

| # | | Category | Improvement |
|---|---|---|---|
| **21** | 🟣 | gene editing | Dual-cassette landing-pad knock-in strategy |
| **22** | 🟣 | gene editing | High-fidelity Cas9 (eSpCas9 / HF1) to cut off-targets |
| **23** | 🟣 | gene editing | Truncated 17-18nt guides for specificity |
| **24** | 🟢 | cost | Shared CAI target >0.85 for CHO |
| **25** | 🟢 | cost | CpG dinucleotide reduction |
| **26** | 🟢 | cost | PolyA / terminator hygiene, no cryptic polyA |
| **27** | 🔵 | delivery | LNP mRNA co-expression size fit (654 + 1338 bp) |
| **28** | 🔵 | delivery | AAV dual-cassette packaging limit analysis |
| **29** | 🔴 | cancer-curing potency | SPR + T-cell blockade validation assay panel |
| **30** | 🟣 | gene editing | Off-target screen + FTO/regulatory gate |

### 🟣 21. Dual-cassette landing-pad knock-in strategy

`gene editing`

Put a reusable 'docking station' into the hamster cell's genome once, then click both the heavy and light chain genes into it together, in a known place, in a known orientation, one copy each.

```diff
- Heavy and light chain cassettes co-transfected on separate plasmids or on one plasmid, integrating randomly at variable copy number and variable chain
+ One characterised landing pad containing orthogonal recombinase target sites (for example a pair of non-compatible FRT or lox variants, or a Bxb1 attP
```

**Why.** Assembled IgG output in CHO is governed less by the absolute expression of either chain than by their ratio.

### 🟣 22. High-fidelity Cas9 (eSpCas9 / HF1) to cut off-targets

`gene editing`

Use the most accurate versions of the CRISPR scissors, delivered in a form that acts briefly and then disappears, and then prove across the whole genome that nothing else got cut.

```diff
- Wild-type SpCas9 delivered as a plasmid, which expresses for days and accumulates off-target cuts; off-target assessment by in silico prediction alone
+ High-fidelity variant (SpCas9-HF1, eSpCas9(1.1), HypaCas9 or the engineered thermostable iGeoCas9 of Section 10.5) delivered as ribonucleoprotein with
```

**Why.** The high-fidelity Cas9 variants work by a common principle: wild-type SpCas9 has more non-specific DNA-binding energy than it needs for on-target cleavage, so neutralising some of the non-specific contacts raises the threshold for cleaving mismatched sites while leaving on-target activity largely intact.

### 🟣 23. Truncated 17-18nt guides for specificity

`gene editing`

Make the CRISPR guide RNAs slightly shorter than standard. Counter-intuitively, a shorter guide is fussier about matching, so it cuts the intended site and ignores near-misses.

```diff
- Standard 20-nucleotide protospacers throughout the supplied guide set, e.g. HC_5prime_KI CAGGTGCAGCTGGTGCAGAG (20 nt) PAM CGG.
+ Truncated guides of 17 or 18 nucleotides, generated by deleting 2-3 nucleotides from the 5' end only — the PAM-distal end — leaving the PAM-proximal s
```

**Why.** The result is genuinely counter-intuitive and worth stating carefully.

### 🟢 24. Shared CAI target >0.85 for CHO

`cost`

Make sure the two chains are optimised with exactly the same rulebook and end up in the same performance band, instead of being optimised separately and ending up mismatched.

```diff
- Each chain optimised independently. Baseline metrics: HC CAI 0.984, GC 66.00%, GC3 100.0%; LC CAI 0.980, GC 67.89%, GC3 100.0%. Matched by accident ra
+ A single declared specification applied to both chains, with acceptance bands rather than point targets: global GC 52-58%; GC3 60-75%; CpG <= 40/kb; m
```

**Why.** Two chains optimised under different rules will have different elongation characteristics, and because assembled IgG output depends on the ratio of the two chains, a mismatch in translational efficiency becomes a mismatch in chain supply that no amount of promoter tuning can fully correct - promoter tuning changes transcript abundance, while codon choice changes protein output per transcript, and the two are not interchangeable.

### 🟢 25. CpG dinucleotide reduction

`cost`

Reduce the number of CG letter-pairs in both genes. Cells treat dense CG as a sign of foreign DNA and respond by silencing it or by raising an immune alarm.

```diff
- HC 82 CpG (61.1/kb); LC 46 CpG (70.3/kb). Combined 128 CpG across 1,995 bp.
+ HC 50 CpG (37.3/kb); LC 21 CpG (32.1/kb). Combined 71 CpG. Net reduction 57 CpG, 44.5% fewer, with zero amino-acid change.
```

**Why.** CpG dinucleotides are suppressed in vertebrate genomes and are enriched in bacterial and viral DNA, which is why vertebrates evolved to treat CpG density as a pattern of foreign origin.

### 🟢 26. PolyA / terminator hygiene, no cryptic polyA

`cost`

Make sure each gene has one clear 'stop transcribing here' signal at its end, and that neither gene accidentally contains a premature one in the middle.

```diff
- A single vendor-default polyA signal reused on both cassettes, with no systematic scan of either ORF for internal polyadenylation hexamers.
+ Two different, strong, fully characterised polyA signals - one per cassette, so the two transcription units cannot recombine or read through into one 
```

**Why.** Premature polyadenylation inside an ORF truncates the transcript and produces a truncated protein, and it is an easy failure to introduce accidentally when raising A/T content, which is exactly what this programme does deliberately.

### 🔵 27. LNP mRNA co-expression size fit (654 + 1338 bp)

`delivery`

Check whether both antibody chains could instead be delivered as mRNA in a lipid nanoparticle, letting the patient's own cells make the antibody. The genes are small enough; the hard parts are everything else.

```diff
- Antibody manufactured in CHO bioreactors, purified, formulated, shipped cold, and injected as protein. Cost of goods is dominated by cell culture and 
+ Hypothetical alternative format: two mRNAs, one encoding the heavy chain (1,341 or 1,338 nt ORF) and one encoding the light chain (654 nt ORF), co-for
```

**Why.** Size is not the obstacle for an mRNA antibody; four other things are.

### 🔵 28. AAV dual-cassette packaging limit analysis

`delivery`

Work out whether both antibody genes could fit inside a single AAV viral vector for long-term expression. They can, but only with a compact design, and the clinical trade-offs are serious.

```diff
- No vectorised-antibody option analysed.
+ Explicit packaging arithmetic against the roughly 4.7 kb AAV genome limit, with a recommended two-vector or self-cleaving-peptide architecture and a c
```

**Why.** AAV genomes above about 4.7 kb package inefficiently and produce truncated, heterogeneous genomes, so the limit is practical rather than absolute and designs should target well under it.

### 🔴 29. SPR + T-cell blockade validation assay panel

`cancer-curing potency`

Define one fixed set of tests that every candidate must pass, run the same way every time, so that results from different improvements can actually be compared to each other.

```diff
- Each improvement validated ad hoc with whichever assay seemed appropriate, on different days, against different reference lots, with different accepta
+ A four-tier panel with pre-specified acceptance criteria, a single frozen reference lot run as a control on every plate and every chip, and a requirem
```

**Why.** The reason this is tagged cancer-curing rather than cost is that the question every one of these improvements ultimately has to answer is whether the molecule works better in a patient, and that question can only be answered by a comparable, potency-anchored measurement system.

### 🟣 30. Off-target screen + FTO/regulatory gate

`gene editing`

Keep an explicit, continuously updated record of what is patented, what is published, which edits change the molecule's regulatory identity, and which claims we are and are not making. This is research planning, not legal advice.

```diff
- Sequence engineering pursued without a documented position on patent landscape or regulatory pathway, so that a technically successful programme can t
+ A living document recording, per improvement: whether the edit changes the primary sequence relative to the reference product; which regulatory pathwa
```

**Why.** Three distinct issues are routinely conflated and should be separated.

---

## What the codon work actually did

![before and after GC](viz/before_after_codon_gc.svg)

*Local GC content in a 60 bp sliding window, baseline versus CHO-optimised, both chains.*

![key metrics](viz/key_edits_comparison.svg)

*Four manufacturability metrics side by side, before and after.*

| Metric | HC baseline | HC optimised | LC baseline | LC optimised |
|---|---|---|---|---|
| Global GC (%) | 66.00 | **55.03** | 67.89 | **55.20** |
| GC at third codon position (%) | 100.00 | **70.02** | 100.00 | **66.97** |
| CpG per kb | 61.1 | **37.3** | 70.3 | **32.1** |
| Longest G/C run (bp) | 12 | **8** | 11 | **8** |
| G/C runs ≥ 10 bp | 6 | **0** | 4 | **0** |
| Synonymous codon changes | — | 187 | — | 104 |
| Amino-acid changes | — | **0** | — | **0** |

A GC3 of exactly 100% in both baseline chains is the signature of a greedy, CAI-maximising back-translation. It is the problem, not the achievement.

---

## ⚠️ Corrections you should know about before building anything

Six supplied variant definitions name residues that do not exist at the stated positions, because the labels follow a Kabat-style convention while the sequence files are numbered sequentially. Residue identities were verified by direct translation.

| Supplied | Residue actually there | Corrected | Status |
|---|---|---|---|
| `PH-LC-Y92H` | LC 92 is **Cys** — the C23–C92 Vκ disulfide partner | `PH-LC-Y91H` | **Do not build. Excluded.** |
| `PH-LC-Y49H` | LC 49 is Arg | `PH-LC-Y57H` | Superseded |
| `AM-LC-Y50F` | LC 50 is Leu | `AM-LC-Y57F` | Superseded |
| `AM-LC-D93E` | LC 93 is Gln | `AM-LC-D97E` | Superseded |
| `FW-LC-K42Q` | LC 42 is already Gln — a no-op | `FW-LC-K43Q` | Superseded |
| `AM-HC-D99E` | HC 99 is Arg | `AM-HC-D100E` | Superseded |
| `FW-HC-K75Q` | HC 75 is Ser — a no-op | `FW-HC-K84Q` | Superseded |

Verified correct and requiring no change: `AM-HC-Y33F`, `AM-HC-N55Q`, `PH-HC-Y32H`, `PH-HC-Y101H`, `AM-LC-S32A`, `COST-HC-K447del`.

---

## Contents

- **Hamster-Wheel-Sequence-Improvements** — the full document: all thirty improvements with methodology, before/after diffs, scientific background, a subcutaneous self-administration analysis, a review of recent CRISPR editor and delivery advances, a curing-first strategy section, CRISPR protocol appendices and references.
- **viz/** — the five annotated figures: `lc_domain_map.png`, `hc_domain_map.png`, `before_after_codon_gc.png`, `key_edits_comparison.png`, `improvement_category_overview.png`.
- **CREDITS.md**

---

## Honest limits

Nothing here has been built or measured. These are designs, metrics computed from sequence, and protocols. The amino-acid candidates in particular are screening candidates — pembrolizumab already binds PD-1 with picomolar affinity, and most attempts to improve on that make things worse. Every CRISPR guide is a design candidate that has not been through genome-wide off-target screening. The strategic material is framed as hypothesis about incentives and contains no allegation that any company has acted unlawfully. None of this is medical, legal or regulatory advice.

---

Spencer Brown · Incurable · incurable.ai
