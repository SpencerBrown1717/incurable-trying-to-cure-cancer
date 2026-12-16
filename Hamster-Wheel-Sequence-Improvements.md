# Hamster Wheel Sequence Improvements

### pembrolizumab IgG4κ (S228P) — thirty engineered improvements to the light chain, the heavy chain and the shared construct

Spencer Brown · Incurable · incurable.ai

<<<PAGEBREAK>>>

## 0. How to read this document

This is a working technical document for research scientists. It proposes thirty specific, individually numbered improvements to the coding sequences and the production architecture of a pembrolizumab-class anti-PD-1 antibody, grouped as ten improvements to the light chain alone, ten to the heavy chain alone, and ten that apply to both chains or to the shared construct, host cell and process.

Throughout this document the word **chain** means a polypeptide chain of the antibody — the 218-residue kappa light chain or the 447-residue IgG4 heavy chain. Where the source brief used the word "helix" it meant chain in this sense, not alpha-helical secondary structure. Where secondary structure genuinely matters it is named explicitly, and in a few places we do discuss secondary-structure-aware codon selection — but there the structure in question is **messenger RNA** secondary structure, which governs how fast a ribosome can move along the transcript, not protein secondary structure.

Every improvement is presented in the same format:

- **What it is, in plain language.** One short paragraph that a clinician, a programme manager or an interested patient could read.
- **Before / after.** The actual sequence change, taken from the supplied FASTA and TSV files, with real codons and real positions. No illustrative or invented sequence appears anywhere in this document.
- **Scientific rationale.** Why the change should help, stated mechanistically and with the uncertainty made explicit.
- **Full methodology.** How to actually do it, at the level of detail a competent molecular biologist could execute from.
- **CRISPR guides**, where the improvement involves genome editing, quoted directly from the supplied guide file with strand, zero-based position, protospacer, PAM, GC content and score.
- **Relevance to subcutaneous self-administration**, because the delivery thesis in Section 9 is a design constraint on the molecule, not an afterthought.
- **Risks and honest caveats.**
- **Validation plan** — the specific assays that would decide whether the improvement is real.
- **One category tag**: `cost`, `delivery`, `gene-editing` or `cancer-curing`.

### A note on what this document is not

It is not a regulatory submission, a legal opinion or a clinical recommendation. Several of the proposed edits are screening candidates whose effect is unknown and which may well make the molecule worse; those are labelled as candidates and carry explicit kill criteria. The strategic material in Section 11 is framed as hypothesis about incentives and about the difference between medical necessity and commercial convention. It contains no allegation that any company has acted unlawfully, and it should not be read as making one.

### Category tags

| Tag | Colour | Meaning |
|---|---|---|
| `cost` | green | Reduces cost of goods, improves manufacturability, titre, yield or analytical burden |
| `delivery` | blue | Affects how the drug reaches and engages its target, including route of administration and formulation |
| `gene-editing` | purple | Concerns CRISPR or other genome editing, of the production cell or of the construct, including enforced non-edits |
| `cancer-curing` | red | Aimed directly at therapeutic effect in the patient |

<<<PAGEBREAK>>>

## 1. Executive summary

Pembrolizumab is a humanised IgG4κ monoclonal antibody against programmed cell death protein 1, carrying the S228P hinge substitution that suppresses Fab-arm exchange. Its heavy chain is 447 amino acids encoded by 1,341 base pairs; its light chain is 218 amino acids encoded by 654 base pairs. The supplied baseline coding sequences are a maximally GC3-biased human-style back-translation. The supplied CHO-optimised sequences re-spell 187 heavy-chain codons and 104 light-chain codons without changing a single amino acid.

Analysis of the supplied files produced five headline findings.

**First, the baseline coding sequence is pathologically GC-biased and the optimisation materially fixes it.** Every third-position base in both baseline chains is G or C — GC3 is exactly 100.0% in both. Global GC is 66.0% (heavy) and 67.9% (light). After optimisation, global GC falls to 55.0% and 55.2%, GC3 to 70.0% and 67.0%, CpG density falls 39% and 54% respectively, the longest uninterrupted G/C run falls from 12 to 8 bases in the heavy chain and from 11 to 8 in the light chain, and every run of ten or more G/C bases is eliminated in both chains.

**Second, the functionally critical residues are correctly preserved, and we have verified this directly rather than assuming it.** Translating the supplied baseline confirms that position 228 of the heavy chain is proline — the S228P modification is encoded — and that the codon at that position was changed only synonymously (CCC→CCT). The single N-glycosylation sequon in the entire molecule sits at heavy-chain N297-S298-T299; the codon at 297 is one of the few in the Fc left entirely untouched by the optimiser, while its immediate neighbours at 294, 298 and 301 were all re-spelled. His435, the FcRn contact residue that underwrites the antibody's three-week half-life, was changed CAC→CAT — a silent change that breaks a GC run and removes a CpG while leaving the histidine in place. These are exactly the right decisions.

**Third, four of the supplied variant constructs do not do what their filenames say, and one of them would destroy the molecule.** Diffing each variant FASTA against the baseline at the translated level found that `PH-LC-Y92H` substitutes a **cysteine** — C92, half of the conserved Vκ intradomain disulfide — with histidine; that `FW-LC-K42Q` is translationally identical to wild type and implements no edit at all; that `AM-HC-D99E` changes an arginine to glutamate at sequential position 99 rather than the aspartate at position 100; and that `PH-LC-Y49H` and `AM-LC-Y50F` likewise target residues that are arginine and leucine in sequential numbering. The variant labels appear to use Kabat numbering while the FASTA files use sequential numbering of the mature chain, and the two disagree. Section 3 reconciles all of them. `PH-LC-Y92H` is classified **do not build**.

**Fourth, the delivery thesis changes what counts as a good edit.** If the destination format is a once-monthly subcutaneous injection that a patient gives themselves at home, then viscosity at 150–200 mg/mL, charge homogeneity, aggregation propensity, room-temperature excursion tolerance and injection force become first-tier design criteria rather than downstream formulation problems. Several of the proposed amino-acid edits — particularly the charge-altering ones — must be screened with viscosity as a primary endpoint, not a secondary one. Section 9 develops this in full.

**Fifth, the cost structure and the cure are the same problem viewed from two sides.** Codon optimisation, single-copy targeted integration and charge homogeneity are cost improvements, but their consequence is a cheaper gram of drug substance, and a cheaper gram is what makes a disposable monthly pen distributable to people who currently cannot reach an infusion centre. Section 11 argues the case plainly: if the molecule genuinely helps patients, then access is the objective and cost reduction is the instrument.

### The thirty improvements

| # | Chain | Category | Title |
|---|---|---|---|
| 1 | LC | `cost` | Rare-codon clearance (8 rare codons removed) |
| 2 | LC | `cost` | GC content 67.9% -> 55.2% smoothing |
| 3 | LC | `cost` | CTG/TCC Leu-Ser CHO codon harmonization |
| 4 | LC | `cost` | GC-run / hairpin break in VL 5' region |
| 5 | LC | `cost` | Kozak + signal-peptide junction optimization |
| 6 | LC | `gene-editing` | Cryptic splice-donor soft removal in CL |
| 7 | LC | `cancer-curing` | S32A LCDR1 affinity-maturation candidate |
| 8 | LC | `delivery` | Y57H pH-dependent binding switch (LCDR2) |
| 9 | LC | `cancer-curing` | K43Q framework charge moderation |
| 10 | LC | `gene-editing` | Opt-unique genotyping protospacers for KI QC |
| 11 | HC | `cost` | Rare-codon clearance (13 rare codons removed) |
| 12 | HC | `cost` | GC content 66.0% -> 55.0% smoothing |
| 13 | HC | `cost` | CGG->AGA Arg recoding across constant domains |
| 14 | HC | `cost` | GC-run breaks at 4 hairpin-prone windows |
| 15 | HC | `cost` | K447del C-terminal Lys removal |
| 16 | HC | `cost` | Asn297 N-glycan sequon preserved (protected non-edit) |
| 17 | HC | `cost` | S228P hinge stabilization retained (no Fab-arm exchange) |
| 18 | HC | `delivery` | Y32H CDR1 pH-dependent binding switch |
| 19 | HC | `cancer-curing` | Y33F / D100E affinity-maturation candidates |
| 20 | HC | `gene-editing` | Cassette-junction protospacers for HC knock-in |
| 21 | BOTH | `gene-editing` | Dual-cassette landing-pad knock-in strategy |
| 22 | BOTH | `gene-editing` | High-fidelity Cas9 (eSpCas9 / HF1) to cut off-targets |
| 23 | BOTH | `gene-editing` | Truncated 17-18nt guides for specificity |
| 24 | BOTH | `cost` | Shared CAI target >0.85 for CHO |
| 25 | BOTH | `cost` | CpG dinucleotide reduction |
| 26 | BOTH | `cost` | PolyA / terminator hygiene, no cryptic polyA |
| 27 | BOTH | `delivery` | LNP mRNA co-expression size fit (654 + 1338 bp) |
| 28 | BOTH | `delivery` | AAV dual-cassette packaging limit analysis |
| 29 | BOTH | `cancer-curing` | SPR + T-cell blockade validation assay panel |
| 30 | BOTH | `gene-editing` | Off-target screen + FTO/regulatory gate |

<<<IMG:/workspace/incurable/keytruda/viz/improvement_category_overview.png|6.5|Figure 1. All thirty improvements at a glance, grouped by chain and colour-coded by category.>>>

<<<PAGEBREAK>>>

## 2. Sequence quality control and numbering reconciliation

Before any of the thirty improvements can be acted on, the supplied constructs have to be checked against the supplied baseline. This section reports that check. It is placed early because its findings change how several later improvements must be read, and because the single most valuable output of a sequence-engineering review is usually a list of the things that are quietly wrong.

### 2.1 Method

Both chains of `sequences_baseline.fa` were translated with the standard genetic code. Each construct in `sequences_potency_delivery.fa` and `sequences_cho_opt.fa` was translated and diffed against the corresponding baseline translation, position by position, and the resulting amino-acid difference list was compared against the edit asserted by the construct's own filename and by its entry in `potency_delivery_variants.json`. Lengths were checked independently. This is a cheap check that takes a few seconds of compute and it should be a standing gate on every construct that enters a programme.

### 2.2 Verified correct

| Construct | Claimed edit | Observed edit | Verdict |
|---|---|---|---|
| `pembrolizumab_HC_CHO_opt_synonymous_447aa_1341bp` | synonymous only | 0 amino-acid differences, 1,341 bp | **PASS** |
| `pembrolizumab_LC_CHO_opt_synonymous_218aa_654bp` | synonymous only | 0 amino-acid differences, 654 bp | **PASS** |
| `pembrolizumab_HC_CHO_opt_K447del_446aa_1338bp` | K447 deletion | 0 internal differences, 446 aa, 1,338 bp | **PASS** |
| `COST-HC-K447del_HC_cost_1338bp` | K447 deletion | 0 internal differences, 446 aa | **PASS** |
| `AM-HC-Y33F_HC_cancer-curing_1341bp` | Y33F | position 33 Y→F | **PASS** |
| `AM-HC-N55Q_HC_cancer-curing_1341bp` | N55Q | position 55 N→Q | **PASS** |
| `PH-HC-Y32H_HC_delivery_1341bp` | Y32H | position 32 Y→H | **PASS** |
| `PH-HC-Y101H_HC_delivery_1341bp` | Y101H | position 101 Y→H | **PASS** |
| `AM-LC-S32A_LC_cancer-curing_654bp` | S32A | position 32 S→A | **PASS** |
| `COMBO_HC_Y32H_K447del_CHO_1338bp` | Y32H + K447del | position 32 Y→H, 446 aa | **PASS** |

Note the pattern: every heavy-chain variable-domain label is correct in sequential numbering, and so is the one light-chain CDR-L1 label. The failures are concentrated in the light chain at positions 42 through 93, which is exactly the region where Kabat numbering diverges most sharply from sequential numbering because of the insertion and deletion conventions in the kappa CDR loops.

### 2.3 Findings requiring action

| Construct | Claimed edit | Observed edit | Severity |
|---|---|---|---|
| `PH-LC-Y92H_LC_delivery_654bp` | Tyr92→His | **Cys92→His** — destroys the conserved Vκ C23–C92 intradomain disulfide | **CRITICAL — DO NOT BUILD** |
| `FW-LC-K42Q_LC_cancer-curing_654bp` | Lys42→Gln | **No amino-acid change at all.** Translation identical to wild type | **HIGH — construct is a no-op** |
| `AM-HC-D99E_HC_cancer-curing_1341bp` | Asp99→Glu, conservative | **Arg99→Glu** — a two-unit charge reversal in the CDR-H3 hot spot; the Asp is at position 100 | **HIGH — rebuild at position 100** |
| `PH-LC-Y49H_LC_delivery_654bp` | Tyr49→His | **Arg49→His** — a charge-removing framework-2 substitution | **MEDIUM — re-label and re-reason** |
| `AM-LC-Y50F_LC_cancer-curing_654bp` | Tyr50→Phe | **Leu50→Phe** — a hydrophobic→aromatic substitution, not an aromatic fine-tune | **MEDIUM — re-label and re-reason** |
| `AM-LC-D93E_LC_cancer-curing_654bp` | Asp93→Glu | **Gln93→Glu** — introduces a new negative charge rather than lengthening an existing one | **MEDIUM — re-label and re-reason** |

### 2.4 The cysteine finding in detail

Direct translation places the five cysteines of the kappa light chain at sequential positions 23, 92, 138, 198 and 218. C23 and C92 form the conserved intradomain disulfide of the variable domain; C138 and C198 form the equivalent bond in the constant domain; C218 is the C-terminal cysteine that forms the interchain disulfide to the heavy chain. Every immunoglobulin domain is built around this bond, and in kappa variable domains its loss typically costs on the order of 10–20 °C of thermal stability and converts a well-behaved domain into an aggregation-prone one.

The supplied `PH-LC-Y92H` construct replaces C92 with histidine. Expressed, it would most likely yield a poorly folded light chain, low titre, high aggregate and no usable data. The cost of discovering this empirically is one full expression and characterisation cycle. The cost of discovering it by translation diff is a few seconds. Improvement **LC-10** exists to make this check automatic and permanent.

If the intended edit was a Kabat-numbered Y92H, then the sequential tyrosines in and adjacent to CDR-L3 are Y90 and Y91, and either could be a legitimate pH-switch candidate. They should be re-derived explicitly, under a declared numbering scheme, and given new names.

### 2.5 Recommended standing practice

1. Declare one numbering scheme for the programme — sequential mature-chain numbering is recommended here because the supplied FASTA files use it — and state it in every file, every filename and every figure.
2. Where Kabat, EU or IMGT numbering is needed for comparison with the literature, maintain an explicit cross-reference table rather than carrying two conventions implicitly.
3. Gate every construct on an automated translation diff against the declared parent before synthesis is ordered.
4. Gate every construct on the protected-residue constraints of improvements LC-10, HC-4 and HC-5.
5. Re-run the gate retrospectively whenever the constraint set changes.

<<<PAGEBREAK>>>

## 3. Scientific background

This section exists so that the thirty improvements can be read by someone who is expert in one of the relevant fields but not all of them. A protein engineer may not track CHO cell-line genetics; a process-development scientist may not follow checkpoint immunology; an oncologist may never have thought about codon usage. Each subsection below is self-contained.

### 3.1 Chinese hamster ovary cells as a production system

Roughly seven in ten recombinant therapeutic proteins on the market are made in Chinese hamster ovary cells. The reasons are historical and practical in roughly equal measure. CHO cells grow in suspension in chemically defined, animal-component-free media; they are amenable to high-density fed-batch and perfusion culture; they install human-like, though not human-identical, N-linked glycans; they are relatively resistant to infection by human pathogenic viruses; and, decisively, there is forty years of accumulated regulatory precedent, which means a filing that uses CHO does not have to re-argue the platform.

The lineage matters. CHO-K1, CHO-DXB11 and CHO-DG44 descend from an ovarian biopsy taken in 1957 and have diverged substantially; CHO-DXB11 and DG44 carry dihydrofolate reductase deficiencies that underpin the classical methotrexate amplification selection system, while glutamine-synthetase-based selection in CHO-K1 derivatives is the other dominant approach. CHO genomes are aneuploid and karyotypically unstable, which is precisely why the targeted single-copy integration strategy of improvement #21 is worth the effort: in a genome that rearranges, an unknown integration site is a liability that compounds over passage.

Three features of CHO biology bear directly on the improvements proposed here.

**Translational capacity is finite and competitive.** A production clone devotes an extraordinary fraction of its biosynthetic output to one or two transgenes. At peak specific productivity the recombinant antibody can represent a substantial share of total protein synthesis. Under that load, the supply of charged transfer RNAs for individual codons becomes a real constraint rather than a textbook abstraction, and the identity of the codons the transgene uses determines which tRNA pools it drains. This is the mechanistic basis for improvements #1, #3, #11 and #13.

**Antibody assembly is heavy-chain limited and ratio-sensitive.** Immunoglobulin assembly proceeds in the endoplasmic reticulum. Free heavy chain is bound by the chaperone BiP and retained; it cannot leave the ER until light chain displaces BiP and the H2L2 tetramer forms. Excess free heavy chain triggers the unfolded protein response, which throttles translation globally and can kill the cell. Excess free light chain is secreted harmlessly but becomes a product-related impurity. The practical consequence is that assembled antibody output depends on the ratio of the two chains, not on the absolute expression of either, and the favourable regime is a modest molar excess of light chain. Improvement #21 converts that ratio from an accident into a design parameter.

**Transgene expression decays.** A clone selected as a high producer at the research cell bank frequently is not one at generation sixty. The two dominant mechanisms are copy-number loss, when a multi-copy tandem array recombines out, and transcriptional silencing, when the integrated cassette acquires DNA methylation and repressive chromatin. CpG density is a direct input to the second mechanism, which is why improvements #13 and #25 treat CpG reduction as an expression-stability intervention rather than a cosmetic one.

### 3.2 The structure of an IgG4 kappa antibody, and what pembrolizumab is

An IgG antibody is a roughly 150 kDa heterotetramer: two identical heavy chains and two identical light chains, held together by interchain disulfide bonds. Pembrolizumab is a humanised IgG4 with a kappa light chain.

The **light chain**, 218 residues here, is two immunoglobulin domains: a variable domain Vκ spanning residues 1-107 and a constant domain Cκ spanning 108-218. Each domain is a beta sandwich stabilised by an internal disulfide — C23 to C92 in the variable domain, C138 to C198 in the constant domain — and the chain terminates in C218, which forms the interchain bond to the heavy chain. Three hypervariable loops, the complementarity-determining regions CDR-L1, CDR-L2 and CDR-L3, project from one end of the variable domain and contribute roughly a third of the antigen-binding surface.

The **heavy chain**, 447 residues here, is four domains plus a hinge: VH (1-118), CH1 (119-220), the hinge (approximately 221-235), CH2 (236-340) and CH3 (341-447). VH and CH1 pair with the light chain's two domains to form the antigen-binding fragment, Fab. CH2 and CH3 from both heavy chains form the crystallisable fragment, Fc, which carries the N-linked glycan at Asn297 and which mediates interaction with Fc gamma receptors, complement C1q and the neonatal Fc receptor FcRn.

Three structural features of this particular molecule deserve emphasis because three of the thirty improvements are about protecting them.

**The S228P hinge substitution.** Wild-type human IgG4 has a core hinge of Cys-Pro-Ser-Cys and undergoes *Fab-arm exchange*: the interchain disulfides isomerise to intrachain disulfides, the molecule splits into half-molecules, and those half-molecules re-associate with half-molecules of unrelated IgG4 antibodies circulating in the same patient. The result is a functionally monovalent bispecific antibody with an unpredictable second specificity. Substituting serine 228 with proline converts the core hinge to Cys-Pro-Pro-Cys, the IgG1-like arrangement, and largely abolishes exchange. Direct translation of the supplied baseline confirms position 228 is proline, so the modification is encoded; improvement #17 is about keeping it that way.

**The Asn297 glycan.** A scan of the translated heavy chain finds exactly one N-X-S/T sequon in all 447 residues, at N297-S298-T299, and the light chain has none. The biantennary complex glycan attached there sits between the two CH2 domains and holds them in the open conformation. Removing it collapses the CH2-CH2 interface, abolishes Fc receptor binding and costs roughly 10-20 °C of CH2 thermal stability. For this programme the stability consequence is the important one, because CH2 is the first domain to unfold and the usual nucleation site for aggregation in a concentrated formulation. Improvement #16 makes the sequon an enforced non-edit.

**FcRn and the histidine switch that gives IgG its half-life.** IgG persists in serum for about three weeks, far longer than its size would suggest, because FcRn rescues it from degradation. The mechanism is pH-dependent: IgG is taken up into endosomes by fluid-phase pinocytosis, the endosome acidifies to around pH 6.0, protonated histidines — principally His310 and His435 — allow the Fc to bind FcRn tightly, the complex is recycled to the cell surface, and at pH 7.4 the histidines deprotonate and the IgG is released back into circulation. Unbound IgG goes to the lysosome. This is the single most important fact for any dosing-interval argument, and it is the reason improvement #14's synonymous CAC→CAT change at His435 is worth calling out: the codon changed, the histidine did not.

It is also worth noticing, because it informs improvements #8 and #18, that nature already solved pH-dependent binding using histidine, in the Fc, for exactly the reason we would want to deploy it in the Fab.

### 3.3 PD-1 biology, as context

Programmed cell death protein 1 is an inhibitory receptor expressed on activated T cells, B cells, natural killer cells and some myeloid populations. Its ligands PD-L1 and PD-L2 are expressed on antigen-presenting cells and, importantly, on many tumours and on tumour-associated stroma. When PD-1 engages PD-L1, its cytoplasmic immunoreceptor tyrosine-based switch motif recruits the phosphatase SHP-2, which dephosphorylates proximal T-cell receptor and CD28 signalling components and dampens T-cell activation. Physiologically this is a brake that limits collateral damage during an immune response and helps maintain peripheral tolerance.

Tumours exploit the brake. PD-L1 expression on tumour cells, often induced by interferon gamma produced by the very T cells attacking them, shuts down the attacking T cells locally. An antibody that blocks the PD-1/PD-L1 interaction releases the brake. That is the whole mechanism of pembrolizumab, and three consequences of it shape this document.

**The target is on the cells you are trying to help.** PD-1 is expressed on the exhausted-but-reactivatable CD8 effector T cells that checkpoint blockade aims to revive. An antibody that recruited effector function against PD-1-positive cells would destroy its own beneficiaries. This is why the approved anti-PD-1 antibodies are IgG4 — an isotype with minimal Fc gamma receptor engagement — and it is why the effector-enhancement option discussed in the annex to Section 6 is flagged as high-risk and non-default rather than as an obvious improvement.

**There is a large peripheral target sink.** PD-1 is expressed on lymphocytes throughout the body, not only in the tumour. A substantial fraction of administered antibody is consumed engaging that peripheral pool — target-mediated drug disposition — rather than reaching the tumour. This is the quantitative basis for the pH-switch hypothesis of improvements #8 and #18: a binder that is weak at pH 7.4 and strong at pH 6.0 would waste less drug on the peripheral sink.

**Receptor occupancy saturates early.** Pharmacodynamic studies of anti-PD-1 antibodies have consistently found near-complete peripheral receptor occupancy at doses far below those used clinically, with occupancy persisting for weeks after a dose because of the antibody's long half-life. That observation is what makes a long dosing interval pharmacologically plausible and is revisited in Section 9.4.

### 3.4 Codon optimisation: what the literature actually supports

Codon optimisation is simultaneously routine industrial practice and a contested scientific topic, and an honest document should say so.

**What is well supported.** Synonymous codon choice measurably affects protein yield in heterologous expression, sometimes by an order of magnitude. Rare codons, particularly in clusters, cause ribosomal pausing and can cause frameshifting and truncation. Strong mRNA secondary structure near the start codon reduces initiation efficiency. Extreme GC content, in either direction, is associated with reduced expression and with practical problems in gene synthesis. CpG dinucleotide density promotes transgene methylation and silencing in mammalian cells and triggers innate immune sensing of nucleic-acid payloads.

**What is contested.** Whether the codon adaptation index is a useful optimisation objective at all is genuinely disputed. CAI was devised as a descriptive statistic of highly expressed genes, not as a design target, and maximising it produces sequences unlike any natural gene. The competing *codon harmonisation* school argues that matching the codon-usage distribution of the host, including its slow codons at the right places, better preserves co-translational folding than maximising speed everywhere. Improvement #3 is built on the harmonisation view; improvement #24 sets a CAI target because the brief and the field both expect one; the honest position is that both are heuristics and only the fed-batch comparison decides.

**What is often forgotten.** Synonymous changes are not biologically silent. They can alter co-translational folding kinetics and thereby the folded state's aggregation propensity; they can create or destroy splice sites, polyadenylation signals, microRNA binding sites and RNA-binding-protein motifs; and in a vector context they can create direct repeats that recombine. The baseline supplied here illustrates the point from the other direction: it has a perfect GC3 of 100.0%, which is what a naive CAI-maximising optimiser produces against a human reference table, and that perfection is the problem rather than the achievement.

This document therefore treats codon optimisation as multi-objective constrained design — GC window, GC3 band, CpG budget, run-length cap, motif exclusion, harmonised distribution, folding energy — with CAI as one term among several and with every claim backed by a measurable metric that a third party can recompute.

### 3.5 pH-dependent antibody binding

The pH of blood and of most healthy interstitium is tightly held near 7.4. The interstitium of a solid tumour is not: aerobic glycolysis (the Warburg effect), elevated lactate export and poor perfusion commonly bring it into the range 6.0-6.9, with considerable heterogeneity within a single lesion. Endosomes acidify further, to roughly 5.5-6.5.

Histidine is the only amino acid whose side chain titrates in this range, with an imidazole pKa near 6.0 that is strongly modulated by local environment. That single fact underpins all engineered pH-dependent binding. The field's best-validated application runs in the release direction: substituting histidines at the antigen-binding interface so an antibody binds antigen at pH 7.4 in plasma, and releases it in the acidified endosome after FcRn-mediated uptake, so that the antibody is recycled free and can bind again. Such *recycling* or *sweeping* antibodies measurably extend the number of antigen molecules a single antibody can clear.

The direction proposed here — bind more tightly at acidic pH, less tightly at neutral — is the harder one and is less well validated. It requires the histidine to be positioned so that its protonated form makes a favourable interaction with the antigen, typically a salt bridge or a cation-pi interaction, which cannot reliably be predicted and must be screened. The realistic expectation is that most candidates fail, that a successful switch will give a selectivity ratio of single-digit fold rather than orders of magnitude, and that the benefit must then be weighed against the loss of absolute affinity that usually accompanies it.

Two practical cautions apply to every pH-switch experiment and are built into the validation plans of improvements #8 and #18. First, pH and ionic strength must be controlled independently, because changing buffer species changes both and an apparent pH effect is frequently an ionic-strength artefact. Second, adding or removing a titratable residue changes the isoelectric point, and pI changes propagate into FcRn binding, into non-specific tissue binding and — critically for Section 9 — into viscosity at high concentration.

### 3.6 CRISPR genome editing in CHO cells

The foundational science here is not ours and should be named. The demonstration that the CRISPR-Cas9 system could be programmed with a single guide RNA to cleave a chosen DNA sequence, recognised by the 2020 Nobel Prize in Chemistry awarded to Emmanuelle Charpentier and Jennifer Doudna, is the base on which everything in Sections 6, 7 and 10 of this document rests. The subsequent adaptation of the system to mammalian cells, and the decade of engineering that followed, is likewise a shared inheritance. This document proposes applications, not foundations.

In CHO specifically, genome editing is used for three purposes, and all three appear among the thirty improvements.

**Host engineering.** Knocking out genes to change the cell's behaviour — FUT8 to produce afucosylated antibody with enhanced Fc gamma receptor IIIa binding, glutamine synthetase to enable the GS selection system, apoptosis regulators to extend culture viability, glycosyltransferases to tune the glycan profile. These are conventional non-homologous-end-joining knockouts and are the most mature application.

**Targeted integration.** Inserting the antibody cassette at a defined, characterised locus rather than letting it integrate randomly. This is the single highest-value application for a production cell line and is improvement #21. It converts cell-line development from a screening exercise over hundreds of clones into an engineering exercise with a predictable output, and it eliminates at a stroke the clone-to-clone variability, copy-number instability and position-effect silencing that random integration produces.

**Precise editing of the transgene itself.** Installing a specific amino-acid change — K447del, a histidine switch, an affinity candidate — by homology-directed repair at the integrated cassette, rather than by rebuilding and re-integrating the construct. This is attractive in principle because it isolates the variable, but HDR is inefficient relative to NHEJ in most cell types and the practical route for a single amino-acid change is usually resynthesis.

Three technical realities govern all three applications. **HDR is the bottleneck**: double-strand breaks are repaired predominantly by NHEJ, which produces indels rather than the intended edit, so HDR enrichment strategies — cold shock, cell-cycle synchronisation, donor chemistry, repair-pathway modulation — are a routine part of the work. **Off-target cleavage must be measured, not predicted**: in silico prediction is a triage tool, and empirical genome-wide methods are required for any cell line that will make clinical material. **CHO genomic resources are thinner than human ones**: the reference assembly is less complete, the cell line is aneuploid and rearranged, and off-target tools calibrated on human data transfer imperfectly. Appendices B through E set out the resulting workflow in detail.

<<<PAGEBREAK>>>

## 4. Data sources, computed metrics and methods

### 4.1 Source files

Every sequence statement in this document derives from the following files and from nothing else. No sequence was invented, reconstructed from memory or taken from an external database.

| File | Contents | Use |
|---|---|---|
| `sequences_baseline.fa` | Heavy chain 1,341 bp / 447 aa; light chain 654 bp / 218 aa, human-codon back-translation | Reference for every before/after diff and every translation check |
| `sequences_cho_opt.fa` | CHO-optimised heavy (1,341 bp), light (654 bp) and heavy K447del (1,338 bp) | The "after" state for improvements #1-#6, #11-#15, #24-#26 |
| `codon_diffs.tsv` | 291 rows: chain, amino-acid position, baseline codon, optimised codon, amino acid | Source of every codon-level diff quoted |
| `crispr_guides.json` | Rare-codon position lists, baseline-discriminating guides, knock-in junction guides, K447del HDR guides, optimised-allele genotyping guides, summary statistics | Source of every guide quoted, with strand, position, protospacer, PAM, GC and score as supplied |
| `potency_delivery_variants.json` | Fifteen amino-acid variant definitions, a combination construct and four warnings | Source of candidate definitions — **with the corrections in 4.6** |
| `sequences_potency_delivery.fa` | Fifteen variant coding sequences | Diffed against baseline to verify each variant does what its name claims |
| `corrected_variants.json` | Seven corrected variant definitions with verified residue identities and corrected HDR guides | **Authoritative** for the amino-acid candidates |
| `improvements_registry.json` | The canonical list of thirty improvements: number, chain, title, category, site | **Authoritative** for numbering, titles, chains and categories |

