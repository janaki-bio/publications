# publications
This repository lists my peer-reviewed publications, reports and software in computational biology and bioinformatics.

## Peer-reviewed publications

### 2025

**Behrens T, Balasubramanian J, Ivask M, Nõmm M, Kavak A, Secher JB, Kadarmideen HN, Rabaglino MB.**
In vitro processes alter the embryonic disc epigenome and transcriptome in the pre-implantation elongated bovine embryo.
*Biology of Reproduction*, 2025;115(2):348–360.
🔗 [doi: 10.1093/biolre/ioaf095](https://doi.org/10.1093/biolre/ioaf095) | PMID: 40511846

---

### 2021

**Niranjan V, Rao A, Janaki B, Uttarkar A, Setlur AS, Chandrashekar K, Udayakumar M.**
Molecular Docking and Interaction Studies of Identified Abscisic Acid Receptors in Oryza sativa: An In-Silico Perspective on Comprehending Stress Tolerance Mechanisms.
*Current Genomics*, 2021 Dec 31;22(8):607–619.
🔗 [doi: 10.2174/1389202923666211222161006](https://doi.org/10.2174/1389202923666211222161006) | PMID: 35386188 | PMCID: PMC8922326

---

## Reports and software 

### 2026

**Balasubramanian, J.** (2026).
Does ambient-RNA correction protect group comparisons in single-cell data? A ground-truth benchmark (Version 1.0.0) [Computer software].
*Zenodo*.
🔗 [doi: 10.5281/zenodo.24650593](https://doi.org/10.5281/zenodo.24650593) | [GitHub](https://github.com/janaki-bio/ambient-rna-contamination-benchmark)

Ground-truth benchmark of 7 ambient-RNA correction and filtering configurations of 4 tools (SoupX, DecontX, FastCAR, DropletUtils) for group comparisons in single-cell RNA-seq. It is built in R/Bioconductor and Docker on 11 mouse embryo samples with 540 planted differences per split. When contamination matched the tools' reference profile, four of five correction configurations cut false differential-expression calls in contamination-prone genes from 43–364 to fewer than 5 on average. When it differed most, they removed only 11–22%. A diagnostic to flag mismatched samples reached 66% sensitivity against a 70% target set in advance, and is reported as a negative result.

**Balasubramanian, J.** (2026).
IVP vs IVV day-15 bovine conceptuses: embryonic disc and extra-embryonic membrane RNA-seq analysis (Version 1.0.0) [Computer software].
*Zenodo*.
🔗 [doi: 10.5281/zenodo.24579460](https://doi.org/10.5281/zenodo.24579460) | [GitHub](https://github.com/janaki-bio/ivp-conceptus-rnaseq)

Reproducible R/Bioconductor pipeline and report for an exploratory comparison of embryonic disc and extra-embryonic membrane transcriptomes of same-length IVP and IVV day-15 bovine conceptuses, with paired tissue models, gene-set enrichment and leave-one-embryo-out sensitivity analyses. Uses samples from Behrens et al. (2025).

**Balasubramanian, J.** (2026).
What do mRNA-based predictions of microRNA expression measure? An attribution analysis of 337 miRNA precursors in TCGA breast tumours (Version 1.0) [Report and code].
*Zenodo*.
🔗 [doi: 10.5281/zenodo.24032845](https://doi.org/10.5281/zenodo.24032845) | [GitHub](https://github.com/janaki-bio/mirna_mrna_research)

Shows that mRNA-based miRNA predictions in TCGA breast tumours are inflated by shared sequencing batches, and that host-gene, locus and tumour-state models reproduce most of the remaining accuracy.

---

## 🗂️ Biocuration Work

### CovidKosha Database — Biocurator
**BdataA / IBAB, Bengaluru | Oct 2020 – Mar 2021**

Curated 60+ research papers on SARS-CoV-2 for [CovidKosha](https://covidkosha.org), a COVID-19 knowledge database developed by IBAB and Bangalore Bioinnovation Centre.

- Categories covered: pathophysiology, immunology, molecular interactions, and drug studies
- Recognised as a top-performing voluntary curator by Dr. Kshitish K Acharya (Founder, BdataA)
- 🔗 [Contributor profile](https://covidkosha.org/team_profile.pl)

---

*Last updated: November 2026*
