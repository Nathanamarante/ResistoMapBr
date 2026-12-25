# ResistoMapBr

**Planned rewrite of [ResistoMap](https://github.com/Nathanamarante/ResistoMap): antimicrobial resistance
determinants in public *Salmonella enterica* genomes from Brazil, as a reproducible pipeline.**

![Status](https://img.shields.io/badge/status-planned%2C%20not%20started-lightgrey)

> **Status: not started.** As of December 2026 there is no code in this repository. It is where the analysis
> first attempted in [ResistoMap](https://github.com/Nathanamarante/ResistoMap) will be rewritten from scratch.
> ResistoMap itself is discontinued and stays public as a record of where the work started.

---

## Where this comes from

ResistoMap was a coursework project: a single Google Colab notebook that screened 716 public *S. enterica*
genomes from Brazil for resistance genes, with BLASTn against 75 reference sequences from CARD.

Its outputs were then audited against NCBI's own AMRFinderPlus calls for the same assemblies. The audit found
problems that cannot be patched in place:

- **Low sensitivity.** The screen recovers 692 of 2,064 acquired resistance determinants, 33.5%, across the
  675 genomes that could be compared.
- **Intrinsic genes counted as resistance.** Eight of the mean 10.1 "resistance genes" per genome are
  intrinsic chromosomal genes of *S. enterica*, expected in essentially every genome.
- **Alleles counted as genes.** The 43 "distinct genes" reported collapse to at most 19 detection patterns.
- **Not reproducible.** The notebook runs only on the author's Google Drive, with no pinned versions.

The full list, with the evidence for each item, is in the
[Known issues](https://github.com/Nathanamarante/ResistoMap#known-issues) section of the ResistoMap README.

---

## What is planned

- **AMRFinderPlus as the caller**, so that allele naming, point mutations and the intrinsic/acquired
  distinction come from a curated source. The BLAST screen will be kept as a second, independent method, and
  the agreement between the two reported as a result in its own right.
- **Nextflow and containers**, with every tool and database version pinned and recorded.
- **A declared cohort**: export date, filters and accession list versioned here, and the data downloaded by the
  pipeline instead of committed.
- **Tests and continuous integration**, with a small test cohort that runs in minutes.
- **Named analysis decisions**: acquired determinants only, one call per locus, an explicit definition of
  multidrug resistance, collection date instead of record creation date.

The longer-term aim is a tool that anyone can run on their own genomes, not only on this cohort.

None of this exists yet. This page will be replaced by real documentation when the first milestone lands.

---

## Em português

**Situação: não iniciado.** Em dezembro de 2026 este repositório ainda não tem código. É aqui que a análise
feita no [ResistoMap](https://github.com/Nathanamarante/ResistoMap) será reescrita do zero. O ResistoMap foi um
projeto de disciplina, está descontinuado e segue público como registro de onde o trabalho começou.

A auditoria dos resultados dele contra as chamadas do AMRFinderPlus do próprio NCBI mostrou problemas que não
se resolvem com remendo: o rastreio recupera 33,5% dos determinantes adquiridos, oito dos 10,1 "genes de
resistência" médios por genoma são genes cromossômicos intrínsecos, e o notebook só roda no Google Drive do
autor. A lista completa está na seção
[Problemas conhecidos](https://github.com/Nathanamarante/ResistoMap/blob/main/README.pt.md#problemas-conhecidos).

O plano é um pipeline reprodutível: AMRFinderPlus como chamador, Nextflow com contêineres e versões fixadas,
coorte declarada e baixada pelo próprio pipeline, testes e integração contínua. A meta de longo prazo é uma
ferramenta que qualquer pessoa possa rodar nos próprios genomas.

---

**Author:** Nathan Bryce Amarante de Sá ([@Nathanamarante](https://github.com/Nathanamarante))