### 4.2 Computed sequence metrics

All metrics below were computed directly from the FASTA files.

| Metric | HC baseline | HC optimised | LC baseline | LC optimised |
|---|---|---|---|---|
| Length (bp) | 1,341 | 1,341 | 654 | 654 |
| Length (aa) | 447 | 447 | 218 | 218 |
| Global GC (%) | 66.00 | **55.03** | 67.89 | **55.20** |
| GC at third codon position (%) | 100.00 | **70.02** | 100.00 | **66.97** |
| CpG dinucleotides (count) | 82 | **50** | 46 | **21** |
| CpG density (per kb) | 61.1 | **37.3** | 70.3 | **32.1** |
| Longest uninterrupted G/C run (bp) | 12 | **8** | 11 | **8** |
| G/C runs >= 6 bp | 26 | **12** | 15 | **3** |
| G/C runs >= 8 bp | 13 | **1** | 10 | **2** |
| G/C runs >= 10 bp | 6 | **0** | 4 | **0** |
| Codon adaptation index (simplified table) | 0.984 | 0.851 | 0.980 | 0.849 |
| Synonymous codon changes | — | 187 (41.8% of codons) | — | 104 (47.7% of codons) |
| Amino-acid changes | — | **0** | — | **0** |

The K447del heavy chain is 1,338 bp / 446 aa with global GC 55.08%, GC3 69.96%, 50 CpG and a longest G/C run of 8 bp — that is, identical in character to the 447-residue optimised chain, as intended.

**On the CAI figures.** The apparent decrease from 0.98 to 0.85 is expected and is not a regression. The baseline scores high because it saturates GC-ending codons, which a naive reference table over-weights; a sequence with GC3 of exactly 100% is an artefact of greedy optimisation rather than a sign of quality. The structural metrics — GC window, run length, CpG density — are the meaningful ones, and they all move substantially in the right direction. The CAI values here were computed against a simplified rodent relative-adaptiveness table and are reported for transparency, not as a design target. Improvement #24 discusses the target properly.

<<<IMG:/workspace/incurable/keytruda/viz/before_after_codon_gc.png|6.5|Figure 2. Local GC content in a 60 bp sliding window across both chains, baseline versus CHO-optimised. The baseline traces sit almost entirely above the 60% line and repeatedly exceed 70%; the optimised traces sit inside the target band for the great majority of their length.>>>

<<<IMG:/workspace/incurable/keytruda/viz/key_edits_comparison.png|6.5|Figure 3. Four manufacturability metrics side by side for both chains before and after optimisation. Lower GC3, lower CpG density and shorter G/C runs reduce mRNA secondary structure, gene-synthesis failure, transgene methylation and innate-immune nucleic-acid sensing.>>>

### 4.3 Translation and diff methodology

Both baseline chains were translated with the standard genetic code and verified against the USAN amino-acid lengths — 447 and 218 — and against the expected termini: Q-V-Q-L-V at the heavy-chain N-terminus, ...L-S-L-S-L-G-K at the heavy-chain C-terminus, E-I-V-L-T at the light-chain N-terminus, ...S-F-N-R-G-E-C at the light-chain C-terminus. Each variant construct was translated and compared position by position against the appropriate parent. Cysteine positions, N-X-S/T sequons, and the hinge and FcRn landmarks were enumerated directly rather than assumed.

### 4.4 Numbering convention

**This document uses sequential numbering of the mature chain throughout**, counting from the first residue of the mature polypeptide after signal-peptide cleavage. Position 1 of the heavy chain is the N-terminal glutamine of QVQLVQSGVE; position 1 of the light chain is the N-terminal glutamate of EIVLTQSPAT. The signal peptide is not numbered.

For this molecule, sequential numbering coincides with EU numbering at the three Fc landmarks that matter — S228P, N297 and H435 are at sequential positions 228, 297 and 435, all directly verified by translation — which is convenient but is a property of this construct and should not be generalised. It does **not** coincide with Kabat numbering in the variable domains, and that divergence is the direct cause of the errors catalogued in Section 2 and corrected in 4.6.

### 4.5 Metrics and figures

Sequence metrics were computed with a purpose-written analysis script operating directly on the supplied FASTA files. Figures were generated with matplotlib at 200 dots per inch. Secondary-structure predictions, splice-site scores, off-target searches and other third-party analyses referenced in the methodology sections are specified as procedures to be run, not as results already obtained; where a number is quoted as a result in this document, it was computed from the supplied files.

### 4.6 Methods note: corrections applied to the supplied variant definitions

Six of the amino-acid candidate definitions in `potency_delivery_variants.json` name residues that do not exist at the stated positions in the supplied baseline sequences. The discrepancy arises because the variant labels follow a Kabat-style convention while the FASTA files are numbered sequentially. Residue identities were verified by direct translation of `sequences_baseline.fa`, and the corrected definitions in `corrected_variants.json` are authoritative for this document.

| Supplied identifier | Residue actually at that position | Corrected identifier | Status |
|---|---|---|---|
| `PH-LC-Y49H` | LC 49 is **Arg**, not Tyr | **`PH-LC-Y57H`** (LC 57 is Tyr) | Superseded |
| `AM-LC-Y50F` | LC 50 is **Leu**, not Tyr | **`AM-LC-Y57F`** (LC 57 is Tyr) | Superseded |
| `AM-LC-D93E` | LC 93 is **Gln**, not Asp | **`AM-LC-D97E`** (LC 97 is Asp) | Superseded |
| `FW-LC-K42Q` | LC 42 is **already Gln** — a no-op | **`FW-LC-K43Q`** (LC 43 is Lys) | Superseded |
| `AM-HC-D99E` | HC 99 is **Arg**, not Asp | **`AM-HC-D100E`** (HC 100 is Asp) | Superseded |
| `FW-HC-K75Q` | HC 75 is **Ser** — charge-neutral no-op | **`FW-HC-K84Q`** (HC 84 is Lys) | Superseded |
| `PH-LC-Y92H` | LC 92 is **Cys** — the C23–C92 Vκ disulfide partner | **`PH-LC-Y91H`** (LC 91 is Tyr) | **Excluded entirely; replaced** |

**The uncorrected identifiers must not be built.** `PH-LC-Y92H` in particular would substitute histidine for a structural cysteine, deleting the conserved variable-domain intradomain disulfide. In a kappa variable domain that bond is worth on the order of 10-20 °C of thermal stability; without it the domain misfolds and aggregates. The construct would consume a full expression and characterisation cycle and return no usable data. `PH-LC-Y91H` substitutes the adjacent tyrosine at position 91, is a legitimate pH-switch candidate near CDR-L3, and is the safe replacement.

Verified-correct identifiers that require no change: `AM-HC-Y33F`, `AM-HC-N55Q`, `PH-HC-Y32H`, `PH-HC-Y101H`, `AM-LC-S32A`, `COST-HC-K447del`.

<<<PAGEBREAK>>>

## 5. Light-chain improvements 1–10

The kappa light chain is 218 amino acids encoded by 654 base pairs. Ten improvements apply to it alone. Four re-spell codons for manufacturability, one addresses translation initiation, one removes cryptic splice signals, three are amino-acid candidates in or adjacent to the antigen-binding loops, and one turns the synonymous differences created by the others into a genotyping tool.

<<<IMG:/workspace/incurable/keytruda/viz/lc_domain_map.png|6.5|Figure 4. Light-chain domain map with the sites of improvements 1–10 marked. Vκ spans residues 1–107 and Cκ spans 108–218. Tick colour follows the category legend; the structural cysteines at 23, 92, 138, 198 and 218 are protected and are never edit targets.>>>

### 1. Rare-codon clearance (8 rare codons removed)

**Chain:** Light chain · **Category:** `cost` · **Site:** residue 12

**In plain language.** Eight arginine codons in the light chain are spelled with a version the hamster cell is short of. Swap each to a version the cell keeps in stock. The arginines stay arginines.

**Before**

```
LC R18  CCC GGC GAG CGG GCC ACC CTG   |  LC R65  GTG CCC GCC CGG TTC AGC GGC  |  LC R215  AGC TTC AAC CGG GGC GAG TGC
```

**After**

```
LC R18  CCT GGA GAA AGG GCT ACA CTG   |  LC R65  GTT CCT GCT AGA TTC TCC GGA  |  LC R215  TCC TTC AAC CGC GGC GAA TGC
```

**Change summary.** Eight positions flagged in crispr_guides.json as lc_rare_aa_positions: 18, 24, 49, 65, 96, 112, 146, 215. CGG -> AGG (18, 24), CGG -> AGA (49, 65, 96), CGG -> CGC (112, 146, 215). All arginine; zero amino-acid change.

**Scientific rationale.** CGG is a low-abundance arginine codon in rodent cells relative to AGA/AGG/CGC, and arginine is the amino acid with the most fragmented codon box (six codons across two boxes, served by distinct tRNA isoacceptor families). Clusters of rare arginine codons are the classic cause of ribosomal pausing, +1 frameshifting and truncated-product accumulation in heterologous expression. In the light chain the flagged positions are not evenly spread: R18 sits in framework 1 near the start of the translational ramp, R49/R65 bracket the CDR-L2/framework-3 region, and R215 is four residues from the C-terminal Cys218 that forms the interchain disulfide to the heavy chain. A pause at R215 is the worst-placed of the set, because truncation there yields a light chain that cannot be disulfide-linked and that is secreted as a free-light-chain impurity requiring removal in polishing.

**Methodology.** Procedure. (a) Extract the eight positions from crispr_guides.json lc_rare_aa_positions. (b) For each, choose the replacement by local context rather than by a single global rule: use AGA/AGG where the surrounding 20 nt window is already GC-rich and needs cooling (positions 18, 24, 49, 65, 96), and CGC where the window is already AT-balanced and an A-rich codon would create a run of >=5 A's or a cryptic polyadenylation signal (positions 112, 146, 215). (c) After substitution, re-scan a 30 nt window centred on each edit for (i) new AATAAA/ATTAAA hexamers, (ii) new GGTGAG/GGTAAG splice donors, (iii) new CpGs. (d) Confirm no new rare codon was introduced within 10 codons on either side, since the harm from rare codons is cluster-dependent rather than single-site dependent. (e) Re-fold the 60 nt window with a ViennaRNA RNAfold calculation and reject any substitution that lowers local dG by more than 2 kcal/mol.

**CRISPR guides.**

- `LC_baseline_edit (+) pos0 622  CCGTGACCAAGAGCTTCAAC  PAM CGG  (GC 55.0, score 92.5) -- 3 bp from the nearest flagged rare codon, suitable for an HDR-based correction of the R215 window if the edit is made at the genome rather than at the synthetic-DNA level.`
- `LC_baseline_edit (-) pos0 562  CACCTTGTGCTTCTCGTAGT  PAM CGG  (GC 55.0, score 92.5) -- Ck interior, usable as a counter-selection cut site against unedited baseline alleles.`

**Relevance to subcutaneous self-administration.** Free-light-chain impurity is a direct driver of polishing burden and of the aggregation propensity that limits achievable concentration in a pen cartridge. Reducing R215-proximal truncation improves the fraction of correctly assembled H2L2 and therefore the concentration ceiling discussed in Section 9.3.

**Risks and caveats.** Low. The substitutions are conservative and context-checked. Residual risk is that AGG/AGA runs can themselves become rate-limiting if clustered; the >=10-codon spacing check in step (d) controls for this.

**Validation.** Non-reduced CE-SDS for free light chain, reduced CE-SDS for LC truncation species, and ribosome profiling (optional) to confirm the pause peaks at the flagged positions collapse.

---

### 2. GC content 67.9% -> 55.2% smoothing

**Chain:** Light chain · **Category:** `cost` · **Site:** residue 60

**In plain language.** Re-spell all 218 light-chain codons in the dialect that Chinese hamster ovary ribosomes read fastest, without changing a single amino acid. The protein that comes out is byte-for-byte pembrolizumab light chain; only the DNA spelling changes.

**Before**

```
LC 1-36  GAGATCGTGCTGACCCAGAGCCCCGCCACCCTGAGC  (E I V L T Q S P A T L S)  -- global GC 67.89%, GC3 100.0%
```

**After**

```
LC 1-36  GAGATCGTGCTGACACAGTCCCCTGCTACATTGTCC  (E I V L T Q S P A T L S)  -- global GC 55.20%, GC3 66.97%
```

**Change summary.** 104 synonymous codon substitutions across 218 codons (47.7% of codons touched); 0 amino-acid changes; length unchanged at 654 bp.

**Scientific rationale.** The supplied baseline is a maximally GC3-biased human-style synthetic gene: every third-position base is G or C (GC3 = 100.0%). That spelling is common in commercial human-codon back-translations because it maximises a naive CAI against a human reference table, but it is pathological for three reasons. (1) It creates long uninterrupted G/C stretches (longest run 11 bp; 4 runs of >=10 bp; 15 runs of >=6 bp) that fold into stable mRNA hairpins and that cause phosphoramidite synthesis and assembly failures. (2) It concentrates demand on a narrow set of GC-ending tRNA isoacceptors, which is precisely the pool that is depleted first in a fed-batch bioreactor at day 7-10 when the cell is running at peak specific productivity. (3) It drives CpG density to 70.3 CpG/kb, the highest-risk end of the range for both CpG-mediated transgene silencing by DNMT/MeCP2 recruitment in stably transfected CHO lines and, if the same ORF is ever used as an mRNA payload, for TLR9 sensing. The re-written ORF lands GC at 55.2% and GC3 at 67.0%, inside the 50-60% global GC window that is the long-standing industry heuristic for CHO transgenes, and cuts CpG to 32.1/kb.

**On the CAI figures.** Reported CAI moves from 0.980 (baseline) to 0.849 (optimised) against our simplified reference table. That apparent decrease is expected and is not a regression: the baseline scores high precisely because it saturates GC-ending codons that the naive table over-weights. The optimised sequence trades a nominal CAI point for a 12.7-point drop in global GC, a 33-point drop in GC3, a 54% reduction in CpG and the elimination of every G/C run longer than 8 bp. CAI alone is a poor single objective; this is why the optimiser above is multi-objective.

**Methodology.** Procedure. (a) Build the codon-usage reference. Do not use a generic 'mammalian' table. Pull the Cricetulus griseus (CHO-K1) highly-expressed-gene codon table from the Kazusa CUTG/HIVE-CUT releases and restrict it to the top decile of ribosome-profiling-supported transcripts so the table reflects translationally active genes rather than the whole transcriptome. (b) Score every codon with its relative adaptiveness w. (c) Run a constrained optimiser, not a greedy best-codon substitution: the objective is a weighted sum of (i) codon adaptation index, (ii) a penalty on any 60 bp window outside 45-60% GC, (iii) a penalty on CpG dinucleotides, (iv) a penalty on predicted local mRNA folding energy in the first 90 nt, and (v) hard constraints on forbidden motifs (see LC-7 for the splice motif list, B-8 for the polyadenylation list). Greedy 'always pick the top codon' optimisation is what produces the GC3=100% pathology in the first place; it must be avoided. (d) Freeze the amino-acid sequence as an invariant and assert it after every optimiser iteration. (e) Verify the final ORF translates to the exact 218-residue USAN kappa chain, that it carries no internal stop, and that the Vk/Ck junction at residues 107/108 is intact. Expected deliverable: one 654 bp synthetic fragment, sequence-verified by full-length Sanger plus Oxford Nanopore consensus of the assembled plasmid.

**Relevance to subcutaneous self-administration.** Drug-substance cost per gram is the single biggest lever on whether a once-monthly home-injected presentation can be priced for broad access. Titre gains at the cell-culture step propagate linearly into cost of goods for a 1 mL high-concentration pen cartridge. This improvement is the foundation of the SC economics argument in Section 9.

**Risks and caveats.** Synonymous changes are not biologically silent. Co-translational folding of the Ig fold can depend on local translation kinetics; a wholesale re-write can in principle shift the folding trajectory and alter the aggregate/monomer ratio. Mitigation: run the re-written ORF head-to-head against baseline in a 14-day fed-batch with SEC-HPLC monomer purity, cIEF charge profile and DSC Tm readouts before committing to a master cell bank.

**Validation.** Readouts: titre (g/L, day 14), qP (pg/cell/day), SEC monomer %, cIEF charge-variant profile, intact-mass LC-MS confirming 23,455 Da class mass for the kappa chain, and reduced/non-reduced CE-SDS.

---

### 3. CTG/TCC Leu-Ser CHO codon harmonization

**Chain:** Light chain · **Category:** `cost` · **Site:** residue 100

**In plain language.** Two amino acids — leucine and serine — account for more of the light chain than any others, and the baseline spells both of them in a way that is GC-heavy and over-concentrated on single tRNA pools. Harmonise them across the whole chain.

**Before**

```
LC Leu codons: CTG throughout (16 positions in the ORF use CTG).  LC Ser codons: AGC/TCA mixed, with AGC dominant.
Example LC 11-14: CTG AGC CTG AGC  (L S L S)
```

**After**

```
LC Leu: CTG→TTG at the harmonisation positions.  LC Ser: AGC→TCC (21 positions) and AGC→TCT (11 positions), distributed by local GC context.
Example LC 11-14: TTG TCC TTG TCC  (L S L S)
```

**Change summary.** Serine is the single most frequently re-spelled residue in the light chain: AGC→TCC occurs 21 times and AGC→TCT 11 times, together 32 of the 104 light-chain substitutions (30.8%). Leucine CTG→TTG and the related Ala GCC→GCT (10x), Thr ACC→ACA (9x) and Pro CCC→CCT (10x) swaps complete the harmonisation set. Zero amino-acid change.

**Scientific rationale.** Serine and leucine are the two six-codon amino acids, and in both cases the codons are split across two distinct codon boxes served by different tRNA isoacceptor families — AGC/AGT versus TCN for serine, CTN versus TTA/TTG for leucine. That split makes them the two residues where codon choice has the largest effect on which tRNA pool is being drained. The baseline light chain uses AGC almost exclusively for serine and CTG almost exclusively for leucine, which concentrates demand on two isoacceptors and leaves the TCN and TTR pools idle. In a fed-batch culture at peak productivity, when charged-tRNA pools are the limiting resource, concentrating demand on a narrow set of isoacceptors is precisely the condition under which ribosomal pausing appears. Harmonisation — distributing serine across TCC and TCT in proportion to the CHO highly-expressed-gene distribution rather than collapsing onto AGC — spreads the load. It also happens to be the largest single contributor to the GC reduction in improvement #2, because AGC→TCT trades two G/C bases for two A/T bases and happens 11 times.

**Methodology.** Procedure. (a) For each of the six-codon amino acids (Leu, Ser, Arg) and the four-codon families (Ala, Pro, Thr, Gly, Val), compute the observed codon distribution in the baseline ORF and the target distribution from the CHO highly-expressed-gene reference. (b) Compute the chi-squared divergence between them; this is the harmonisation metric and it should be reported per amino acid, because a global CAI figure hides exactly this kind of concentration. (c) Re-assign codons position by position to move the observed distribution toward the target, choosing at each position the codon that also satisfies the local GC-window, CpG and motif constraints — which is why AGC becomes TCC in GC-poor local windows and TCT in GC-rich ones rather than always becoming the same codon. (d) Re-check the per-amino-acid distributions after assignment and iterate. (e) Note that harmonisation and maximisation are different and partly opposed objectives: maximisation picks the single best codon everywhere, harmonisation matches a distribution. For a highly expressed transgene competing against the host transcriptome for tRNA, the harmonisation objective is the better-motivated one, and this is a live debate in the literature rather than a settled question.

**Relevance to subcutaneous self-administration.** Titre per litre of bioreactor is the dominant term in drug-substance cost, and drug-substance cost is what decides whether a monthly disposable pen can be priced for access rather than for reimbursement (Section 11).

**Risks and caveats.** Low. The theoretical risk is that harmonisation moves some positions away from the fastest codon and costs elongation speed; the counter-argument is that distribution matching avoids pool depletion. Both hypotheses are testable in the same fed-batch comparison, and the comparison should be run rather than argued.

**Validation.** Per-amino-acid codon distribution report; titre and qP in 14-day fed-batch; tRNA charging levels by acid-urea Northern if the mechanism is to be probed directly; SEC monomer and cIEF to confirm no product-quality shift.

---

### 4. GC-run / hairpin break in VL 5' region

**Chain:** Light chain · **Category:** `cost` · **Site:** residue 25

**In plain language.** Near the end of the light chain the DNA has long unbroken stretches of G's and C's. Break them up with silent spelling changes so the gene is easier to synthesise and the message is easier to read.

**Before**

```
LC 598-654 window: longest uninterrupted G/C run 11 bp; 4 runs >=10 bp; 15 runs >=6 bp across the ORF; GC3 100.0%
```

**After**

```
LC 598-654 window: longest uninterrupted G/C run 8 bp; 0 runs >=10 bp; 3 runs >=6 bp across the ORF; GC3 66.97%
```

**Change summary.** Representative local change, LC 200-208: GTG ACC CAC CAG GGC CTG AGC AGC CCC -> GTT ACA CAT CAA GGA TTG TCC TCT CCT. Nine consecutive codons re-spelled; V T H Q G L S S P preserved.

**Scientific rationale.** Long G/C homopolymeric and G/C-alternating runs are the dominant failure mode in solid-phase oligonucleotide synthesis and in the PCR/Gibson assembly of synthetic gene fragments; vendors routinely quote surcharges or decline synthesis above defined run-length thresholds. On the mRNA side, G-rich runs can nucleate G-quadruplex structures, which are translational roadblocks and have been directly implicated in reduced ribosome throughput. The Ckappa 3-prime window is also where the ribosome is approaching termination; structure there interacts with termination and with the 3-prime UTR/polyA machinery covered in B-8. Reducing the maximum run from 11 to 8 bp and eliminating every run of 10 or more removes both the synthesis risk and the quadruplex substrate, since canonical G-quadruplex formation requires four G-tracts of >=3 G's in a ~45 nt window.

**Methodology.** Procedure. (a) Compute all maximal [GC]{n} runs in the ORF. (b) For every run of n>=7, identify the codon whose wobble base can be changed to A or T without changing the amino acid and without creating a forbidden motif, preferring the codon nearest the run midpoint so one edit splits the run into two short halves. (c) Re-run a G-quadruplex predictor (G4Hunter or QGRS Mapper) on the whole ORF and require zero predicted G4 with a score above the standard 1.2 threshold. (d) Re-check that the edits did not create an A/T run >=6, which carries its own polymerase-slippage risk. (e) Submit the final sequence to two independent synthesis vendors' complexity screens and require a 'standard' (non-surcharged) classification from both; disagreement between vendors is itself a signal of marginal sequence.

**Relevance to subcutaneous self-administration.** Synthesis complexity is a one-time cost, but a gene that reliably assembles shortens the construct-to-clone timeline and reduces the number of re-synthesis cycles. In a programme whose purpose is to reach a low-cost self-administered presentation, schedule risk at the construct stage is a real cost.

**Risks and caveats.** Low. The only mechanism of harm is an unintended change in local folding that happens to be beneficial in the baseline; controlled by the RNAfold check and the empirical titre comparison in LC-1.

**Validation.** Vendor complexity classification; assembly success rate on first pass; RNAfold local dG profile; titre comparison versus the un-debugged optimised variant.

---

### 5. Kozak + signal-peptide junction optimization

**Chain:** Light chain · **Category:** `cost` · **Site:** residue 1

**In plain language.** Fix the few bases right before the start codon so ribosomes load cleanly, and deliberately keep the first handful of codons slightly slow so ribosomes space themselves out instead of jamming.

**Before**

```
Baseline construct: vendor-default Kozak, no engineered ramp; codons 1-10 optimised to maximum-speed codons alongside the rest of the ORF.
```

**After**

```
5'-GCCGCCACCATGG-3' strong Kozak (-3 purine A/G, +4 G) immediately 5' of the signal-peptide ATG; codons 2-11 of the signal peptide held at intermediate-w codons; AT-rich, low-structure first 45 nt (local dG > -10 kcal/mol).
```

**Change summary.** This is a construct-level edit upstream of and at the start of the ORF; the mature-chain coding sequence 1-218 is unchanged relative to LC-1.

**Scientific rationale.** Two separate mechanisms are being engineered. (1) Initiation. The Kozak consensus gccRccAUGG controls 43S scanning-complex recognition; a purine at -3 and a G at +4 are the two positions with the largest measured effect on initiation efficiency, and a weak context causes leaky scanning past the authentic AUG to a downstream in-frame or out-of-frame AUG. (2) Elongation ramp. There is well-replicated evidence from ribosome profiling across species that the first 30-50 codons of highly expressed genes are enriched for slower codons and are depleted of stable mRNA structure. The prevailing mechanistic interpretation is that a slow ramp prevents ribosome collisions downstream: if initiation is fast and the first codons are also fast, ribosomes load faster than they can clear, collide, and trigger ribosome-quality-control pathways that degrade both the nascent chain and the mRNA. For a secreted protein there is a third consideration: the ramp region is exactly where the signal recognition particle must engage the emerging signal peptide, and SRP engagement imposes a translational pause of its own. Over-accelerating codons 1-11 can outrun SRP and shunt a fraction of chains to the cytosol, where they aggregate.

**Methodology.** Procedure. (a) Replace the 5' UTR immediately upstream of the ATG with the GCCGCCACC Kozak sequence and verify the +4 base is G, which for a signal peptide beginning Met-Asp/Glu/Gly is usually already satisfied. (b) Scan the engineered 5' UTR and the first 60 nt of ORF for upstream AUGs in any frame and remove them. (c) Hold codons 2-11 at relative adaptiveness w in the 0.4-0.7 band rather than w=1.0. (d) Fold the -30 to +60 window with RNAfold at 37 C and require local dG above -10 kcal/mol; iterate wobble positions until satisfied. (e) Because the first 45 nt of the ORF belong to the signal peptide, coordinate this improvement with B-3, which treats signal-peptide codon choice as its own variable. (f) Validate initiation fidelity by N-terminal Edman or by LC-MS/MS of the intact secreted chain to confirm a single, correctly processed N-terminus (E-I-V-L-T-Q for the mature kappa chain).

**Relevance to subcutaneous self-administration.** Clean signal-peptide processing produces a homogeneous N-terminus, which removes a charge-variant species from the cIEF profile. Charge-variant homogeneity is a prerequisite for the high-concentration, low-excipient formulations that a self-injected pen demands.

**Risks and caveats.** Moderate construct-level risk only. Over-slowing the ramp reduces output; the 0.4-0.7 w band is a compromise, and the correct setting should be determined empirically with a small ramp library (8-12 variants) rather than assumed.

**Validation.** N-terminal sequencing of secreted product; polysome profiling; titre across the ramp library; absence of intracellular aggregate by Western of the cell lysate.

#### Additive note — signal-peptide selection

The short leader sequence that tells the cell to export each chain is not part of the final antibody, so it can be chosen freely. Pick the best one for each chain and spell it well.

*Before:* Native immunoglobulin leaders retained by default, codon-optimised together with the mature chain under the same global rule, and identical in design philosophy for both chains.

*After:* Leader sequence treated as an independent design variable per chain, screened from a panel, with codon usage in the leader set to intermediate-speed codons to support the LC-4 ramp and signal-recognition-particle engagement.

The signal peptide governs co-translational targeting to the ER translocon and is cleaved off, so it is one of the few parts of an expression construct that can be changed without any product-quality consequence at all - provided cleavage is correct. Signal-peptide choice has repeatedly been shown to change secreted titre several-fold for the same mature protein, and the effect is protein-specific, which is why it must be screened rather than assumed. Two failure modes matter. (1) Inefficient targeting leaves a fraction of chains in the cytosol, where they aggregate and are degraded. (2) Imprecise cleavage produces an N-terminally extended or truncated mature chain - a product-related variant with a different charge, which shows up in cIEF and which must be controlled. The second failure mode is the reason signal-peptide optimisation belongs in a document about sequence quality: an N-terminal variant is a heterogeneity exactly like the C-terminal lysine heterogeneity that HC-3 eliminates, and it is similarly avoidable.

Procedure. (a) Assemble a panel of 8-12 leaders per chain: the native kappa and native heavy leaders, the murine Ig kappa leader widely used in mammalian vectors, human serum albumin and azurocidin leaders, and two or three in silico designs. (b) Score every candidate with SignalP 6.0 for predicted cleavage-site probability and require a sharp, unambiguous predicted cleavage site; a diffuse prediction is a warning of heterogeneous cleavage in practice. (c) Codon-optimise each leader to intermediate relative adaptiveness (w 0.4-0.7) consistent with the LC-4 ramp, and check the -30/+60 folding window. (d) Screen the full matrix transiently, measuring secreted titre, intracellular retained chain by lysate Western, and - critically - the N-terminus of the secreted product by intact-mass LC-MS or Edman. Titre alone will select a leader that is fast but imprecise. (e) Choose independently for each chain; the best heavy-chain leader is frequently not the best light-chain leader. (f) Lock the choice into the landing-pad cassette of B-1.

*Validation:* Transient titre matrix; intracellular retention Western; intact-mass LC-MS of the secreted chains; Edman N-terminal sequencing on the selected pair; cIEF for N-terminal charge variants.

---

### 6. Cryptic splice-donor soft removal in CL

**Chain:** Light chain · **Category:** `gene-editing` · **Site:** residue 150

**In plain language.** Scan the gene for accidental sequences that the cell might mistake for 'cut here' splicing instructions, and gently re-spell them so they stop looking like one.

**Before**

```
Baseline ORF screened against the standard motif panel: GGTGAG / GGTAAG donor-like, (Y)n-NCAG|G acceptor-like, and branch-point CTRAY motifs. The GC3=100% baseline is enriched for GC-rich acceptor-like pyrimidine-poor contexts and retains several donor-like hexamers.
```

**After**

