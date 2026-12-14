# Genomics studies (Dec 2026 – current)

## Study 1: Genomic placement and host-gene context of human and mouse miRNAs

This study looks at every miRBase microRNA locus in **human (*Homo sapiens*, GRCh38)** and **mouse (*Mus musculus*, GRCm39)**. It asks three questions:

1. **Where are the miRNA genes?** Precursor (hairpin) loci are counted per chromosome for each species.
2. **What kind of gene are they in?** Each hairpin is assigned to one of the four transcription-unit (TU) categories from Rodriguez et al. (2004): intronic or exonic, in a protein-coding or a non-coding host.
3. **Is this conserved between human and mouse?** Sequences are compared all against all. For conserved pairs, the analysis checks the host gene, the neighbouring genes (synteny), the TU category, and the pathways the host genes are enriched for.

The whole analysis is one Jupyter notebook, [`notebooks/mirna_rnacentral_four_categories.ipynb`](notebooks/mirna_rnacentral_four_categories.ipynb). It runs top to bottom in Google Colab, and the notebook in this repo keeps the outputs from that run.

### Data sources

| Source | Used for | Version |
|---|---|---|
| [RNAcentral](https://rnacentral.org) public PostgreSQL database | miRBase loci, genomic coordinates, sequences | Release 28 (Oct 2026) |
| [Ensembl](https://www.ensembl.org) GTF gene annotation | Host genes, exons and neighbouring genes | Release 116 |
| [g:Profiler](https://biit.cs.ut.ee/gprofiler/) | Pathway enrichment (GO:BP, Reactome, KEGG) | Web API, queried at run time |

The notebook connects with the read-only credentials that RNAcentral [publishes for public use](https://docs.rnacentral.org/database). It contains no private keys. [`docs/rnacentral_schema.webp`](docs/rnacentral_schema.webp) is a diagram of the RNAcentral database tables, kept for reference.

### Key results

**miRBase loci pulled from RNAcentral**

| | Human | Mouse |
|---|---:|---:|
| miRBase accessions | 4,573 | 3,212 |
| Precursor (hairpin, `MI…`) | 1,917 | 1,234 |
| Mature (`MIMAT…`) | 2,656 | 1,978 |

**Four-category classification of hairpin loci on primary chromosomes** (same-strand host only)

| Category | Human | Mouse |
|---|---:|---:|
| Coding TU, intronic miRNA (Direct/co-expression I) | 770 (48.2%) | 732 (59.7%) |
| Non-coding TU, intronic miRNA (Co-regulatory II) | 319 (20.0%) | 112 (9.1%) |
| Coding TU, exonic miRNA (Direct/co-expression II) | 314 (19.6%) | 238 (19.4%) |
| Non-coding TU, exonic miRNA (Co-regulatory I) | 196 (12.3%) | 144 (11.8%) |
| *No annotated same-strand host (not in the percentages)* | *493* | *306* |

**Human vs mouse conservation**

- **Hairpins:** 296 of 1,917 human hairpins have a conserved, highly conserved or identical mouse match (14 identical).
- **Mature miRNAs:** 833 of 2,656 human mature miRNAs are conserved (304 identical). Only 20.9% share an identical seed (nt 2–8) with their best mouse hit.
- **Naming:** 44 conserved hairpins and 361 conserved mature miRNAs have different names in the two species, so matching by name alone would miss them.
- **Genomic setting:** of 300 conserved hairpin pairs, 54.0% sit in the same (orthologous) host gene and 67.3% fall in the same TU category. The median synteny score is 0.71.
- **Pathways:** 135 enriched pathway terms are shared between human and mouse within the same category. Most of them (92) are in the coding-intronic category.

The thresholds and scoring are explained in the notebook's markdown cells (sections 5b and 5c).

### Figures

All figures are in [`figures/`](figures/). The high-resolution PNGs are the files the notebook saved. [`figures/notebook_inline/`](figures/notebook_inline/) holds the lower-resolution copies that were embedded in the notebook's cell outputs.

| | |
|---|---|
| **Fig. 1:** Precursor loci per chromosome, human vs mouse | ![](figures/fig1_loci_per_chromosome_columns.png) |
| **Fig. 2:** Each chromosome's share of loci (slices under 3% grouped as *Other*) | ![](figures/fig2_share_by_chromosome_pies.png) |
| **Fig. 3:** Cumulative share, chromosomes ranked largest to smallest | ![](figures/fig3_cumulative_share_by_chromosome.png) |
| **Fig. 4:** Best-hit sequence similarity, human vs mouse | ![](figures/fig4_sequence_similarity_hsa_vs_mmu.png) |
| **Fig. 5:** Synteny scores of conserved hairpin pairs, split by whether the host gene is conserved | ![](figures/fig5_synteny_conserved_pairs.png) |

### Output tables

All tables are CSV files in [`results/tables/`](results/tables/). Files starting with `hsa_` are human and `mmu_` are mouse. [`results/mirna_outputs.zip`](results/mirna_outputs.zip) is the original download of all outputs from the notebook run.

| File | Contents |
|---|---|
| `{hsa,mmu}_mirbase_loci_rnacentral.csv` | Raw export: one row per miRBase accession × genomic placement |
| `{hsa,mmu}_nonprimary_placements.csv` | Placements on patches, alt haplotypes and unplaced scaffolds, kept out of the counts |
| `{hsa,mmu}_chromosome_summary.csv` | Per-chromosome counts, strand split, median hairpin length, share of loci |
| `{hsa,mmu}_precursors_classified.csv` | Every hairpin with its host gene(s) and four-category assignment |
| `{hsa,mmu}_four_category_summary.csv` | Category counts and proportions |
| `{hsa,mmu}_category_by_chromosome.csv` | Category counts per chromosome |
| `{hsa,mmu}_mirbase_sequences.csv` | Precursor and mature sequences (RNA alphabet), lengths and seeds |
| `hsa_mmu_precursor_sequence_comparison.csv` | Each human hairpin's best mouse match and its conservation level |
| `hsa_mmu_mature_sequence_comparison.csv` | Same, for mature miRNAs, with seed match |
| `{hsa,mmu}_precursors_genomic_context.csv` | Host genes and the 3 nearest protein-coding neighbours on each side |
| `hsa_mmu_conserved_precursor_pairs_context.csv` | Conserved pairs: same host gene, same category, synteny score |
| `hsa_mmu_category_crosstab_sequence_matched.csv` | Human category × mouse category for conserved pairs |
| `host_gene_pathway_enrichment.csv` | g:Profiler enrichment per species and category |
| `host_gene_pathways_shared_hsa_mmu.csv` | Terms significant in both species for the same category |

### Reproducing the analysis

1. Open the notebook in [Google Colab](https://colab.research.google.com/) or any Jupyter environment with Python 3.
2. Run all cells in order. The notebook installs `psycopg2-binary` and `rapidfuzz` itself, and also uses `pandas`, `numpy`, `matplotlib` and `requests`.
3. You need outbound network access to the RNAcentral database (port 5432), the Ensembl FTP site and the g:Profiler API. The two Ensembl GTF files are a few hundred MB together.

Results can change slightly with later RNAcentral or Ensembl releases. Both versions are pinned or recorded in the notebook.

### Repository layout

```
notebooks/   analysis notebook (with outputs)
figures/     saved figures; notebook_inline/ = images embedded in the notebook
results/     tables/ = all CSV outputs; mirna_outputs.zip = original bundle
docs/        reference material (RNAcentral schema diagram)
```

### Reference

Rodriguez A, Griffiths-Jones S, Ashurst JL, Bradley A. Identification of mammalian microRNA host genes and transcription units. *Genome Research* 14(10A):1902–1910 (2004). doi:10.1101/gr.2722704
