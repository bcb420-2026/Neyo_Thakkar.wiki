## Week 05 - Differential Expression 


### MDS Plot 
---
Saw that the knockdown (different shRNA constructs but had same targets) went in opposite directions on Dim 1 of sh1 went left, while sh2 went right. Controls were together in the middle, but the replicates in each group were packed tightly, so it wasn't random noise but a real biological event likely from off-target effects from the two different shRNA constructs hitting different genes. 

### Model Redesign
---
Originally had the design matrix as just `~ condition`, but after the MDS result I changed it to `~ shRNA + condition` so the model accounts for construct specific off-target effect after talking to Professor Isserlin.

### DE Results
---
Used quasi-likelihood F-test with BH correction (FDR < 0.05) and a fold-change cutoff of |log2FC| > 1 like it was shown in-class. The knockdown gene made the cutoff, so it was used as a positive control. 

### Errors
---
1) Figured out how to deal with shRNA effects using  `~ shRNA + condition`.
2) Heatmap looked off because I was using raw logCPM instead of Z-scored values.
3) I kept getting different values in the final matrix but it was mainly due to:  

`gene_counts <- gene_counts[1:(n_raw - 5), ]
n_raw <- n_raw - 5 `

I was trying to remove the summary statistics but deleting the last 5 rows repeatedly. Run the whole pipeline start to finish, no chunks.

4) I added inline R expression in the assessment parts so it would always be correct based on what the run would show at that time, even if the ensemble was updated (I know questions about reproducibility so I didn’t use them when stating final conclusion)

