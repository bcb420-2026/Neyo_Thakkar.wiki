## Week 04 - Dataset Cleaning and ID Mapping

### HGNC Symbol Mapping
---
My dataset used gene symbols as row identifiers. It was unclear what the authors had used to annotate this so I had to work backwards to find ensemble ids for them and see if the entries were indeed valid HGNC.

<details>
<summary><b>Click to view Mapping Strategy</b></summary>

Since BioMart returns all possible matches without prioritization, I initially put in a priority system: 

1.  Biotype Priority: protein_coding > lncRNA > pseudogene > etc:

biotype_priority <- c(
  "protein_coding" = 1, "lncRNA" = 2,
  "transcribed_unprocessed_pseudogene" = 3,
  "transcribed_processed_pseudogene"   = 4,
  "transcribed_unitary_pseudogene"      = 5,
  "processed_pseudogene" = 6, "unprocessed_pseudogene" = 7,
  "unitary_pseudogene" = 8, "miRNA" = 9,
  "snRNA" = 10, "snoRNA" = 11, "rRNA" = 12,
  "TEC" = 13
)



2.  Assembly Filter: Only kept genes on the Primary Assembly and removed all alternative scaffolds, which are basically highly variable regions and difficult to map.
3.  Sex Chromosomes: If there was still a tie then I preferred the X chromosome version for consistency. 
4.  Final Tiebreaker: If a tie still remained (same chromosome + biotype + assembly), I selected the lowest alphabetical Ensembl ID so at least it's reproducible.

There were a surprising amount of ids that mapped to the same ids:

<img width="973" height="449" alt="image" src="https://github.com/user-attachments/assets/2e2ecd39-062d-46da-8f54-26862be23474" />

</details>



### Data Normalization & Visualization

---

This was more of just “black-box”, I understood what I was doing but a lot of the functions in the edgeR package made it more of a “plug and play” type scenario. 

I calculated log2-CPM values to stabilize variance across the dynamic range of expression. In the initial exploration, There was a heavy tail around at -5, which was the noise of genes with zero counts (priorcount added a small value so you dont get an error when you do log(0)).

After filtering TMM normalization was done and the heavy left tail disappeared, the dataset was ready for DE analysis.

### Errors
---
1) The struggle with mapping backwards, the priority list was basically discarded and anything that didn’t add through primary assembly and valid HGNC symbols were thrown out. A rescue was done to find other older aliases and a decent chunk was recovered. 

