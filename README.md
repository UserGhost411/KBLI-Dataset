# KBLI Dataset

This repository contains a comprehensive dump of the KBLI (Klasifikasi Baku Lapangan Usaha Indonesia) dataset. KBLI is Indonesia's standard industrial classification system.

## Available Versions

This repository currently provides datasets for multiple KBLI releases:

| Version | Description | Directory |
| :------ | :---------- | :-------- |
| KBLI 2020 | Dataset based on the 2020 KBLI classification. | `2020/` |
| KBLI 2025 | Dataset based on the 2025 KBLI classification. | `2025/` |

Each version is maintained independently because classifications, descriptions, and codes may change between KBLI releases.

## Repository Structure

```text
.
├── 2020/
│   ├── kbli_lengkap.json
│   ├── kbli_golpok.json
│   ├── kbli_gol.json
│   ├── kbli_subgol.json
│   └── kbli_kelompok.json
│
├── 2025/
│   ├── kbli_lengkap.json
│   ├── kbli_golpok.json
│   ├── kbli_gol.json
│   ├── kbli_subgol.json
│   └── kbli_kelompok.json
│
└── README.md
```

## Data Format

All datasets are currently available only in `JSON` format.

## KBLI Classification Structure

The KBLI classification system is structured hierarchically and consists of the following levels:

| Class Level | Code Format | Description | Included |
| :---------- | :---------- | :---------- | :-------- |
| Section | A | Highest level, broad economic sectors | No |
| Division | XX | Two-digit code, general categories | Yes |
| Group | XXX | Three-digit code, specific categories | Yes |
| Class | XXXX | Four-digit code, detailed activities | Yes |
| Subclass | XXXXX | Five-digit code, most granular classification | Yes |

Each additional digit refines the classification.

Example:

- Section: `A`
- Division: `01`
- Group: `011`
- Class: `0111`
- Subclass: `01111`

## Dataset Files

Each KBLI version contains the following files.

| Class | Filename | 2020 Data | 2025 Data |
| :---- | :------- | ---------: |  ---------: |
| Full | `kbli_lengkap.json` | 2686 | 2421 |
| Division | `kbli_golpok.json` | 87 | 87 |
| Group | `kbli_gol.json` | 244 | 256 |
| Class | `kbli_subgol.json` | 565 | 519 |
| Subclass | `kbli_kelompok.json` | 1790 | 1559 |

> The total number of records may differ between KBLI versions as classifications are periodically revised.

## Usage

This dataset can be used to:

- Understand the structure of Indonesian industries.
- Categorize businesses using official KBLI classifications.
- Perform statistical and economic analysis.
- Build applications that require KBLI classification data.
- Compare changes between KBLI 2020 and KBLI 2025.

## Choosing a Version

Use the dataset corresponding to the regulation or business process you are working with.

- Use the `2020/` dataset when working with KBLI 2020 classifications.
- Use the `2025/` dataset when working with KBLI 2025 classifications.

The two versions should be treated as separate datasets because codes, names, and classification structures may have changed.

## Legal Information & Disclaimer

>**IMPORTANT**: This dataset is provided "as is" without any warranty, express or implied. While we strive for accuracy, we cannot guarantee the completeness or correctness of all information contained herein.

**This data is publicly available on [oss.go.id](https://oss.go.id).**

**By using this dataset, you acknowledge and agree that you are solely responsible for its interpretation and application. We are not liable for any direct, indirect, incidental, special, or consequential damages arising from the use or inability to use this dataset, or for any actions taken based on the information provided.**

>This dataset is for general informational purposes only and does not constitute legal advice. Please consult with a qualified legal professional for any legal concerns or interpretations related to KBLI or business classifications.

>Using this public data for legitimate and ethical purposes, consistent with its public availability, should not lead to legal repercussions.
