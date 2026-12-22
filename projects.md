---
layout: default
title: Projects
permalink: /projects/
---

# Projects

Selected research, computational biology, and biotechnology engineering work from McMaster University[cite: 2, 3, 4, 40, 44, 59, 62].

<div class="projects-grid">

  <article class="project-card">
    <div class="project-meta">
      <span class="badge">Flagship</span>
      <span class="timeframe">Capstone · 2025</span>
    </div>
    <h2>Investigating Thermodynamic Properties of DNA Denaturation and Renaturation</h2>
    <p>
      Evaluated RT-PCR and DSC melting workflows against nearest-neighbor predictions for db22
      oligonucleotides and mismatches, pairing Python curve-fitting/QC scripts with buffer and
      dye troubleshooting[cite: 3].
    </p>
    <ul class="tags">
      <li>RT-PCR</li>
      <li>DSC</li>
      <li>Python</li>
      <li>Thermodynamics</li>
    </ul>
    <a href="#dna-thermodynamics">Read case study →</a>
  </article>

  <article class="project-card">
    <div class="project-meta">
      <span class="badge">Computational Bio</span>
      <span class="timeframe">Transcriptomics</span>
    </div>
    <h2>KRAS-Dependent Transcriptome in KRAS-Mutant PDAC</h2>
    <p>
      Analyzed acute KRAS-knockdown RNA-seq data in R (DESeq2, fgsea, GSVA) and validated a
      200-gene KRAS-UP signature in TCGA-PAAD survival and ROC models[cite: 2].
    </p>
    <ul class="tags">
      <li>RNA-seq</li>
      <li>R / DESeq2</li>
      <li>GSEA &amp; GSVA</li>
      <li>Survival Analysis</li>
    </ul>
    <a href="#kras-pdac-transcriptome">Read case study →</a>
  </article>

  <article class="project-card">
    <div class="project-meta">
      <span class="badge">Molecular Bio</span>
      <span class="timeframe">Dec 2023</span>
    </div>
    <h2>GAPDH Gene Isolation &amp; Cloning Workflow (Basil / pJET1.2)</h2>
    <p>
      End-to-end wet-lab pipeline covering genomic DNA extraction, nested PCR, column
      purification, pJET1.2 ligation, <em>E. coli</em> transformation, and miniprep verification[cite: 44, 45, 48].
    </p>
    <ul class="tags">
      <li>Nested PCR</li>
      <li>Cloning</li>
      <li>Gel Electrophoresis</li>
      <li>Transformation</li>
    </ul>
    <a href="#gapdh-cloning">Read case study →</a>
  </article>

  <article class="project-card">
    <div class="project-meta">
      <span class="badge">Computational</span>
      <span class="timeframe">Sep 2024</span>
    </div>
    <h2>2D Lung Infection Zone Classifier</h2>
    <p>
      Built a Python and Matplotlib utility to map 2D coordinates onto four lung zones with
      boundary checks and out-of-range error handling[cite: 40, 41, 42, 43].
    </p>
    <ul class="tags">
      <li>Python</li>
      <li>Matplotlib</li>
      <li>Modeling</li>
    </ul>
    <a href="#lung-infection-model">Read case study →</a>
  </article>

</div>

---

## Coursework &amp; Simulation Highlights

* **Pharmacokinetics &amp; Pharmacodynamics (BIOTECH 3PM3):** Simulated single- and multi-dose IV bolus, intermittent infusion, oral, and flip-flop regimens, plus experimentally estimated sodium salicylate partition behavior ($K_{o/w} = 21.14$, $\mathrm{p}K_a \approx 4.22$)[cite: 4, 16, 19, 20, 21, 25, 33].
* **Bioprocess Control &amp; Tuning (BIOTECH 3BC3 / 3B03):** Configured PID loops and open-loop/closed-loop simulations in UniSim Design ($K_c = 3.00$, $T_i = 3.00$) and MATLAB/Simulink[cite: 59, 60, 62, 66].

---

## Case Studies

### Investigating Thermodynamic Properties of DNA Denaturation and Renaturation {#dna-thermodynamics}
* **Context:** BIOTECH 4TR3 Capstone II (McMaster University), supervised by Dr. Rashid Abu-Ghazalah[cite: 3].
* **Approach:** Benchmarked experimental oligonucleotide melting temperatures ($T_m$) across RT-PCR (SYTO-13, 96-well plate uniformity checks) and DSC against IDT OligoAnalyzer and Wittwer calculators, supported by Python scripts using derivative, Boltzmann, and $\alpha$-curve normalization with QC gates[cite: 3].
* **Key Findings &amp; Troubleshooting:** Identified a systematic positive $T_m$ offset (~60.1 °C observed vs. 50.8 °C theoretical for 4 µM duplex) and ruled out stock concentration and dye-lot contamination as sole causes; isolated cacodylic acid buffer-related thermal artifacts in DSC and mismatch detection limits above 30 °C in RT-PCR[cite: 3].
* **Next Steps:** Expand low-temperature RT-PCR protocols, verify duplex completion via gel electrophoresis, and compare against power-compensated/two-furnace DSC[cite: 3].

### Investigating the KRAS-Dependent Transcriptome in KRAS-Mutant PDAC {#kras-pdac-transcriptome}
* **Context:** Collaborative transcriptomics and survival-modeling report (team project)[cite: 2].
* **Approach:** Processed RNA-seq reads (FastQC, HISAT2, featureCounts on hg38) and ran DESeq2 differential expression (1,333 upregulated, 793 downregulated genes at FDR < 0.05), fgsea Hallmark enrichment, and GSVA scoring across 147 TCGA-PAAD primary PDAC samples[cite: 2].
* **Key Findings:** Acute KRAS knockdown highlighted proliferative suppression (E2F, G2M, MYC targets) and interferon-alpha signaling; the top-200 KRAS-UP signature stratified progression-free/overall survival and achieved a 3-year ROC AUC of 0.77 vs. 0.70 for Hallmark KRAS-UP[cite: 2].
* **Publication Note:** Confirm co-author sign-off before linking full figures or scripts[cite: 2].

### GAPDH Gene Isolation &amp; Cloning Workflow (Basil / pJET1.2) {#gapdh-cloning}
* **Context:** BIOTECH 3B03 Lab Report (McMaster University)[cite: 44].
* **Approach:** Extracted basil and *Arabidopsis* gDNA, amplified *GAPDH* via initial and nested PCR, purified amplicons by spin-column chromatography, ligated into pJET1.2, transformed *E. coli*, and screened miniprep plasmids on agarose gels[cite: 44, 45, 48, 50, 53].
* **Key Findings:** Verified PCR amplification and transformation colony growth, while diagnosing co-amplified/double bands and single-band miniprep results (2,000–3,000 bp) as evidence of incomplete insert resolution requiring follow-up sequencing/restriction checks[cite: 50, 53, 54, 58].

### 2D Lung Infection Zone Classifier {#lung-infection-model}
* **Context:** BIOTECH 3CM3 Assignment 2 (McMaster University)[cite: 40].
* **Approach:** Implemented a Python/Matplotlib script accepting $(x, y)$ coordinates to classify infection locations across four diagonal lung zones and boundary conditions[cite: 41, 42, 43].
* **Artifact:** Best presented as a sanitized code snippet + sample zone plot rather than a full standalone page[cite: 41].

[Back home](/)
