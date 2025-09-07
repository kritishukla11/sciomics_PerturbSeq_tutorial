# Perturb-seq Variant Phenotyping Tutorial

This repository contains a tutorial for working with **single-cell RNA-seq Perturb-seq data**, 
demonstrating analysis workflows for variant-driven phenotypes in cancer.

It is part of the **UNC Sciomics Initiative** training series.

---

## Repository Structure

    .
    ├── PerturbSeq.ipynb                   # Main tutorial notebook
    ├── RUNFIRST_packageinstall.ipynb      # Environment setup helper
    ├── cell_variant_info.csv              # Example variant metadata
    ├── MAPK_gene_set.csv                  # Example MAPK pathway gene set
    ├── PI3K-AKT-mTOR_gene_set.csv         # Example PI3K-AKT-mTOR pathway gene set
    └── environment.yml                    # Conda environment specification

---

## Data Requirements

This tutorial uses **Perturb-seq single-cell data** available at **GEO accession: GSE161824**.  

- Download the raw data from the [GEO portal](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE161824).  
- Place the data files into a `data/` directory within this repository before running the notebooks.  

### Citation
If you use this tutorial or the underlying data, please cite the original authors:

> Ursu O, Neal JT, Shea E, Thakore PI, Jerby-Arnon L, Nguyen L, Dionne D, Diaz C, Bauman J, Mosaad MM, Fagre C, Lo A, McSharry M, Giacomelli AO, Ly SH, Rozenblatt-Rosen O, Hahn WC, Aguirre AJ, Berger AH, Regev A, Boehm JS.  
> **Massively parallel phenotyping of coding variants in cancer with Perturb-seq.**  
> *Nat Biotechnol.* 2022 Jun;40(6):896-905. doi: 10.1038/s41587-021-01160-7.  
> Epub 2022 Jan 20. Erratum in: *Nat Biotechnol.* 2022 Nov;40(11):1691. doi: 10.1038/s41587-022-01495-9. PMID: 35058622.

---

## Getting Started

### 1. Clone the repository
    git clone https://github.com/<your-username>/perturb-seq-tutorial.git
    cd perturb-seq-tutorial

### 2. Create the conda environment
    conda env create -f environment.yml
    conda activate perturb-seq

### 3. Run the tutorial
Launch Jupyter and open the notebooks:

    jupyter notebook

- Start with `RUNFIRST_packageinstall.ipynb` to install dependencies.  
- Then continue with `PerturbSeq.ipynb`.

---

## Requirements
- Python 3.9+
- Conda or mamba
- Jupyter Notebook / JupyterLab


---

## Acknowledgments
Developed as part of the **UNC Sciomics Initiative**.  
Data courtesy of Ursu et al. (2022) — *Nat Biotechnol.*
