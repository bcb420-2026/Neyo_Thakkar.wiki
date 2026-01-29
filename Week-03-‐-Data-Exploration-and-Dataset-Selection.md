## Week 03 - Data Exploration and Dataset Selection

### Dataset Choice: GSE198568
I selected **GSE198568: Full-length transcriptome sequencing reveals gene expression signatures in human soft tissue sarcomas.**

### Script Tweaks
---
I changed the search scripts so it includes compressed file names. My dataset didn't pass a few later filters because the supplementary files were bundled in a .TAR file: 

1) I updated the LIKE operator from %ovarian% to %Sarcoma%.

2) I noticed my dataset was initially being filtered out by the supplementary file check. I modified grep to include TAR and raw.

### Errors & Troubleshooting
---
1) Error: bad_weak_ptr during dbConnect

Fix: re-ran the connection block.

```{r}
library(DBI)
library(RSQLite)
con <- dbConnect(SQLite(), 'GEOmetadb.sqlite')
```

2) Error: no such table: gse

Fix: See working directory "getwd()" and if the GEOmetadb.sqlite is in the same directory as the markdown file. If not, move it there