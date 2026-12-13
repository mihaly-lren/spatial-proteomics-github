# Subcellular CD44 polarization in human gliomas

An independent exploratory project using spatial proteomics to study how proteins are organized within brain cancer cells and how that organization relates to nearby immune cells.

## Motivation

Conventional proteomics asks which proteins are present and how abundant they are. Spatial proteomics adds another question: where are those proteins? Here, I explore whether the distribution of a protein within a single cell can provide information about its interactions with surrounding cells in the tumor microenvironment.

I focus on CD44, a protein involved in cell adhesion and migration in the brain. The goal is to develop an image-analysis workflow that moves from individual cell interfaces to tissue-wide polarization measurements and patient-level summaries. This project reuses publicly available multiplexed imaging and the original authors' cell segmentation and phenotype annotations.

## Visual overview

![Six-panel overview of subcellular CD44 polarization in human gliomas](figures/spatial_proteomics_overview.png)

**Figure 1. Exploring CD44 polarization in human gliomas in the brain.** (A–B) Multiplexed tissue imaging, cell segmentation, and identification of tumor and immune cells. (C) CD44 distribution in three neighboring tumor–macrophage pairs. (D) Schematic of how polarization strength and direction are calculated using geometric and CD44-weighted cell centers. (E–F) Comparison of CD44 polarization strength and alignment toward nearby immune cells in three gliomas of different WHO grades. Filled points show observed alignment and open points show shuffled reference values reconstructed from rounded summaries. The pilot includes 106,174 tumor cells passing computational quality checks, with one patient per grade.

## Analysis workflow

| Chapter | Notebook | What it does |
|---|---|---|
| 01 | [Tumor–immune interfaces](01_tumor_immune_interfaces.ipynb) | Explore multiplexed imaging, match segmented cells to phenotypes, identify adjacent tumor–macrophage pairs, and compare CD44 intensity in the halves facing toward and away from each partner. |
| 02 | [Single-cell polarization atlas](02_polarization_atlas.ipynb) | Define a cell-size-normalized intensity-weighted centroid displacement, map polarization vectors across a tissue, and relate their directions to nearby immune cells. Code provided; saved execution outputs were not available for this chapter. |
| 03 | [Cohort-level polarization](03_cohort_polarization.ipynb) | Apply the centroid-based measurements to multiple gliomas, summarize by tissue and patient, compare WHO grades, and use shuffled directions as a reference for immune-directed alignment. Three-sample pilot completed. |

### What the measurements mean

- **Interface enrichment (Chapter 1):** `(mean_toward - mean_away) / (mean_toward + mean_away)`. A positive value means higher mean CD44 fluorescence on the side facing the neighboring cell.
- **Intrinsic polarization strength (Chapters 2–3):** distance between the geometric center and CD44 intensity-weighted center, divided by the equivalent cell radius. This is a first-moment measure of directional asymmetry, not overall protein abundance or all possible spatial heterogeneity.
- **Immune-directed alignment:** cosine of the angle between the polarization vector and the direction to the nearest immune-cell centroid. +1 points toward the immune cell, 0 is perpendicular, and −1 points away. Chapter 3 uses a 60-pixel centroid-distance cutoff and a within-tissue direction-shuffle reference.

## Preliminary results

The pilot successfully processed three tissues from three patients, representing 106,174 annotated tumor cells passing computational QC. The full dataset contains 30 annotated CODEX tissues from 25 patients; WHO grade metadata were available for all 30 tissues.

| WHO grade | Tumor cells (QC) | Median polarization strength | Nearby cells eligible for alignment | Fraction pointing toward immune cells | Mean alignment | Observed minus shuffled alignment |
|---|---:|---:|---:|---:|---:|---:|
| 2 | 46,793 | 0.104 | 6,599 | 49.7% | −0.001 | −0.002 |
| 3 | 8,329 | 0.098 | 426 | 53.5% | +0.056 | +0.062 |
| 4 | 51,052 | 0.105 | 32,843 | 49.4% | −0.011 | −0.011 |

In these three specimens, intrinsic CD44 polarization strength was similar, while the grade 3 specimen showed a modest tendency for CD44 to point toward nearby immune cells. A similar pattern was seen for macrophage-directed alignment. These observations motivate investigating protein orientation separately from protein abundance and polarization strength.