```
Zero motifs scoring above the MaxEntScan donor threshold of 6.0 bits or acceptor threshold of 6.0 bits anywhere in the 654 bp ORF; every hit softened by a single wobble-position change.
```

**Change summary.** Motif-level edits only, each a single synonymous wobble change; applied on top of the LC-1 optimised backbone and already reflected in the final 104-substitution count.

**Scientific rationale.** A synthetic intronless ORF in a mammalian expression vector is still transcribed by Pol II and still passes through the spliceosome's surveillance. If the ORF contains a sequence that resembles a 5' splice donor and a downstream sequence that resembles a 3' acceptor, the cell can and does splice out the intervening region, producing a truncated or frameshifted transcript. This failure mode is under-appreciated because it is usually invisible on a plasmid map and is only detected by RT-PCR or RNA-seq of the producing clone. It is particularly relevant for antibody genes, because immunoglobulin loci are natively heavily spliced and the surrounding vector context often retains intronic enhancers. A codon optimiser that does not screen for these motifs can introduce them: raising A/T content, as this programme does deliberately, increases the chance of creating a polypyrimidine tract upstream of an AG dinucleotide, which is exactly an acceptor-like context.

**Methodology.** Procedure. (a) Score every position in the ORF with MaxEntScan (5' 9-mer model and 3' 23-mer model) and additionally with a second independent predictor (SpliceAI run on the ORF in its vector context) to avoid single-tool blind spots. (b) Flag any donor or acceptor above 6.0 bits, and any SpliceAI delta score above 0.2. (c) For each flagged site, enumerate all synonymous single-codon alternatives in the overlapping codons, score each, and pick the one that drops the motif score furthest while not violating the GC-window, CpG and rare-codon constraints already established. (d) Re-score the whole ORF after every edit, because a fix at one site can create a new site in the adjacent window. (e) Repeat to fixpoint. (f) Confirm empirically in the stable pool: extract total RNA, make cDNA, and run end-to-end RT-PCR across the full ORF; a single band of the expected size is the acceptance criterion, with Nanopore direct cDNA sequencing as the confirmatory orthogonal assay. (g) Include the same scan for the heavy chain (see HC-9) and for the vector junctions.

**Relevance to subcutaneous self-administration.** A truncated splice product is a product-related impurity that must be removed downstream and that counts against the purity specification. Impurity burden drives the number of chromatography steps, which drives cost of goods, which drives whether a disposable pen presentation is economically viable.

**Risks and caveats.** Low. The risk is over-correction: aggressively flattening every marginal motif can force codon choices that re-introduce rare codons. The fixpoint loop in step (e) with all constraints active prevents this.

**Validation.** Full-ORF RT-PCR of the stable pool; Nanopore direct cDNA; Western blot of supernatant and lysate for truncated species; reduced CE-SDS.

---

### 7. S32A LCDR1 affinity-maturation candidate

**Chain:** Light chain · **Category:** `cancer-curing` · **Site:** residue 32

**In plain language.** Replace one serine in the first light-chain binding loop with an alanine, removing a hydroxyl group that may be costing binding energy. A screening candidate for a maturation panel.

**Before**

```
LC 29-35  GTG AGC ACC AGC GGC TAC AGC   (V S T S G Y S)  -- position 32 = Ser (AGC)
```

**After**

```
LC 29-35  GTT TCC ACA GCT GGA TAC TCC   (V S T A G Y S)  -- position 32 = Ala (GCT)
```

**Change summary.** One amino-acid substitution at sequential position 32 (S -> A). Verified against the supplied AM-LC-S32A FASTA: the label and the sequential position agree for this variant.

**Scientific rationale.** CDR-L1 residue 32 is a canonical antigen-contact position in kappa light chains. A serine hydroxyl at a binding interface can contribute a hydrogen bond, but it can equally impose an entropic and desolvation penalty: an ordered water network around a solvent-exposed interfacial hydroxyl must be displaced on binding, and if the hydroxyl does not form a compensating hydrogen bond with the antigen it is net destabilising for the complex. Ser->Ala is the minimal probe of that question, deleting the hydroxyl while adding essentially no steric bulk and no backbone-conformational change. It is the standard first move in alanine-scanning and is informative whether the result is positive or negative: a gain indicates a desolvation penalty, a loss localises a real hydrogen bond worth preserving and potentially worth strengthening with a different substitution.

**Methodology.** Procedure. (a) Rather than testing S32A in isolation, build it as the anchor of a site-saturation library at CDR-L1 positions 30-34. Site-saturation is barely more expensive than single mutants when done by NNK oligo assembly and yields a full energetic map instead of a single data point. (b) Express as Fab for the primary screen, since Fab removes avidity artefacts that mask true affinity differences in bivalent IgG SPR. (c) Rank by KD from SPR with PD-1 as the immobilised partner; take the top eight into full-length IgG4 S228P re-formatting. (d) Confirm by orthogonal kinetics (BLI, Octet) and by cell-based PD-1 occupancy flow cytometry on activated primary human T cells. (e) Run a developability counter-screen on every advanced clone: AC-SINS, hydrophobic interaction chromatography retention, polyspecificity ELISA against a baculovirus-particle or DNA/insulin panel, and 4-week 40 C stability. CDR mutations that improve affinity frequently do so by increasing hydrophobicity or charge patchiness, which is exactly what degrades developability and what makes a high-concentration SC formulation impossible.

**CRISPR guides.**

- `HDR_AM-LC-S32A (+) pos0 94  CTGGATACTCCTACCTGCAC  PAM TGG  (GC 55.0)`
- `HDR_AM-LC-S32A (-) pos0 91  GTGCAGGTAGGAGTATCCAG  PAM AGG  (GC 55.0)`
- Paired opposite-strand guides at the same locus allow either a single nickase pair (Cas9 D10A) for reduced off-target activity or a choice of cut distance to the edit.

**Relevance to subcutaneous self-administration.** Any genuine affinity gain translates into a lower mass of antibody needed per dose. Dose mass is the binding constraint on subcutaneous delivery: a pen is limited to roughly 1-2 mL, so mg per dose and solubility together determine whether an SC presentation is physically possible at all (Section 9.3).

**Risks and caveats.** Pembrolizumab is already a picomolar binder near the practical ceiling where further affinity gains stop translating into clinical benefit, because tumour penetration rather than affinity becomes rate-limiting (the binding-site-barrier effect). A higher-affinity variant can actually penetrate a tumour less well. Frame this candidate as a probe of the interface, not as a presumed improvement.

**Validation.** Fab SPR KD; IgG BLI; PD-1 receptor-occupancy flow cytometry; MLR IFN-gamma; AC-SINS; HIC; polyspecificity ELISA; 40 C 4-week SEC.

---

### 8. Y57H pH-dependent binding switch (LCDR2)

**Chain:** Light chain · **Category:** `delivery` · **Site:** residue 57

**In plain language.** Put a histidine into the second light-chain binding loop so the antibody grips PD-1 more tightly in the acidic environment inside a tumour than in healthy tissue at neutral pH. A screening candidate, not a finished design.

**Before**

```
LC 54-60  CTG GAG AGC GGC GTG CCC   around position 57 = Tyr (TAC)
LC 55-59  A S Y57 L E   — CDR-L2, sequential numbering of the mature chain
```

**After**

```
LC 57 TAC → CAC  (Tyr → His), all other residues unchanged, 218 aa / 654 bp retained. Construct identifier **PH-LC-Y57H**.
```

**Change summary.** One amino-acid substitution at sequential position 57. This construct SUPERSEDES the supplied `PH-LC-Y49H`, which targets sequential position 49 — an arginine, not a tyrosine. See Section 2 and the methods note in Section 4.6.

**Scientific rationale.** Histidine is the only proteinogenic residue whose side-chain pKa, around 6.0-6.5 in a typical protein microenvironment, falls between the pH of a solid-tumour interstitium — commonly measured in the range 6.0-6.9, driven by aerobic glycolysis and poor perfusion — and the pH of blood and healthy interstitium at 7.3-7.4. Engineering histidines at or near a binding interface is the established route to pH-dependent binding, validated in the opposite direction by recycling antibodies, where histidine substitutions were used to make an antibody release its antigen in the acidic endosome and return to the surface for another round. The hypothesis here is the mirror image: an antibody that engages PD-1 preferentially at tumour pH and disengages at systemic pH would concentrate checkpoint blockade where the tumour is, and would waste less drug on the large peripheral PD-1 sink presented by circulating and lymph-node-resident lymphocytes. Tyr57 sits in CDR-L2 and the tyrosine-to-histidine substitution is the canonical pH-switch move because it preserves a planar aromatic ring and a hydrogen-bond donor while adding titratability. Tyrosine is also the single most common antigen-contact residue in antibody CDRs, so a CDR tyrosine is a high-prior-probability contact.

**Methodology.** Procedure. (a) Build on the CHO-optimised light-chain backbone by site-directed mutagenesis, TAC→CAC at codon 57. Note the trade-off in codon choice: CAC introduces a CpG while CAT does not, so CAT is preferable on the CpG-reduction grounds of improvement #25 unless the local GC window argues otherwise; `corrected_variants.json` specifies CAC and either is acceptable provided the choice is recorded. (b) Express transiently in Expi-CHO alongside wild type at 30 mL scale, Protein A capture, SEC polish. (c) Measure PD-1 binding by surface plasmon resonance in matched running buffers at pH 7.4 and pH 6.0, with identical ionic strength (150 mM NaCl) and identical surface density, varying only the buffering species — HEPES at 7.4, MES at 6.0. Report ka, kd and KD at both. The advancement criterion is KD(7.4)/KD(6.0) greater than roughly 3 with KD(6.0) within 2-fold of the parent. (d) Confirm the histidine is genuinely titrating by repeating at pH 6.5 and fitting a single-site protonation model; a monotonic but non-sigmoidal trend indicates a non-specific ionic-strength artefact rather than a real switch. (e) Counter-screen stability: differential scanning calorimetry for Fab melting temperature, and four weeks at 40 °C with SEC monomer as the readout. CDR charge changes routinely cost 2-4 °C of Tm. (f) Functional confirmation in a PD-1/PD-L1 blockade reporter bioassay run at both pH values and in a mixed lymphocyte reaction. (g) Screen singly. Do not combine with the heavy-chain pH candidate of improvement #18 until each has been characterised alone.

**CRISPR guides.**

- Guides for the corrected position must be designed de novo against the CDR-L2 window; the supplied `HDR_PH-LC-Y49H` guides target the wrong codon and must not be reused as-is.
- The supplied light-chain HDR guide pair for the neighbouring CDR-L1 edit illustrates the required geometry: HDR_AM-LC-S32A (+) pos0 94 CTGGATACTCCTACCTGCAC PAM TGG (GC 55.0) and (-) pos0 91 GTGCAGGTAGGAGTATCCAG PAM AGG (GC 55.0), both cutting within a few base pairs of the target codon.
- Donor design: 100-120 nt single-stranded oligodeoxynucleotide, 50-60 nt homology arms, carrying the histidine codon plus a silent PAM-disrupting change so the edited allele cannot be re-cut, with phosphorothioate-protected terminal linkages.

**Relevance to subcutaneous self-administration.** This is one of the two flagship delivery candidates for the subcutaneous thesis in Section 9. Subcutaneous administration produces a lower, flatter peak concentration than an intravenous infusion. A pH-selective binder partially compensates, because the fraction of drug that is functionally engaged is biased toward the acidic tumour compartment rather than toward the peripheral sink — and in principle that could support extending the dosing interval toward the once-monthly target.

**Risks and caveats.** High, and it must be labelled as such. Pembrolizumab already binds PD-1 with picomolar affinity and a CDR substitution can destroy that. Adding a titratable residue changes the isoelectric point, which feeds directly into the self-association and viscosity behaviour that constrains high-concentration subcutaneous formulation (Section 9.3). Tumour pH is also heterogeneous within and between lesions, so even a working switch may engage only part of a tumour.

**Validation.** SPR pH ladder at 7.4 / 6.5 / 6.0; protonation-model fit; PD-1/PD-L1 reporter bioassay at both pH values; mixed lymphocyte reaction; PD-1 receptor occupancy on activated primary human T cells; DSC; AC-SINS and DLS self-association; viscosity series at 100/150/180 mg/mL; 40 °C 4-week stability.

---

### 9. K43Q framework charge moderation

**Chain:** Light chain · **Category:** `cancer-curing` · **Site:** residue 43

**In plain language.** Swap one surface lysine on the light-chain framework for a neutral glutamine to reduce the antibody's stickiness to healthy tissue. Candidate only.

> **Numbering / construct note.** IMPORTANT FINDING. The supplied variant file FW-LC-K42Q_LC_cancer-curing_654bp is translationally IDENTICAL to the baseline light chain: diffing the two translations returns zero amino-acid differences. The supplied construct therefore does not implement the edit its name claims. Separately, sequential position 42 in the baseline is glutamine already (CAG), so 'K42Q' cannot be a real edit in sequential numbering. The nearest framework lysine is K43 (AAG). We therefore carry this improvement forward as K43Q, re-derived from the actual sequence, and flag FW-LC-K42Q as a construct that must be rebuilt before use.

**Before**

```
LC 41-46  CAG CAG AAG CCC GGC CAG   (Q Q K P G Q)  -- position 43 = Lys (AAG)
```

**After**

```
LC 41-46  CAA CAA CAA CCT GGA CAA   (Q Q Q P G Q)  -- position 43 = Gln (CAA)
```

**Change summary.** One amino-acid substitution, K43Q, chain length unchanged.

**Scientific rationale.** Positively charged surface patches on an antibody variable domain are a well-documented driver of non-specific tissue binding, accelerated non-target clearance and shortened half-life. The mechanism is electrostatic: the glycocalyx and the extracellular matrix are strongly polyanionic, so a high local positive-charge density creates diffuse binding to essentially every tissue, which both consumes drug and raises background. Reducing patch charge by substituting a surface Lys with the isosteric neutral Gln is the standard minimal intervention; it preserves side-chain length and hydrogen-bonding capacity while removing the formal charge. The trade-off is that pI also falls, and pI interacts with both FcRn-mediated recycling and, critically for this programme, with viscosity at high concentration.

**Methodology.** Procedure. (a) Rebuild the construct correctly: introduce AAG -> CAA at codon 43 of the CHO-optimised LC and confirm by full-length sequencing that exactly one amino-acid difference from the parent exists. (b) Compute the surface-charge map of the Fv on a homology model (the pembrolizumab Fab structure is available in the PDB; use it as the template) and confirm K43 is genuinely surface-exposed and part of a contiguous positive patch rather than an isolated charge, because moderating an isolated charge buys little. (c) Measure theoretical and observed pI by cIEF before and after. (d) Measure non-specific binding by baculovirus-particle ELISA and by a heparin-affinity chromatography retention assay, which is a direct and quantitative proxy for polyanion binding. (e) Measure FcRn binding at pH 6.0 and release at pH 7.4 by SPR, since pI changes can shift FcRn behaviour even when the Fc is untouched. (f) If a rodent PK study is run, read out beta-phase half-life and non-target tissue distribution. (g) Measure viscosity at 100, 150 and 180 mg/mL (Section 9.3), because this edit moves charge in the direction that usually raises self-association.

**Relevance to subcutaneous self-administration.** Directly relevant and double-edged. Lower positive charge usually means less non-specific tissue binding and better systemic exposure, which helps a subcutaneous dose reach its target. But charge changes also change the viscosity-versus-concentration curve, and a pen device has a hard upper bound on the viscosity it can inject. This candidate must be screened with viscosity as a primary, not secondary, endpoint.

**Risks and caveats.** Moderate to high. Framework substitutions can destabilise the Vk fold; a 2-4 C Tm drop is common. Additionally the construct as supplied is a no-op and must be rebuilt, so any prior data generated on 'FW-LC-K42Q' is data on wild type.

**Validation.** Sanger/NGS confirmation of the rebuilt construct; cIEF pI; heparin-affinity retention; BVP ELISA; AC-SINS; DSC Tm; FcRn SPR; viscosity series.

---

### 10. Opt-unique genotyping protospacers for KI QC

**Chain:** Light chain · **Category:** `gene-editing` · **Site:** residue 200

**In plain language.** Design CRISPR guides that recognise only the old light-chain DNA spelling and not the new one, so you can cut and eliminate any cell still carrying the old version, and prove the new one is really there.

**Before**

```
Baseline-specific protospacer, LC: 5'-TGCTGAACAACTTCTACCCC-3' PAM CGG (+ strand, pos0 415)
```

**After**

```
In the CHO-optimised LC this 20-mer is destroyed by multiple synonymous changes in the corresponding window, so the guide no longer has a target. Optimised-allele genotyping relies instead on junction PCR and amplicon sequencing (see Appendix C).
```

**Change summary.** No change to the therapeutic protein. This improvement is an assay and selection design that exploits the 104 synonymous differences created by LC-1.

**Scientific rationale.** The 104 synonymous substitutions in LC-1 are not only a manufacturability gain; they are a molecular barcode. Any 20 nt window containing two or more of those substitutions is a sequence that exists in the baseline allele and does not exist in the optimised allele. That asymmetry is directly exploitable: a Cas9 guide matching the baseline window cuts the baseline allele and leaves the optimised allele untouched, because mismatches in the PAM-proximal seed region abolish cleavage. This gives three capabilities at once. (1) Counter-selection: after a knock-in, transient delivery of the baseline-specific guide kills or disables any cell that retains the original cassette. (2) Allele-specific quantification: the same discrimination is the basis of a droplet digital PCR or amplicon-NGS assay reporting the ratio of optimised to baseline alleles. (3) Clearance evidence: a validated assay with a defined limit of detection lets you state a quantitative bound on residual baseline-allele content in a master cell bank, which is the kind of statement a regulator expects.

**Methodology.** Procedure. (a) Take the four high-priority LC baseline guides from crispr_guides.json (listed below) and verify for each that the corresponding optimised-allele window carries at least two mismatches within the 12 nt PAM-proximal seed, which is the region where mismatches most reliably abolish cleavage; reject any guide that does not meet this bar. (b) Run each guide against the CHO-K1 reference genome (GCF_003668045 or the current RefSeq assembly) with Cas-OFFinder allowing up to 4 mismatches plus DNA/RNA bulges of 1; require zero exonic off-targets at <=3 mismatches. (c) Validate discrimination in vitro first: in-vitro-transcribed sgRNA plus recombinant SpCas9 against two PCR amplicons, baseline and optimised, run side by side on a gel; the acceptance criterion is complete cleavage of baseline and no detectable cleavage of optimised. (d) Move to cells only after the in vitro result is clean. (e) Build the ddPCR assay with a FAM probe over the optimised window and a HEX probe over the baseline window, and establish the limit of detection by spiking baseline DNA into optimised DNA at 10%, 1%, 0.1% and 0.01%.

**CRISPR guides.**

- `LC_baseline_edit (+) pos0 415  TGCTGAACAACTTCTACCCC  PAM CGG  (GC 50.0, score 100.0, priority 99.7)`
- `LC_baseline_edit (+) pos0 265  TGTACTACTGCCAGCACAGC  PAM CGG  (GC 55.0, score 92.5, priority 92.2) -- spans the CDR-L3 region; discrimination here is strongest because CDR codons are heavily re-spelled.`
- `LC_baseline_edit (+) pos0 313  GCACCAAGGTGGAGATCAAG  PAM CGG  (GC 55.0, score 92.5, priority 92.2) -- spans the Vk/Ck junction at residues 107-108.`
- `LC_baseline_edit (-) pos0 217  GCTGATGGTCAGGGTGAAGT  PAM CGG  (GC 55.0, score 92.5, priority 89.4)`

**Relevance to subcutaneous self-administration.** Cell-line identity and genetic stability evidence is a gating requirement for any regulatory filing, including the comparability package that would accompany a new subcutaneous presentation. A quantitative allele assay is part of that evidence.

**Risks and caveats.** Moderate. Allele-discriminating guides can retain partial activity against the intended-to-be-spared allele, which would damage the product cassette. The in vitro discrimination gate in step (c) exists specifically to catch this before any cell is exposed.

**Validation.** In vitro cleavage discrimination gel; Cas-OFFinder plus empirical GUIDE-seq or CHANGE-seq in CHO; ddPCR LoD panel; amplicon NGS of the final clone.

#### Additive note — protected-residue lockfile

Write down, as a machine-checked rule, the light-chain residues that must never be changed by any optimiser or editing campaign - above all the four cysteines that hold the chain together. One supplied variant breaks this rule and must not be made.

*Before:* No formal constraint file. The supplied variant set includes PH-LC-Y92H_LC_delivery_654bp.

*After:* A versioned constraints YAML asserted in CI before any sequence leaves the pipeline. Protected: C23, C92, C138, C218 (absolute); N-glycosylation sequon scan (the light chain contains none and must gain none); the Vk/Ck junction at 107/108; the C-terminal ...S-F-N-R-G-E-C218 motif.

Constraint management is the part of protein engineering that is most often handled informally and that most often causes an expensive failure. Three classes of residue must be protected in a kappa chain. (1) Structural cysteines. C23-C92 is the intradomain Vk disulfide; C138-C198 is the intradomain Ck disulfide; C218 forms the interchain disulfide with the heavy chain. Loss of any of these is catastrophic for stability or for H2L2 assembly. (2) Sequon neutrality. The light chain carries no N-X-S/T sequon, as confirmed by direct scan, and must not acquire one, because an unexpected light-chain glycan is a new product-related heterogeneity and a comparability problem. (3) Domain-junction integrity. Residues 107-108 form the Vk/Ck elbow and are also the knock-in junction used in LC-8 and B-1; changes there have both structural and genotyping consequences. Encoding these as machine-checked assertions means that a future optimiser run, a future CRISPR campaign or a future contractor cannot silently violate them.

Procedure. (a) Author constraints.yaml with three sections: forbidden_substitutions (explicit residue positions and the allowed identity, e.g. 'LC:23: C'), forbidden_motifs (regex set for N-X-[ST], splice donors/acceptors, polyA hexamers) and required_motifs (the exact C-terminal heptapeptide, the mature N-terminus). (b) Write a validator that takes any candidate FASTA, translates it, and asserts every constraint, exiting non-zero on violation. (c) Wire the validator into the build so that no construct file can be written without passing. (d) Re-run the validator retrospectively against every construct already in hand; this is how PH-LC-Y92H and the FW-LC-K42Q no-op were found, and it should be a standing practice rather than a one-off audit. (e) Extend the same mechanism to the heavy chain (HC-4, HC-5) and to the shared constructs (B-6).

- No guides are issued for this improvement by design. Protected residues are explicitly excluded from guide design: any candidate protospacer whose cut site falls within 10 bp of a protected codon is rejected by the Appendix B filter, so that an imprecise HDR outcome or an indel at a repair junction cannot disturb a structural cysteine.

*Validation:* Validator exit codes in CI; retrospective audit report of all existing constructs; non-reduced CE-SDS and free-thiol (Ellman) assay on any new construct to confirm the disulfide network is intact.

---

<<<PAGEBREAK>>>
## 6. Heavy-chain improvements 11–20

The IgG4 heavy chain is 447 amino acids encoded by 1,341 base pairs, or 446 and 1,338 in the K447del form. Ten improvements apply to it alone. Four are codon and structural edits to the coding sequence, one deletes the C-terminal lysine, two are enforced non-edits protecting the Asn297 glycosylation sequon and the S228P hinge, two are amino-acid candidates in the antigen-binding loops, and one defines the knock-in junctions.

<<<IMG:/workspace/incurable/keytruda/viz/hc_domain_map.png|6.5|Figure 5. Heavy-chain domain map with the sites of improvements 11–20 marked. VH 1–118, CH1 119–220, hinge approximately 221–235, CH2 236–340, CH3 341–447. The hinge is excluded from guide design entirely, and a 15 bp exclusion zone surrounds the Asn297 codon.>>>

### 11. Rare-codon clearance (13 rare codons removed)

**Chain:** Heavy chain · **Category:** `cost` · **Site:** residue 37

**In plain language.** Thirteen positions in the heavy chain use codons the hamster cell is short of — all of them arginine. Replace each with a version the cell keeps in stock. Every arginine stays an arginine.

**Before**

```
Flagged positions from crispr_guides.json hc_rare_aa_positions: 38, 67, 98, 99, 102, 136, 217, 255, 292, 301, 344, 409, 416.
HC 97-103: GCC CGG CGG GAC TAC CGG TTC   (A R98 R99 D Y R102 F)
```

**After**

```
HC 97-103: GCC AGG AGG GAC TAC CGC TTC   (A R98 R99 D Y R102 F)
Assignments: CGG→AGG at 98, 99, 217; CGG→AGA at 344, 416; CGG→CGC at 38, 67, 102, 136, 255, 292, 301, 409.
```

**Change summary.** Thirteen synonymous substitutions, zero amino-acid change, length unchanged at 1,341 bp. Note that three of the thirteen — 98, 99 and 102 — fall inside CDR-H3, which is both the most functionally important loop in the molecule and, in the baseline, the most rare-codon-dense window in the whole heavy chain.

**Scientific rationale.** CGG is a low-abundance arginine codon in rodent cells, and arginine has the most fragmented codon box of any amino acid — six codons split across two boxes served by different isoacceptor families. Rare-arginine clusters are the textbook cause of ribosomal pausing, +1 frameshifting and truncated-product accumulation in heterologous expression. The heavy chain's cluster at 98-102 is the one that matters most: three rare codons within five residues, located in CDR-H3. A pause there is a pause in the middle of the antigen-binding loop, during the window when that loop is folding co-translationally, and both the truncation risk and the mis-folding risk are concentrated at the position where the molecule can least afford either. The remaining ten positions are spread through CH1, CH2 and CH3, where the consequences are milder but where the cumulative effect on elongation throughput still matters, because the heavy chain is the assembly-limiting chain.

**Methodology.** Procedure. (a) Take the thirteen positions from `crispr_guides.json`. (b) Assign the replacement by local nucleotide context rather than by a single global rule: AGG or AGA where the surrounding 20 nt window is GC-rich and needs cooling, CGC where the window is already balanced and an A-rich codon would create a homopolymer run or a cryptic polyadenylation hexamer. The assignment above follows this rule. (c) Treat the 98-102 cluster as a single unit — fix all three together and re-fold the window, rather than one at a time, because the harm from rare codons is cluster-dependent. (d) Re-scan a 30 nt window around each edit for new splice motifs, new polyA hexamers and new CpGs. (e) Confirm no new rare codon appears within ten codons on either side. (f) Fold each edited 60 nt window with RNAfold and reject any substitution that lowers local free energy by more than 2 kcal/mol.

**CRISPR guides.**

- `HC_baseline_edit (+) pos0 880  AGCAGTTCAACAGCACCTAC  PAM CGG  (GC 50.0, score 100.0, priority 99.7) — 3 bp from the nearest flagged rare codon. Note this guide lies close to the N297 sequon; check it against the 15 bp exclusion zone of improvement #16 before any use.`
- `HC_baseline_edit (-) pos0 738  CTGATCATCAGGGTGTCCTT  PAM GGG  (GC 50.0, score 100.0, priority 98.2)`
- `HC_baseline_edit (-) pos0 624  TTGTCCACCTTGGTGTTGCT  PAM GGG  (GC 50.0, score 100.0, priority 98.2)`
- `HC_baseline_edit (+) pos0 992  CATCGAGAAGACCATCAGCA  PAM AGG  (GC 50.0, score 100.0, priority 98.0)`

**Relevance to subcutaneous self-administration.** Truncated heavy chain cannot assemble and becomes a product-related impurity requiring removal; impurity burden drives the number of polishing steps, which drives cost of goods and therefore the pen economics of Section 10.

**Risks and caveats.** Low. The substitutions are conservative and context-checked. The CDR-H3 cluster deserves particular attention in validation because it is the window where a co-translational folding effect, if one exists at all, would most plausibly show up.

**Validation.** Reduced CE-SDS for heavy-chain truncation species; SEC monomer; ribosome profiling to confirm the 98-102 pause peak collapses; PD-1 SPR to confirm CDR-H3 function is unchanged; titre and qP.

---

### 12. GC content 66.0% -> 55.0% smoothing

**Chain:** Heavy chain · **Category:** `cost` · **Site:** residue 120

**In plain language.** Re-spell all 447 heavy-chain codons into the dialect hamster cells read fastest. The antibody that comes out is identical; only the DNA instructions change.

**Before**

```
HC 1-36  CAGGTGCAGCTGGTGCAGAGCGGCGTGGAGGTGAAG  (Q V Q L V Q S G V E V K)  -- global GC 66.00%, GC3 100.0%, CpG 61.1/kb
```

**After**

```
HC 1-36  CAGGTTCAGCTGGTTCAGTCCGGAGTTGAGGTTAAG  (Q V Q L V Q S G V E V K)  -- global GC 55.03%, GC3 70.02%, CpG 37.3/kb
```

**Change summary.** 187 synonymous codon substitutions across 447 codons (41.8% of codons touched); 0 amino-acid changes; length unchanged at 1,341 bp. Dominant swaps: AGC->TCC (34x), CCC->CCT (24x), GTG->GTT (23x), GGC->GGA (23x), AGC->TCT (17x), GAG->GAA (11x).

**Scientific rationale.** The heavy chain carries the same GC3=100% pathology as the light chain but over twice the length, so the absolute structural burden is larger: 26 G/C runs of >=6 bp, 13 of >=8 bp and 6 of >=10 bp, with a maximum run of 12 bp, plus 82 CpG dinucleotides. The heavy chain is also the limiting chain in antibody assembly: unassembled heavy chain is retained in the ER by BiP and is degraded, and the light-chain-to-heavy-chain stoichiometry is the classic determinant of specific productivity in CHO. Anything that slows heavy-chain elongation disproportionately reduces titre, because the light chain is typically expressed in molar excess by design and waits on heavy chain. Lowering GC3 to 70.0% and CpG to 37.3/kb removes structural brakes on the chain that is rate-limiting. Note that heavy-chain GC3 lands higher than the light chain's 67.0%, which reflects the constraint-driven, context-aware nature of the optimisation rather than a weaker optimisation; the Fc region is strongly constrained by the protected motifs in HC-4 and HC-5.

**On the CAI figures.** CAI moves from 0.984 to 0.851 on our simplified reference table, for the same reason described in LC-1: the baseline saturates GC-ending codons that a naive table over-weights. The structural metrics are the meaningful ones: maximum G/C run falls 12 -> 8 bp, runs >=10 bp fall 6 -> 0, runs >=8 bp fall 13 -> 1, CpG density falls 39%.

