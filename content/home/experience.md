---
# An instance of the Experience widget.
# Documentation: https://wowchemy.com/docs/page-builder/
widget: experience

# This file represents a page section.
headless: true

# Order that this section appears on the page.
weight: 30

title: Experience
subtitle:

# Date format for experience
#   Refer to https://wowchemy.com/docs/customization/#date-format
date_format: Jan 2006

# Experiences.
#   Add/remove as many `experience` items below as you like.
#   Required fields are `title`, `company`, and `date_start`.
#   Leave `date_end` empty if it's your current employer.
#   Begin multi-line descriptions with YAML's `|2-` multi-line prefix.
experience:
  - title: Research Assistant (part-time until Aug 2026)
    company: PCR Laboratory, Bangladesh Medical University (BMU)
    company_url: 'https://bmu.ac.bd/'
    location: Dhaka, Bangladesh
    date_start: '2024-11-01'
    date_end: ''
    description: |
      Supervisors: [Dr. S M Rashed Ul Islam](https://scholar.google.com/citations?user=lAGY-V8AAAAJ&hl=en&authuser=1), Associate Professor; [Dr. Tanvir Hossain](https://scholar.google.com/citations?user=UsY6uSEAAAAJ&hl=en), Assistant Professor
      
      Responsibilities and Experience:
      - Collected histopathologically confirmed biopsy/FFPE samples, extracted DNA, and screened for HPV by multiplex and nested PCR genotyping.
      - Confirmed HPV-16/18 by Sanger sequencing of the L1 gene and profiled HPV-associated host proteins (p16INK4a, pRB, cyclin D1, p53) by immunohistochemistry; machine learning analysis identified HPV status as the most discriminative feature over lifestyle risk factors.
      - Identified malignant cells by CNV inference across 4 public HNSCC scRNA-seq studies (78 patients), characterized tumor-specific genes and transcription factor networks (pySCENIC, decoupleR), and am currently validating candidates by qRT-PCR in patient tissue.

      Project: 
      - Genomic Exploration of HPV-Associated Head Neck Squamous Cell Carcinoma Occurrence in Bangladesh: An Integrative Histopathological Analysis and Molecular Profiling of HPV.
      - Machine learning-driven identification and quantitative validation of cancer-specific biomarkers across multiple carcinomas.
      
      Institutions in collaboration:
      - Department of Surgical Oncology, Department of Otolaryngology–Head & Neck Surgery, and Department of Pathology, BMU; Department of Surgical Oncology, National Institute of Cancer Research & Hospital (NICRH); and BMB, SUST. [More Info](/project/cancer-biomarkers/)

      GitHub:
      - [HNSCC-HPV](https://github.com/Prokash21/HNSCC-HPV), [HNSCC-MS-Thesis](https://github.com/Prokash21/HNSCC-MS-Thesis)

  - title: Research Collaboration (remote)
    company: Baylor College of Medicine (BCM)
    company_url: 'https://www.bcm.edu/'
    location: Houston, Texas, United States
    date_start: '2026-05-01'
    date_end: ''
    description: |
      Mentors: Dr. Md. Abul Hassan Samee, Baylor College of Medicine; Dr. Ashis Saha, Genentech

      Responsibilities and Experience:
      - Tested whether genetically defined cell types improve forecasting of neural circuit activity in mouse visual cortex, using ridge and FiLM-conditioned MLP models on Allen Institute two-photon calcium imaging and optotagged Neuropixels recordings.
      - Inferred cell types from neuronal activity and compared them with activity-based phenotype across multiple datasets.

      GitHub:
      - [celltype-circuit-prediction](https://github.com/Prokash21/celltype-circuit-prediction)

  - title: Research Volunteer
    company: Trau Group, AIBN, The University of Queensland (UQ)
    company_url: 'https://www.uq.edu.au/'
    location: Brisbane, Australia (remote)
    date_start: '2025-02-01'
    date_end: '2025-10-31'
    description: |
      Advisor: [Dr. Tanvir Hossain](https://scholar.google.com/citations?user=UsY6uSEAAAAJ&hl=en), Ph.D., Trau Group
      
      Responsibilities and Experience:
      - Conducted bulk small RNA-seq analysis on cancer cell lines (HeLa, MCF7, MDA-MB-231, A549, H1975) and mesenchymal stem cells.
      - Filtered glycoRNAs using ncRNAtools (RNAcentral API) and selected the best features by RFE-RF for ML analysis.
      - Identified sncRNA markers of EMT, extracellular vesicles (EVs), and lung cancer, including shared markers, and analyzed their qRT-PCR validation results.
      - Contributed data analysis and wrote the methods and results.

      Project: 
      - Chip development for small non-coding RNA (sncRNA) isolation and marker-based cancer detection. 
      
      GitHub: 
      - [small-non-coding-RNA](https://github.com/Prokash21/small-non-coding-RNA)
#      - Performed bulk ncRNA-seq analyses across cancer cell lines to study miRNA #  expression and their roles in extracellular vesicles, EMT, and lung cancer.

  - title: Undergraduate Research Assistant
    company: Advanced Bioinformatics Lab, BMB, SUST
    company_url: 'https://www.sust.edu/departments/bmb'
    location: Sylhet, Bangladesh
    date_start: '2025-03-01'
    date_end: '2025-07-31'
    description: |
      Supervisors: [Dr. Tanvir Hossain](https://scholar.google.com/citations?user=UsY6uSEAAAAJ&hl=en), Assistant Professor; [Papia Rahman](https://www.sust.edu/departments/bmb/faculty/papia-bmb@sust.edu), Lecturer
      
      Responsibilities and Experience:
      - Applied a variational autoencoder (VAE) with integrated gradients to 643 head and neck squamous cell carcinoma (HNSCC) transcriptomes integrated from 26 datasets to identify candidate genes from latent-space attribution.
      - Assessed the candidate genes' differential expression, copy number, mutation, and survival association.
      - Performed differential methylation analysis on TCGA-HNSC 450K arrays and integrated hyper- and hypomethylated promoter genes with DEGs.

      Project:
      - Deep Neural Profiling Identifies RAP1GAP2 as a Latent Regulator in Head and Neck Squamous Cell Carcinoma.
      
      GitHub: 
      - [Deep-Neural-Profiling](https://github.com/Prokash21/Deep-Neural-Profiling)

  - title: Undergraduate Research Assistant
    company: Laboratory of Genomics and Transcriptomics (AG-Lab), SUST
    company_url: 'https://www.sust.edu/departments/bmb'
    location: Sylhet, Bangladesh
    date_start: '2023-11-01'
    date_end: '2024-12-31'
    description: |
      Supervisor: [Dr. Ajit Ghosh](https://scholar.google.com/citations?hl=en&user=VESJwAMAAAAJ), Associate Professor
      
      Responsibilities and Experience:
      - Leveraged random forest and XGboost to identify key salinity stress regulators in tomato, leading to the development of BioSalT.
      - Extracted RNA from plant samples, quantified by Nanodrop, and confirmed cDNA synthesis and primer specificity by PCR with EF1α (housekeeping) and target-gene primers, followed by gel electrophoresis.
      - Validated candidate biomarkers by qRT-PCR using the ΔΔCt method to compute relative log2 fold changes.
      - Profiled conserved domains and motifs of m6A regulators, built phylogenies (1000 bootstrap) in MEGA and visualized results in iTOL.

      Projects:
      - Genome-wide identification and characterization of m6A regulatory genes in Soybean: Insights into evolution, miRNA interactions, and stress responses.
      - BioSalT (biomarkers of salinity stress in tomato): a multigene machine learning model for early salinity stress detection in Solanum lycopersicum.
      
      GitHub: 
      - [BioSalT](https://github.com/Prokash21/BioSalT), [Genome-Wide](https://github.com/Prokash21/Genome-Wide)

  - title: Undergraduate Research Assistant
    company: Bioinformatics Lab, BMB, SUST
    company_url: 'https://www.sust.edu/departments/bmb'
    location: Sylhet, Bangladesh
    date_start: '2022-10-01'
    date_end: '2025-01-31'
    description: |
      Supervisors: [Dr. Tanvir Hossain](https://scholar.google.com/citations?user=UsY6uSEAAAAJ&hl=en), Assistant Professor; [Saifuddin Sarker](https://scholar.google.com/citations?user=rbbTjC4AAAAJ&hl=en), Research Officer; [Preonath Chondrow Dev](https://preonath.github.io/about.html), Research Officer
      
      Responsibilities and Experience:
      - Implemented a complete RNA-seq workflow in Bash for gene quantification from GEO/SRA FASTQ files, and applied edgeR, limma, and DESeq2 to identify and compare DEGs across multiple conditions, including Mpox-infected cell lines.
      - Constructed PPI networks in STRING and identified hub genes (cytoHubba) and functional modules (MCODE) enriched in biological pathways.
      - Benchmarked 15 algorithms in PyCaret and employed the best-fitted classifier to identify candidate biomarkers.
      - Designed, built (front end and back end), and deployed omicML on AWS, a GUI platform enabling biologists to build biomarker algorithms from transcriptomic data without coding.

      Projects:
      - Identification of potential biomarkers for 2022 Mpox virus infection: a transcriptomic network analysis and machine learning approach.
      - markerMPXV: upregulation of RRAD and building of a biomarker algorithm for Mpox virus infection in comparison with other viral pathologies. [Used as a case study for [omicML](https://omicml.org/)]
      - omicML: an integrative tool of bioinformatics and machine learning algorithms to identify transcriptomic biomarkers

      GitHub: 
      - [Mpox-Project](https://github.com/Prokash21/2022_MPXV_Project), [Biomarker-Discovery](https://github.com/Prokash21/biomarker-discovery), [Bulk-RNA-seq](https://github.com/Prokash21/RNA-Seq-Analysis), [DGE-analysis](https://github.com/Prokash21/DGE-analysis), [omicML_RNA-seq](https://github.com/Prokash21/omicML_RNA-seq), [omicML-raw](https://github.com/Prokash21/omicML_raw)

  - title: Independent Projects
    company: Self-directed learning projects
    company_url: ''
    description: |
      Projects I took on independently to learn new methods hands-on:
      - **Parkinson's disease scRNA-seq:** end-to-end analysis of cerebrospinal fluid from 20 donors (Parkinson's and healthy controls) in Scanpy and Seurat, covering QC, Harmony integration, clustering, cell-type annotation, pseudobulk DESeq2, MrVI and pathway/TF analysis. GitHub: [PD-NK-cells-scRNAseq](https://github.com/Prokash21/PD-NK-cells-scRNAseq/tree/main/parkinson%20disease)
      - **scRNA-seq pipeline (Seurat):** QC, clustering, cell-type annotation, trajectory, differential expression and enrichment analysis in R. GitHub: [PD-NK-cells-scRNAseq](https://github.com/Prokash21/PD-NK-cells-scRNAseq)
      - **Patch-seq and epilepsy:** linked gene expression to neuronal electrophysiology (firing rate, rheobase, input resistance) with interpretable models on Allen Institute Patch-seq data, in a Snakemake pipeline. GitHub: [Celltypes-Patchseq-Epilepsy](https://github.com/Prokash21/Celltypes-Patchseq-Epilepsy)
      - **Allen Brain data:** explored Allen Institute cell-type, electrophysiology and Patch-seq datasets in Python. GitHub: [Allen-Brain](https://github.com/Prokash21/Allen-Brain)
      - **Neuroimaging:** set up an R workflow for brain MRI morphometry and brain network analysis. GitHub: [Neuroimaging](https://github.com/Prokash21/Neuroimaging)
      - **DeepFoldChange:** a deep learning framework that emulates statistical models for differential gene expression analysis. Compiled a multi-source gene expression database and trained it with an MLPRegressor. GitHub: [DeepFoldChange](https://github.com/Prokash21/DeepFoldChange)
      - **Computational neuroscience:** reran and modernized classic models from the University of Washington course (LNP, Poisson neurons, Hodgkin–Huxley, neural decoding, information theory). GitHub: [Computational-Neuroscience](https://github.com/Prokash21/Computational-Neuroscience)
---
