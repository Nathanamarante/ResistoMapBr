# ResistoMapBr

**Cohort-level antimicrobial resistance genotype profiling of bacterial genome assemblies, as a reproducible
Nextflow pipeline.** Rewrite of [ResistoMap](https://github.com/Nathanamarante/ResistoMap); the first case
study is *Salmonella enterica* from Brazil.

![Status](https://img.shields.io/badge/status-in%20preparation-yellow)

> **Status: in preparation, not ready for use.** This repository holds the plan; no code has been published
> yet. Everything below describes the design, not something you can run today.

---

## What it will do

You give the pipeline a list of assembled bacterial genomes (local FASTA files or NCBI accessions) and a
metadata table. It returns the resistance determinants found in each genome, an organism-specific
interpretation of them, statistics for the whole cohort and a report.

| Step | What happens |
| --- | --- |
| 1. Validate | The sample sheet, the metadata and the parameters are checked before anything runs |
| 2. Download | Assemblies given by accession are fetched with NCBI Datasets |
| 3. Quality control | Total length, number of contigs and N50 are measured; assemblies out of range are flagged |
| 4. Detect | [AMRFinderPlus](https://github.com/ncbi/amr) runs on each assembly, with the organism as a parameter |
| 5. Merge | The calls of all samples go into one table |
| 6. Interpret | A versioned rules file, with a source for each rule, separates what counts as a determinant from intrinsic genes, and flags predicted multidrug-resistant genotypes |
| 7. Analyse the cohort | Proportions with confidence intervals by metadata column (serovar, source and year in the case study), repeated with one isolate per SNP cluster; agreement with the genotypes NCBI publishes for the same isolates |
| 8. Report | Results, parameters, and software and database versions in one MultiQC report |

Existing pipelines such as [nf-core/funcscan](https://nf-co.re/funcscan) already run AMRFinderPlus and other
detection tools on contigs. What this project adds is the layer after detection: steps 6 and 7.

**Case study.** Nothing in the pipeline will be specific to one country or one dataset. The Brazilian
*S. enterica* genomes in NCBI Pathogen Detection are the cohort used to show that it works. The export, the
inclusion criteria and the number of isolates each criterion removes will be versioned in this repository.

---

## What changes from ResistoMap

[ResistoMap](https://github.com/Nathanamarante/ResistoMap) was the final project of a graduate course:
one Google Colab notebook. It is discontinued and stays public as the starting point of this work.

| | ResistoMap | ResistoMapBr (planned) |
| --- | --- | --- |
| Detection | BLASTn with a small set of CARD reference sequences; no dedicated resistance-gene caller | AMRFinderPlus with its curated database, versions pinned and recorded |
| Point mutations | Outside the search | Called for the organisms AMRFinderPlus supports |
| Genomes analysed | Part of the available list; how they were chosen is not recorded | Frozen export, written criteria, every exclusion counted |
| Chromosomal genes found in almost every isolate | Counted as resistance genes | Kept in the table, left out of the counts by a rule with a source |
| Year | Date the record was created | Date of collection, with missing values shown |
| Uncertainty | Percentages without intervals | 95% confidence intervals and a one-isolate-per-cluster analysis |
| External check | None | Agreement with the genotypes published by NCBI |
| Reproducibility | Notebook tied to one Google Drive | Containers, versioned parameters, automated tests and CI |

The evidence behind the left column, with a script that recomputes the counts, is in the
[Known issues](https://github.com/Nathanamarante/ResistoMap#known-issues-december-2026-review) section of the
ResistoMap README.

---

## Limits

- **Genotype, not phenotype.** The output describes sequences. It does not predict susceptibility and is not
  meant for clinical decisions.
- **Assemblies only.** Raw reads, plasmid reconstruction, MLST and phylogeny are outside the first release.
- **One organism with rules.** Other organisms accepted by AMRFinderPlus can be run, but only *Salmonella* will
  have interpretation rules and a case study in the first release.
- **A convenience cohort.** Public genomes reflect who sequenced and submitted. Proportions will describe the
  isolates analysed, not the bacterial population.

---

## Credits

Project by Nathan Bryce Amarante de Sá ([@Nathanamarante](https://github.com/Nathanamarante)), who set the goal
and will write the code. The plan was written by an AI agent (Claude), which will also review the code.

The pipeline will be built from the [nf-core](https://nf-co.re) template and reuse nf-core modules. It is not
part of nf-core. It is also unrelated to the 2017 web tool
[ResistoMap](https://doi.org/10.1101/070714), which maps the human gut resistome.