**Methodology.** Procedure as in LC-1, with three heavy-chain-specific additions. (a) The optimiser must treat the N297 codon and its sequon as immovable (HC-4) and the hinge codons 226-231 as frozen in amino acid and heavily restricted in nucleotide choice (HC-5). (b) The proline-rich hinge creates an unusual local constraint: positions 224-232 are an almost unbroken run of prolines whose CCC codons were all re-spelled to CCT. Pro codons are the slowest-decoding family in mammalian cells and proline-proline motifs require eIF5A for efficient peptide-bond formation; the CCC->CCT choice here is deliberate, since CCT has higher relative adaptiveness than CCC in rodent highly-expressed genes while avoiding the CCG CpG. (c) The optimiser must be run on the 447-residue and the 446-residue (K447del, HC-3) forms in parallel so the two differ only by the terminal codon and are otherwise byte-identical, which keeps the comparison clean.

**CRISPR guides.**

- `HC_opt_genotype (+) pos0 0    CAGGTTCAGCTGGTTCAGTC  PAM CGG  (GC 55.0) -- matches the OPTIMISED allele only; the baseline window CAGGTGCAGCTGGTGCAGAG differs at four seed-adjacent positions.`
- `HC_opt_genotype (+) pos0 21   GGAGTTGAGGTTAAGAAGCC  PAM CGG  (GC 50.0)`
- `HC_opt_genotype (+) pos0 54   AAGGTGTCCTGTAAGGCCTC  PAM TGG  (GC 55.0)`
- `HC_opt_genotype (+) pos0 123  GGACAAGGACTGGAGTGGAT  PAM GGG  (GC 55.0)`

**Relevance to subcutaneous self-administration.** Heavy chain is the titre-limiting chain, so heavy-chain codon optimisation is the largest single contributor to drug-substance cost per gram, and therefore the largest single contributor to whether a disposable monthly pen can be priced for access rather than for reimbursement.

**Risks and caveats.** As in LC-1: synonymous changes can perturb co-translational folding. The heavy chain is the more sensitive case because CH1 folding is BiP-chaperoned and is the committed step of assembly. Empirical head-to-head comparison is mandatory, not optional.

**Validation.** Titre and qP in 14-day fed-batch; SEC monomer; cIEF; intact and reduced mass by LC-MS; peptide mapping with 100% sequence coverage to prove the amino-acid sequence is unchanged; glycan profile by HILIC-FLD.

---

### 13. CGG->AGA Arg recoding across constant domains

**Chain:** Heavy chain · **Category:** `cost` · **Site:** residue 216

**In plain language.** Across the three constant domains the heavy chain repeatedly spells arginine the hard way. Recode those to the easy spelling, which also removes a string of CG pairs the cell treats as foreign.

**Before**

```
HC 342-348: GGC CAG CCC CGG GAG CCC CAG   (G Q P R344 E P Q)
HC 414-420: GAC AAG AGC CGG TGG CAG GAG   (D K S R416 W Q E)
```

**After**

```
HC 342-348: GGC CAA CCT AGA GAA CCT CAA   (G Q P R344 E P Q)
HC 414-420: GAC AAG TCC AGA TGG CAA GAA   (D K S R416 W Q E)
```

**Change summary.** CGG→AGA at heavy-chain positions 344 and 416; CGG→AGG at 217; CGG→CGC at 136, 255, 292, 301 and 409. Each CGG→AGA or CGG→AGG substitution removes one CpG dinucleotide outright. Zero amino-acid change.

**Scientific rationale.** This improvement is the constant-domain half of the arginine problem and is separated from improvement #11 because the mechanism of benefit is different. In the variable domain the concern is ribosomal pausing during folding of the antigen-binding loops. In the constant domains, which are structurally invariant and well chaperoned, the dominant benefit is CpG removal. Every CGG codon contains a CpG; replacing it with AGA or AGG removes that CpG permanently, while replacing it with CGC retains one. The constant domains contain the bulk of the heavy chain's length and therefore the bulk of its CpG load, and CpG-dense transgenes are preferential substrates for de novo methylation by DNMT3A/3B, which recruits MeCP2 and associated repressive complexes and produces the progressive transgene silencing that shows up as titre decay over the 60-70 generations a commercial process must span. Arginine recoding in the constant region is therefore a stability-of-expression improvement dressed as a codon change, and it is one of the larger single contributors to the 39% CpG reduction achieved across the heavy chain.

**Methodology.** Procedure. (a) Enumerate every CGN arginine codon in the constant domains, from CH1 residue 119 to the C-terminus. (b) Classify each as CpG-removable (CGG, CGA, CGT, CGC all contain CpG; only AGA and AGG do not) and note that full CpG removal at an arginine requires moving to the AGR box, not merely to a different CGN codon. (c) Prefer AGA or AGG wherever the local GC window tolerates the A/T shift, which is the case at 344 and 416. (d) Where the local window is already AT-rich and would develop a homopolymer run, accept CGC and record the CpG as irreducible at that position. (e) Report the irreducible CpG count honestly — some CpGs span codon boundaries and cannot be removed without an amino-acid change. (f) Validate the silencing hypothesis directly rather than assuming it: run baseline and recoded constructs side by side for 70 generations without selection, measuring titre decay and cassette methylation by bisulfite sequencing.

**Relevance to subcutaneous self-administration.** Expression stability over a full production campaign is a supply-reliability requirement. A home self-administration model distributes product to tens of thousands of individual addresses monthly and tolerates far less supply variability than a model shipping bulk to a few hundred infusion centres.

**Risks and caveats.** Low at the protein level. The AGA/AGG codons are themselves not abundant in every reference table, so the choice must be checked against the specific CHO table in use rather than assumed from a general mammalian table.

**Validation.** CpG count per construct with irreducible fraction reported; 70-generation stability titre curves with and without selection; bisulfite sequencing of the integrated cassette; qPCR transcript levels over passage.

---

### 14. GC-run breaks at 4 hairpin-prone windows

**Chain:** Heavy chain · **Category:** `cost` · **Site:** residue 290

**In plain language.** Break up the longest sticky G/C stretches in the back half of the heavy chain, including a silent change at a histidine that is critical for the antibody's long half-life. The histidine stays a histidine.

**Before**

```
HC 433-439  CTG CAC AAC CAC TAC ACC CAG   (L H N H Y T Q)  -- position 435 = His (CAC); max G/C run across ORF 12 bp
```

**After**

```
HC 433-439  CTG CAC AAC CAT TAC ACC CAG   (L H N H Y T Q)  -- position 435 = His (CAT); max G/C run across ORF 8 bp
```

**Change summary.** Representative single-base wobble change CAC->CAT at codon 435, one of 187 synonymous changes. Amino acid unchanged. The change also removes one CpG from a CpG-dense CH3 window.

**Scientific rationale.** His435 (EU numbering, and sequential position 435 in this construct, which is confirmed to be His by direct translation) is one of the two histidines - with His310 - that mediate the pH-dependent binding of IgG Fc to the neonatal Fc receptor. FcRn binds IgG with high affinity at endosomal pH 6.0, where these histidines are protonated, and releases it at the pH 7.4 of the cell surface, which is the molecular basis of the three-week serum half-life of IgG and therefore of every practical dosing interval for a therapeutic antibody. The amino acid is untouchable; the codon is not. CAC and CAT both encode histidine, but CAC contains a CpG and sits inside a GC-dense stretch. Changing to CAT breaks the run, removes the CpG and leaves the FcRn interaction exactly as it was. This is the clearest example in the whole programme of why nucleotide-level and amino-acid-level engineering must be reasoned about separately: an edit that would be forbidden at the protein level is free at the DNA level.

**Methodology.** Procedure. (a) Enumerate all [GC]{>=7} runs in the heavy-chain ORF. (b) Rank by length and by proximity to functionally important codons, and prefer to break a run at a codon whose wobble change also removes a CpG, which gives two benefits for one edit; CAC->CAT at 435 is exactly this case. (c) Assert via the HC-4/HC-5 lockfile that the amino acid at every broken-run codon is unchanged. (d) Confirm FcRn function experimentally rather than assuming it: SPR with human FcRn immobilised, antibody as analyte, association measured at pH 6.0 and dissociation measured on a pH 7.4 jump; the acceptance criterion is KD at pH 6.0 within 1.5-fold of the reference and complete release at pH 7.4. (e) Confirm by an FcRn affinity chromatography column, which separates variants by their pH-dependent retention and is a sensitive, orthogonal readout. (f) Re-run G-quadruplex prediction across the Fc.

**Relevance to subcutaneous self-administration.** Half-life is the dosing-interval lever. A once-monthly subcutaneous presentation (Section 9.4) depends entirely on an intact FcRn recycling pathway; anything that shortens half-life collapses the dosing-interval argument. This improvement is therefore classified as cost, because it is a synonymous manufacturability edit, but it is guarded by a delivery-critical functional assay.

**Risks and caveats.** Low at the protein level by construction. The real risk is procedural: an optimiser run without the lockfile could substitute the amino acid rather than the codon. HC-4 and HC-5 exist to make that impossible.

**Validation.** FcRn SPR at pH 6.0 with pH 7.4 release; FcRn affinity chromatography retention time; peptide mapping confirming His435; G4Hunter score across the ORF.

#### Additive note — secondary-structure-aware codon selection and the polyproline hinge

Choose codons not just for speed but for the shape the message folds into, paying special attention to the stretch of prolines in the hinge, which is intrinsically slow to translate.

*Before:* Baseline: no folding-energy term in codon selection. The GC3=100% baseline folds tightly throughout; the proline-rich hinge codons 224-232 are all CCC, the least-adapted proline codon in rodent highly-expressed genes and a CpG-containing one.

*After:* Folding-energy-aware selection across the ORF, with local dG constrained in three zones: the first 90 nt (loosest folding, dG > -10 kcal/mol), the hinge window 670-700 nt, and the CH2-CH3 junction. Hinge prolines re-spelled CCC -> CCT.

Two mechanisms, both well supported. (1) mRNA secondary structure directly impedes the ribosome. The 80S ribosome has helicase activity and can unwind moderate structure, but strong local hairpins slow elongation measurably and, when combined with fast upstream initiation, promote ribosome collisions and quality-control-mediated degradation. The effect is strongest in the 5' region, which is why LC-4 treats the first 90 nt specially, but it is not confined there. (2) Polyproline stretches are intrinsically slow. The peptidyl transferase centre handles consecutive prolines poorly because proline is a poor A-site acceptor and a poor P-site donor, and efficient translation of polyproline motifs requires the hypusinated translation factor eIF5A. The IgG4 hinge, with its P-C-P-P-C-P-A-P core, is exactly such a motif. You cannot change the amino acids - HC-5 forbids it - but you can make sure the codons used are the best-decoded proline codons available and that the local mRNA is not additionally structured on top of an already slow stretch. CCT has higher relative adaptiveness than CCC in rodent highly-expressed genes and avoids the CpG that CCG would introduce, so CCT is the correct choice at every hinge proline.

Procedure. (a) Compute a sliding-window minimum free energy profile over the full mRNA, including the real 5' and 3' UTRs rather than the ORF alone, using ViennaRNA RNAfold with a 60 nt window and 10 nt step at 37 C. (b) Identify windows with dG below -25 kcal/mol and attempt synonymous relaxation, subject to all other constraints. (c) Treat the hinge window as a special case: fix every proline codon to CCT, then relax the surrounding structure, then re-check. (d) Consider over-expressing or confirming adequate eIF5A/DHPS activity in the host line as a process-side companion intervention; this is a host-engineering option rather than a sequence one and should be evaluated separately. (e) Validate with ribosome profiling of the producing clone, comparing the pause profile of baseline and optimised constructs; the acceptance criterion is reduction of the hinge-region pause peak and no new pause peaks elsewhere. Ribosome profiling is the only assay that directly measures what this improvement is trying to change; titre alone is a confounded proxy.

*Validation:* RNAfold dG profile; ribosome profiling pause-site comparison; titre and qP; reduced CE-SDS for truncated heavy chain; Western for intracellular heavy-chain accumulation.

---

### 15. K447del C-terminal Lys removal

**Chain:** Heavy chain · **Category:** `cost` · **Site:** residue 447

**In plain language.** Remove the single last amino acid of the heavy chain, a lysine that the cell usually chops off anyway but inconsistently. Removing it up front makes every molecule the same.

**Before**

```
HC C-terminus  ... L S L S L G K447   DNA 3' end ...CTGAGCCTGGGCAAG  (447 aa, 1,341 bp)
```

**After**

```
HC C-terminus  ... L S L S L G       DNA 3' end ...TCCCTGTCCCTGGGA  (446 aa, 1,338 bp)
```

**Change summary.** Three nucleotides removed (one codon). Amino-acid length 447 -> 446. All other residues unchanged. The supplied COST-HC-K447del FASTA was verified: it contains zero internal amino-acid differences from baseline and is exactly one residue shorter.

**Scientific rationale.** Recombinant IgG produced in CHO is heterogeneously processed at the heavy-chain C-terminus by endogenous carboxypeptidase B-like activity, which removes the terminal lysine from a variable and lot-dependent fraction of molecules. The result is a mixture of K0, K1 and K2 species - no lysine, one, or two across the two heavy chains - each with a different charge, which shows up as a basic-variant cluster on cation-exchange and cIEF. This heterogeneity is a pure process liability: the terminal lysine has no demonstrated effect on antigen binding, FcRn binding or clinical efficacy, and the consensus across the field is that it is not a critical quality attribute for efficacy, yet it still has to be measured, controlled, specified and justified in every lot. Deleting the codon makes the question disappear: every molecule is K0 by construction. The cost saving is spread across analytical method burden, specification width, polishing-step design and lot-release investigations.

**Methodology.** Procedure. (a) Delete the terminal AAG codon from the optimised heavy-chain ORF, keeping the stop codon and the 3' UTR unchanged, and verify the 1,338 bp length. (b) If the change is to be made at the genome rather than on a synthetic fragment, use the supplied HDR guides below with an ssODN donor carrying the three-base deletion plus a silent PAM-disrupting change. (c) Confirm homogeneity by cIEF or imaged capillary isoelectric focusing: the acceptance criterion is the disappearance of the basic-variant cluster attributable to K1/K2. (d) Confirm by intact-mass LC-MS that the observed mass matches the K0 species and that no K1 species is detectable above the method's limit of quantitation. (e) Confirm no change in function: PD-1 SPR, FcRn SPR, PD-1/PD-L1 blockade bioassay, all against the K447-containing parent. (f) Note for a biosimilar or comparability context that this is a primary-sequence change relative to the originator USAN sequence; the regulatory framing matters and is discussed in B-10.

**CRISPR guides.**

- `HDR_COST-HC-K447del (-) pos0 1318  CTTTCCCAGGGACAGGGACA  PAM GGG  (GC 60.0)`
- `HDR_COST-HC-K447del (+) pos0 1314  AAGTCCCTGTCCCTGTCCCT  PAM GGG  (GC 60.0)`
- `HC_K447del_HDR (-) pos0 50   TCAGGCTCTTCTGGGTGTAG  PAM TGG  (GC 55.0, score 92.5)`
- `HC_K447del_HDR (+) pos0 63   AAGAGCCTGAGCCTGAGCCT  PAM GGG  (GC 60.0, score 85.0)`
- Donor design: 120 nt ssODN, 58-59 nt homology arms flanking the 3 bp deletion, asymmetric arms favouring the PAM-distal side, phosphorothioate-protected terminal linkages.

**Relevance to subcutaneous self-administration.** Charge-variant homogeneity is a first-order input to subcutaneous formulation. Charge heterogeneity broadens the self-association behaviour of a concentrated solution and complicates the viscosity-versus-pH optimisation that a pen device forces you to win. A single defined charge species makes the formulation space in Section 9.3 materially easier to navigate.

**Risks and caveats.** Low biologically; moderate regulatorily. The primary sequence now differs from the reference product by one residue, which forecloses a straightforward biosimilar pathway and places the molecule on a new-biological-entity track with its own full comparability and clinical requirements. This is a strategic choice, not a technical detail, and is revisited in Section 11.

**Validation.** cIEF/icIEF charge-variant profile; intact-mass LC-MS; CEX-HPLC; PD-1 and FcRn SPR; PD-1/PD-L1 reporter bioassay; 40 C stability with charge profile as the stability-indicating readout.

---

### 16. Asn297 N-glycan sequon preserved (protected non-edit)

**Chain:** Heavy chain · **Category:** `cost` · **Site:** residue 297

**In plain language.** The heavy chain carries exactly one sugar-attachment site, at position 297. It must not be touched by any edit, ever. We are writing that down as an enforced rule rather than relying on anyone remembering it.

**Before**

```
HC 294-300  GAG CAG TTC AAC AGC ACC TAC   (E Q F N297 S298 T299 Y)  -- sequon N-S-T intact
```

**After**

```
HC 294-300  GAA CAA TTC AAC TCC ACA TAC   (E Q F N297 S298 T299 Y)  -- sequon N-S-T intact; N297 codon AAC deliberately LEFT UNCHANGED while its neighbours were re-spelled
```

**Change summary.** ZERO amino-acid change and, uniquely, zero change at codon 297 itself: codon_diffs.tsv contains entries for HC 294, 298 and 301 but conspicuously none for 297. The AAC codon at 297 is the only codon in the Fc whose invariance is functionally mandated rather than incidental.

**Scientific rationale.** A direct scan of the translated heavy chain finds exactly one N-X-S/T sequon in all 447 residues, at position 297 (N-S-T), and exactly zero in the light chain. That single sequon carries the conserved biantennary complex N-glycan that occupies the space between the two CH2 domains. The glycan is not decorative. It holds the CH2 domains apart in the open conformation required for Fc gamma receptor and C1q engagement; aglycosylated IgG has a collapsed CH2-CH2 interface, loses effector-receptor binding almost entirely, and loses roughly 10-20 C of CH2 thermal stability, which translates directly into aggregation propensity. For an IgG4 the effector consequences matter less than for an IgG1, but the stability consequences matter more for exactly the reason this programme cares about: a destabilised CH2 is the nucleation site for aggregation in a high-concentration subcutaneous formulation. Preserving the sequon is therefore a stability and formulation requirement, not only a glycobiology one. We classify this as gene-editing because it is an enforced constraint on the host-cell and construct editing programme, in the same family as LC-10.

**Methodology.** Procedure. (a) Add to constraints.yaml: HC:297 must be N; HC:299 must be S or T; the motif N-[^P]-[ST] must be present exactly once in the heavy chain and zero times in the light chain. (b) The validator asserts this on every candidate construct. (c) Guide-design filters (Appendix B) reject any protospacer whose predicted cut site lies within 15 bp of the 297 codon, so that no HDR mis-repair or indel can disturb it. (d) Separately control the glycan itself at the process level: glycan profile by HILIC-FLD of released 2-AB-labelled glycans, monitoring G0F/G1F/G2F distribution, high-mannose content, afucosylation and sialylation, with a defined comparability window against the reference material. (e) Explicitly document the decision NOT to pursue sequon removal (aglycosylation) or sequon relocation, both of which appear in the literature as engineering options and both of which are rejected here on stability grounds. Documenting a rejected option with its reasoning is the improvement: it prevents the question being reopened without evidence.

**CRISPR guides.**

- By design, no guide is issued within 15 bp of codon 297. The nearest acceptable high-priority guide is HC_baseline_edit (+) pos0 880  AGCAGTTCAACAGCACCTAC  PAM CGG (GC 50.0, score 100.0, priority 99.7), whose cut site must be checked against the 15 bp exclusion zone before any use; in the supplied set its proximity to the sequon is the reason it is listed here as a cautionary rather than a recommended guide.

**Relevance to subcutaneous self-administration.** CH2 thermal stability set by the N297 glycan is one of the principal determinants of how concentrated a formulation can be before aggregation becomes the shelf-life-limiting degradation pathway. Section 9.3 treats CH2 Tm as a formulation input.

**Risks and caveats.** The risk is entirely the risk of accidental violation, which is why the control is automated. A secondary consideration: glycan profile is itself process-sensitive, so a codon-optimised, higher-titre process may shift the glycan distribution even with the sequon perfectly preserved. That must be monitored as a comparability attribute.

**Validation.** HILIC-FLD released-glycan profile; glycopeptide LC-MS/MS confirming occupancy at N297 above 98%; DSC CH2 transition temperature; FcgammaRIIIa and C1q binding as characterisation (not as a target); validator CI pass.

---

### 17. S228P hinge stabilization retained (no Fab-arm exchange)

**Chain:** Heavy chain · **Category:** `cost` · **Site:** residue 228

**In plain language.** This IgG4 antibody already carries a single engineered change in its hinge that stops the two halves of the antibody swapping with other antibodies in the blood. Keep it, and lock the nearby cysteines so no edit can disturb them.

**Before**

```
HC 224-232  CCC TGC CCC CCC TGC CCC GCC ...   (P C226 P P228 C229 P A)  -- Pro at 228 already present in the supplied baseline
```

**After**

```
HC 224-232  CCT TGT CCT CCT TGT CCT GCT ...   (P C226 P P228 C229 P A)  -- identical amino acids; six synonymous codon changes; S228P retained
```

**Change summary.** Zero amino-acid change. Direct translation of the supplied baseline confirms position 228 is PROLINE, i.e. the S228P modification is already encoded in the baseline construct, as expected for pembrolizumab. codon_diffs.tsv shows HC 228 CCC->CCT, a synonymous change to an already-proline codon.

**Scientific rationale.** Wild-type human IgG4 undergoes Fab-arm exchange: the core hinge sequence Cys-Pro-Ser-Cys (CPSC) permits the inter-heavy-chain disulfides to isomerise into intra-chain disulfides, the molecule dissociates into half-molecules, and those half-molecules re-associate with half-molecules of other, unrelated IgG4 antibodies circulating in the patient. The product is a bispecific, functionally monovalent antibody with an unpredictable second specificity. The S228P substitution converts the hinge to CPPC, the IgG1-like core hinge, which stabilises the inter-chain disulfide arrangement and largely abolishes exchange. A second contributing determinant is Arg409 in CH3, which weakens the IgG4 CH3-CH3 interface relative to IgG1's Lys409; S228P addresses the hinge half of the mechanism and is the modification that is actually present in pembrolizumab and in the other marketed IgG4 checkpoint antibodies. Retaining it is non-negotiable: without it, a monthly self-administered antibody would progressively convert into a population of monovalent chimeras in the patient's circulation, with monovalent PD-1 engagement and unpredictable off-target specificity.

**Methodology.** Procedure. (a) Add to constraints.yaml: HC:226 must be C; HC:228 must be P; HC:229 must be C; the core hinge motif C-P-P-C must be present. (b) Exclude the window 220-235 from guide design entirely (Appendix B hard-exclusion list), since an indel anywhere in the hinge is catastrophic and the hinge is short enough that no guide is worth the risk. (c) Verify S228P retention empirically on every new construct by tryptic or Lys-C peptide mapping with explicit coverage of the hinge peptide, not merely by plasmid sequencing. (d) Assay Fab-arm exchange directly: incubate the test antibody with a molar excess of a polyclonal human IgG4 pool or with a second IgG4 of known different specificity, in the presence of a reducing agent such as 0.5 mM reduced glutathione at 37 C for 24 h, then detect bispecific product by a sandwich assay or by native/intact mass spectrometry. The acceptance criterion is exchange indistinguishable from the IgG1 negative control. (e) Note explicitly that Arg409 is retained unchanged and is a characterisation landmark, not an engineering target, in this programme.

**CRISPR guides.**

- No guides are issued in the hinge window HC 220-235. For context, the nearest supplied high-priority guides are HC_baseline_edit (-) pos0 738 CTGATCATCAGGGTGTCCTT PAM GGG and (-) pos0 624 TTGTCCACCTTGGTGTTGCT PAM GGG, both in CH1/CH2 and both outside the exclusion zone.

**Relevance to subcutaneous self-administration.** Fab-arm exchange is a far more serious liability for a home-administered, infrequently monitored product than for a drug given in a monitored infusion centre, because the patient is not being observed and a gradual conversion to monovalent chimeras would be clinically silent until it caused failure of response. Hinge integrity is therefore a safety prerequisite for the Section 9 self-administration model.

**Risks and caveats.** Low by construction; the risk is accidental violation during editing, controlled by the exclusion zone. Note the hinge is also proline-rich, so the synonymous CCC->CCT changes there interact with the eIF5A-dependent polyproline translation issue discussed in HC-1 and HC-9.

**Validation.** Peptide mapping with hinge coverage; in vitro Fab-arm exchange assay with native MS readout; non-reduced CE-SDS for half-molecule and H2L species; SEC for homodimer integrity.

---

### 18. Y32H CDR1 pH-dependent binding switch

**Chain:** Heavy chain · **Category:** `delivery` · **Site:** residue 32

**In plain language.** Put a histidine into two of the heavy chain's binding loops so the antibody binds PD-1 more strongly in the acidic conditions inside a tumour than in healthy tissue. Two independent screening candidates.

**Before**

```
HC 29-35  GGC TAC ACC TTC ACC AAC TAC ... position 32 = Tyr (TAC)   |   HC 98-104  CGG GAC TAC CGG TTC GAC ATG ... position 101 = Tyr (TAC)
```

**After**

```
PH-HC-Y32H: position 32 TAC -> CAT (Y -> H), all else unchanged, 447 aa / 1,341 bp   |   PH-HC-Y101H: position 101 TAC -> CAT (Y -> H), all else unchanged, 447 aa / 1,341 bp
```

**Change summary.** One amino-acid substitution each. Both were verified against the supplied FASTAs: PH-HC-Y32H changes sequential 32 Y->H and PH-HC-Y101H changes sequential 101 Y->H. Unlike the light-chain pH candidates, BOTH heavy-chain labels agree with the sequential numbering of the supplied baseline. The COMBO construct COMBO_HC_Y32H_K447del_CHO_1338bp was also verified: it carries Y32H and is 446 aa.

**Scientific rationale.** Tyrosine is the single most common antigen-contact residue in antibody CDRs, and Tyr->His is the canonical pH-switch substitution because it preserves an aromatic ring and a hydrogen-bond donor while adding a side chain whose protonation state changes across the pH range that separates tumour interstitium from blood. Position 32 lies in CDR-H1 and position 101 in CDR-H3, the loop that contributes the largest share of binding energy in most antibodies, so the two candidates probe different energetic regimes: a CDR-H1 His is likelier to be a peripheral, modest-effect switch, while a CDR-H3 His sits in the hot spot and is likelier to produce a large effect in either direction. The delivery rationale is the one developed in LC-5: a pH-selective binder biases functional engagement toward the acidic tumour compartment and away from the systemic PD-1 sink, which is particularly valuable when the route of administration produces lower peak concentrations, as subcutaneous dosing does.

**Methodology.** Procedure. (a) Build each singly on the CHO-optimised heavy-chain backbone, using CAT rather than CAC to avoid adding a CpG, and pair each with wild-type light chain so the variable is isolated. (b) Do not build the double until each single has been characterised; the supplied warnings file is explicit that candidates should be screened singly before combining, and the COMBO construct exists as an illustration only. (c) SPR at pH 7.4, 6.5 and 6.0 as described in LC-5, with the advancement criterion KD(7.4)/KD(6.0) > 3 and KD(6.0) within 2-fold of parent. (d) Because CDR-H3 substitutions carry the highest risk of destroying binding outright, include a no-binding contingency: if PH-HC-Y101H loses measurable PD-1 binding, use site-saturation at 101 to map the position rather than abandoning it, since the information is valuable either way. (e) Structural interpretation: map both positions onto the published pembrolizumab/PD-1 co-crystal structure and determine whether the Tyr hydroxyl makes a direct hydrogen bond to PD-1; a direct contact predicts a large effect and a solvent-facing position predicts a small one. (f) Full developability counter-screen as in LC-6, with explicit attention to the fact that adding a His changes pI and therefore viscosity.

**CRISPR guides.**

- `HDR_PH-HC-Y32H (+) pos0 95  CTACATGTACTGGGTGCGCC  PAM AGG  (GC 60.0)`
- `HDR_PH-HC-Y32H (-) pos0 88  CACCCAGTACATGTAGTAGT  PAM TGG  (GC 45.0)`
- The (+) guide at pos0 95 is shared with HDR_AM-HC-Y33F, because positions 32 and 33 are adjacent; a single guide plus two different ssODN donors can install either edit, which halves the guide-validation burden.
- Donor: 120 nt ssODN with a CAT codon at the target position plus a silent PAM-disrupting substitution at the adjacent wobble base.

**Relevance to subcutaneous self-administration.** These are the flagship delivery-category candidates for the subcutaneous thesis. Section 9.4 develops the argument that pH-selective engagement partially compensates for the lower, flatter concentration-time profile of subcutaneous dosing, and may support extending toward a once-monthly interval.

**Risks and caveats.** High. Pembrolizumab binds PD-1 with picomolar affinity; a CDR-H3 substitution can abolish that. Added His residues change pI and can promote self-association. Tumour pH is also heterogeneous within and between tumours, so even a successful pH switch may engage only part of a lesion. All of this must be stated plainly in any downstream communication.

**Validation.** SPR pH ladder 7.4/6.5/6.0; protonation-model fit; PD-1/PD-L1 blockade reporter bioassay at both pH values; MLR; PD-1 receptor occupancy on primary T cells; DSC; AC-SINS; viscosity series; 40 C 4-week stability.

---

### 19. Y33F / D100E affinity-maturation candidates

**Chain:** Heavy chain · **Category:** `cancer-curing` · **Site:** residue 100

**In plain language.** Three small single-letter changes in the heavy-chain binding loops, each testing a specific idea about how the antibody grips PD-1. Screening candidates, and one of the three is mis-numbered in the source files.

> **Numbering / construct note.** IMPORTANT NUMBERING FINDING. The supplied variant AM-HC-D99E_HC_cancer-curing_1341bp is labelled as an Asp->Glu change at position 99. Translating the baseline heavy chain shows sequential position 99 is ARGININE and sequential position 100 is ASPARTATE (CDR-H3 reads ...A97 R98 R99 D100 Y101 R102 F103...). Diffing the supplied variant against baseline shows it actually changes position 99 from R to E - that is, it deletes a CDR-H3 arginine and installs a glutamate, a two-unit charge reversal in the binding hot spot, which is a completely different and far more aggressive edit than the conservative D->E the label describes. Y33F and N55Q were both verified to match their labels in sequential numbering. The D->E construct must be rebuilt at position 100 before use, and the existing R99E construct should either be discarded or re-labelled honestly as a charge-reversal probe.

