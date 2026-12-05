# RefScaff-Bench

**Benchmarking Reference-Based Genome Assembly Scaffolders Across Bacterial Isolates and Metagenome-Assembled Genomes (MAGs)**

RefScaff-Bench is an open, reproducible benchmarking suite developed at the **Center for Bioinformatics, Saarland University**. It evaluates graph-based (**MeDuSa**), algebraic rearrangement (**Multi-CSAR**), and breakpoint-synteny (**Ragout**) genome scaffolders across both isolate cohorts and CAMI2 metagenomic communities using **QUAST**, **BGC-QUAST**, **antiSMASH**, **GECCO**, and **DeepBGC**.

---

## Repository Architecture

| Repository | Scope | Key Focus |
| :--- | :--- | :--- |
| **[refscaff-bench.github.io](https://github.com/refscaff-bench/refscaff-bench.github.io)** | Portal & Docs | Landing page (`/`), PyData Sphinx documentation (`/docs/`), and interactive experiment dashboards (`/projects/`). |
| **[core-framework](https://github.com/refscaff-bench/core-framework)** | Pipeline & Metrics | Reproducible Snakemake + Docker workflow, NCBI/CAMI2 curation, `auNGA_norm`, and Ceiling Closure Fraction (`CCF`). |
| **[exp-01-reference-count](https://github.com/refscaff-bench/exp-01-reference-count)** | Experiment 01 | Scaling guide reference panels from 5 to 20 genomes (`REF_05` to `REF_20`) across 10 bacterial genera. |
| **[exp-02-phylogenetic-distance](https://github.com/refscaff-bench/exp-02-phylogenetic-distance)** | Experiment 02 | Strain vs. species guide divergence (`pyANI-plus`) and reference-bias misassembly curves. |
| **[exp-03-tool-parameters](https://github.com/refscaff-bench/exp-03-tool-parameters)** | Experiment 03 | Internal scaffolder hyperparameters, synteny block scales, and artificial N-gap padding sensitivity. |
| **[exp-04-mag-bgc-recovery](https://github.com/refscaff-bench/exp-04-mag-bgc-recovery)** | Experiment 04 | CAMI2 MAG scaffolding, Gold Standard Assembly (GSA) ceiling decomposition, and Biosynthetic Gene Cluster recovery. |

---

## Community & Academic Citation

* **Questions & Ideas:** Join the [RefScaff-Bench Discussions](https://github.com/orgs/refscaff-bench/discussions).
* **Portal:** [https://refscaff-bench.github.io](https://refscaff-bench.github.io)
* **Author:** Sina Berk Golech · Center for Bioinformatics, Saarland University (2026)
