

## 1. What sort of data is it? What sort of information does it offer us?

It is a discovery platform containing knowledge database focused on human gene-disease associations and variant-disease associations: It links human genes and genomic variants to specific diseases, clinical phenotypes, and normal/abnormal traits.

---
## 2. When and where was it published? Was it published?

Yes it was published in January 2017 in Nucleic Acids Research and a preprint of 2026 update was available on bioRxiv on 5th January 2026.

---
## 3. Is this annotation set updated regularly or is it a static source?

It is updated quarterly according to their website. It uses something called NLP pipeline to get the genomic data from the published articles.

---
## 4. Where can I find this data?

The main platform and web interface is: https://www.disgenet.com/
You can also access it through an R package: disgenet2r.

---
## 5. How is the data formatted and released? Does it exist in some sort of standard file format?

The data is released in:

CSV/TSV for easy parsing in R or Python via the web interface and JSON through their API. 

---
## 6. What identifiers are associated with these annotations?

Genes: Mapped using NCBI Gene IDs, UniProt IDs, Ensembl IDs, and official HGNC Symbols.

Diseases & Traits: Standardized using UMLS (Unified Medical Language System) Concept Unique Identifiers (CUIs). These CUIs allow cross-referencing to other major disease vocabularies like MeSH, OMIM, Disease Ontology (DO), Human Phenotype Ontology (HPO), and ICD-10.

Variants: Mapped using dbSNP IDs.

---
## References 

Janet Piñero, Àlex Bravo, Núria Queralt-Rosinach, Alba Gutiérrez-Sacristán, Jordi Deu-Pons, Emilio Centeno, Javier García-García, Ferran Sanz, Laura I. Furlong, DisGeNET: a comprehensive platform integrating information on human disease-associated genes and variants, Nucleic Acids Research, Volume 45, Issue D1, January 2017, Pages D833–D839, https://doi.org/10.1093/nar/gkw943

Janet Piñero, Juan Manuel Ramírez-Anguita, Josep Saüch-Pitarch, Francesco Ronzano, Emilio Centeno, Ferran Sanz, Laura I Furlong, The DisGeNET knowledge platform for disease genomics: 2019 update, Nucleic Acids Research, Volume 48, Issue D1, 08 January 2020, Pages D845–D855, https://doi.org/10.1093/nar/gkz1021

Janet Piñero, Núria Queralt-Rosinach, Àlex Bravo, Jordi Deu-Pons, Anna Bauer-Mehren, Martin Baron, Ferran Sanz, Laura I. Furlong, DisGeNET: a discovery platform for the dynamical exploration of human diseases and their genes, Database, Volume 2015, 2015, bav028, https://doi.org/10.1093/database/bav028