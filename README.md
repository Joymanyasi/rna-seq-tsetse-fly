# RNA-Seq Analysis of Chemosensory Gene Expression in *Glossina morsitans morsitans*

This repository documents the end-to-end RNA-Seq workflow used in the 
following peer-reviewed publication:

> Kabaka JM, Wachira BM, Mang'era CM et al. (2020). Expansions of 
> chemosensory gene orthologs among selected tsetse fly species and their 
> expressions in *Glossina morsitans morsitans* tsetse fly. 
> *PLOS Neglected Tropical Diseases*, 14(6): e0008341.  
> DOI: [10.1371/journal.pntd.0008341](https://doi.org/10.1371/journal.pntd.0008341)

---

## Project Overview

Tsetse flies (*Glossina* spp.) are vectors of Human African Trypanosomiasis 
(sleeping sickness) and Animal African Trypanosomiasis (nagana). This study 
used RNA-Seq to profile differential expression of chemosensory gene orthologs 
in male *G. m. morsitans* antennae and head tissues, with the goal of 
identifying molecular targets for species-specific tsetse fly attractants 
and repellents.

---

## Data Availability

Raw RNA-Seq data are publicly available on NCBI Sequence Read Archive (SRA):

| Library | Tissue | Accession |
|---|---|---|
| Antennae transcriptomes | Male *G. m. morsitans* antennae | [PRJNA343267](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA343267) |
| Head transcriptomes | Male *G. m. morsitans* head | [PRJNA343269](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA343269) |

- Platform: Illumina HiSeq 2500
- Read type: 75 bp single-end
- Replicates: 2 independent biological replicates per tissue (50 flies each)
- Sequencing centre: Yale University Center of Genome Analysis (YCGA)

---

## Biological Sample Preparation

### Fly rearing and priming
- Colony-reared teneral male *G. m. morsitans* (1–3 days old) were fed 
  defibrinated bovine blood as their initial post-eclosion blood meal
- Flies were starved for 72 hours post-feeding to prime host-seeking 
  chemosensory responses
- Antennae were dissected at 09:30 hrs (peak biting activity) and 
  snap-frozen in liquid nitrogen

### Tissue dissection
- Antennae were hand-dissected from the head into 1.5 ml microtubes 
  kept cold in liquid nitrogen
- Head tissues were similarly collected from 40-day-old males (72 hrs starved)

---

## Wet Lab Workflow
Tissue collection (antennae / head)
│
▼
Total RNA extraction — TRIzol reagent (Invitrogen)
Mechanical crushing with RNase-free plastic pestles
│
▼
gDNA removal — TURBO DNase (Ambion Life Technologies)
Confirmed by PCR using tsetse-specific beta-tubulin primers
│
▼
RNA quality assessment — Agilent Bioanalyzer 2100
RIN scores verified to meet sequencing-grade thresholds
│
▼
RNA quantification — Qubit fluorometry
│
▼
cDNA library preparation — TruSeq RNA Sample Prep Kit (Illumina)
Strand-specific libraries
│
▼
Sequencing — Illumina HiSeq 2500
75 bp single-end reads

---

## Bioinformatics Pipeline

### Step 1 — Raw read quality control
**Tool:** FastQC (Babraham Bioinformatics)  
- Assessed per-base sequence quality, GC content, adapter contamination, 
  and duplication levels across all libraries

### Step 2 — Read trimming and filtering
**Tool:** CLC Genomics Workbench v10  
Settings applied:
- Removal of low-quality sequences (limit = 0.05)
- Removal of ambiguous nucleotides (maximum 2 allowed)
- Terminal nucleotide trimming (10 nt from 5' end, 1 nt from 3' end)
- Length filter: minimum 15 nt, maximum 1000 nt

### Step 3 — Reference alignment
**Tool:** CLC Genomics Workbench v10  
**Reference:** *G. m. morsitans* gene-set v1.9 from 
[VectorBase](https://vectorbase.org)  
Mapping settings:
- Mismatch cost: 2
- Insertion/deletion cost: 3
- Length fraction: 0.8
- Similarity fraction: 0.8
- Maximum hits per read: 10
- Strand specificity: both strands

### Step 4 — Expression quantification
**Tool:** CLC Genomics Workbench v10  
- Reads per kilobase per million mapped reads (**RPKM**)
- Counts per million (**CPM**)

### Step 5 — Differential expression analysis
**Tool:** edgeR (R/Bioconductor)  
Thresholds applied:
- Fold change ≥ 2
- FDR-corrected p-value < 0.05
- Minimum CPM ≥ 1 (to filter lowly expressed genes)
- Chemosensory biological significance threshold: fold change ≥ 1.25

### Step 6 — Functional annotation
**Tool:** BLAST (blastp)  
- *G. m. morsitans* protein sequences queried against *D. melanogaster* 
  sequences
- Significance threshold: e-value < 0.001

### Step 7 — Gene set enrichment analysis
**Tool:** WebGestalt (GSEA approach)  
- *D. melanogaster* homologs used as proxy (tsetse fly not in WebGestalt DB)
- GO terms, KEGG, PANTHER, Reactome, and BioGRID network analysis

---

## Key Results Summary

- RNA-Seq yielded **17.9–23.3 million reads** per library
- **51–69.6%** of reads mapped to the *G. m. morsitans* gene-set
- **88.4%** unique mappings achieved
- **2,179 transcripts** higher in head; **2,158 transcripts** higher in antennae
- Most abundantly expressed chemosensory transcripts in antennae: 
  *Orco, Or56a, Obp19a, Lush, Ir8a, Ir25a, Gr21a, Gr63a*
- Antennae enriched for: olfaction, cilium mechanoreception, neuronal growth
- Head enriched for: vision, muscle activity, neuropeptide regulation

---

## Tools and Software Summary

| Step | Tool | Version |
|---|---|---|
| Quality control | FastQC | Babraham Bioinformatics |
| Trimming & alignment | CLC Genomics Workbench | v10 |
| Expression quantification | CLC Genomics Workbench | v10 |
| Differential expression | edgeR | R/Bioconductor |
| Homology search | BLAST (blastp) | NCBI |
| Gene set enrichment | WebGestalt | GSEA |
| Statistical analysis | R | Base + FactoMineR, Factoextra |

---

## Repository Structure
rna-seq-tsetse-fly/
├── README.md          # This file — full workflow documentation
├── methods/
│   └── pipeline-notes.md    # Additional protocol details
└── results/
└── summary-stats.md     # Mapping and expression statistics

---

## Author

**Joy Manyasi Kabaka**  
MSc Biotechnology, Kenyatta University  
BSc Biochemistry & Molecular Biology, JKUAT  
📧 jmanyasa@gmail.com  
🔗 [PLOS NTDs Publication](https://doi.org/10.1371/journal.pntd.0008341) |
[NCBI SRA PRJNA343267](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA343267)

---

## Citation

If you use this workflow or find it useful, please cite the original publication:

Kabaka JM, Wachira BM, Mang'era CM, Rono MK, Hassanali A, Okoth SO, 
Oduol VO, Macharia RW, Murilla GA, Mireji PO (2020). Expansions of 
chemosensory gene orthologs among selected tsetse fly species and their 
expressions in *Glossina morsitans morsitans* tsetse fly. 
*PLoS Negl Trop Dis* 14(6): e0008341. 
https://doi.org/10.1371/journal.pntd.0008341