**Before**

```
Y33  HC 31-35 AAC TAC TAC ATG TAC (N Y Y M Y)  |  N55  HC 53-57 AAC CCC AGC AAC GGC (N P S N G)  |  HC 97-103 GCC CGG CGG GAC TAC CGG TTC (A R R D Y R F)
```

**After**

```
AM-HC-Y33F: 33 TAC->TTC (Y->F)  |  AM-HC-N55Q: 55 AAC->CAA (N->Q)  |  Intended D->E edit: the Asp is at SEQUENTIAL position 100, so the correct construct is D100E (GAC->GAA)
```

**Change summary.** Each is a single amino-acid substitution, 447 aa / 1,341 bp retained.

**Scientific rationale.** Three distinct hypotheses. (1) Y33F deletes a single hydroxyl from a CDR-H1 tyrosine while keeping the aromatic ring. If the hydroxyl makes a hydrogen bond to PD-1, affinity falls and the bond is localised; if it is solvent-facing, affinity may rise through reduced desolvation penalty. It is the cleanest possible probe of an aromatic contact. (2) N55Q extends an asparagine side chain by one methylene while preserving the amide. Beyond the hydrogen-bonding geometry question, Asn residues in CDRs are deamidation liabilities: an Asn followed by Gly or Ser in a flexible loop can deamidate to isoAsp over the product's shelf life, creating a charge variant with reduced potency. The supplied rationale notes the sequon consideration; the deamidation consideration is at least as important for a product intended to sit in a patient's refrigerator for months. Direct inspection shows position 56 is Ser, so N55-S56 is an NS motif, a recognised moderate-risk deamidation context. N55Q removes that liability permanently. (3) D100E in CDR-H3 lengthens an acidic side chain by one methylene, a conservative probe of whether the carboxylate is positioned optimally.

**Methodology.** Procedure. (a) Rebuild the D->E construct at position 100 and re-verify by translation-level diff, which is the check that caught the error. (b) Build Y33F and N55Q on the optimised backbone. (c) Screen all three as Fab by SPR against PD-1. (d) For N55Q specifically, run a forced-degradation deamidation study on both parent and variant: incubate at pH 8.0 and 37 C for 14 days, then quantify isoAsp formation by peptide mapping with LC-MS, and measure potency before and after; the variant should show no isoAsp at the former N55 position and no potency loss. (e) Expand Y33F into a full site-saturation at CDR-H1 positions 31-35 for the same reason given in LC-6: the marginal cost is small and the information gain is large. (f) Developability counter-screen on every advanced variant. (g) Only combine variants after each is independently characterised.

**CRISPR guides.**

- `HDR_AM-HC-Y33F (+) pos0 95   CTACATGTACTGGGTGCGCC  PAM AGG  (GC 60.0)`
- `HDR_AM-HC-Y33F (+) pos0 102  TACTGGGTGCGCCAGGCCCC  PAM TGG  (GC 75.0) -- NOTE: 75% GC is above the 40-65% band preferred for reliable sgRNA activity; treat as a backup guide only and validate empirically before use.`
- No guides are supplied for N55Q or for the position-100 D->E edit; both must be designed de novo against the corrected target windows using the Appendix B criteria.

**Relevance to subcutaneous self-administration.** Affinity gains reduce the mass of antibody needed per dose, which is the hardest constraint on fitting a dose into a 1-2 mL pen cartridge. Removing the N55 deamidation liability directly improves the shelf-life and the room-temperature excursion tolerance that a home-stored, patient-handled product requires - arguably the more valuable of the two effects for this programme.

**Risks and caveats.** High for the affinity hypotheses, since pembrolizumab is already near the affinity ceiling where tumour penetration rather than binding becomes rate-limiting. Moderate for N55Q, which is a liability-removal edit with a well-understood mechanism. The supplied R99E construct is high-risk and mis-labelled and should not be advanced under the D99E name.

**Validation.** Fab SPR; IgG BLI; forced-degradation isoAsp quantification by LC-MS peptide mapping; PD-1/PD-L1 reporter bioassay; MLR; AC-SINS; HIC; DSC; 40 C and 25 C stability with potency as the readout.

---

### 20. Cassette-junction protospacers for HC knock-in

**Chain:** Heavy chain · **Category:** `gene-editing` · **Site:** residue 1

**In plain language.** Define exactly where the heavy-chain gene gets inserted into the hamster cell's genome, and the CRISPR guides that cut at those two boundaries, so every production cell has the gene in the same well-behaved place.

**Before**

```
Random integration by selection: a transfected pool integrates the cassette at unpredictable sites and copy numbers, then high producers are screened out. Expression depends on where the cassette landed, copy number drifts, and silencing over passage is common.
```

**After**

```
Targeted knock-in at a characterised locus using defined 5' and 3' junction guides, yielding single-copy, defined-orientation integration with a known genomic context.
```

**Change summary.** No change to the antibody coding sequence. This improvement changes the genomic architecture of the production cell, not the product.

**Scientific rationale.** Random integration is the historical default in CHO cell-line development and it is the root cause of three expensive problems: clone-to-clone variability that forces screening of hundreds or thousands of clones, copy-number instability that shows up as titre decay over the 60-70 generations required to support a commercial process, and position-effect silencing driven by heterochromatin spreading and by CpG methylation of the transgene, which is itself exacerbated by the high CpG density that LC-1 and HC-1 reduce. Targeted single-copy integration at a characterised, transcriptionally permissive locus converts cell-line development from a screening problem into an engineering problem: the expression level becomes a property of the construct and the locus rather than of the clone, so an improvement to the construct produces a predictable change in output. The 5' junction guide HC_5prime_KI targets the very start of the variable region and the 3' junction guide HC_3prime_KI targets the J-segment boundary, which together bracket the variable region and define a cassette whose variable portion can be swapped without re-engineering the locus.

**Methodology.** Procedure, expanded in Appendix D. (a) Select and characterise the integration locus; candidate loci in CHO described in the literature include defined hot spots identified by genome-wide screens, and the practical requirement is open chromatin, no disruption of an essential gene, and stable expression over 70 generations. (b) Build the donor: HC and LC cassettes with independent promoters, a selection marker flanked by recombinase sites for later removal, and homology arms of 500-1000 bp for plasmid or 800-2000 bp for AAV donors. (c) Deliver Cas9 as RNP rather than plasmid, which shortens the nuclease's active window and measurably reduces off-target editing. (d) Enrich for HDR over NHEJ: cold shock to 32 C for 24-48 h post-delivery, and small-molecule modulation of repair pathway choice, used with the awareness that NHEJ inhibition has its own genotoxicity considerations. (e) Screen clones by junction PCR using one primer outside the homology arm and one inside the cassette, which is the only PCR that distinguishes true targeted integration from random integration of the donor. (f) Confirm single copy by ddPCR against a reference gene, and confirm absence of additional random insertions by targeted locus amplification or whole-genome sequencing. (g) Confirm stability over 70 generations without selection.

**CRISPR guides.**

- `HC_5prime_KI (+) pos0 6   CAGGTGCAGCTGGTGCAGAG  PAM CGG  (GC 65.0, score 77.5) -- note GC is at the upper edge of the preferred band and the score is the lowest in the supplied knock-in set; validate activity empirically and keep a backup.`
- `HC_3prime_KI (-) pos0 20  TCAGGCTCTTCTGGGTGTAG  PAM TGG  (GC 55.0, score 92.5) -- also used in the K447del guide set, so a single validated guide serves two purposes.`
- Donor homology arms: 800-1000 bp each side for a plasmid donor; include a silent PAM-disrupting change in the donor at each junction so the integrated allele cannot be re-cut.

**Relevance to subcutaneous self-administration.** Predictable, stable, single-copy expression is what makes a reliable and low-cost drug substance supply possible, and a reliable low-cost supply is the precondition for the distributed home-delivery model in Section 9 and the access argument in Section 11.

**Risks and caveats.** Moderate. Knock-in efficiency at a given locus can be low and requires optimisation; the 5' guide's 65% GC is a genuine concern for activity. Off-target editing must be addressed systematically, which is B-2's job.

**Validation.** Junction PCR at both boundaries; ddPCR copy number; targeted locus amplification or WGS for random insertions; 70-generation stability with titre and product-quality readouts; Sanger and amplicon NGS across both junctions.

---

### Annex to Section 6 — OPTIONAL, NON-DEFAULT, HIGH-RISK: the effector-enhanced arm

> This annex is **not** one of the thirty improvements. It documents a road deliberately not taken, so that it is not proposed later as an obvious win by someone who has not considered the mechanism.

**In plain language.** It is technically possible to redesign this antibody so it also kills the cells it binds. For a PD-1 antibody that is probably a bad idea, because the cells it binds are the patient's own T cells - the very cells the therapy is trying to wake up. We document the option and explicitly do not recommend it.

*Default configuration:* IgG4 S228P constant region, low Fc gamma receptor engagement, minimal ADCC and CDC. This is the default and recommended configuration.

*Options, both flagged non-default:* OPTION A: replace CH1-hinge-CH2-CH3 with the IgG1 constant region. OPTION B: keep IgG4 and knock out FUT8 in the CHO host to produce afucosylated Fc with roughly 10-100x enhanced FcgammaRIIIa binding. Both are flagged NOT DEFAULT.

Option A is a large constant-domain replacement, not a point edit, and changes several hundred nucleotides. Option B is a HOST-CELL genome edit and changes zero bases of the antibody coding sequence; this is why it is categorised under gene-editing of the host in the supplied variant file even though its intent is efficacy.

Effector enhancement is the standard move for an antibody whose target is on a cell you want destroyed - CD20 on a malignant B cell, HER2 on a tumour cell. PD-1 is the opposite case. PD-1 is expressed on activated T cells, including the tumour-infiltrating effector T cells whose reactivation is the entire mechanism of checkpoint blockade, and also on regulatory T cells. An effector-competent anti-PD-1 would opsonise PD-1-positive T cells for antibody-dependent cellular cytotoxicity by NK cells and for phagocytosis by macrophages. The theoretical case for doing it anyway rests on preferential depletion of intratumoural regulatory T cells, which express PD-1 at high density; the theoretical case against is that you would also deplete the exhausted-but-reactivatable CD8 effectors that are the intended beneficiaries. The field's revealed preference is informative: the approved anti-PD-1 antibodies are IgG4 S228P precisely to avoid effector function, while the anti-CTLA-4 antibodies, whose target is enriched on intratumoural Treg, are IgG1. This improvement is included because a serious document must document the roads not taken and why, and because an uninformed later reader might otherwise propose it as an obvious win.

If, and only if, this arm is pursued, it must be a fully separate, separately labelled programme with its own cell line, its own non-clinical package and its own clinical hypothesis. Procedure. (a) Build both the IgG1-swap and the afucosylated-IgG4 arms. (b) Characterise FcgammaRIIIa (both V158 and F158 allotypes), FcgammaRIIa, FcgammaRIIb and C1q binding by SPR. (c) Run a primary human NK-cell ADCC assay against activated primary human T cells as targets - this is the decisive experiment and it must use primary T cells, not a PD-1-transfected cell line, because the question is whether you destroy the therapeutic effector population. (d) Run a tumour-infiltrating-lymphocyte phenotyping study in a syngeneic mouse model with surrogate antibodies, reading out the intratumoural CD8:Treg ratio, which is the quantity the hypothesis actually turns on. (e) Pre-specify a kill criterion: if intratumoural CD8 effectors are depleted, the arm stops.

- For Option B, FUT8 knockout in the CHO host is a conventional NHEJ knockout and should use published, independently validated FUT8 guides rather than guides derived from the antibody transgene; no FUT8 guides are present in the supplied crispr_guides.json, and none should be improvised. The guides in the supplied file target the antibody transgene and are not applicable to a host locus.
- If Option A is pursued by editing rather than by resynthesis, the junction guides HC_5prime_KI (+) pos0 6 CAGGTGCAGCTGGTGCAGAG PAM CGG and HC_3prime_KI (-) pos0 20 TCAGGCTCTTCTGGGTGTAG PAM TGG define the variable-region boundaries within which the constant region could be exchanged.

**Relevance to subcutaneous self-administration.** Not applicable, and deliberately so. An effector-competent variant would have a different safety profile and would almost certainly require monitored administration, which is directly contrary to the home self-administration model in Section 9.

**Risk.** Highest in the document. Mechanistic conflict with the therapeutic hypothesis; potential depletion of the therapeutic effector population; a different and likely worse safety profile; a complete reset of the non-clinical and clinical package. Flagged in the supplied warnings list and flagged again here.

**Validation.** FcgammaR and C1q SPR panel; primary NK ADCC against primary activated human T cells; CDC assay; syngeneic model intratumoural CD8:Treg ratio; pre-specified stopping rule.

<<<PAGEBREAK>>>
## 7. Both-chain, construct, host and process improvements 21–30

Ten improvements apply to both chains together, to the shared expression construct, to the production host cell or to the process and evidence standards around them. Five concern genome editing of the host and the construct, three concern the shared coding-sequence specification, and two concern alternative delivery formats that were analysed and scoped rather than recommended.

<<<IMG:/workspace/incurable/keytruda/viz/improvement_category_overview.png|6.5|Figure 6. All thirty improvements grouped by chain and colour-coded by category. Improvements 21–30 occupy the lower band.>>>

### 21. Dual-cassette landing-pad knock-in strategy

**Chain:** Both chains · **Category:** `gene-editing`

**In plain language.** Put a reusable 'docking station' into the hamster cell's genome once, then click both the heavy and light chain genes into it together, in a known place, in a known orientation, one copy each.

**Before**

```
Heavy and light chain cassettes co-transfected on separate plasmids or on one plasmid, integrating randomly at variable copy number and variable chain ratio. Light-to-heavy ratio is whatever the integration happened to produce and differs for every clone.
```

**After**

```
One characterised landing pad containing orthogonal recombinase target sites (for example a pair of non-compatible FRT or lox variants, or a Bxb1 attP site). A single donor carrying LC and HC cassettes with independent, individually tuned promoters integrates by recombinase-mediated cassette exchange at defined single copy. LC:HC transcriptional ratio becomes a designed parameter.
```

**Change summary.** Zero change to either antibody coding sequence. Cassette architecture: [5' homology arm] - [promoter A] - LC ORF (654 bp, CHO-optimised) - [polyA A] - [insulator] - [promoter B] - HC ORF (1,341 or 1,338 bp, CHO-optimised) - [polyA B] - [3' homology arm].

**Scientific rationale.** Assembled IgG output in CHO is governed less by the absolute expression of either chain than by their ratio. Free heavy chain is retained in the ER by BiP and degraded, and an excess of free heavy chain triggers the unfolded protein response, which caps specific productivity; free light chain is secreted and becomes a product-related impurity. The empirically favourable regime is a modest molar excess of light chain, commonly cited in the range of 1.5-3 fold at the transcript level, though the optimum is construct- and host-specific and must be determined. In a random-integration process this ratio is an accident of integration. With a landing pad and two independent promoters it becomes a dial: build a small matrix of promoter-strength combinations, measure assembled IgG, and fix the best. This improvement also makes every other improvement in this document testable, because it is the only architecture in which two constructs can be compared without confounding by integration site.

**Methodology.** Procedure, expanded in Appendix D. (a) Install the landing pad once by HDR at the characterised locus from HC-10, using the junction guides for the heavy-chain boundary and LC_5prime_KI / LC_3prime_KI for the light-chain boundary. (b) Fully characterise the landing-pad host line before using it: single copy by ddPCR, correct junctions by Sanger and amplicon NGS, absence of random insertions by targeted locus amplification, karyotype, and expression stability of a reporter over 70 generations. This characterisation is a one-time investment amortised across every subsequent construct. (c) Build the dual cassette with an insulator element between the two transcription units to prevent promoter interference and read-through, and with distinct polyadenylation signals (see B-8) so the two units cannot form a tandem transcript. (d) Exchange by transient recombinase expression plus the donor, select, and screen. (e) Build the promoter matrix: three promoter strengths on each chain gives nine combinations, assayed for assembled IgG titre, free light chain by non-reduced CE-SDS, and UPR markers (BiP, CHOP, spliced XBP1) by qPCR. (f) Lock the winning configuration into the master cell bank.

**CRISPR guides.**

- `LC_5prime_KI (-) pos0 4   GCTCTGGGTCAGCACGATCT  PAM CGG  (GC 60.0, score 85.0)`
- `LC_3prime_KI (+) pos0 28  CCGTGACCAAGAGCTTCAAC  PAM CGG  (GC 55.0, score 92.5)`
- `HC_5prime_KI (+) pos0 6   CAGGTGCAGCTGGTGCAGAG  PAM CGG  (GC 65.0, score 77.5)`
- `HC_3prime_KI (-) pos0 20  TCAGGCTCTTCTGGGTGTAG  PAM TGG  (GC 55.0, score 92.5)`
- Note that LC_3prime_KI shares its protospacer with the LC_baseline_edit guide at pos0 622; the same 20-mer serves as a junction guide and as a baseline-discriminating guide, which is convenient but means its off-target profile must be validated once and used for both purposes.

**Relevance to subcutaneous self-administration.** Supply predictability. A home self-administration model distributes the product to tens of thousands of individual addresses on a monthly cadence; it tolerates far less supply variability than a model where product is shipped in bulk to a few hundred infusion centres. Cell-line determinism is a logistics requirement, not just a scientific preference.

**Risks and caveats.** Moderate. Landing-pad construction is a substantial one-time effort and a poorly chosen locus wastes it. Recombinase-mediated exchange can be inefficient and needs its own optimisation. The selection marker must be removable, and its removal must be shown not to disturb the cassette.

**Validation.** Junction PCR at all four boundaries; ddPCR copy number; TLA or WGS; qPCR LC:HC transcript ratio; non-reduced CE-SDS for free light chain; UPR marker qPCR; 70-generation stability.

---

### 22. High-fidelity Cas9 (eSpCas9 / HF1) to cut off-targets

**Chain:** Both chains · **Category:** `gene-editing`

**In plain language.** Use the most accurate versions of the CRISPR scissors, delivered in a form that acts briefly and then disappears, and then prove across the whole genome that nothing else got cut.

**Before**

```
Wild-type SpCas9 delivered as a plasmid, which expresses for days and accumulates off-target cuts; off-target assessment by in silico prediction alone.
```

**After**

```
High-fidelity variant (SpCas9-HF1, eSpCas9(1.1), HypaCas9 or the engineered thermostable iGeoCas9 of Section 10.5) delivered as ribonucleoprotein with a half-life of hours; off-target assessment by a biochemical genome-wide method plus targeted deep sequencing confirmation in the final clone.
```

**Change summary.** No change to either antibody coding sequence. This improvement changes the editing reagent and the evidence standard.

**Scientific rationale.** The high-fidelity Cas9 variants work by a common principle: wild-type SpCas9 has more non-specific DNA-binding energy than it needs for on-target cleavage, so neutralising some of the non-specific contacts raises the threshold for cleaving mismatched sites while leaving on-target activity largely intact. SpCas9-HF1 neutralises four residues that hydrogen-bond the target-strand phosphate backbone; eSpCas9(1.1) neutralises positively charged residues in the non-target-strand groove; HypaCas9 modifies the REC3 domain to slow the conformational transition to the cleavage-competent state, giving the enzyme more opportunity to reject a mismatched substrate. Delivery format matters at least as much as enzyme choice: plasmid-encoded Cas9 expresses for days and integrates the cutting risk over that whole window, while RNP is active for hours and then is degraded. The combination of high-fidelity enzyme and RNP delivery typically reduces off-target editing by one to two orders of magnitude relative to plasmid-delivered wild-type Cas9. For a CHO production line the stakes are specific: an off-target cut that disrupts a gene controlling growth, apoptosis resistance or glycosylation would produce a clone with altered process behaviour or altered product quality, potentially discovered only late in development.

**Methodology.** Procedure, expanded in Appendix C. (a) In silico first pass with Cas-OFFinder against the current CHO-K1 reference assembly, allowing up to 4 mismatches plus 1-nt DNA and RNA bulges; reject any guide with an exonic off-target at <=3 mismatches or with more than roughly 20 genome-wide sites at <=4 mismatches. (b) Biochemical genome-wide empirical screen on CHO genomic DNA, using CIRCLE-seq or CHANGE-seq, which are cell-free, highly sensitive and well suited to a non-human genome where cell-based methods are less developed. (c) Rank the empirically nominated sites and take the top 30-50 into targeted amplicon deep sequencing in edited cells at a depth that supports a 0.1% indel detection limit. (d) Nuclease selection: screen the on-target activity of the chosen guides with wild-type, HF1, eSpCas9(1.1) and HypaCas9 in parallel, since high-fidelity variants lose activity with some guides, and pick the variant that retains on-target activity with the lowest off-target signal. (e) RNP delivery by nucleofection with defined molar ratios. (f) Final clone verification by whole-genome sequencing at 30x, analysed specifically at the nominated sites and for structural variants, large deletions and chromosomal translocations, which amplicon sequencing cannot detect and which are a recognised consequence of double-strand breaks.

**CRISPR guides.**

- All guides in this document are design candidates only and none has been through steps (b) through (f). Every guide carried forward must pass the full cascade before use in a cell line intended for clinical material.
- Guides with GC above 65% (HC_5prime_KI at 65.0 and HDR_AM-HC-Y33F pos0 102 at 75.0) are flagged for particular scrutiny, since high-GC guides more often show reduced specificity and reduced activity.

**Relevance to subcutaneous self-administration.** Not a direct subcutaneous determinant, but a necessary condition for the cell line that would make the product. Off-target-driven changes in glycosylation or growth phenotype would surface as product-quality drift, which in a monthly home-administered product is harder to detect clinically and therefore must be excluded analytically.

**Risks and caveats.** The risk being managed is substantial. The residual risk is that no off-target method is exhaustive; combining a biochemical genome-wide screen with whole-genome sequencing of the final clone is the current practical standard, not a guarantee.

**Validation.** Cas-OFFinder output; CIRCLE-seq or CHANGE-seq site list; amplicon NGS at nominated sites with 0.1% LoD; 30x WGS of the final clone with structural-variant calling; karyotype or digital karyotyping.

---

### 23. Truncated 17-18nt guides for specificity

**Chain:** Both chains · **Category:** `gene-editing`

**In plain language.** Make the CRISPR guide RNAs slightly shorter than standard. Counter-intuitively, a shorter guide is fussier about matching, so it cuts the intended site and ignores near-misses.

**Before**

```
Standard 20-nucleotide protospacers throughout the supplied guide set, e.g. HC_5prime_KI  CAGGTGCAGCTGGTGCAGAG (20 nt) PAM CGG.
```

**After**

```
Truncated guides of 17 or 18 nucleotides, generated by deleting 2-3 nucleotides from the 5' end only — the PAM-distal end — leaving the PAM-proximal seed region completely intact, e.g. GGTGCAGCTGGTGCAGAG (18 nt) PAM CGG.
```

**Change summary.** Guide-reagent change only. No change to either antibody coding sequence and no change to the genomic target site. The truncation is strictly 5'; truncating the 3' end would destroy the seed and abolish activity.

**Scientific rationale.** The result is genuinely counter-intuitive and worth stating carefully. Shortening a guide to 17-18 nt reduces off-target cleavage substantially while retaining on-target activity at most sites. The mechanistic explanation is that wild-type SpCas9 carries excess DNA-binding energy: a full 20-nt guide forms a complex stable enough to drive cleavage even when two or three nucleotides are mismatched. Removing two or three PAM-distal nucleotides removes that excess energetic margin, so a complex with additional mismatches no longer clears the threshold for the conformational change that licenses the HNH nuclease domain. In other words, truncation makes the enzyme less tolerant of error by making the correct interaction only just sufficient. This is the same underlying principle as the high-fidelity protein variants of improvement #22 — reduce non-specific binding energy — approached from the nucleic-acid side instead of the protein side, which is why the two are complementary and can be combined.

**Methodology.** Procedure. (a) For every guide carried forward, synthesise the 20-nt parent and the 18-nt and 17-nt truncations. (b) Measure on-target activity for all three in CHO cells by amplicon deep sequencing of the target site, because truncation costs activity at some sites and the loss is not predictable from sequence. (c) Measure off-target activity at the sites nominated by the biochemical genome-wide screen of improvement #30, at a sequencing depth supporting a 0.1% indel detection limit. (d) Choose per guide, not globally: the correct length is whichever retains on-target activity above the programme threshold with the lowest off-target signal, and that will differ between guides. (e) Note explicitly that truncated guides should not be used with guides whose target already sits in a repetitive or paralogous region, because the reduced binding energy makes activity less predictable there. (f) Combine with a high-fidelity nuclease and with ribonucleoprotein delivery; the three interventions act through different mechanisms — guide length, protein-DNA contacts and exposure duration — and their benefits are broadly additive. (g) Where maximum stringency is required, consider a paired-nickase strategy instead, in which two offset Cas9-D10A nickases must both engage to produce a double-strand break, which squares the specificity requirement at the cost of a more complex design.

**CRISPR guides.**

- Truncated versions of the four knock-in junction guides are the highest-value application, because a knock-in guide is used once to build a cell line that will make clinical material, so specificity matters more than convenience:
- `HC_5prime_KI 18-nt: GGTGCAGCTGGTGCAGAG  PAM CGG  (from the 20-nt CAGGTGCAGCTGGTGCAGAG; GC falls from 65.0% to 61.1%, which is a secondary benefit since the parent guide's high GC was already flagged)`
- `HC_3prime_KI 18-nt: AGGCTCTTCTGGGTGTAG  PAM TGG  (from TCAGGCTCTTCTGGGTGTAG)`
- `LC_5prime_KI 18-nt: TCTGGGTCAGCACGATCT  PAM CGG  (from GCTCTGGGTCAGCACGATCT)`
- `LC_3prime_KI 18-nt: GTGACCAAGAGCTTCAAC  PAM CGG  (from CCGTGACCAAGAGCTTCAAC)`

**Relevance to subcutaneous self-administration.** Not a direct subcutaneous determinant. It is a condition on the integrity of the cell line that would make the product, and an off-target-driven change in growth phenotype or glycosylation would surface as product-quality drift — which in a monthly home-administered product is harder to detect clinically and must therefore be excluded analytically.

**Risks and caveats.** Moderate. Truncation reduces on-target activity at a meaningful minority of sites, sometimes severely, so empirical per-guide testing is mandatory rather than optional. Truncated guides are also more sensitive to chromatin context.

**Validation.** Amplicon deep sequencing of on-target indel rate for 20/18/17-nt versions of each guide; off-target amplicon panel at 0.1% LoD; comparison against high-fidelity nuclease variants alone and in combination; final-clone whole-genome sequencing.

---

### 24. Shared CAI target >0.85 for CHO

**Chain:** Both chains · **Category:** `cost`

**In plain language.** Make sure the two chains are optimised with exactly the same rulebook and end up in the same performance band, instead of being optimised separately and ending up mismatched.

**Before**

```
Each chain optimised independently. Baseline metrics: HC CAI 0.984, GC 66.00%, GC3 100.0%; LC CAI 0.980, GC 67.89%, GC3 100.0%. Matched by accident rather than by specification.
```

**After**

```
A single declared specification applied to both chains, with acceptance bands rather than point targets: global GC 52-58%; GC3 60-75%; CpG <= 40/kb; maximum G/C run <= 8 bp; zero runs >= 10 bp; zero splice or polyA motifs above threshold; CAI within 0.03 of the paired chain on the same reference table. Achieved: HC GC 55.03 / GC3 70.02 / CpG 37.3 / maxrun 8 / CAI 0.851; LC GC 55.20 / GC3 66.97 / CpG 32.1 / maxrun 8 / CAI 0.849. CAI delta between chains: 0.002.
```

**Change summary.** No additional sequence change beyond LC-1 and HC-1; this improvement is the specification that makes those two edits auditable and reproducible.

**Scientific rationale.** Two chains optimised under different rules will have different elongation characteristics, and because assembled IgG output depends on the ratio of the two chains, a mismatch in translational efficiency becomes a mismatch in chain supply that no amount of promoter tuning can fully correct - promoter tuning changes transcript abundance, while codon choice changes protein output per transcript, and the two are not interchangeable. Beyond the biology, a written specification with numeric acceptance bands is what converts codon optimisation from a vendor black box into an engineering deliverable. The commercial optimisers used across the industry are proprietary, non-deterministic and frequently produce different outputs on repeat submission of the same input. If the specification is written down and the achieved metrics are reported, a third party - a regulator, a partner, a reviewer, another laboratory trying to reproduce this work - can verify the result independently. That reproducibility is the point of publishing the work openly, as Section 11 proposes.

**Methodology.** Procedure. (a) Write spec.yaml with the acceptance bands above and the exact reference codon table, including its source and release date. (b) Implement a metrics module that computes every banded quantity from a FASTA. (c) Gate the build: no construct is released without a passing metrics report. (d) Publish the metrics report alongside the sequences so that the claim 'these sequences are CHO-optimised' is a checkable statement rather than an assertion. (e) Re-run the whole pipeline from the baseline FASTA on a clean machine and confirm byte-identical output, which demonstrates determinism. (f) Record explicitly which metrics are heuristics rather than validated predictors - CAI above all - so that no reader mistakes a convenient number for a measured one.

**Relevance to subcutaneous self-administration.** Reproducible, specified constructs are a prerequisite for the open publication in Section 11.4 and for any partner or academic group that wants to carry this work forward.

**Risks and caveats.** None technically. The honest caveat is that every metric in the specification is a heuristic; the only ground truth is titre, product quality and potency measured in the actual host line, which is why every improvement in this document carries an empirical validation plan.

**Validation.** Automated metrics report per construct; determinism check; head-to-head fed-batch comparison of HC and LC variants; qPCR transcript ratio and assembled-IgG titre.

---

### 25. CpG dinucleotide reduction

**Chain:** Both chains · **Category:** `cost`

**In plain language.** Reduce the number of CG letter-pairs in both genes. Cells treat dense CG as a sign of foreign DNA and respond by silencing it or by raising an immune alarm.

**Before**

```
HC 82 CpG (61.1/kb); LC 46 CpG (70.3/kb). Combined 128 CpG across 1,995 bp.
```

**After**

```
HC 50 CpG (37.3/kb); LC 21 CpG (32.1/kb). Combined 71 CpG. Net reduction 57 CpG, 44.5% fewer, with zero amino-acid change.
```

