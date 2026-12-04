# btc-ABSOLUTE
Nextflow wrapper for ABSOLUTE v1.5

ABSOLUTE assesses tumor purity and ploidy, and runs in two phases:
- Phase I: generate all possible purity/ploidy solutions as well as Rdata object for force calling mutations at specific locations
- Phase II: after manually selecting a purity/ploidy solution, conduct force calling on the original Phase I input data.

To run:
```
nextflow run main.nf --samplesheet path/to/samplesheet.csv --outdir . --phase {1 or 2}
```

This pipeline is formatted for batch processing of samples, as specified in the samplesheet. Samplesheet file paths must be absolute or relative to the directory from which `main.nf` is run.

Samplesheet Phase I format:
```
sample,seg_path,indel_path,snp_path
sample_1,*.capseg.txt,*.indel,*.snp
sample_2,*.capseg.txt,*.indel,*.snp
```

Samplesheet Phase II format
```
sample,seg_path,indel_path,snp_path,purity,ploidy,rdata_path
sample_1,*.capseg.txt,*.indel,*.snp,0.00,0.00,phase_1_outdir/*.PP-modes.data.RData
sample_2,*.capseg.txt,*.indel,*.snp,0.00,0.00,phase_1_outdir*.PP-modes.data.RData
```

# Additional Documentation
[ABSOLUTE Review Guide](https://docs.google.com/document/d/1vRH3NMc4YWmcXlvjzyM-vzqVt4uYZSSaEu-8amqe9wk)


# ABSOLUTE Cirro Use Instructions

Each ABSOLUTE pipeline in Cirro has a samplesheet table on the run form. Cirro writes the samplesheet CSV at launch. Add one row per sample and use the file pickers to select each file from any dataset in the project. The sample name must be identical across all files for the same sample.

## ABSOLUTE Preprocess

Inputs are a MAF file from Funcotator or a similar component, plus the ICONICC `seg.txt` and `processed_counts` files.

| Column | File |
|---|---|
| `sample` | Sample name |
| `maf` | `*.maf` |
| `segfile` | `*.seg.txt` |
| `processed_counts` | `*_processed_counts.txt` |

## ABSOLUTE Part 1

Inputs are the outputs of ABSOLUTE Preprocess.

| Column | File |
|---|---|
| `sample` | Sample name |
| `seg_path` | `*.capseg.txt` |
| `indel_path` | `*.indel` |
| `snp_path` | `*.snp` |

## ABSOLUTE Part 2

Inputs are the outputs of ABSOLUTE Preprocess and ABSOLUTE Part 1. After reviewing the Part 1 solutions, enter the selected purity and ploidy for each sample directly in the samplesheet table.

| Column | Value |
|---|---|
| `sample` | Sample name |
| `seg_path` | `*.capseg.txt` |
| `indel_path` | `*.indel` |
| `snp_path` | `*.snp` |
| `purity` | Selected purity, from 0 to 1 |
| `ploidy` | Selected ploidy, greater than 0 |
| `rdata_path` | `*.PP-modes.data.RData` from Part 1 |
