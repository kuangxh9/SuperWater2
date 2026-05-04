# SuperWater2

**Toward Rapid and Accurate Bridging Water Prediction**

This repository contains the data preprocessing component of SuperWater2. The preprocessing workflow prepares protein-ligand complex data for training models that predict bridging water molecules in binding sites.

## Data preprocessing overview

The pipeline starts from the public PLINDER dataset and builds a curated set of protein-ligand complexes suitable for SuperWater2 model development. It standardizes input structures, identifies valid protein-ligand systems, preserves relevant binding-site water information, and produces training-ready metadata files.

The preprocessing step is designed to be reproducible, resumable, and based only on publicly available PLINDER data.

## Dataset source

- **Primary source:** PLINDER 2024-06/v2
- **Data type:** Protein-ligand complex structures with curated pocket-water information
- **External datasets:** No additional external structural datasets are used in this preprocessing stage

## What the preprocessing produces

The workflow generates:

- curated system-level metadata,
- filtered protein-ligand complex manifests,
- water and ligand summaries,
- training manifests for downstream graph construction and model training.

The recommended default training manifest is:

```text
data/metadata/plinder/tier_strict_training_manifest.csv
```

## Filtering scope

At a high level, the preprocessing keeps systems that:

- contain a sufficiently sized protein,
- include at least one valid small-molecule ligand,
- have suitable crystallographic quality,
- contain binding-site water information relevant to bridging water prediction.

The pipeline also removes common sources of ligand-label noise, including protein modifications and annotated crystallization artifacts.

## Dataset scale

| Stage | Systems |
|---|---:|
| Indexed PLINDER systems | 479,812 |
| Filtered candidate systems | 78,318 |
| Recommended strict training set | 76,885 |
| Graph-ready systems after downstream preprocessing | 74,538 |

## Main outputs

```text
data/metadata/plinder/
    all_complexes_manifest.csv
    superwater2_training_manifest.csv
    tier_strict_training_manifest.csv
    tier_moderate_training_manifest.csv
    tier_full_training_manifest.csv
```

## Notes

This README summarizes only the data preprocessing stage of SuperWater2. Model architecture, training, evaluation, and inference details are handled separately.

PLINDER provides pocket-relevant water annotations rather than exhaustive crystallographic solvent. This is aligned with the SuperWater2 objective of predicting bridging waters in protein-ligand binding sites.