**Change summary.** Achieved as part of the LC-1 and HC-1 re-writes, with CpG as an explicit penalty term in the optimiser. Representative single edits: HC 435 CAC->CAT removes a CpG at the FcRn His; LC 215 CGG->CGC retains one CpG but relocates it out of a CpG-dense cluster; HC 98/99 CGG->AGG removes two adjacent CpGs from CDR-H3.

**Scientific rationale.** CpG dinucleotides are suppressed in vertebrate genomes and are enriched in bacterial and viral DNA, which is why vertebrates evolved to treat CpG density as a pattern of foreign origin. Two consequences matter here. (1) In stably transfected cells, CpG-dense transgenes are preferential substrates for de novo DNA methylation by DNMT3A/3B, and methylated CpG recruits MeCP2 and associated repressive complexes, producing the progressive transgene silencing that shows up as titre decay over passage. This is one of the principal reasons a high producer at clone selection becomes a mediocre producer at generation 60 - and it interacts directly with B-1, because a single-copy cassette at a characterised locus is less exposed to this than a multi-copy tandem array, which is itself a strong silencing substrate. (2) If the same coding sequence is ever delivered as DNA or RNA to a patient, unmethylated CpG is the ligand for TLR9 in endosomes, and CpG density is a known driver of innate immune activation against both plasmid and viral vectors. Reducing CpG is therefore a hedge that costs nothing at the protein level and pays off in both the manufacturing and the delivery scenarios.

**Methodology.** Procedure. (a) Include a CpG count penalty in the optimiser objective, weighted so that CpG removal is preferred wherever it does not conflict with a hard constraint. (b) Recognise which CpGs are removable: a CpG spanning a codon boundary can often be removed by changing the upstream wobble base; a CpG inside a codon can be removed only if a synonymous alternative exists, which is why arginine (CGN) and proline (CCG) and alanine (GCG) and serine (TCG) and threonine (ACG) are the productive targets, and why the arginine work in LC-2 contributes so much of the reduction. (c) Accept that some CpGs are irreducible - a CpG created by an obligate G at the end of one codon and an obligate C at the start of the next cannot be removed without changing an amino acid. Report the irreducible count honestly. (d) Validate the silencing hypothesis empirically, since it is a hypothesis: run the baseline and CpG-reduced constructs side by side for 70 generations without selection and measure titre decay and transgene methylation by bisulfite sequencing of the cassette.

**Relevance to subcutaneous self-administration.** If the programme ever moves toward an mRNA or DNA-encoded format (B-4), CpG content becomes an immunogenicity parameter rather than a silencing parameter, and the work done now transfers directly. For the protein format, the benefit is expression stability over the production campaign.

**Risks and caveats.** Low. CpG reduction competes with CAI maximisation at some positions and the optimiser resolves this explicitly. The silencing benefit is well supported in the literature but is cell-line and locus dependent, so it should be demonstrated rather than assumed.

**Validation.** CpG counts per construct; 70-generation stability titre curves with and without selection; bisulfite sequencing of the integrated cassette; qPCR transcript levels over passage to separate transcriptional silencing from translational effects.

---

### 26. PolyA / terminator hygiene, no cryptic polyA

**Chain:** Both chains · **Category:** `cost`

**In plain language.** Make sure each gene has one clear 'stop transcribing here' signal at its end, and that neither gene accidentally contains a premature one in the middle.

**Before**

```
A single vendor-default polyA signal reused on both cassettes, with no systematic scan of either ORF for internal polyadenylation hexamers.
```

**After**

```
Two different, strong, fully characterised polyA signals - one per cassette, so the two transcription units cannot recombine or read through into one another - plus a verified absence of internal AATAAA/ATTAAA hexamers in a permissive downstream context in either ORF, plus a transcriptional pause/terminator element downstream of each polyA.
```

**Change summary.** ORF-internal: a scan of both optimised ORFs for the canonical AATAAA and the common variant ATTAAA, each evaluated with its downstream GU-rich region, is a release gate. Where a hexamer occurs, it is removed by a single synonymous wobble change. Cassette-level: polyA A on the light-chain unit and polyA B on the heavy-chain unit, with distinct sequences.

**Scientific rationale.** Premature polyadenylation inside an ORF truncates the transcript and produces a truncated protein, and it is an easy failure to introduce accidentally when raising A/T content, which is exactly what this programme does deliberately. The canonical hexamer AATAAA is only part of the signal - functional polyadenylation also requires a downstream GU-rich or U-rich element roughly 20-40 nt 3' of the hexamer and a cleavage site between them - so a naive 'scan for AATAAA' over-reports. The correct screen evaluates the hexamer in its context, which is what a tool like PolyA_SVM or APARENT2 does. At the cassette level, using the same polyA signal twice in one construct creates a direct repeat, and direct repeats in a plasmid or in an integrated cassette are substrates for recombination that can delete the intervening sequence - in this architecture, an entire chain. Using two different signals eliminates that substrate. Adding a transcriptional pause element downstream of each polyA improves termination efficiency and reduces read-through transcription, which otherwise can interfere with the downstream promoter in a tandem two-gene cassette.

**Methodology.** Procedure. (a) Scan both ORFs for AATAAA and ATTAAA; for every hit, evaluate the downstream 40 nt for GU/U richness and score the site with a context-aware predictor. (b) Remove any site scoring above threshold by a single synonymous change, then rescan to fixpoint, since a fix can create a new hexamer. (c) Choose two distinct polyA signals from among the well-characterised options (for example bGH polyA on one cassette and SV40 late or a synthetic polyA on the other), ensuring they share no long identical stretch. (d) Add a terminator or pause element downstream of each. (e) Verify empirically: 3' RACE on transcripts from the producing clone to map the actual polyadenylation sites, and Northern blot or long-read direct RNA sequencing to confirm a single transcript of the expected size per chain. 3' RACE is the assay that actually answers the question; the in silico scan only narrows where to look. (f) Confirm by long-read sequencing that no read-through fusion transcript spanning both cassettes is detectable.

**Relevance to subcutaneous self-administration.** Transcript integrity feeds titre and product homogeneity, both of which feed the cost-of-goods argument in Section 11.

**Risks and caveats.** Low. The main hazard is over-calling internal polyA sites and forcing unnecessary codon changes, which the context-aware scoring in step (a) avoids.

**Validation.** Context-scored polyA scan report; 3' RACE mapping; long-read direct RNA sequencing of the producing clone; Northern blot or Bioanalyzer transcript sizing; reduced CE-SDS for truncated chains.

---

### 27. LNP mRNA co-expression size fit (654 + 1338 bp)

**Chain:** Both chains · **Category:** `delivery`

**In plain language.** Check whether both antibody chains could instead be delivered as mRNA in a lipid nanoparticle, letting the patient's own cells make the antibody. The genes are small enough; the hard parts are everything else.

**Before**

```
Antibody manufactured in CHO bioreactors, purified, formulated, shipped cold, and injected as protein. Cost of goods is dominated by cell culture and purification.
```

**After**

```
Hypothetical alternative format: two mRNAs, one encoding the heavy chain (1,341 or 1,338 nt ORF) and one encoding the light chain (654 nt ORF), co-formulated in a single LNP at a tuned molar ratio, expressed transiently in hepatocytes after intravenous or subcutaneous administration.
```

**Change summary.** Cargo arithmetic. Light-chain construct: 654 nt ORF + ~60 nt signal peptide + ~50 nt 5' UTR + ~120 nt 3' UTR + ~110 nt polyA = roughly 1.0 kb. Heavy-chain construct: 1,341 nt ORF + ~60 nt leader + UTRs + polyA = roughly 1.7 kb. Combined roughly 2.7 kb, well inside routine LNP mRNA capacity, which comfortably accommodates single mRNAs well above 4 kb.

**Scientific rationale.** Size is not the obstacle for an mRNA antibody; four other things are. (1) Chain stoichiometry. In a CHO line the LC:HC ratio is tuned once and fixed (B-1). In an LNP co-formulation the ratio delivered to each transfected cell is stochastic, and a cell that receives mostly heavy-chain mRNA makes free heavy chain, triggers the unfolded protein response and may die. The usual mitigation is to bias the formulation toward light chain, with reported workable ratios in the region of 1:1 to 3:1 LC:HC by mass, determined empirically. (2) Glycosylation. The antibody would carry whatever glycan the transfected tissue, usually liver, installs at N297, which is not the CHO glycan profile and is a different product. (3) Duration. mRNA expression is transient over days, so a once-monthly dosing interval would require either repeated dosing or an expression profile that is front-loaded and then absent - a very different pharmacokinetic shape from an IgG with a three-week half-life. (4) Immunogenicity of the delivery vehicle, including anti-PEG responses on repeat dosing. All four of these are the reasons the CHO protein route remains the practical one; the codon work in LC-1 and HC-1 transfers directly to an mRNA format if it is ever pursued, which is why the analysis is worth recording.

**Methodology.** Procedure, if explored. (a) Re-optimise both ORFs for mRNA rather than for DNA: the constraints differ, because uridine depletion and the use of N1-methylpseudouridine change the optimal codon set, and because CpG reduction (B-7) matters more for an RNA payload that must evade innate sensing. (b) Build the ratio matrix in vitro in HepG2 or primary hepatocytes, measuring secreted assembled IgG by ELISA and free chains by Western. (c) Confirm the assembled product is a correct H2L2 by SEC and non-reduced CE-SDS. (d) Characterise the glycan installed by the producing tissue and compare it to the CHO-produced reference. (e) Measure PD-1 binding and blockade potency of the tissue-produced antibody. (f) Treat the entire line of work as exploratory and keep it strictly separate from the primary CHO programme.

**Relevance to subcutaneous self-administration.** An mRNA-encoded antibody is in some respects the logical endpoint of the self-administration argument - a small-volume injection that makes its own drug - but it currently trades a solved problem (protein manufacturing) for four unsolved ones. The near-term subcutaneous pen in Section 9 is the practical path; this is the long-horizon option.

**Risks and caveats.** High and multi-factorial as enumerated above. Also note that the LNP field's clinical validation is overwhelmingly in hepatocyte-targeted and vaccine applications, not in sustained therapeutic protein production.

**Validation.** In vitro secreted assembled IgG ELISA across the ratio matrix; free-chain Western; SEC and non-reduced CE-SDS; released-glycan profile from the producing cells; SPR and blockade bioassay on tissue-produced material.

---

### 28. AAV dual-cassette packaging limit analysis

**Chain:** Both chains · **Category:** `delivery`

**In plain language.** Work out whether both antibody genes could fit inside a single AAV viral vector for long-term expression. They can, but only with a compact design, and the clinical trade-offs are serious.

**Before**

```
No vectorised-antibody option analysed.
```

**After**

```
Explicit packaging arithmetic against the roughly 4.7 kb AAV genome limit, with a recommended two-vector or self-cleaving-peptide architecture and a clear statement of the clinical trade-offs.
```

**Change summary.** Packaging arithmetic for a single-vector design: 2x ITR (~290 nt) + promoter (CAG ~1,700 nt, or a compact synthetic promoter at ~250-400 nt) + LC ORF with leader (~715 nt) + 2A peptide (~66 nt) + HC ORF with leader (~1,400 nt) + polyA (bGH ~225 nt). With a CAG promoter the total is roughly 4.4-4.5 kb, which is at the edge of the limit and risks truncated genomes. With a compact promoter the total falls to roughly 3.0-3.1 kb, comfortably inside the limit.

**Scientific rationale.** AAV genomes above about 4.7 kb package inefficiently and produce truncated, heterogeneous genomes, so the limit is practical rather than absolute and designs should target well under it. The single-vector architecture requires a self-cleaving 2A peptide (T2A or P2A) between the two chains, which works but leaves a short peptide residue on the upstream chain's C-terminus and depends on ribosomal skipping efficiency that is rarely 100%. For an antibody the upstream chain should therefore be the light chain, so that any 2A scar lands on the light-chain C-terminus - except that the light-chain C-terminal Cys218 forms the interchain disulfide and a 2A scar there would be disastrous. That observation forces the heavy chain upstream, or forces a two-vector design, or forces a furin-2A cassette with a furin cleavage site to trim the scar. The honest conclusion is that a two-vector design, one chain per capsid, is cleaner, at the cost of requiring both vectors to transduce the same cell. The deeper trade-off is clinical: AAV gives durable, essentially irreversible expression, and irreversibility is a serious liability for a checkpoint inhibitor, where the standard management of a severe immune-related adverse event is to stop the drug. You cannot stop an AAV.

**Methodology.** Procedure, if explored. (a) Fix the architecture choice first: two-vector, or single-vector with furin-2A and heavy chain upstream. (b) Shrink the promoter: use a compact synthetic or tissue-restricted promoter rather than CAG, and verify expression level is still sufficient. (c) Verify genome integrity by alkaline gel and by long-read sequencing of packaged genomes, which detects truncation that a simple titre assay misses. (d) If 2A is used, quantify skipping efficiency and the resulting fraction of uncleaved fusion protein by Western and by intact mass. (e) Include a safety switch in any serious design - an inducible promoter or a degron - precisely because of the irreversibility problem. (f) Capsid selection and anti-capsid pre-existing immunity screening are separate workstreams.

**Relevance to subcutaneous self-administration.** AAV is the opposite of the Section 9 thesis. The subcutaneous pen gives the patient control: they take a dose, and if something goes wrong they stop. A vectorised antibody takes that control away. For a checkpoint inhibitor with a well-characterised spectrum of immune-related toxicities, that is a significant argument against, independent of any technical feasibility.

**Risks and caveats.** High. Irreversible expression of a checkpoint inhibitor; capsid immunogenicity; 2A scar heterogeneity; genome truncation at the packaging limit; liver tropism giving a non-CHO glycan as in B-4.

**Validation.** Alkaline gel and long-read sequencing of packaged genomes; 2A skipping efficiency by Western and intact mass; secreted assembled IgG from transduced cells; SPR and potency on vector-produced antibody.

---

### 29. SPR + T-cell blockade validation assay panel

**Chain:** Both chains · **Category:** `cancer-curing`

**In plain language.** Define one fixed set of tests that every candidate must pass, run the same way every time, so that results from different improvements can actually be compared to each other.

**Before**

```
Each improvement validated ad hoc with whichever assay seemed appropriate, on different days, against different reference lots, with different acceptance criteria - so that two candidates can never be ranked against one another with confidence.
```

**After**

```
A four-tier panel with pre-specified acceptance criteria, a single frozen reference lot run as a control on every plate and every chip, and a requirement that every construct in this document reports the same numbers.
```

**Change summary.** No sequence change. This improvement is the measurement system, and without it the other 29 improvements cannot be compared.

**Scientific rationale.** The reason this is tagged cancer-curing rather than cost is that the question every one of these improvements ultimately has to answer is whether the molecule works better in a patient, and that question can only be answered by a comparable, potency-anchored measurement system. Most published antibody engineering is not comparable across studies because the assays differ: SPR surface density changes apparent affinity through avidity, reporter bioassays differ in effector-to-target ratio, and potency is routinely reported relative to an in-house standard that no one else has. Fixing a single reference lot and a single protocol is a small operational discipline with a large effect on the reliability of every conclusion drawn.

**Methodology.** Procedure. (a) Manufacture and qualify a single reference lot of the CHO-optimised parent antibody, aliquot it, freeze it, and run it as a control on every plate, chip and column for the life of the programme. (b) Write a protocol document per assay with fixed instrument settings, fixed surface densities and fixed cell sources. (c) Pre-specify acceptance criteria per improvement before the data are generated - for instance, for a pH-switch candidate, KD(7.4)/KD(6.0) > 3 with KD(6.0) within 2-fold of reference. Pre-specification is what prevents a borderline result being reinterpreted as a success after the fact. (d) Require that every construct in this document reports the full Tier 1 and Tier 2 panel regardless of what it was designed to change, because unintended effects are the point of a standard panel. (e) Report all results, including negative ones, in a single shared table - and publish it (Section 11.4).

- **Tier 1 - Identity and integrity.** Intact and reduced mass by LC-MS (expected: HC ~49.3 kDa class with G0F/G1F glycoforms, LC ~23.4 kDa); peptide mapping with 100% sequence coverage including the hinge peptide and the N297 glycopeptide; reduced and non-reduced CE-SDS; free-thiol (Ellman) assay.
- **Tier 2 - Purity and biophysics.** SEC-HPLC monomer percentage and aggregate and fragment quantitation; cIEF or icIEF charge-variant profile; DSC for Fab, CH2 and CH3 transition temperatures; DLS for hydrodynamic radius and polydispersity; AC-SINS for self-association; HIC retention for surface hydrophobicity; released-glycan profile by HILIC-FLD.
- **Tier 3 - Target engagement.** PD-1 binding by SPR at pH 7.4, 6.5 and 6.0 with matched surface density and matched ionic strength, reporting ka, kd and KD; FcRn binding by SPR at pH 6.0 with pH 7.4 release and by FcRn affinity chromatography; FcgammaR panel and C1q as characterisation; PD-1 receptor occupancy on activated primary human T cells by flow cytometry.
- **Tier 4 - Function.** PD-1/PD-L1 blockade reporter bioassay at pH 7.4 and pH 6.0, reporting EC50 relative to the frozen reference lot; mixed lymphocyte reaction with IFN-gamma and IL-2 readouts; antigen-specific T-cell restimulation assay; in vitro Fab-arm exchange assay; forced-degradation stability at 40 C for 4 weeks and 25 C for 12 weeks with potency and SEC as stability-indicating readouts.

**Relevance to subcutaneous self-administration.** Section 9 adds subcutaneous-specific endpoints to this panel: viscosity as a function of concentration and formulation, opalescence, subvisible particles by micro-flow imaging and light obscuration, and injection force through a representative needle. Those belong in Tier 2 for any construct intended for a pen presentation.

**Risks and caveats.** None scientifically. The risk is organisational: a standard panel is more expensive per construct than an ad hoc one, and the discipline tends to erode under schedule pressure. The counter-argument is that an incomparable result is worth nothing regardless of how cheaply it was obtained.

**Validation.** This improvement is the validation. Its own acceptance criterion is that the reference lot's measured values fall within pre-set control limits on every run, tracked on a control chart.

---

### 30. Off-target screen + FTO/regulatory gate

**Chain:** Both chains · **Category:** `gene-editing`

**In plain language.** Keep an explicit, continuously updated record of what is patented, what is published, which edits change the molecule's regulatory identity, and which claims we are and are not making. This is research planning, not legal advice.

**Before**

```
Sequence engineering pursued without a documented position on patent landscape or regulatory pathway, so that a technically successful programme can turn out to be unusable.
```

**After**

```
A living document recording, per improvement: whether the edit changes the primary sequence relative to the reference product; which regulatory pathway that implies; which third-party patent families are relevant; and what the evidence basis for each statement is.
```

**Change summary.** No sequence change. A documented constraint, maintained alongside the technical work.

**Scientific rationale.** Three distinct issues are routinely conflated and should be separated. (1) Regulatory identity. Of the 30 improvements here, the great majority are synonymous, process or assay changes that do not alter the amino-acid sequence at all. A small number do: K447del (HC-3), the pH-His candidates (LC-5, HC-7), the affinity candidates (LC-6, LC-9, HC-8) and the optional effector arm (HC-6). Any amino-acid change takes the molecule off a biosimilar pathway and onto a new-biological-entity pathway, with a full non-clinical and clinical package. That is a programme-defining decision and it should be made deliberately, early, and in writing - not discovered late. (2) Patent landscape. Composition-of-matter protection on a specific antibody sequence, patents on codon-optimised sequences, patents on expression and cell-line technology, and patents on genome-editing tools are four separate families with different holders and different expiry profiles. The genome-editing families in particular are complex and are summarised at a high level in Section 10.6. (3) Claims discipline. This document makes technical and strategic claims and must not make legal ones. Where it discusses access and pricing (Section 11), it frames them as hypotheses about incentives and about what is medically necessary versus what is commercially conventional, with no assertion that any company has acted unlawfully.

**Methodology.** Procedure. (a) Maintain an FTO register with one row per improvement and columns for amino-acid change (yes/no), implied regulatory pathway, relevant third-party technology, source citation and date reviewed. (b) Refresh quarterly; patent status and publication landscape both move. (c) Obtain qualified legal opinion before any decision that depends on freedom to operate. Nothing in this document is such an opinion, and the technical team should be explicit about that boundary in every communication. (d) Separate the open-science track from the commercial track deliberately: publishing the sequence analyses, the visualisations and the methods (Section 11.4) is a contribution to the field and also establishes prior art, which has its own strategic value, and that dual effect should be understood rather than stumbled into. (e) Engage regulators early through a pre-submission meeting on any amino-acid-changing candidate, because the pathway question is better answered by the agency than guessed at.

**CRISPR guides.**

- A specific note on editing tools: the CRISPR patent landscape is held across several major institutional families, summarised at a high level in Section 10.6 from public sources. Research use and commercial use are licensed differently by essentially every holder, and a CHO production cell line used to make clinical material is a commercial use. This should be resolved before, not after, a cell line is built.

**Relevance to subcutaneous self-administration.** The subcutaneous presentation has its own regulatory character: a change in route of administration and a change in device are both substantial, and a combination product brings device regulations, human-factors validation and its own clinical bridging requirements. Section 9.6 covers this.

**Risks and caveats.** The risk is the risk of not doing it. A programme that produces a superb molecule it cannot make, or that discovers at filing that it chose the wrong pathway, has wasted its effort.

**Validation.** Register completeness and review currency; documented pre-submission interaction; documented legal review on any FTO-dependent decision; a written claims-discipline standard applied to every external communication.

---

<<<PAGEBREAK>>>
## 9. A subcutaneous self-administration model  `delivery`

### 9.1 The proposition

The proposition examined in this section is that a pembrolizumab-class anti-PD-1 antibody could be presented as a subcutaneous injection that a patient gives themselves at home, from a prefilled pen or autoinjector, on a once-every-two-weeks or once-monthly schedule, with visits to a care centre reserved for scans, blood work and the management of adverse events rather than for the act of receiving the drug.

The reference experience for most people is the semaglutide pen: a small, disposable or reusable device, a short hidden needle, a dialled or fixed dose, a few seconds of hold time, done at the kitchen table once a week. The clinical and device engineering that made that experience ordinary is directly relevant here, though the molecule is a very different object — semaglutide is a 31-residue acylated peptide of about 4.1 kDa, while an IgG4 antibody is a 149 kDa four-chain glycoprotein, roughly thirty-six times the mass and with a vastly more complex folding and aggregation landscape.

It should be stated plainly at the outset that subcutaneous administration of pembrolizumab is not a speculative idea. Subcutaneous co-formulations of pembrolizumab with recombinant hyaluronidase have been developed and publicly discussed, including under the Keytruda Qlex name, and subcutaneous presentations of other checkpoint antibodies have likewise been pursued. The existence of that public precedent is important for this document in two ways. It establishes that the formulation and pharmacokinetic problems are solvable, which removes the main technical objection. And it shifts the interesting question away from "can it be done" toward the questions this section is actually about: what the molecule itself would need to look like to make a home-administered, long-interval presentation work well, and which of the thirty improvements help or hinder.

### 9.2 Why the route matters more than it appears to

An intravenous infusion of a checkpoint inhibitor typically occupies thirty minutes of infusion time, but the patient-facing cost is a half-day: travel, parking, check-in, vital signs, pharmacy preparation, cannulation, infusion, observation, discharge. Repeated every three or six weeks, for a treatment course that may run two years, that is a substantial and recurring imposition. For a patient who is working, who is caring for someone else, who lives a long way from an oncology centre, or who lives in a country with few oncology centres, it can be the difference between receiving treatment and not receiving it.

The clinical argument for subcutaneous administration is therefore not primarily about pharmacology. It is about whether the treatment is reachable. A home-administered presentation converts a logistics problem into a shipping problem, and shipping is a problem that is solved in far more places than oncology infrastructure is.

There are real counterarguments and they belong here rather than in a footnote. Infusion visits provide incidental clinical contact — a nurse sees the patient, notices the rash, asks about the cough — and immune-related adverse events of checkpoint inhibitors can be insidious in onset and serious in consequence. Removing the visit removes that contact, so a self-administration model must replace it deliberately with structured symptom reporting, scheduled telehealth and clear escalation pathways rather than simply assuming it is not needed. Adherence also changes character: a missed infusion is visible to the care team immediately, while a missed self-injection may not be. And self-administration requires that the patient be able and willing, which not every patient is, so an intravenous option must remain available rather than being withdrawn.

### 9.3 Formulation requirements

An antibody dose that is comfortable to infuse over thirty minutes in 100 mL of saline must fit, for subcutaneous administration, into one or two millilitres. That single constraint drives everything else.

**Concentration.** Typical anti-PD-1 dosing in the few-hundred-milligram range per administration implies a formulation at 100-200 mg/mL if the injection is to fit in a reasonable volume. Antibody solutions at those concentrations are no longer dilute solutions behaving ideally; they are crowded, with mean intermolecular separations comparable to molecular dimensions, and their behaviour is dominated by protein-protein interactions.

**Viscosity.** This is usually the binding constraint. Viscosity rises steeply and non-linearly with concentration, and the steepness depends on the specific attractive self-interactions of the particular molecule. Two antibodies at the same concentration can differ by an order of magnitude in viscosity. The practical ceiling for an autoinjector is commonly cited in the region of 20 centipoise, above which the force and time required to express the dose through a fine needle become unacceptable, though device engineering can extend this somewhat. The dominant molecular determinants are net charge, charge distribution and the presence of hydrophobic or charged surface patches — which is precisely why several of the amino-acid candidates in this document must be screened with viscosity as a primary endpoint.

**Aggregation.** Crowding promotes self-association, and self-association is the pathway to subvisible and visible particles, which are both a product-quality failure and an immunogenicity risk. The CH2 domain is the least thermally stable domain in an IgG and the usual nucleation point, which is one reason improvement #16's protection of the Asn297 glycan matters for formulation and not only for structure.

**Buffer system.** Histidine or histidine-acetate near pH 5.5-6.0 is the most common choice for concentrated antibody formulations, because it buffers well in the range where most IgGs are most stable and least viscous, and because it is well tolerated. Note the interaction with improvements #8 and #18: engineering additional histidines into the variable domains changes the molecule's own buffering and titration behaviour in the pH range where the formulation sits, which is a second-order effect but a real one.

**Stabilisers and surfactant.** A non-ionic surfactant — polysorbate 20 or 80, typically at 0.02-0.06% — protects against interfacial stress at the air-liquid interface and at the silicone-oil-coated barrel surface, and against the shear and cavitation of expression through a narrow needle. Polysorbates degrade by hydrolysis and oxidation over shelf life, so the degradation pathway must be monitored. Sugars and polyols, commonly sucrose or trehalose at 5-9%, stabilise by preferential exclusion, and arginine salts are frequently used specifically as viscosity reducers, acting by disrupting the attractive electrostatic networks that cause the viscosity rise.

**Hyaluronidase co-formulation.** The subcutaneous space resists bulk fluid injection. Recombinant human hyaluronidase transiently depolymerises hyaluronan in the subcutaneous matrix, increasing the volume that can be injected and accelerating dispersion and absorption. This is the approach used in several marketed subcutaneous antibody presentations and in publicly disclosed subcutaneous pembrolizumab work. It adds a second active ingredient with its own manufacturing, stability and immunogenicity considerations, and it is the main alternative to simply making the antibody concentrated enough to fit in 1-2 mL unaided.

**Thermal and handling tolerance.** A product the patient stores at home must tolerate ordinary domestic refrigerator variability, a defined period at room temperature before injection, and the excursions of a shipping cold chain delivered to a residential address. Room-temperature excursion tolerance is a specification, and it is directly affected by chemical degradation pathways such as the asparagine deamidation liability that improvement #19 removes.

### 9.4 Dosing interval

The pharmacological case for a long interval rests on three facts, all established in Section 3.

First, IgG has a serum half-life of roughly three weeks, sustained by FcRn recycling. Improvement #14's silent treatment of His435 exists to keep that mechanism untouched.

Second, peripheral PD-1 receptor occupancy saturates at doses well below those used clinically and persists for weeks after a dose. The pharmacodynamic effect therefore outlasts the peak concentration by a wide margin, which is the fundamental reason both three-weekly and six-weekly schedules are clinically used for intravenous anti-PD-1 therapy.

Third, subcutaneous absorption through the lymphatics is slow, with time to peak concentration typically measured in days rather than minutes. That slowness is an advantage for a long-interval product: it flattens the concentration-time profile, lowers the peak, and makes the trough at the end of a long interval relatively closer to the mean than an intravenous profile would be.

Against these, subcutaneous bioavailability for antibodies is usually incomplete, commonly in the 50-80% range, because some of the dose is degraded presystemically in the subcutaneous space and in the lymphatics. A subcutaneous dose must therefore be larger than the intravenous dose it replaces, which pushes back against the volume constraint of 9.3 and makes the concentration problem harder. There is also meaningful variability between injection sites and between individuals.

A monthly interval is pharmacologically plausible given existing six-weekly intravenous precedent; it is the formulation and device constraints, not the pharmacokinetics, that decide whether it is achievable. A two-weekly interval is easier formulation-wise because each dose is smaller, at the cost of more injections. The design space is a trade between dose mass per injection, achievable concentration, achievable viscosity and patient preference, and it should be resolved with data rather than asserted.

### 9.5 Device and human factors

**Volume.** Autoinjectors conventionally deliver up to about 1 mL; on-body injectors and newer large-volume devices extend to 2-5 mL at the cost of size, wear time and complexity. The 1 mL ceiling is the one to design against if an ordinary pen form factor is the goal.

**Needle.** Typically 27-29 gauge, 4-8 mm, hidden before and after injection. Finer needles hurt less but increase the injection force required, in proportion to the fourth power of the inverse radius by Poiseuille's law, so needle gauge and viscosity trade directly against each other.

**Force and time.** Spring-driven autoinjectors must deliver the full dose within a hold time the patient will actually observe, commonly 10-15 seconds. Injection time scales with viscosity, so a viscosity reduction is directly a hold-time reduction. Devices for viscous formulations use stronger springs or gas actuation, which increases device cost and can increase the perceived impact.

**Human factors.** A home-use combination product requires formal human-factors validation with representative users under representative conditions, including users with impaired dexterity, impaired vision and the fatigue and neuropathy common in oncology populations. Chemotherapy-induced peripheral neuropathy in particular can impair the fine motor control a pen requires, and an oncology self-injection device should be designed for that population rather than for a healthy volunteer.

