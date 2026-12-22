---
layout: default
title: Projects
permalink: /projects/
---

# Projects

Selected research, computational biology, and biotechnology engineering work from McMaster University.

## Investigating Thermodynamic Properties of DNA Denaturation and Renaturation
*Flagship · Capstone (BIOTECH 4TR3) · 2025*

Evaluated RT-PCR and DSC melting workflows against nearest-neighbor predictions for db22 oligonucleotides and mismatches, pairing Python curve-fitting/QC scripts (derivative, Boltzmann, and α-curve normalization) with buffer and dye troubleshooting. Identified a systematic positive Tm offset (~60.1 °C observed vs. 50.8 °C theoretical for 4 µM duplex) and isolated cacodylic acid buffer-related thermal artifacts in DSC.

<ul class="tag-list"><li>RT-PCR</li><li>DSC</li><li>Python</li><li>Thermodynamics</li></ul>

## KRAS-Dependent Transcriptome in KRAS-Mutant PDAC
*Computational Bio · Transcriptomics*

Processed RNA-seq reads (FastQC, HISAT2, featureCounts on hg38) and ran DESeq2 differential expression (1,333 upregulated, 793 downregulated genes at FDR < 0.05), fgsea Hallmark enrichment, and GSVA scoring across 147 TCGA-PAAD primary samples. The top-200 KRAS-UP signature stratified survival and reached a 3-year ROC AUC of 0.77 vs. 0.70 for Hallmark KRAS-UP.

<ul class="tag-list"><li>RNA-seq</li><li>R / DESeq2</li><li>GSEA &amp; GSVA</li><li>Survival Analysis</li></ul>

## GAPDH Gene Isolation & Cloning Workflow (Basil / pJET1.2)
*Molecular Bio · Dec 2023*

End-to-end wet-lab pipeline covering genomic DNA extraction, nested PCR, spin-column purification, pJET1.2 ligation, *E. coli* transformation, and miniprep gel verification. Diagnosed co-amplified/double bands and single-band miniprep results (2,000–3,000 bp) as incomplete insert resolution requiring follow-up sequencing.

<ul class="tag-list"><li>Nested PCR</li><li>Cloning</li><li>Gel Electrophoresis</li><li>Transformation</li></ul>

## 2D Lung Infection Zone Classifier
*Computational · Sep 2024*

Built a Python and Matplotlib utility to map 2D coordinates onto four diagonal lung zones with boundary checks and out-of-range error handling.

<ul class="tag-list"><li>Python</li><li>Matplotlib</li><li>Modeling</li></ul>

---

## Coursework & Simulation Highlights

* **Pharmacokinetics & Pharmacodynamics (BIOTECH 3PM3):** Simulated single- and multi-dose IV bolus, intermittent infusion, oral, and flip-flop regimens, plus experimentally estimated sodium salicylate partition behavior (Ko/w = 21.14, pKa ≈ 4.22).
* **Bioprocess Control & Tuning (BIOTECH 3BC3 / 3B03):** Configured PID loops and open-loop/closed-loop simulations in UniSim Design (Kc = 3.00, Ti = 3.00) and MATLAB/Simulink.

[Back home](/)
