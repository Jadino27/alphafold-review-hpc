<div align="center">

# 🧬 AlphaFold: architecture, applications and installation on an HPC cluster

**A 42-page review of AlphaFold, and a working installation on a university HPC cluster without Docker.**

[**Read the document (PDF, 42 pages)**](alphafold-review.pdf) · [What's inside](#whats-inside) · [Prediction experiment](#prediction-experiment) · [Figures](#figures)

![AlphaFold](https://img.shields.io/badge/AlphaFold-2-4285F4)
![Python](https://img.shields.io/badge/Python-3.9-3776AB?logo=python&logoColor=white)
![JAX](https://img.shields.io/badge/JAX-A8B9CC)
![Conda](https://img.shields.io/badge/Conda-44A833?logo=anaconda&logoColor=white)
![OpenMM](https://img.shields.io/badge/OpenMM-8.0-555)
![CUDA](https://img.shields.io/badge/CUDA-76B900?logo=nvidia&logoColor=white)
![HPC](https://img.shields.io/badge/HPC-Linux_cluster-FCC624?logo=linux&logoColor=black)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?logo=latex&logoColor=white)

![AlphaFold pipeline](docs/images/architecture.png)

<sub>The AlphaFold pipeline, adapted from Jumper et al., *Nature* 596 (2021), Fig. 1e, with the four stages
(A to D) marked in the report.</sub>

</div>

Project documentation for the *Advanced Topics in Machine Learning* exam, written by Jad Mahmoud during an
Erasmus semester at Østfold University College, Norway (May 2025).

## What's inside

| Chapter | What it covers |
|---|---|
| **1. Introduction** | the protein folding problem and why predicting 3D structure from the sequence matters |
| **2. Literature review** | the protein folding problem, AlphaFold and the state of the art, applications and extensions |
| **3. Architecture** | multiple sequence alignment (MSA) and why it matters, how AlphaFold works end to end, and a component-level breakdown: Evoformer (row and column attention, outer product mean, triangle updates), Structure Module (Invariant Point Attention, recycling, Amber relaxation) and the databases it relies on |
| **4. Installation on an HPC cluster** | the cluster environment, the setup procedure without Docker (which was not available on the cluster), and the issues met and how they were solved |
| **5. Prediction experiment** | how to read AlphaFold's output and the results of a test prediction |
| **6. Conclusion** | limitations (runtime, resource allocation and I/O, dependency management) and possible extensions of the architecture |

## Installation without Docker

The standard AlphaFold setup builds a Docker image; the cluster had no Docker, so every piece was installed by hand.

| Step | What was done |
|---|---|
| **Environment** | Miniconda and a dedicated `alphafold` Conda environment with Python 3.9 |
| **Dependencies** | AlphaFold's `requirements.txt` with pip (jax, jaxlib, absl-py...), then `openmm=8.0.0` and `pdbfixer` from conda-forge |
| **Docker-only files** | files normally copied by the Docker build, such as `stereo_chemical_props.txt`, downloaded manually |
| **Databases** | UniRef90, MGnify, BFD, UniRef30, PDB70, PDB mmCIF and `obsolete.dat`, downloaded and decompressed (tens to hundreds of GB each) |
| **Fixes** | the `GLIBCXX_3.4.30` error from OpenMM, solved by linking a newer `libstdc++.so.6` into the environment; a CUDA driver (12.0) older than `ptxas` (12.8), which makes XLA disable parallel compilation |

The prediction runs `run_alphafold.py` in monomer mode with the full databases (paths shortened):

```bash
python run_alphafold.py --fasta_paths=input_protein.fasta --output_dir=<results> --data_dir=<alphafold_db> \
  --uniref90_database_path=... --mgnify_database_path=... --bfd_database_path=... \
  --uniref30_database_path=... --pdb70_database_path=... --template_mmcif_dir=... \
  --obsolete_pdbs_path=... --max_template_date=2024-03-01 \
  --db_preset=full_dbs --use_gpu_relax=True --benchmark
```

## Prediction experiment

Test protein: **human hemoglobin subunit beta** (UniProt P68871, 147 residues), a common benchmark that AlphaFold
models accurately and quickly.

| Result | Value |
|---|---|
| Best model | `model_5_pred_0`, mean pLDDT **97.12** (saved as `ranked_0.pdb`) |
| pLDDT of the five models | 96.60 to 97.12 |
| Feature generation (Jackhmmer, HHblits, HHsearch) | about 2,711 s (45 min) |
| Each of the five models (features, compile and predict, benchmark rerun) | about 97 to 157 s |
| Amber relaxation of the best model | about 13 s |

![Runtime and confidence of the run](docs/images/run-results.png)

<sub>Chart drawn from the `timings.json` and `ranking_debug.json` values in Listings 5.1 and 5.2 of the document.
Most of the time goes into the database search, not into the neural network.</sub>

The predicted structure was then compared with the experimental structure of the same protein (PDBe-KB).

## Figures

| Predicted structure (`ranked_0.pdb` in the RCSB molecular viewer) |
|---|
| ![Predicted structure](docs/images/predicted-structure.jpg) |

| AlphaFold log on the cluster: five models loaded, prediction started |
|---|
| ![AlphaFold log](docs/images/alphafold-log.png) |

## Built with

AlphaFold (monomer, `full_dbs` preset), Python 3.9 in a Conda environment, JAX, OpenMM and PDBFixer for the
relaxation, Jackhmmer and HH-suite for the alignments, on an NVIDIA GPU node of the cluster. The document is written
in LaTeX.

## Credits

Exam project for *Advanced Topics in Machine Learning*, Østfold University College (Halden, Norway), Erasmus 2025,
by Jad Mahmoud.

AlphaFold itself is developed by Google DeepMind:
[google-deepmind/alphafold](https://github.com/google-deepmind/alphafold). The architecture diagram at the top is
adapted from Jumper et al., "Highly accurate protein structure prediction with AlphaFold", *Nature* 596, 583-589
(2021).
