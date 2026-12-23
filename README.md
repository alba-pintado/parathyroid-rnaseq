# parathyroid-rnaseq

<p align="center"><img src="docs/banner.png" alt="Project banner" width="100%"></p>

<p align="center"><img src="docs/workflow.svg" alt="Workflow overview" width="100%"></p>

[![Render & deploy](https://github.com/alba-pintado/parathyroid-rnaseq/actions/workflows/site.yml/badge.svg)](https://github.com/alba-pintado/parathyroid-rnaseq/actions/workflows/site.yml)
![R](https://img.shields.io/badge/R-4.3-EC6C97)
![Bioconductor](https://img.shields.io/badge/Bioconductor-DESeq2%20·%20fgsea-7A2048)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

> **MSc Bioinformatics · 4.1 Transcriptomics** — Differential expression and gene set enrichment analysis of **real RNA-seq data** from parathyroid tumour cultures treated with oestrogen-receptor drugs (DPN, OHT), reproducing and extending the course's final assignment.

### **[Read the report → alba-pintado.github.io/parathyroid-rnaseq](https://alba-pintado.github.io/parathyroid-rnaseq/)**

## The question
Primary cultures of parathyroid tumours from 4 patients were treated with **DPN** (diarylpropionitrile, an oestrogen-receptor agonist) or **OHT** (4-hydroxytamoxifen, a competitive antagonist) for **24 h or 48 h** (Haglund *et al.*, 2012).
The collaborator saw clear expression changes after 48 h. **Does DPN already act after 24 h?**

## What the report does
1. **Loads the public counts** from the Bioconductor package [`parathyroidSE`](https://bioconductor.org/packages/parathyroidSE/) and sums technical replicates (`collapseReplicates`).
2. **Quality control:** VST, interactive PCA and a sample-distance heatmap. Samples cluster by **patient**, so patient is modelled as a block (`~ patient + treatment`).
3. **DESeq2** for each drug vs control at 24 h and 48 h, with the Wald test, BH-FDR and **apeglm**-shrunken fold changes. Includes volcano plots, a heatmap of the top genes and downloadable result tables.
4. **GSEA (fgsea)** answering the assignment question: the top-200 up and down genes of DPN at 48 h become two signatures (`DPN_perturbed` / `DPN_unperturbed`), which are tested on the full 24 h ranking. MSigDB **Hallmark** pathways are compared at 24 h vs 48 h.

The report has the same *lab-notebook* look as [biostats-in-R](https://alba-pintado.github.io/biostats-in-R/): pen notes, sticky-note fun facts, a "guess first" quiz and interactive plots.

## Reproduce
```bash
git clone https://github.com/alba-pintado/parathyroid-rnaseq && cd parathyroid-rnaseq
mamba env create -f environment.yml && conda activate parathyroid-rnaseq
Rscript -e 'rmarkdown::render_site("report")'     # → site/index.html
```
Every push re-renders the report with GitHub Actions and publishes it to GitHub Pages.

## Upstream processing (course practical)
The counts in `parathyroidSE` were produced by the original authors. In the course practical, the same samples (SRR479052, SRR479054; chromosome 21) were processed with:
`FastQC/MultiQC` → `FastQ Screen` → `HISAT2` (`--rna-strandness RF`) → `samtools` → `HTSeq-count` (`-s reverse -m union`).
A fully automated version of this upstream workflow is planned as a separate Snakemake repository.

## References
- Haglund F *et al.* (2012). Evidence of a functional estrogen receptor in parathyroid adenomas. *J Clin Endocrinol Metab* 97:4631.
- Love MI, Huber W, Anders S (2014). DESeq2. *Genome Biol* 15:550.
- Zhu A, Ibrahim JG, Love MI (2019). apeglm. *Bioinformatics* 35:2084.
- Korotkevich G *et al.* (2021). Fast gene set enrichment analysis (fgsea). *bioRxiv* 060012.
- Subramanian A *et al.* (2005). Gene set enrichment analysis. *PNAS* 102:15545.
- Course material: Transcriptomics, MSc in Bioinformatics and Data Science in Precision Medicine (ISCIII), CNIO Bioinformatics Unit.

## Author
**Alba Pintado Rodrigo** · Biologist (UAM) · MSc in Bioinformatics and Data Science in Precision Medicine (ISCIII)
