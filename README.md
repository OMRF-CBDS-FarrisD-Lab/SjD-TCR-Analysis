# SjD-TCR-Analysis

Analysis code for:

Jupudi AA, et al. Identification of Sjögren's disease–associated T cell receptor
motifs through deep sequencing. *JCI Insight*. 2025;10(24):e188496.
https://doi.org/10.1172/jci.insight.188496

TCR repertoires were profiled from labial salivary gland biopsies (single-cell
TCR-seq) and peripheral blood (bulk TCR-seq) of Sjögren's disease cases and
matched healthy controls, then analysed for disease-associated CDR3 motifs with
shared putative antigen specificity.

## Pipeline

```
raw sequencing reads
         │
         ▼
   MIGEC/          UMI processing, consensus assembly, error correction
         │
         ▼
   VDJTools/       diversity, clonality, V/J usage, SG–blood overlap
         │
    ┌────┴────┐
    ▼         ▼
 GLIPH/     OLGA/   specificity-group clustering  |  pGen estimation
```

## Contents

| Folder | Purpose |
|---|---|
| `MIGEC/` | UMI processing and consensus assembly from raw reads |
| `VDJTools/` | Repertoire metrics — diversity, clonality, V/J usage, SG–blood overlap |
| `GLIPH/` | GLIPH2 clustering of CDR3β sequences into specificity groups |
| `OLGA/` | Generation probability (pGen) estimation for CDR3β sequences |

## Data

Sequencing data are available as described in the Data Availability statement of
the publication above.

## Environment

R 4.1.2. Tool versions as cited in the paper's Methods.

## Contact

Ananth Aditya Jupudi, PhD — [ORCID 0009-0004-6565-9700](https://orcid.org/0009-0004-6565-9700)
