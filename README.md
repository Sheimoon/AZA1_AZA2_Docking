# AZA1_AZA2_Docking
# Molecular Docking of AZA1 and AZA2 on TRPV1

## Overview

This repository contains the input structures, molecular conformer generation files, docking results, and analysis scripts used to investigate the interactions of azaspiracids (AZA1 and AZA2) with the Transient Receptor Potential Vanilloid 1 (TRPV1) channel.

The molecular docking studies were performed using **UCSF ChimeraX and AutoDock Vina**, considering both human and rat TRPV1 structures. Additional docking experiments involving capsaicin and capsazepine were performed for comparison, including the evaluation of AZA binding in the presence of crystallized capsaicin.

The repository also includes the scripts and documentation used for the analysis and visualization of the docking results, including the commands employed to generate molecular figures in PyMOL.

The repository is organized into two main directories, `Input/` and `Output/`, to facilitate the identification of the original input data, computational procedures, docking results, and subsequent analyses.

## Repository structure

```text
.
├── Input/
│   ├── downloaded_structures/
│   │
│   └── conformers/
│       ├── AZA1/
│       ├── AZA2/
│       └── conformer_generation.ipynb
│
└── Output/
    ├── ChimeraUCSF_Output/
    │   ├── aza1_trpv1_human/
    │   ├── aza1_trpv1_rat/
    │   ├── aza2_trpv1_human/
    │   ├── aza2_trpv1_rat/
    │   ├── capsaicin_trpv1_human/
    │   ├── capsaicina_cristalizada/
    │   └── capsazepina__trpv1_human/
    │
    └── analysis/
        ├── docking_analysis/
        │   └── docking_analysis.ipybn
        └── PyMOL_visualization/
            └── PyMOL_Visualization_Commands.docx
```

*Note: The directory tree provides a general overview of the repository. The individual subdirectories contain the corresponding structure files, docking outputs, and analysis scripts.*

## 1. Input

The `Input/` directory contains the molecular structures and files required to perform the docking experiments.

### 1.1. `downloaded_structures/`

This directory contains the original molecular structures retrieved from public databases:

- **Protein Data Bank (PDB):** Experimental three-dimensional structures of the TRPV1 receptor, including human and rat TRPV1 structures, as well as receptor structures containing crystallized ligands when applicable.
- **PubChem:** Chemical structures of AZA1, AZA2, capsaicin, and capsazepine, downloaded in SDF format.

These files constitute the initial structural input for the subsequent molecular preparation and docking procedures.

### 1.2. `conformers/`

This directory contains the molecular conformers generated for AZA1 and AZA2, organized into separate subdirectories for each compound.

The conformer generation procedure is documented in the Jupyter Notebook `conformer_generation.ipynb`.

The workflow includes:

- Generation of up to 200 conformers per ligand using RDKit and the ETKDGv3 algorithm.
- Energy minimization using the MMFF force field.
- Conformer clustering based on RMSD using the Butina algorithm.
- Selection of representative conformers within an energy window of 10 kcal/mol from the lowest-energy conformation.

The resulting conformer files were used as ligand input structures for the subsequent docking experiments.

## 2. Output

The `Output/` directory contains the molecular docking results and the scripts and documentation used for their subsequent analysis and visualization.

### 2.1. `ChimeraUCSF_Output/`

This directory contains the docking results obtained using UCSF ChimeraX with AutoDock Vina.

The docking experiments include the following configurations:

- **AZA1 and AZA2 – Human TRPV1:** Docking of both azaspiracids against the human TRPV1 receptor.
- **AZA1 and AZA2 – Rat TRPV1:** Docking experiments against the rat TRPV1 receptor for comparative analysis.
- **Capsaicin – Human TRPV1:** Docking of capsaicin against human TRPV1.
- **Capsazepine – Human TRPV1:** Docking of capsazepine against human TRPV1.
- **AZA1/AZA2 – Capsaicin-bound TRPV1:** Docking experiments involving the TRPV1 structure containing crystallized capsaicin, allowing the evaluation of AZA binding in the presence of the co-crystallized ligand.

The corresponding subdirectories contain the output files generated during the docking procedures, including predicted ligand poses and associated docking scores, as well as the prepared receptor and ligand structures where applicable.

### 2.2. `analysis/`

This directory contains the scripts and documentation used to process, compare, analyze, and visualize the molecular docking results.

#### Docking analysis

The analysis scripts are based on the docking output files generated with UCSF ChimeraX and AutoDock Vina. They are used to evaluate and compare predicted binding poses, docking scores, and ligand–receptor interactions across the different experimental configurations.

#### Molecular visualization

This directory also includes a Microsoft Word document, `PyMOL_Visualization_Commands.docx`, containing the PyMOL commands and scripts used to generate the molecular figures presented in the study.

These visualizations are based on the docking poses and molecular structures obtained from the ChimeraX docking workflow.

Additionally, **BIOVIA Discovery Studio Visualizer** was used to visualize and represent ligand–receptor interactions, including two-dimensional interaction diagrams.

## 3. Software and tools

The computational workflow makes use of the following software and tools:

- **RDKit:** Molecular conformer generation, energy minimization, and clustering.
- **UCSF ChimeraX:** Molecular structure preparation, visualization, and docking workflow.
- **AutoDock Vina:** Molecular docking and scoring.
- **PyMOL:** Molecular visualization and generation of structural figures.
- **BIOVIA Discovery Studio Visualizer:** Visualization and analysis of ligand–receptor interactions, including the preparation of two-dimensional interaction diagrams.
- **Python / Jupyter Notebook:** Conformer generation and downstream data analysis.

Software versions and additional computational parameters are documented in the corresponding notebooks and scripts, where applicable.