This is a descriptive pilot, not a validated grade association: there is one patient per grade, no inferential grade tests were run, and the measurements do not establish immune killing, tumor invasion, or treatment response. Cell boundaries and cell phenotypes are derived from the source study. Distances are kept in pixels because the nominal resolution and OME metadata disagree.

## Data and reproducibility

**Dataset:** human IDH-mutant glioma, `hoefflin2026spatial`, available through SPORA. The notebooks use CODEX images, author-provided cell masks, cellular phenotypes, and clinical grade metadata (`GradeTumor`, WHO grading). No raw images, segmentation arrays, or downloaded metadata are included in this repository.

- [SPORA documentation](https://spora.epfl.ch/docs/index.html)
- [Hoefflin et al., Cancer Cell (2026)](https://doi.org/10.1016/j.ccell.2026.08.005)
- [Source clinical metadata (Zenodo)](https://zenodo.org/records/21335411)
- [SPORA dataset conversion example](https://github.com/bunnelab/spora-io/blob/main/examples/create_hoefflin2026spatial.py)
- [PEPSI (2024)](https://pubmed.ncbi.nlm.nih.gov/38160302/) — related motivation for studying subcellular polarity; this project implements a simpler centroid-based measure rather than PEPSI itself.

### Environment

Python 3.12, Jupyter or VS Code, and the packages in `requirements.txt`. Chapter 3 additionally requires the `rclone` executable available on PATH (or in `/opt/homebrew/bin/rclone` on Apple Silicon). The dependency list is reconstructed from notebook imports; it is not an exact environment lockfile.

For a new environment, install the dependencies listed in `requirements.txt` and select that Python environment as the notebook kernel. Existing project environments can be reused. Run notebooks from the repository root.

### Local data layout

Before running the notebooks, obtain the following files from the public dataset, respecting the original data-access and reuse terms. The endpoint is `https://livingobjects.ebi.ac.uk` and the S3 dataset prefix is `s3://bioimaging-01-pub/spora-submissions/hoefflin2026spatial/`.

| Remote path relative to dataset prefix | Local path |
|---|---|
| `metadata/cells.parquet` | `data/metadata/cells.parquet` |
| `metadata/tissues.parquet` | `data/metadata/tissues.parquet` |
| `segmentations/0_5mpp/cell_masks/instances/hoefflin2026spatial_almistmp_0000.npz` | `data/segmentations/hoefflin2026spatial_almistmp_0000.npz` |

Chapter 1 and Chapter 2 read CODEX image tiles from the public S3 endpoint. Chapter 3 retrieves additional masks as needed and temporarily downloads one compressed multiplexed image at a time, extracts CD44 locally, and removes the temporary image. It can retain CD44-only arrays and small per-tissue summary checkpoints for repeat runs. In the completed pilot, one tissue was reused from an earlier checkpoint. The two new image downloads took approximately 110 minutes in total; local extraction and calculations took less than two minutes.

The default `RUN_MODE = "pilot"` processes up to three tissues. After verifying the pilot and available storage, change it to `"full"` to attempt all eligible tissues. The full cohort has not been run. The configured per-image compressed download limit is 20 GiB, the persistent CD44 cache limit is 12 GiB, and the disk reserve is 5 GiB. These are safeguards, not guarantees that every specimen will fit or finish. Large data, caches, and generated results are excluded from version control.

The saved outputs in Chapters 1 and 3 illustrate the completed work; the notebooks have not been rerun after repository packaging. Panel D of the overview is a schematic rather than a measured tissue atlas.

## Next steps

Extend the analysis to the full cohort and explore immune-cell spatial communities. A natural next question is whether clustered and isolated immune cells differ in phenotype, protein expression, subcellular organization, and interactions with tumor cells. Clustering alone does not establish antitumor activity.

## Acknowledgments

The biological images, cell annotations, and clinical metadata were generated by Hoefflin and colleagues and made available through SPORA. This repository contains an independent exploratory analysis, not the original study or an affiliated research project. Please cite the original study and respect the source data and image reuse terms.