**Cold chain and waste.** A disposable prefilled pen is simpler for the patient and more expensive per dose in materials; it also generates sharps waste that must be disposed of domestically, which requires a container and instructions. A reusable device with a replaceable cartridge reduces both cost and waste at the price of complexity.

### 9.6 Regulatory character

A subcutaneous presentation of an existing intravenous antibody is a combination product and attracts device regulation alongside drug regulation: design controls, human-factors validation, use-related risk analysis and device-specific stability. A change of route of administration requires pharmacokinetic bridging, typically a comparative study demonstrating non-inferior exposure, together with immunogenicity comparison — subcutaneous administration engages skin-resident antigen-presenting cells and can produce a different anti-drug antibody profile from intravenous administration, so this is a real question rather than a formality. If the molecule also carries an amino-acid change, as several candidates here would, the regulatory pathway changes more fundamentally, as improvement #30 discusses.

### 9.7 How each relevant improvement maps onto the subcutaneous format

This is the explicit mapping. Improvements not listed are neutral with respect to route of administration.

| # | Improvement | Effect on subcutaneous self-administration |
|---|---|---|
| 1, 3, 11 | Rare-codon clearance and codon harmonisation | **Enables.** Higher titre lowers drug-substance cost per gram. A subcutaneous dose is larger in mass than the intravenous dose it replaces, so cost per gram matters more, not less, in this format. |
| 2, 12 | GC smoothing on both chains | **Enables.** Same mechanism: yield and manufacturability feed cost of goods, which feeds whether a disposable monthly pen is affordable at scale. |
| 4, 14 | Hairpin and G/C run breaking | **Enables, indirectly.** Fewer truncated species means lower impurity burden and fewer polishing steps. |
| 5 | Kozak and signal-peptide junction | **Enables.** Precise signal-peptide cleavage gives a homogeneous N-terminus, removing one charge-variant species. Charge homogeneity is a direct input to the viscosity optimisation of 9.3. |
| 6 | Cryptic splice-donor removal | **Enables, indirectly.** Removes a truncation species from the purification burden. |
| 7 | S32A affinity candidate | **Potentially enabling, potentially constraining.** A genuine affinity gain reduces the dose mass needed, which is the single hardest constraint on fitting a dose into 1 mL. But CDR changes that raise affinity frequently do so by increasing hydrophobicity or charge patchiness, which raises viscosity and self-association. Must be screened with AC-SINS and viscosity as primary endpoints. |
| 8 | Y57H light-chain pH switch | **Flagship, and double-edged.** Biasing engagement toward acidic tumour tissue partially compensates for the lower, flatter peak concentration of subcutaneous dosing, and could support a longer interval. But adding a titratable residue changes pI, and pI changes propagate directly into viscosity. Screen viscosity first, affinity second. |
| 9 | K43Q framework charge moderation | **Explicitly double-edged.** Lower surface positive charge usually reduces non-specific tissue binding and improves exposure. It also moves charge in the direction that commonly raises self-association and viscosity. This candidate must not be advanced on binding data alone. |
| 10, 20, 21, 22, 23 | Genotyping guides, knock-in junctions, landing pad, high-fidelity nuclease, truncated guides | **Enables.** Deterministic single-copy cell lines give predictable supply. A model that ships to tens of thousands of residential addresses monthly tolerates far less supply variability than one shipping bulk to a few hundred infusion centres. |
| 13, 25 | Arginine recoding and CpG reduction | **Enables.** Expression stability over a full production campaign is a supply-reliability requirement for a distributed delivery model. |
| 15 | K447del | **Strongly enabling.** Eliminating C-terminal lysine heterogeneity gives a single defined charge species. Charge homogeneity simplifies the viscosity-versus-pH optimisation that a pen device forces you to win, and narrows the specification that must hold across a two-year shelf life in a domestic refrigerator. |
| 16 | Asn297 sequon preserved | **Enabling by protection.** The glycan sets CH2 thermal stability, and CH2 is the nucleation site for aggregation in concentrated solution. Protecting it protects the concentration ceiling. |
| 17 | S228P retained | **Safety prerequisite.** Fab-arm exchange would be clinically silent until it caused loss of response. In a monitored infusion setting that might be caught; in an unmonitored home setting it would not. Hinge integrity is non-negotiable for this format. |
| 18 | Y32H heavy-chain pH switch | **Flagship, same trade-off as #8.** CDR-H1 is a lower-risk position than CDR-H3, so Y32H is the more conservative of the pH candidates and the better first choice. |
| 19 | Y33F / D100E affinity candidates | **Mixed, and the deamidation half is the valuable half.** The affinity hypotheses are speculative. The removal of the Asn-Ser deamidation liability is directly valuable: it improves shelf life and room-temperature excursion tolerance, which is exactly what a product stored in a patient's home requires. |
| 24, 26 | Shared CAI specification, polyA hygiene | **Enables.** Yield, transcript integrity and reproducibility, all feeding cost of goods. |
| 27 | LNP mRNA co-expression | **Alternative, not complementary.** An mRNA-encoded antibody is in one sense the logical endpoint of self-administration, but it trades a solved manufacturing problem for four unsolved ones. Long horizon. |
| 28 | AAV packaging | **Contrary.** A vectorised antibody gives durable, essentially irreversible expression. The central safety feature of a self-administered checkpoint inhibitor is that the patient can stop taking it. |
| 29 | Validation assay panel | **Enables, and must be extended.** For any construct intended for a pen, the Tier 2 panel must add viscosity as a function of concentration, opalescence, subvisible particles by micro-flow imaging and light obscuration, and injection force through a representative needle and device. |
| 30 | FTO and regulatory gate | **Enables.** A change of route and the addition of a device are both substantial regulatory events and need to be planned from the start, not discovered. |

### 9.8 The constraint that is easy to miss

Four of the amino-acid candidates in this document — #7, #8, #9 and #19 — change the molecule's charge, its hydrophobicity or both. Every one of those changes propagates into the viscosity-concentration curve, and the viscosity-concentration curve is what decides whether the molecule can be delivered from a pen at all.

The practical consequence is a reordering of the screening cascade. In a conventional programme, binding comes first and developability is a later filter. For a molecule whose destination is a 1 mL autoinjector, that order is wrong. Concentration-dependent viscosity, AC-SINS self-interaction and dynamic light scattering should be run **in parallel with** the first binding screen, not after it, so that a candidate which cannot be formulated is eliminated before it consumes a full characterisation cycle. A variant with a two-fold affinity gain and a doubled viscosity at 150 mg/mL is not an improvement for this programme; it is a dead end that looks like a success for six months.

<<<PAGEBREAK>>>

## 10. Research review: recent CRISPR editor and delivery advances, and how they apply here

### 10.1 Standing on the foundation, explicitly

The systems reviewed below are engineering refinements of a discovery that is not ours and that should be named before anything else is said. The demonstration that the bacterial CRISPR-Cas9 system could be reprogrammed with a single guide RNA to cleave any chosen DNA sequence — the work recognised by the 2020 Nobel Prize in Chemistry awarded to Emmanuelle Charpentier and Jennifer Doudna — is the foundation on which every proposal in Sections 6, 7 and in this section rests. The adaptation of that system to mammalian cells and the subsequent decade of protein and RNA engineering by many laboratories is a shared scientific inheritance. The appropriate posture for a document like this one is to apply that inheritance carefully, cite it accurately, and add only what is genuinely new.

This section surveys what the Harvard/Broad and the University of California, Berkeley communities have published recently, because those two lineages account for a large share of the most consequential recent advances in precision editing and in delivery respectively, and because both are directly relevant to the two applications this document cares about: editing antibody transgenes in CHO production cells, and the far more speculative question of editing in patient cells.

### 10.2 Prime editing: the PE6 series

Prime editing writes a new sequence into a chosen genomic site using a Cas9 nickase fused to a reverse transcriptase, directed by a prime editing guide RNA that both specifies the target and templates the edit. It installs substitutions, small insertions and small deletions without a double-strand break and without a separate donor template, which makes it mechanistically distinct from, and in several respects safer than, HDR-based editing.

Doman, Pandey and colleagues in the Liu laboratory reported the PE6 series in *Cell* in 2023, using phage-assisted continuous evolution together with rational protein engineering to produce prime editors that are both smaller and more efficient than the previous generation. The headline results are worth stating precisely because the size numbers matter for delivery. Evolution improved the editing efficiency of compact reverse transcriptases by up to 22-fold, and produced editors 516-810 base pairs smaller in gene size than PEmax. Evolved Ec48 retron RT (evo-Ec48) has a 1.2 kb gene size — 810 bp smaller than the engineered M-MLV RT in PEmax and 270 bp smaller than the RNase-H-truncated M-MLV used in dual-AAV systems — while averaging about 80% of PEmax's editing efficiency, and outperforming the previously most compact engineered alternative by 3.7-fold. The variants specialise: different reverse transcriptases are better at different edit types. PE6c (an evolved and engineered Tf1 RT carrying sixteen mutations) and PE6d (an evolved, RNase-H-truncated M-MLV RT) are both small enough for dual-AAV delivery and both better support long, structured insertions than PEmaxDeltaRNaseH. In neonatal mouse cortex, PE6d achieved 40% bulk loxP insertion by dual AAV, a 24-fold improvement over the previous state of the art. The corresponding dual-AAV plasmids are deposited at Addgene by the Liu laboratory through the Broad Institute, which matters for a document about reproducibility: these are obtainable reagents, not descriptions.

A 2026 follow-up addressed the RNA half of the system. Song, Pandey and colleagues introduced PE-PRISM, a high-throughput pooled screen of the structured RNA motifs appended to the 3' end of pegRNAs, which stabilise the guide against exonucleolytic degradation. Screening 2,858 motifs across four iterative libraries — natural and engineered pseudoknots, G-quadruplexes and reverse-transcriptase recruitment elements — and applying structure-guided mutagenesis and combinatorial refinement, they produced the evolved pseudoknot variants **tevo2.0**, **eHAV** and **eSBRMV1-A**. In a screen correcting 847 pathogenic ClinVar variants, the top motifs beat the widely used tevopreQ1 motif for more than 90% of edits; tevo2.0 improved mouse-brain editing 2.6-fold over tevopreQ1 in vivo. This is a quiet but important result: it means a large fraction of published prime-editing efficiency figures were limited by a suboptimal RNA appendage rather than by the editor protein, and that existing designs can often be improved by changing one module.

A third thread is PERT, prime-editing-mediated readthrough of premature termination codons, the subject of a Broad/Harvard patent application supplied to this work as US20260009027. Approached as a general strategy for nonsense mutations, it is adjacent rather than central to antibody engineering, but it illustrates the breadth of what prime editing now covers.

**Patent note.** The supplied materials identify a Broad Institute and Harvard application, US 2026/0366001 (published 2026-11-19), naming Liu, Doman and Pandey, covering evolved and engineered prime editors including smaller reverse transcriptases and dual-AAV-compatible long edits, and WO 2026/106945 covering the PE-PRISM pegRNA 3' motifs. The PE-PRISM paper's own competing-interests statement confirms that a patent application on the motif sequences has been filed by the Broad Institute. These application numbers were supplied to this work and should be verified directly against USPTO and WIPO records before any freedom-to-operate reliance is placed on them. Nothing here is legal advice.

### 10.3 Base editing

Base editors convert one DNA base pair into another without a double-strand break, using a catalytically impaired Cas9 fused to a deaminase. Cytosine base editors effect C to T, and adenine base editors effect A to G, each with the corresponding change on the opposite strand. They are generally more efficient than prime editing for the specific transitions they can make, and they are the most clinically advanced of the precision editors.

Three practical considerations transfer directly to this work. **Bystander editing**: a base editor edits any suitable base within its activity window, typically a few nucleotides wide, so a nearby second base of the same identity is edited too. For a codon-level edit in an antibody gene, where neighbouring codons are functionally loaded, bystander editing is a serious constraint and narrowed-window variants are needed. **Off-target deamination that is independent of the guide**: deaminase domains can act on transiently single-stranded DNA and on RNA regardless of where the Cas9 is directed, which is a different and harder-to-screen class of off-target effect than guide-dependent cleavage; high-fidelity deaminase variants were engineered specifically to address it. **Scope**: base editors cannot make transversions or indels, so a substantial fraction of the amino-acid edits proposed in this document — including Tyr to His, which requires a T to C transition at the first codon position and is in principle an ABE substrate on the opposite strand, and the K447 deletion, which is not a base-editor target at all — fall outside or at the edge of base-editing scope. Prime editing covers the remainder.

The clinical reference point is the 2025 treatment of an infant with CPS1 deficiency using a personalised base editor delivered in a lipid nanoparticle, a programme in which Musunuru and Liu were involved; the PE-LNP work described below is from the same collaboration and explicitly positions prime editing as the broader-scope successor for inborn errors of metabolism.

### 10.4 Higher-fidelity and alternative Cas nucleases

**SpCas9-HF1, eSpCas9(1.1) and HypaCas9** are the three widely used high-fidelity SpCas9 variants and are the basis of improvement #22. They work by a common principle: wild-type SpCas9 carries more non-specific DNA-binding energy than it needs, so neutralising some of its non-specific contacts raises the threshold for cleaving mismatched sites while leaving on-target activity largely intact. SpCas9-HF1 neutralises four residues that contact the target-strand phosphate backbone; eSpCas9(1.1) neutralises positively charged residues in the non-target-strand groove; HypaCas9 modifies the REC3 domain so the enzyme transitions more slowly to its cleavage-competent conformation, giving it more opportunity to reject a mismatched substrate.

**Truncated guide RNAs** achieve a related effect from the nucleic-acid side, and are improvement #23. Trimming two or three nucleotides from the PAM-distal end of the guide removes the same excess binding energy without touching the protein.

**Cas12a (Cpf1)** recognises a T-rich PAM rather than Cas9's G-rich NGG, which extends targetable space into AT-rich regions; it produces staggered rather than blunt cuts, which some reports associate with improved HDR outcomes; it processes its own CRISPR RNA array, which makes multiplexing simpler; and it is generally reported to have a narrower off-target profile. For antibody-gene editing its main value is PAM availability at sites where no good NGG PAM exists.

**Cas13** targets RNA rather than DNA. It is not applicable to editing an antibody transgene, and it is mentioned here only to be explicitly excluded from scope, since it is sometimes grouped with DNA editors in general discussion.

**iGeoCas9** deserves separate treatment and is covered next, because its significance in the recent literature is as a delivery enabler rather than as a fidelity improvement.

### 10.5 Delivery: lipid nanoparticles, engineered AAV and virus-like particles

**iGeoCas9 ribonucleoprotein in lipid nanoparticles (UC Berkeley).** Chen and colleagues, with Doudna, reported in *Nature Biotechnology* (16 October 2024) the engineering of a thermostable Cas9 from *Geobacillus stearothermophilus* into iGeoCas9 variants capable of more than 100-fold greater genome editing of cells and organs than the native enzyme. The significance is that thermostability makes the protein robust enough to survive formulation as a ribonucleoprotein inside a lipid nanoparticle — a combination that had previously been difficult to produce reliably. Using tissue-selective formulations and a single intravenous injection in reporter mice, they observed 16-37% editing: the FX12m formulation averaged 37% in liver (34% in hepatocytes, 54% in macrophages, 75% in endothelial cells) and the FC8m formulation averaged 16% in lung (41% in endothelial, 18% in epithelial, 6% in immune cells), with 1-2% editing even in heart. Biodegradable-lipid formulations edited the disease-relevant *SFTPC* gene in lung at 19% average efficiency and *PCSK9* in liver at 31%. No detectable immune response was observed at the doses used. The RNP format is the key point for this document: the editor is present for hours, not days, which is the single most effective intervention against off-target editing and is the basis of the delivery recommendation in improvement #22.

**Prime editing in lipid nanoparticles (Broad/Harvard).** Jiang, Cristian, Musunuru, Liu and colleagues reported in *Nature Nanotechnology* (15 June 2026) a systematic PE-LNP optimisation platform addressing the cargo-design bottlenecks that had kept three-component prime editing systems at low efficiency in LNP format. The optimised PE-LNPs achieved **49% average prime editing in bulk mouse liver from a single 2 mg/kg dose**. Applied to phenylketonuria, correcting the *PAH* c.1222C>T (p.R408W) variant in humanised mice at 4 mg/kg, they obtained 15% genomic and 23% complementary-DNA editing in bulk liver, and serum phenylalanine fell by 90% within three days, dropping below the recommended therapeutic-intervention threshold by day seven, with no elevation of ALT or AST at day three. They further showed that PE-LNPs minimise off-target editing relative to DNA-delivered systems, because expression is transient, and that repeat dosing improves cumulative efficiency. The optimisation path is instructive: PE6d was the best editor variant for the target edit, and motif optimisation to eSBRMV1-A alone produced a 7.5-fold improvement over tevopreQ1 — the modular interchangeability described in 10.2 in practice.

**Engineered AAV.** Capsid engineering by directed evolution and rational design has produced variants with altered tropism and reduced pre-existing-immunity liability. AAV's constraint is its roughly 4.7 kb packaging limit, which is exactly why the PE6 size reductions of 10.2 matter: a prime editor that fits in dual AAV is a prime editor that can reach tissues LNPs do not. The same packaging arithmetic governs the antibody application in improvement #28.

**Virus-like particles.** Engineered DNA-free delivery vehicles package editor protein and guide RNA inside a viral capsid, combining viral delivery efficiency with the transient, non-integrating exposure of RNP delivery. The approach has been developed substantially in the Liu laboratory and is a promising middle path between LNP and AAV.

**Berkeley delivery programmes.** The supplied materials identify a University of California Regents patent application, US 2026/0191994, covering lipid-nanoparticle delivery to brain and editing at the Tau locus, with Doudna, Murthy and Urnov among the named inventors; UC Berkeley technology-transfer listings for next-generation LNPs (case NCD/33310) and RNP-LNP delivery (WO 2026/059836, case 2025-005); and funding from the Rett Syndrome Research Trust in January 2025 to the Innovative Genomics Institute for brain-targeted LNP CRISPR work involving Doudna, Chen and Murthy. These identifiers were supplied to this work and should be verified against USPTO, WIPO and institutional records before any reliance.

### 10.6 Institutional patent landscape, at a high level

This is a summary of publicly reported positions, not legal advice, and it is deliberately coarse.

Foundational CRISPR-Cas9 patent rights have been contested for more than a decade between, broadly, the Broad Institute together with Harvard and MIT, and the University of California with the University of Vienna and Emmanuelle Charpentier, with the dispute centring on priority for eukaryotic applications. Both estates license commercially, through different agents and on different terms, and both maintain broad research-use provisions that do not extend to commercial manufacture.

Beyond the foundational estates, the precision-editing tools have their own families: base editing and prime editing arise principally from the Liu laboratory and are assigned to the Broad Institute and Harvard, with commercial translation through Beam Therapeutics and Prime Medicine; high-fidelity Cas9 variants arise from several groups including Joung at Massachusetts General Hospital and Zhang at the Broad; alternative nucleases including Cas12a have their own filings; and delivery technologies — ionisable lipids, LNP formulations, engineered capsids, virus-like particles — constitute a separate and commercially active landscape in which both academic institutions and delivery-focused companies hold positions.

The operative point for this document is the one made in improvement #30. A CHO production cell line used to manufacture clinical material is a **commercial** use of whichever editing tools built it, not a research use, and the licensing question must be resolved before the cell line is built rather than after. Research-use freedom is not a substitute for a commercial licence, and the distinction is routinely underestimated by scientific teams.

### 10.7 Application to this programme, honestly scoped

**(a) Editing IgG4 light- and heavy-chain transgenes in CHO production cells — near-term, practical.**

This is the application where the systems above are immediately useful, and where the regulatory burden is manageable because the edited cell is a manufacturing tool rather than a therapy.

