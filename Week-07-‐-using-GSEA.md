## Week 07 - GSEA Practice

### GSEA Parameters

---

<details>
<summary><b>Click to view Parameters</b></summary>

* Ranked list (Provided): MesenvsImmuno_RNASeq_ranks.rnk
* Gene sets database: downloaded the `Human_GOBP_AllPathways_noPFOCR_no_GO_iea_September_01_2025_symbol.gmt` from Bader Lab website. Removes computationally predicted annotations.
* Collapse/Remap to genes: `No_Collapse` (it contains HGNC symbols)
* Maximum gene set size (200): Filters out massive pathways that tell you very little about the biological changes occurring.
* Minimum gene set size (15): Filters out extremely small pathways to reduce noise
* Gene set permutation: 2000 (was told in class its the standard) 
</details>

### Positive Scores

---

Based on the `na_pos` in enrichment report:

* Top Gene Set: `HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION`
* Nominal p-value: 0.000
* Enrichment Score (ES): 0.86
* Normalized Enrichment Score (NES): 2.58
* False Discovery Rate (FDR): 0.000
* Genes in Leading Edge: 85 genes (The gene set has 152 total genes, and the leading edge tags = 56%. 152 × 0.56 ≈ 85).
* Top gene associated with this geneset: FBN1

### Negative Scores

---

Based on the `na_neg` in enrichment report:

* Top Gene Set: `HALLMARK_INTERFERON_ALPHA_RESPONSE`
* Nominal p-value: 0.000
* Enrichment Score (ES): -0.85
* Normalized Enrichment Score (NES): -2.91
* False Discovery Rate (FDR): 0.000
* Genes in Leading Edge: 59 genes (The gene set has 82 total genes, and the leading edge tags = 72%. 82 × 0.72 ≈ 59).
* Top gene associated with this geneset: `GBP4` (THE ONE AT BOTTOM, or if literally top then that's the lowest expressed gene: `PROCR`).

### Errors

---

1. Warning: Duplicate row identifiers in ranked list. - the program arbitrarily chose one over the other, hopefully wont happen in my actual dataset since in A1 I implemented no duplicates. 

2. Tried to `run GSEA` instead of `run GSEAPreranked`: since I am using my preranked and my own .gmt file from class I need to run the preranked GSEA, otherwise I get:

 `---- Full Error Message ----`

`No templates specified.  Please load a CLS file and choose the phenotype labels.`