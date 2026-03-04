## g:Profiler Enrichment Analysis

<details>
<summary><b>Click to view Parameters</b></summary>

* Organism: Humans (Homo Sapiens)
* Significance Threshold: Benjamini-Hochberg (<0.05)
- Checked off:
    - GO biological process
    - No electronic GO annotations
    - Reactome
    - WikiPathways

version: e113_eg59_p19_6be52918

date: 3/3/2026, 10:32:10 PM

organism: hsapiens

</details>

--- 

1. What is the top term returned in each data source?

GO: Biological Process: immune system process

Reactome: Immune System

WikiPathways: TYROBP causal network in microglia

--- 

2. How many genes are in each of the above genesets returned?

Top GO:BP term size: 2190 genes
 
Reactome term size: 2085 genes

WikiPathways term size: 60 genes

--- 

3. How many genes from our query are found in the above genesets?

GO:BP intersection:  265 genes

Reactome intersection: 218 genes

WikiPathways intersection: 27 genes

---

4. Change g:profiler settings so that you limit the size of the returned genesets (between 5 and 200). Did that change the results?

Yes. the broad term like immune system got filtered out. The results become much more specific and likely biologically meaningful to the actual pathways involved.

---

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

The top GO terms contain Proliferative subtype while the top WikiPathways and Reactome contain Immunoreactive subtype. However, when taking a closer look at the full GO terms: "regulation of mononuclear cell proliferation" - mononuclear cells usually refer to immune cells so the Immunoreactive subtype dominates. 

---

Bonus: Is TFEC found annotated in any of the pathways returned by g:profiler for our query?

Nope. TFEC is not found in any of the pathways after the 5-200 term filter was applied. (Downloaded the .csv and did ctrl-F)
