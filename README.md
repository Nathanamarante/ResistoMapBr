# ResistoMapBr

**Rewrite of [ResistoMap](https://github.com/Nathanamarante/ResistoMap): antimicrobial resistance
determinants in public *Salmonella enterica* genomes from Brazil, as a reproducible pipeline.**

![Status](https://img.shields.io/badge/status-in%20progress-yellow)

> **Status: in progress.** The analysis first attempted in
> [ResistoMap](https://github.com/Nathanamarante/ResistoMap) is being rewritten here from scratch. No code has
> been published yet: the work is paused for the end-of-year holidays (December 2026) and resumes after them.
> ResistoMap itself is discontinued and stays public as a record of where the work started.

---

## Where this comes from

ResistoMap was a coursework project: a single Google Colab notebook that screened 716 public *S. enterica*
genomes from Brazil for resistance genes with BLASTn, using 75 reference sequences from CARD as queries. BLAST+
was its only search tool; no dedicated resistance-gene caller was used.

A review made in December 2026 found problems that cannot be patched in place:

- **Low sensitivity.** Set against the resistance genotypes NCBI publishes for the same assemblies, the screen
  detects 705 of 2,062 acquired resistance determinants (34%) in the 675 genomes that could be compared.
- **Chromosomal genes counted as resistance.** 7.7 of the mean 10.1 "resistance genes" per genome are
  chromosomal genes found in 93.6% to 100% of the genomes analysed.
- **Alleles counted as genes.** The 43 "distinct genes" reported are 19 distinct detection patterns, and most
  of the allele names are not the allele present.
- **A cohort that is not a sample.** Every assembly that can be identified comes from the first 775 of the
  4,561 accessions listed, the oldest part of the collection.
- **Not reproducible.** The notebook can be run only on the author's Google Drive, with no pinned versions.

The full list, with the evidence for each item and a script that recomputes the counts from the committed
tables, is in the [Known issues](https://github.com/Nathanamarante/ResistoMap#known-issues-december-2026-review)
section of the ResistoMap README.

---

## What is planned

- **AMRFinderPlus as the caller**, so that allele naming, point mutations and the handling of intrinsic genes
  come from a curated source. ResistoMap never used it. The BLAST screen will be kept as a second, independent
  method, and the agreement between the two reported as a result in its own right.
- **Nextflow and containers**, with every tool and database version pinned and recorded.
- **A declared cohort**: export date, filters and accession list versioned here, and the data downloaded by the
  pipeline instead of committed.
- **Tests and continuous integration**, with a small test cohort that runs in minutes.
- **Named analysis decisions**: acquired determinants only, one call per locus, an explicit definition of
  multidrug resistance, collection date instead of record creation date.

The longer-term aim is a tool that anyone can run on their own genomes, not only on this cohort.

None of this has been published yet. This page will be replaced by real documentation when the first milestone
lands.

---

## Em português

**Situação: em andamento.** A análise feita no [ResistoMap](https://github.com/Nathanamarante/ResistoMap) está
sendo reescrita aqui do zero. Nenhum código foi publicado ainda: o trabalho está em pausa durante as festas de
fim de ano (dezembro de 2026) e será retomado em seguida. O ResistoMap foi um projeto de disciplina, está
descontinuado e segue público como registro de onde o trabalho começou.

A única ferramenta de busca do ResistoMap foi o BLAST+; nenhuma ferramenta dedicada à identificação de genes
de resistência foi usada. Uma revisão feita em dezembro de 2026 mostrou problemas que não se resolvem com
remendo: em comparação com os genótipos de resistência que o NCBI publica para as mesmas montagens, o rastreio
detecta 34% dos determinantes adquiridos (705 de 2.062, nos 675 genomas comparáveis); em média, 7,7 dos 10,1
"genes de resistência" por genoma são genes cromossômicos, encontrados em 93,6% a 100% dos genomas analisados;
os 43 "genes distintos" são 19 padrões de detecção, e a maioria dos nomes de alelo não corresponde ao alelo
presente; toda montagem que pode ser identificada vem dos primeiros 775 dos 4.561 acessos listados, a parte
mais antiga da coleção; e o notebook só pode ser executado no Google Drive do autor. A lista completa está na
seção [Problemas
conhecidos](https://github.com/Nathanamarante/ResistoMap/blob/main/README.pt.md#problemas-conhecidos-revisão-de-dezembro-de-2026).

O plano é um pipeline reprodutível: AMRFinderPlus como ferramenta de identificação dos genes, Nextflow com
contêineres e versões fixadas, coorte declarada e baixada pelo próprio pipeline, testes e integração contínua.
A meta de longo prazo é uma ferramenta que qualquer pessoa possa rodar nos próprios genomas.

---

**Author:** Nathan Bryce Amarante de Sá ([@Nathanamarante](https://github.com/Nathanamarante))