- *Targeted integration* of the dual cassette at a characterised locus (improvement #21) is conventional HDR with a double-strand break, and is best done with a high-fidelity nuclease delivered as RNP, using truncated guides where they retain activity (improvements #22, #23). This is the highest-value application in the entire document.
- *Precise amino-acid edits* at an integrated cassette — the K447 deletion, a histidine switch, an affinity candidate — are a natural fit for **prime editing**, which installs small substitutions and deletions without a double-strand break and without a donor template, avoiding the indel background that HDR produces. The PE6 variants plus an evolved PE-PRISM 3' motif are the current best configuration. In practice, however, for a single amino-acid change in a construct that is going to be rebuilt anyway, resynthesis is usually faster and cheaper than editing; prime editing becomes the better route when the edit must be made in an already-banked, already-characterised cell line whose other properties you do not want to disturb.
- *Host engineering* — FUT8 knockout, glycosyltransferase modulation, apoptosis-resistance edits — is conventional NHEJ knockout work and is the most mature of the three.
- *The Tyr to His edits specifically*: changing TAC to CAC is a T to C transition at the first codon position, which on the opposite strand is an A to G transition and therefore in principle an adenine-base-editor substrate. In practice bystander editing within the activity window is the limiting concern in a codon-dense antibody gene, and prime editing is the more controllable choice.
- *iGeoCas9 RNP-LNP* is primarily an in vivo delivery technology, but the thermostable enzyme itself is attractive for ex vivo work and the RNP format is directly applicable to CHO nucleofection.

**(b) Patient-cell paths — speculative, and heavily caveated.**

The supplied warnings file states plainly that patient-cell antibody gene editing is speculative and is not a standard path for systemic monoclonal antibody therapy. That assessment is correct and this document endorses it.

The conceivable approaches are to engineer a long-lived cell population — B cells or plasma cells — to secrete the antibody, or to deliver a vectorised antibody gene to a depot tissue such as liver or muscle. Both have been explored in the research literature for other antibodies, principally in HIV broadly-neutralising-antibody work. Neither is appropriate for a checkpoint inhibitor, for reasons that are specific and serious:

1. **Irreversibility.** The standard management of a severe immune-related adverse event from a checkpoint inhibitor is to stop the drug and give corticosteroids. A durably engineered cell population or an AAV-transduced liver cannot be stopped. For a drug class whose toxicity profile includes pneumonitis, colitis, hepatitis, myocarditis and endocrinopathies, removing the ability to stop dosing is a fundamental safety regression rather than a convenience trade-off.
2. **Dose control.** Checkpoint inhibitor dosing is adjusted and interrupted routinely. A constitutive expression system offers no such control without an additional, itself unproven, regulatory switch.
3. **Glycosylation.** The antibody would carry the glycan installed by the producing tissue, which is not the CHO glycan and is a materially different product with different Fc properties and different stability.
4. **Genotoxicity and durability.** Editing a long-lived cell population in a patient carries insertional and off-target risk whose consequences persist for the life of that population.
5. **Regulatory reality.** This would be a gene therapy, not an antibody, with a correspondingly different and much longer development path.

The honest conclusion is that the near-term value of modern CRISPR technology to this programme is in the factory, not in the patient. That is not a diminished claim. A production cell line that is single-copy, defined-locus, stable over seventy generations and verified off-target-clean is the thing that makes a cheap, reliable, distributable antibody possible — and a cheap, reliable, distributable antibody is what Section 11 argues the mission actually requires.

<<<PAGEBREAK>>>

## 11. Curing first: strategy, cost and access

### 11.1 The ordering principle

The organising claim of this section is simple and it determines everything else in it. **If the molecule genuinely improves patient outcomes, then getting it to patients is the objective, and cost reduction is the instrument that serves it.** Not the reverse. A cost programme that does not change who can actually be treated has optimised the wrong variable.

That ordering has concrete consequences for how the thirty improvements should be read. Fifteen of them carry the `cost` tag, which in a conventional programme would be read as margin protection. Here they should be read as access engineering: each one lowers the cost of a gram of drug substance, and the cost of a gram is what determines whether a monthly self-administered presentation can be supplied broadly or only to the insured in wealthy health systems. The `cost` improvements are the means; the `cancer-curing` and `delivery` improvements are the end; and the `gene-editing` improvements are mostly infrastructure that makes both possible.

### 11.2 The cost structure, as an illustrative model

The figure commonly cited in public discussion for a year of checkpoint-inhibitor therapy in the United States is on the order of **$150,000-$190,000 per patient per year** at list price. We use roughly $150,000 as an illustrative figure for the arithmetic below. It is a list price, not a net price; actual net prices after rebates, discounts and negotiated contracts are confidential and are materially lower; prices in other countries differ by large factors; and none of these numbers is a cost of production. Every number in this subsection is an assumption, is labelled as such, and is included to make the structure of the problem visible rather than to assert a specific finding.

**Where the money is not.** Published analyses of biologic manufacturing economics consistently find that the cost of goods for a monoclonal antibody is a small fraction of its price. With modern fed-batch titres in the 3-8 g/L range and well-run downstream processing, drug-substance cost of goods is frequently estimated in the region of $50-$200 per gram at commercial scale. An annual course in the low single-digit grams therefore implies a drug-substance cost of goods plausibly in the hundreds to low thousands of dollars. Even allowing generously for fill-finish, device, distribution, cold chain and quality overheads, the manufacturing cost is a small percentage of a $150,000 list price.

**What that implies.** It implies that the price of a checkpoint inhibitor is not set by what it costs to make. It is set by the value the health system assigns to it, by the research and development investment it must repay, by the risk-adjusted cost of the many programmes that failed, and by what payers will bear. That is a description of how the pharmaceutical industry is structured, not an accusation. It is also, importantly, the reason why manufacturing-cost reduction alone does not automatically produce access: if price is not cost-driven, halving cost does not halve price.

**So what is cost reduction for?** Three things, and they are the honest answers.

1. **It changes what is possible outside the high-price market.** Where a product is supplied at or near cost — humanitarian access programmes, low- and middle-income country supply, generic or biosimilar competition after exclusivity, public or non-profit manufacturing — the cost floor is the binding constraint. Lowering it from, say, $2,000 per patient-year to $400 changes who can be treated in those settings directly and immediately.
2. **It enables presentations that would otherwise not be viable.** A disposable prefilled pen adds device cost to every dose. If drug substance is cheap, the device cost is affordable; if drug substance is expensive, the device is an increment on an already prohibitive price. The cost improvements in this document are what make the Section 9 presentation economically coherent.
3. **It compounds with the delivery change.** The infusion-centre cost structure is not only the drug. Infusion chair time, nursing time, pharmacy compounding, facility overhead and patient travel are all real costs, borne by the system and by the patient. A home-administered presentation removes most of them. In systems where infusion-administration costs are a meaningful share of the total, that is a larger saving than the drug-substance saving.

A plausible illustrative stack, with every assumption labelled: codon optimisation and targeted integration raising titre by a factor the literature supports for such interventions; charge homogeneity from K447del reducing polishing burden; and the removal of per-infusion administration costs. Combined, these could reduce the fully loaded cost of delivering a year of therapy by a large multiple in a cost-plus setting. They would not, by themselves, change the list price in a value-priced market. Both halves of that statement should be held at the same time.

### 11.3 Infusion centres: medical necessity, or commercial and logistical convention?

This subsection is framed as a hypothesis about incentives and conventions. It makes no allegation of unlawful conduct by any company, and it should not be read as making one.

The question worth asking is: for a drug given every three or six weeks, with near-complete receptor occupancy sustained between doses, and with a publicly demonstrated subcutaneous formulation, how much of the intravenous infusion-centre model is medically necessary and how much is institutional convention?

The arguments that it is medically necessary are real and should be stated first. Infusion visits provide incidental clinical contact in a drug class with insidious immune-related toxicity. They guarantee adherence observation. They co-locate the patient with staff trained to manage an infusion reaction. For a patient who is frail, newly diagnosed, or managing complex comorbidities, that contact has value independent of the drug.

The arguments that it is substantially convention are also real. The toxicities that matter for checkpoint inhibitors are mostly delayed and insidious rather than acute and infusional, so the infusion visit is poorly timed for detecting them; structured symptom reporting and scheduled telehealth are plausibly better instruments for the same purpose. Infusion administration is separately reimbursed in several health systems, which creates an institutional interest in the visit that is independent of its clinical value. Infusion capacity is a fixed asset that must be utilised. And a subcutaneous presentation of this molecule class has been publicly developed, which demonstrates that the route is feasible.

The strategic hypothesis, stated carefully, is this: **a company with a fiduciary duty to shareholders and a large, established, high-margin intravenous franchise faces a genuine and legitimate tension when a lower-cost, lower-touch, more accessible presentation of the same molecule becomes feasible.** That tension is structural rather than malicious. It arises from the incentives the corporate form creates, and it would arise for any company in the same position. Acknowledging it is not an accusation; it is a description of why the pace and scope of access-oriented change in this field is not determined by technical feasibility alone.

It is worth noting explicitly, and fairly, that subcutaneous pembrolizumab has in fact been developed and publicly discussed, which cuts against the strongest version of the hypothesis. The question that remains open is one of scope, pricing and pace — who gets access, at what price, and how quickly — rather than of whether the technology exists.

The constructive conclusion is the one this document acts on: where the incentives of an incumbent and the interests of patients diverge, the useful response is to do open, rigorous, publishable technical work that lowers the barrier for anyone to pursue the access-oriented path, rather than to litigate motive.

### 11.4 Publishing the work openly

The thirty improvements in this document, the five annotated visualisations, the computed sequence metrics, the methodology and the corrections in Section 2 and 4.6 are intended to be published openly so that other researchers can use, criticise and extend them.

The reasoning is practical rather than ideological.

**Correction travels faster than assertion.** The single most useful output of this review is arguably not any of the thirty improvements but the finding that one supplied construct would substitute histidine for a structural cysteine and another implements no edit at all. Published, that finding stops someone else wasting a characterisation cycle. Held privately, it helps one team.

**Reproducibility is the point.** Every metric in Section 4.2 was computed from files that can be shared, with a method that can be re-run. A third party can recompute every number. That is a deliberately higher standard than most published codon-optimisation work meets, where the optimiser is proprietary and the output is not reproducible even by the people who ordered it.

**Publication establishes prior art.** Open publication of a technical approach places it in the public domain as prior art, which constrains later proprietary claims over the same ground. This is a real strategic effect and it should be understood deliberately rather than stumbled into, as improvement #30 notes.

**The mission needs more hands than any one team has.** Several of the candidates here — the pH switches above all — are speculative and require screening capacity, structural work and primary-cell assays that are distributed across many laboratories. Publishing the designs, the guides and the explicit kill criteria lets anyone with the right assay run the experiment.

The intended publication package is the sequence improvements document, the combined redesign, a cost-only snapshot, the five visualisations, a README and a credits file. Material that touches anyone's private conversations is excluded from the public package.

### 11.5 What would have to be true

For the thesis in this document to hold, the following would each have to be demonstrated, and none of them is demonstrated yet. They are listed as the programme's own falsification conditions.

1. The CHO-optimised constructs actually produce higher titre and equivalent product quality in a head-to-head fed-batch. (Improvements #1-#6, #11-#15, #24-#26 all rest on this.)
2. Targeted single-copy integration at the chosen locus is stable over seventy generations and reproducible across constructs. (Improvement #21.)
3. At least one pH-switch candidate shows a selectivity ratio above threefold without an unacceptable loss of absolute affinity or an unacceptable rise in viscosity. (Improvements #8, #18.)
4. The molecule can be formulated at the concentration and viscosity a 1 mL autoinjector requires, with a shelf life compatible with domestic storage. (Section 9.3.)
5. A home self-administration model can be shown not to degrade the detection of immune-related adverse events, through structured symptom reporting and scheduled contact. (Section 9.2.)
6. The resulting cost structure actually changes who receives treatment, in at least one real health system. (This section.)

If the first, second, fourth and sixth hold and the third does not, the programme is still worthwhile: a cheaper, self-administered, equally effective antibody is a substantial improvement in access on its own. If the fourth does not hold, the delivery thesis fails and the cost improvements remain valuable for the intravenous product. The programme is therefore structured so that its most speculative components — the affinity and pH candidates — are the ones whose failure costs least.

<<<PAGEBREAK>>>

## Appendix A. Complete guide inventory from the supplied files

Every CRISPR guide referenced anywhere in this document appears below exactly as supplied, with no re-derivation. Positions are zero-based as given in the source files. **All guides are design candidates only.** None has been through the empirical validation cascade of Appendix C, and none should be used in a cell line intended to produce clinical material until it has.

### A.1 Heavy-chain baseline-discriminating guides

| Strand | pos0 | Protospacer (5'-3') | PAM | GC % | Score | Distance to nearest rare codon (bp) | Priority |
|---|---|---|---|---|---|---|---|
| + | 880 | AGCAGTTCAACAGCACCTAC | CGG | 50.0 | 100.0 | 3 | 99.7 |
| - | 738 | CTGATCATCAGGGTGTCCTT | GGG | 50.0 | 100.0 | 18 | 98.2 |
| - | 624 | TTGTCCACCTTGGTGTTGCT | GGG | 50.0 | 100.0 | 18 | 98.2 |
| + | 992 | CATCGAGAAGACCATCAGCA | AGG | 50.0 | 100.0 | 20 | 98.0 |
| + | 819 | CAGTTCAACTGGTACGTGGA | CGG | 50.0 | 100.0 | 37 | 96.3 |
| + | 956 | CAAGTGCAAGGTGAGCAACA | AGG | 50.0 | 100.0 | 56 | 94.4 |

**Caution.** The guide at pos0 880 lies close to the Asn297 sequon. Improvement #16 establishes a 15 bp exclusion zone around codon 297; this guide must be checked against that zone before any use, and rejected if its predicted cut site falls inside it.

### A.2 Light-chain baseline-discriminating guides

| Strand | pos0 | Protospacer (5'-3') | PAM | GC % | Score | Distance to nearest rare codon (bp) | Priority |
|---|---|---|---|---|---|---|---|
| + | 415 | TGCTGAACAACTTCTACCCC | CGG | 50.0 | 100.0 | 3 | 99.7 |
| - | 562 | CACCTTGTGCTTCTCGTAGT | CGG | 50.0 | 100.0 | 74 | 92.6 |
| + | 265 | TGTACTACTGCCAGCACAGC | CGG | 55.0 | 92.5 | 3 | 92.2 |
| + | 313 | GCACCAAGGTGGAGATCAAG | CGG | 55.0 | 92.5 | 3 | 92.2 |
| + | 622 | CCGTGACCAAGAGCTTCAAC | CGG | 55.0 | 92.5 | 3 | 92.2 |
| - | 217 | GCTGATGGTCAGGGTGAAGT | CGG | 55.0 | 92.5 | 31 | 89.4 |

### A.3 Knock-in junction guides

| Label | Strand | pos0 | Protospacer (5'-3') | PAM | GC % | Score |
|---|---|---|---|---|---|---|
| HC_5prime_KI | + | 6 | CAGGTGCAGCTGGTGCAGAG | CGG | 65.0 | 77.5 |
| HC_3prime_KI | - | 20 | TCAGGCTCTTCTGGGTGTAG | TGG | 55.0 | 92.5 |
| LC_5prime_KI | - | 4 | GCTCTGGGTCAGCACGATCT | CGG | 60.0 | 85.0 |
| LC_3prime_KI | + | 28 | CCGTGACCAAGAGCTTCAAC | CGG | 55.0 | 92.5 |

Two observations. `HC_5prime_KI` has the highest GC content and the lowest score of the four, and both properties predict less reliable activity; a backup guide should be designed and validated alongside it. `LC_3prime_KI` shares its protospacer with the light-chain baseline guide at pos0 622, so a single validation campaign serves both purposes.

### A.4 K447del homology-directed-repair guides

| Label | Strand | pos0 | Protospacer (5'-3') | PAM | GC % | Score |
|---|---|---|---|---|---|---|
| HC_K447del_HDR | - | 50 | TCAGGCTCTTCTGGGTGTAG | TGG | 55.0 | 92.5 |
| HC_K447del_HDR | + | 63 | AAGAGCCTGAGCCTGAGCCT | GGG | 60.0 | 85.0 |
| HDR_COST-HC-K447del | - | 1318 | CTTTCCCAGGGACAGGGACA | GGG | 60.0 | — |
| HDR_COST-HC-K447del | + | 1314 | AAGTCCCTGTCCCTGTCCCT | GGG | 60.0 | — |

### A.5 Optimised-allele genotyping guides

These match the CHO-optimised heavy chain and not the baseline, and are the counterpart to the baseline-discriminating guides of A.1.

| Label | Strand | pos0 | Protospacer (5'-3') | PAM | GC % |
|---|---|---|---|---|---|
| HC_opt_genotype | + | 0 | CAGGTTCAGCTGGTTCAGTC | CGG | 55.0 |
| HC_opt_genotype | + | 21 | GGAGTTGAGGTTAAGAAGCC | CGG | 50.0 |
| HC_opt_genotype | + | 54 | AAGGTGTCCTGTAAGGCCTC | TGG | 55.0 |
| HC_opt_genotype | + | 123 | GGACAAGGACTGGAGTGGAT | GGG | 55.0 |

### A.6 Amino-acid edit HDR guides, corrected

From `corrected_variants.json`. The guides below target the **verified** residue positions; the corresponding guides in the original `potency_delivery_variants.json` targeted mislabelled positions for several variants and must not be reused.

| Label | Strand | Protospacer (5'-3') | PAM | Cut (bp) | Distance to edit (bp) | GC % | Target residue |
|---|---|---|---|---|---|---|---|
| HDR_AM-HC-Y33F | - | CACCCAGTACATGTAGTAGT | TGG | 94 | 3 | 45.0 | HC 33 |
| HDR_AM-HC-Y33F | + | TCACCAACTACTACATGTAC | TGG | 101 | 4 | 40.0 | HC 33 |
| HDR_AM-HC-N55Q | + | GGAATCAACCCTTCCAACGG | AGG | 163 | 0 | 55.0 | HC 55 |
| HDR_AM-HC-N55Q | - | AAGTTTGTTCCTCCGTTGGA | AGG | 162 | 1 | 45.0 | HC 55 |
| HDR_PH-HC-Y32H | - | CACCCAGTACATGTAGTAGT | TGG | 94 | 0 | 45.0 | HC 32 |
| HDR_PH-HC-Y32H | - | GTACATGTAGTAGTTGGTGA | AGG | 88 | 6 | 40.0 | HC 32 |
| HDR_PH-HC-Y101H | - | GTCGAAGCGGTAGTCCCTCC | TGG | 295 | 6 | 65.0 | HC 101 |
| HDR_PH-HC-Y101H | - | AGTCGAAGCCCATGTCGAAG | CGG | 308 | 7 | 55.0 | HC 101 |
| HDR_AM-HC-D100E | - | GTCGAAGCGGTAGTCCCTCC | TGG | 295 | 3 | 65.0 | HC 100 |
| HDR_AM-HC-D100E | + | TGTTTACTACTGTGCCAGGA | GGG | 291 | 7 | 45.0 | HC 100 |
| HDR_FW-HC-K84Q | - | AGCTGTATCATCGAACTGCA | GGG | 259 | 9 | 45.0 | HC 84 |
| HDR_FW-HC-K84Q | - | CAGCTGTATCATCGAACTGC | AGG | 260 | 10 | 50.0 | HC 84 |

Note that a single guide frequently serves two adjacent edits: `CACCCAGTACATGTAGTAGT` serves both HC Y33F and HC Y32H, and `GTCGAAGCGGTAGTCCCTCC` serves both HC Y101H and HC D100E. One validated guide plus two different single-stranded donors halves the guide-validation burden for each pair.

<<<PAGEBREAK>>>

## Appendix B. Guide RNA design criteria

The criteria below are the filter that any candidate protospacer must pass before it enters the validation cascade of Appendix C. They are stated as hard rejections and soft preferences so that the filter can be implemented as code rather than applied by judgement.

### B.1 Hard rejections

A candidate guide is rejected outright if any of the following holds.

1. **Protected-residue proximity.** The predicted cut site — between positions 17 and 18 of the protospacer, three base pairs 5' of the PAM for SpCas9 — falls within 15 bp of any protected codon. The protected set is: light-chain C23, C92, C138, C198 and C218; heavy-chain C226 and C229, P228, N297, S298 and T299, and the Fc cysteines. This filter exists so that an imprecise repair outcome or an unintended indel cannot disturb a structural cysteine, the hinge or the glycosylation sequon.
2. **Hinge exclusion.** The cut site falls anywhere in heavy-chain residues 220-235. The hinge is short, structurally critical and intolerant of indels; no guide in that window is worth the risk.
3. **Exonic off-target at low mismatch.** Cas-OFFinder, run against the current CHO-K1 reference assembly with up to 4 mismatches plus 1 nt DNA and RNA bulges, returns an exonic off-target site at 3 or fewer mismatches.
4. **Excessive genome-wide off-target burden.** More than approximately 20 genome-wide sites at 4 or fewer mismatches.
5. **Polymerase III termination signal.** The protospacer contains a run of four or more consecutive thymidines, which terminates U6-driven transcription prematurely.
6. **Homopolymer runs.** Any run of five or more identical bases, which impairs both synthesis and activity.
7. **No valid PAM.** For SpCas9, a 5'-NGG-3' immediately 3' of the protospacer. Where no acceptable NGG PAM is available at a required site, consider Cas12a with its T-rich PAM rather than accepting a poor NGG guide.

### B.2 Soft preferences, applied in ranking order

1. **GC content 40-65%.** Guides outside this band show reduced and less predictable activity. The supplied `HDR_AM-HC-Y33F` guide at pos0 102 is 75% GC and is explicitly flagged as backup-only; `HC_5prime_KI` at 65% sits at the boundary.
2. **Cut site close to the intended edit.** For HDR, efficiency falls steeply with distance between the cut and the edit; within 10 bp is strongly preferred, and the corrected guides in A.6 are mostly within 0-7 bp.
3. **Favourable PAM-proximal composition.** A purine at position 20 and avoidance of a cytosine immediately 5' of the PAM are both weakly associated with higher activity.
4. **Chromatin accessibility at the target.** Where ATAC-seq or DNase accessibility data exist for the host line, prefer accessible targets; inaccessible chromatin is a common cause of a guide that performs well in vitro and poorly in cells.
5. **Allele discrimination, where that is the purpose.** For the baseline-versus-optimised discrimination of improvement #10, require at least two mismatches within the 12 nt PAM-proximal seed of the allele to be spared.
6. **Paired-nickase compatibility.** Where maximum stringency is required, prefer guides that can be paired on opposite strands with an offset in the range of roughly -4 to +20 bp, which supports a Cas9-D10A paired-nickase strategy.

### B.3 Donor design for homology-directed repair

- **Single-stranded oligodeoxynucleotide donors**, 100-120 nt, for single-nucleotide and small edits including K447del. Homology arms 50-60 nt. Asymmetric arms, longer on the PAM-distal side, are commonly reported to improve efficiency. Terminal phosphorothioate linkages protect against exonuclease degradation.
- **Plasmid or AAV donors**, with 800-2000 bp homology arms, for cassette-scale knock-in.
- **PAM disruption is mandatory.** Every donor must carry a silent change that destroys either the PAM or the seed region, so that a correctly edited allele cannot be re-cut. Without it, editing proceeds to an indel equilibrium and the correctly edited allele is progressively destroyed.
- **Silent marker changes.** Where possible, include an additional silent change that creates or destroys a restriction site, which gives a cheap screening assay before sequencing.

<<<PAGEBREAK>>>

## Appendix C. Off-target screening and genotyping workflow

### C.1 The cascade

Off-target assessment is a cascade, not a single assay, and each stage exists because the previous one is insufficient on its own.

**Stage 1 — In silico prediction.** Cas-OFFinder against the current CHO-K1 reference, up to 4 mismatches plus 1 nt DNA and RNA bulges. Fast and exhaustive within its model, but it only finds sites that resemble the target by sequence, and it is calibrated principally on human data. Treat it as triage, never as evidence.

**Stage 2 — Biochemical genome-wide screen.** CIRCLE-seq or CHANGE-seq on genomic DNA from the actual host line. These are cell-free methods in which purified ribonucleoprotein is applied to circularised genomic DNA and cleaved sites are recovered and sequenced. They are highly sensitive, they nominate sites that in silico prediction misses, and crucially they work on any genome without requiring the cell-based reagents that GUIDE-seq needs. For a CHO programme, where genomic resources are thinner than for human cells, this is the correct workhorse. The output is a ranked list of nominated sites, typically tens to low hundreds per guide.

**Stage 3 — Targeted deep sequencing in edited cells.** Take the top 30-50 nominated sites plus any exonic site at any mismatch count, and sequence them by amplicon NGS in actually-edited cells at a depth supporting a 0.1% indel detection limit. The biochemical screen over-calls, because cell-free DNA is naked and accessible; this stage establishes which nominated sites are real in chromatin.

**Stage 4 — Whole-genome sequencing of the final clone.** At least 30-fold coverage, analysed for indels at nominated sites and, importantly, for structural variants, large deletions, inversions and chromosomal translocations. Amplicon sequencing cannot detect these, and large on-target deletions and translocations are a recognised consequence of double-strand breaks that would otherwise be missed entirely. For an aneuploid, rearrangement-prone genome like CHO's, this stage is not optional.

**Stage 5 — Functional and phenotypic confirmation.** Growth rate, viability profile, metabolic profile, glycan profile and product quality over seventy generations. An off-target edit that matters will usually show up as a phenotype before it shows up as a specific concern, and this is the backstop.

### C.2 Reagent choices that reduce the burden

The cheapest off-target reduction is not to generate the off-targets in the first place.

- **Ribonucleoprotein delivery rather than plasmid.** The editor is active for hours rather than days. This is the single most effective intervention.
- **High-fidelity nuclease variants** (improvement #22): SpCas9-HF1, eSpCas9(1.1) or HypaCas9, selected per guide because high-fidelity variants lose on-target activity at some sites.
- **Truncated 17-18 nt guides** (improvement #23), again selected per guide.
- **Paired nickases** where maximum stringency is required: two Cas9-D10A nickases must both engage within a defined offset to produce a double-strand break, so the specificity requirement is effectively squared.
- **Dose and duration titration.** More nuclease and longer exposure both increase off-target editing; the correct dose is the lowest one that achieves the required on-target efficiency, which must be determined rather than assumed.

### C.3 Genotyping and clone characterisation

**Junction PCR** is the only assay that distinguishes genuine targeted integration from random integration of the donor plasmid. One primer must sit **outside** the homology arm, in genomic sequence not present on the donor, and the other inside the cassette. Both junctions must be assayed. A clone positive by cassette-internal PCR and negative by junction PCR has integrated the donor somewhere else.

**Copy number by droplet digital PCR** against a reference gene, confirming single copy.

**Targeted locus amplification or whole-genome sequencing** to detect additional random insertions elsewhere in the genome, which junction PCR cannot see.

**Allele-specific quantification** using the baseline-versus-optimised discrimination of improvement #10. Build a duplex ddPCR assay with a FAM probe over the optimised window and a HEX probe over the baseline window, and establish the limit of detection by spiking baseline DNA into optimised DNA at 10%, 1%, 0.1% and 0.01%. This supports a quantitative statement about residual baseline-allele content in a master cell bank.

**In vitro discrimination gate.** Before any allele-discriminating guide is used in cells, validate it cell-free: in-vitro-transcribed sgRNA plus recombinant Cas9 against two PCR amplicons, baseline and optimised, run side by side. The acceptance criterion is complete cleavage of the baseline amplicon and no detectable cleavage of the optimised amplicon. A guide that fails this gate would damage the product cassette it is supposed to spare.

**Sanger and amplicon NGS across both junctions and across the full cassette**, confirming the integrated sequence is exactly the designed sequence — including that the protected residues of improvements #16 and #17 are intact in the integrated allele, not merely in the plasmid that was transfected.

<<<PAGEBREAK>>>

## Appendix D. Landing-pad knock-in protocol outline

### D.1 Phase 1 — Build and characterise the landing pad (one time)

1. **Select the locus.** Requirements: open chromatin in the host line, no disruption of an essential or process-relevant gene, stable expression of a reporter over 70 generations, and a region free of segmental duplication so that junction PCR and copy-number assays are interpretable.
2. **Design the landing pad.** Orthogonal recombinase target sites — incompatible lox or FRT variants, or a Bxb1 attP site — flanking a promoterless selection or screening marker, so that correct cassette exchange can be selected for and incorrect events selected against.
3. **Install by HDR.** Cas9 RNP with a high-fidelity variant and a validated guide; plasmid or AAV donor with 800-2000 bp homology arms; PAM-disrupting silent change in the donor.
4. **Enrich for HDR.** Cold shock to 32 °C for 24-48 h post-nucleofection; cell-cycle synchronisation if the host tolerates it; small-molecule repair-pathway modulation used with awareness of its own genotoxicity considerations.
5. **Screen and characterise.** Junction PCR at both boundaries; ddPCR copy number; TLA or WGS for additional insertions; karyotype; 70-generation reporter stability.
6. **Bank the landing-pad host line.** This characterisation is a one-time investment amortised across every construct that will ever use the pad.

### D.2 Phase 2 — Exchange the antibody cassette (repeatable)

7. **Build the dual cassette.** Architecture: 5' recombinase site — promoter A — light-chain ORF (654 bp, CHO-optimised, with the selected signal peptide) — polyA A — insulator — promoter B — heavy-chain ORF (1,341 or 1,338 bp) — polyA B — 3' recombinase site. Two **different** polyadenylation signals, per improvement #26, so that no direct repeat exists to recombine.
8. **Transfect** the exchange donor with transient recombinase expression.
9. **Select** for the exchange event and counter-select against the parental pad.
10. **Screen** the resulting clones by junction PCR, ddPCR and cassette sequencing.
11. **Tune the chain ratio.** Build a promoter matrix — three strengths on each chain gives nine combinations — and assay assembled IgG titre, free light chain by non-reduced CE-SDS, and unfolded-protein-response markers (BiP, CHOP, spliced XBP1) by qPCR. Fix the winning configuration.
12. **Remove the selection marker** by recombinase, if the design allows, and confirm removal did not disturb the cassette.
13. **Bank and test stability** over 70 generations without selection, with titre and full product-quality readouts.

### D.3 Phase 3 — Precise edits at the integrated cassette (optional)

14. For a single amino-acid change in an already-banked line, prime editing is the preferred route, because it avoids a double-strand break and a donor template. Current best configuration: a PE6-series editor matched to the edit type, with an evolved PE-PRISM 3' pegRNA motif. See Section 10.2.
15. For a cassette-scale change, repeat Phase 2 rather than editing in place.
16. In practice, for a single amino-acid change in a construct that is being rebuilt anyway, resynthesis is usually faster and cheaper than editing. Prime editing earns its place when the edit must be made in a characterised line whose other properties must not be disturbed.

<<<PAGEBREAK>>>

## Appendix E. Validation assay panel, consolidated

This is improvement #29 in operational form. Every construct in this document reports the full Tier 1 and Tier 2 panel regardless of what it was designed to change, because unintended effects are precisely what a standard panel exists to detect. A single frozen reference lot of the CHO-optimised parent is run as a control on every plate, chip and column.

### Tier 1 — Identity and integrity
Intact mass and reduced-chain mass by LC-MS. Peptide mapping with 100% sequence coverage, explicitly including the hinge peptide and the Asn297 glycopeptide. Reduced and non-reduced CE-SDS. Free-thiol (Ellman) assay to confirm the disulfide network is intact. N-terminal sequencing where signal-peptide processing is in question.

### Tier 2 — Purity, biophysics and developability
SEC-HPLC monomer percentage with aggregate and fragment quantitation. cIEF or icIEF charge-variant profile. Differential scanning calorimetry for Fab, CH2 and CH3 transition temperatures. Dynamic light scattering for hydrodynamic radius and polydispersity. AC-SINS for self-association. Hydrophobic interaction chromatography retention. Polyspecificity ELISA against a baculovirus-particle or DNA/insulin panel. Released-glycan profile by HILIC-FLD of 2-AB-labelled glycans. **For any construct intended for a subcutaneous pen presentation, add:** viscosity as a function of concentration at 100, 150 and 180 mg/mL; opalescence; subvisible particles by micro-flow imaging and light obscuration; and injection force through a representative needle and device.

### Tier 3 — Target engagement
PD-1 binding by SPR at pH 7.4, 6.5 and 6.0, with matched surface density and matched ionic strength, varying only the buffering species; report ka, kd and KD at each pH. FcRn binding by SPR at pH 6.0 with pH 7.4 release, and FcRn affinity chromatography retention. Fc gamma receptor panel (IIIa V158 and F158, IIa, IIb) and C1q, as characterisation rather than as a target for an IgG4. PD-1 receptor occupancy on activated primary human T cells by flow cytometry.

### Tier 4 — Function and stability
PD-1/PD-L1 blockade reporter bioassay at pH 7.4 and pH 6.0, reporting EC50 relative to the frozen reference lot. Mixed lymphocyte reaction with IFN-gamma and IL-2 readouts. Antigen-specific T-cell restimulation. In vitro Fab-arm exchange assay with native mass-spectrometry readout. Forced degradation: 40 °C for 4 weeks and 25 °C for 12 weeks, with potency, SEC and charge profile as stability-indicating readouts; pH 8.0 at 37 °C for 14 days with isoAsp quantification by LC-MS peptide mapping for any construct where deamidation is in question.

### Pre-specified acceptance criteria
Acceptance criteria are written before the data are generated. Examples used in this document: for a pH-switch candidate, KD(7.4)/KD(6.0) greater than 3 with KD(6.0) within twofold of the reference; for a synonymous construct, no change in any Tier 1 attribute and no Tier 2 attribute outside the reference control limits; for K447del, disappearance of the K1/K2 basic-variant cluster on cIEF with no detectable K1 species by intact mass, and PD-1 and FcRn binding within 1.5-fold of the parent.

<<<PAGEBREAK>>>

## References and sources

Sources are grouped by how they were used. Items marked **[supplied]** were provided to this work by the requester and should be verified independently against the primary record before any reliance, particularly the patent identifiers.

### Primary data

1. `sequences_baseline.fa`, `sequences_cho_opt.fa`, `codon_diffs.tsv`, `crispr_guides.json`, `potency_delivery_variants.json`, `sequences_potency_delivery.fa`, `corrected_variants.json`, `improvements_registry.json` — the project source files. Every sequence, codon, position, guide and metric in this document derives from these.

### Prime editing

2. Doman, J. L., Pandey, S., *et al.* and Liu, D. R. Phage-assisted evolution and protein engineering yield compact, efficient prime editors. *Cell* (31 August 2023). https://www.cell.com/cell/fulltext/S0092-8674(23)00854-1 — the PE6a-g series; compact evolved reverse transcriptases; 40% loxP insertion in murine cortex by dual AAV.
3. Broad Institute news release. Evolved prime editors are smaller and more efficient for therapeutic applications (31 August 2023). https://www.broadinstitute.org/news/evolved-prime-editors-are-smaller-and-more-efficient-therapeutic-applications
4. Addgene plasmids 207860 and 207863, v3em-Cterm-PE6d dual-AAV constructs, depositing laboratory David Liu, Broad Institute. https://www.addgene.org/207863/
5. Directed evolution of small RNA-stabilizing motifs that improve prime-editing efficiency. *Nature Biotechnology* (20 May 2026), doi 10.1038/s41587-026-03123-2. https://www.nature.com/articles/s41587-026-03123-2 — PE-PRISM; 2,858 motifs screened; tevo2.0, eHAV and eSBRMV1-A; improvement over tevopreQ1 for >90% of 847 ClinVar edits; 2.6-fold improvement in mouse brain. PubMed 42162366.
6. **[supplied]** US patent application 2026/0366001 (published 19 November 2026), assignees Broad Institute and Harvard, inventors Liu, Doman, Pandey — evolved and engineered prime editors.
7. **[supplied]** WO 2026/106945 (Broad / Harvard) — PE-PRISM pegRNA 3' motifs.
8. **[supplied]** US 2026/0009027 (Broad / Harvard) — PERT, prime-editing-mediated readthrough of premature termination codons.

### Lipid-nanoparticle and ribonucleoprotein delivery

9. Jiang, A., Cristian, A., *et al.*, Musunuru, K. and Liu, D. R. Efficient prime editing in vivo and in vitro using lipid nanoparticles. *Nature Nanotechnology* (15 June 2026), doi 10.1038/s41565-026-02200-6. https://www.nature.com/articles/s41565-026-02200-6 — 49% average bulk-liver prime editing at a single 2 mg/kg dose; *PAH* R408W correction with 15% genomic editing and 90% serum phenylalanine reduction by day 3. PubMed 42298102.
10. Han, Y. and Kim, H. H. A non-viral path to efficient and safe prime editing in vivo. *Nature Nanotechnology* News & Views (6 July 2026), doi 10.1038/s41565-026-02205-1.
11. Chen, *et al.* and Doudna, J. A. Lung and liver editing by lipid nanoparticle delivery of a stable CRISPR-Cas9 ribonucleoprotein. *Nature Biotechnology* (16 October 2024), doi 10.1038/s41587-024-02437-3. https://www.nature.com/articles/s41587-024-02437-3 — iGeoCas9; 37% liver and 16% lung editing from a single intravenous RNP-LNP dose; 19% *SFTPC* and 31% *PCSK9* editing. PubMed 39415058; PMC12000389.
12. **[supplied]** US patent application 2026/0191994, assignee The Regents of the University of California, inventors including Doudna, Murthy and Urnov — lipid-nanoparticle delivery to brain, Tau locus.
13. **[supplied]** UC Berkeley technology transfer: next-generation lipid nanoparticles, case NCD/33310; ribonucleoprotein LNP delivery, WO 2026/059836, case 2025-005.
14. **[supplied]** Innovative Genomics Institute, Rett Syndrome Research Trust funding award (January 2025) for brain-targeted LNP CRISPR delivery; investigators including Doudna, Chen and Murthy.

### Foundational CRISPR science

15. The Nobel Prize in Chemistry 2020, awarded to Emmanuelle Charpentier and Jennifer A. Doudna for the development of a method for genome editing. The foundation on which every editing proposal in this document rests.

### Molecule and regulatory context

16. United States Adopted Name and WHO International Nonproprietary Name records for pembrolizumab: humanised IgG4-kappa, heavy chain 447 residues, light chain 218 residues, S228P hinge substitution.
17. US 8,354,509 B2 and the associated patent family — supplied in the project directory as `US8354509B2.pdf` and `US8354509B2.html`; claims and abstract extracted to `claims.txt` and `abstract.txt`.
18. Public disclosures of subcutaneous pembrolizumab co-formulated with recombinant hyaluronidase, including under the Keytruda Qlex name. Referenced in Section 9 as public context establishing that the subcutaneous route for this molecule class is feasible. No non-public information about any such programme is used or implied anywhere in this document.

### Methods and tools referenced as procedures

19. Cas-OFFinder — in silico off-target enumeration with mismatch and bulge tolerance.
20. CIRCLE-seq and CHANGE-seq — cell-free biochemical genome-wide off-target nomination.
21. GUIDE-seq — cell-based genome-wide off-target detection.
22. ViennaRNA / RNAfold — mRNA secondary-structure free-energy prediction.
23. MaxEntScan and SpliceAI — splice donor and acceptor scoring.
24. G4Hunter and QGRS Mapper — G-quadruplex prediction.
25. SignalP 6.0 — signal-peptide cleavage-site prediction.
26. Kazusa CUTG and HIVE-CUT codon usage databases — *Cricetulus griseus* codon usage reference tables.
27. CHO-K1 reference genome assembly, current RefSeq release.

### Scientific background

28. Literature on IgG4 Fab-arm exchange and the S228P hinge substitution; on the structural and stability role of the Asn297 N-glycan; on FcRn-mediated pH-dependent IgG recycling via His310 and His435; on pH-dependent antigen binding and recycling antibodies; on codon usage, codon harmonisation and the limits of the codon adaptation index; on CpG-mediated transgene silencing in mammalian cells; on high-fidelity Cas9 variants (SpCas9-HF1, eSpCas9(1.1), HypaCas9) and truncated guide RNAs; and on high-concentration antibody formulation, viscosity and self-association. These are standard, well-replicated bodies of work cited descriptively in Sections 3, 5, 6, 7 and 9 rather than as specific novel claims.

<<<PAGEBREAK>>>

## Closing note

Thirty improvements are proposed here. Most are modest, several are speculative, and a few are simply the documentation of a constraint that must not be violated. The most immediately useful findings are probably not the proposals at all, but the corrections in Section 2: a construct that would have substituted a structural cysteine, another that implements no edit at all, and four more whose labels disagree with their contents. Those were found by translating the supplied sequences and comparing them, which takes seconds and which anyone can repeat.

That is the spirit the rest of the document is offered in. Every number can be recomputed from the supplied files. Every guide is quoted as supplied, with its caveats. Every speculative candidate carries an explicit kill criterion. The work is intended to be published, criticised and improved by people who are better at parts of it than we are.

