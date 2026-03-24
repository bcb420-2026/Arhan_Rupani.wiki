I will use this document as lab journal to write about my progress and make notes throughout the duration of this course.

- in the homework assignment for docker I was able to write the docker file successfully and was also able to create the matrix and the desk object in R, however I ran into problems when using the DESeq() function :(
Not sure how to fix that so I will ask about it to the prof + read more about deseq2 and dge in general

### Command to start a container from BCB430 image
```
docker run -e PASSWORD=changeit --rm -v /Users/arhanrupani/Desktop/Winter_26/BCB420:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2026-arm64
```

### R functions notes

- search() shows which ones are currently loaded.
- mode() returns the mode of an object
- typeof() returns its type
- class() tells you what class it belongs to
- The seq() function is a flexible, generic way to generate sequences
seq(from=2, to=6, by=2) 
- order()


***

## Working on GEO exploration activity (Jan 26, 2026)
- Includes some R related side quests as well
### Namespace (R Packages by Wickham H. ch10.2)
- search path system in R (ch10.3)
- difference between attaching vs loading a packge (ch10.4)

### Learning SQLite
- https://dept.stat.lsa.umich.edu/~jerrick/courses/stat506_f24/07-sql.html#left-right-outer-joins. 
Great resource to learn SQLite in R, very similar to prof's worksheet. 
- Left join prioritizes the left table rows and right join priotizes right table rows
- If one or more rows of the same elemnt present in joining then both the rows are kept




***

## Assignment 1

Useful functions learnt:
R
- paste0()
- substring()
- writeLines()

Bash
- while loop
- IFS

Fun future TODOs: 
- look into sparse matrices from the matrix package
- learn how to control the yaxis spacings 

Consistent guide for myself: \
- First line of any code block is a comment
about what the whole block does 
- Other comments inside the block specify what a given block og code does 
- The last comment in the block specifies the state of the 
- Default directory presumed at the start of each code block is "/home/rstudio/projects"

***

Annotations sources - journal entry



***
Gprofiler - journal entry




***
GSEA - journal entry



***
Assignment 2 entries

Thresholded over-representation analysis

With your significantly up-regulated and down-regulated set of genes run a thresholded gene set enrichment analysis

- Which method did you choose and why?
- What annotation data did you use and why? What version of the annotation are you using?
- How many genesets were returned with what thresholds?
- Run the analysis using the up-regulated set of genes, and the down-regulated set of genes separately. How do these results compare to using the whole list (i.e all differentially expressed genes together vs. the up-regulated and down regulated differentially expressed genes separately)?

Present your results with the use of tables and screenshots. All figures should have appropriate figure legends.
If using figures create a figures directory in your repo and make sure all references to the figures are relative in your Rmarkdown notebook.

- how does the try and catch in r work?
- gmt files stand for gen matrix transposed files which are a standardized waky to store gene-sets/pathways

Ran ORA using g:Profiler with GO:BP, WikiPathways, and Reactome. Used exclude_iea = TRUE to keep annotations high-quality. Checked the version info for all three sources programmatically. Noticed that running ORA on the combined vs. split (up/down) gene lists gave noticeably different numbers of significant terms — the combined list was most permissive. Thought about using Jaccard similarity to formally compare the three result sets but decided it was out of scope.

Tried running GSEA from R using the CLI but kept hitting errors I couldn't resolve. Eventually switched to the desktop GUI which worked fine. Used the C5 MsigDB geneset (c5.all.v2026.1.Hs.symbols.gmt). Generated the .rnk file using log10(p_val) * sign(avg_log2FC) as the ranking metric. Loaded the output TSV files back into R for display.

Built the enrichment map in Cytoscape using permissive thresholds (p < 0.05, FDR < 0.25, overlap = 0.5). Used AutoAnnotate to cluster and label the network. The two major themes that emerged — ribosomal biogenesis/translation and growth factor receptor signaling — were consistent with what came out of ORA, which was reassuring. Could not get meta-cluster labels to display in the collapsed network view despite several attempts.

Found literature supporting the ribosomal biogenesis finding in AML specifically (Chen et al., Robichaud et al.). The translation theme was the most dominant and novel finding relative to the original paper's analysis. Still need to fill in the TODO for the side-by-side ORA vs GSEA comparison table before final submission.


***
Assignment 3 (presentation notes)

Objective is to communicate:
1. Workflow
2. key findings
3. Interpretations

presentation must be based on the ranked data and enrichment analysis performed in Assignment #1 and 2.

Introduction:
Clearly explains the biological question, dataset, and motivation
- [] Brief summary of dataset
- [ ] normalization / pipeline (DEG selection, log norm, etc etc)
- [ ] (Assignment 1 stuff)

Methods: 
- [ ] Non-thresholded enrichment analysis approach
- [ ] gene sets used
- [ ] versions 
- [ ] citations.

Results:

- [ ] Summary of enrichment results.
- [ ] Cytoscape visualization (enrichment map screenshot, thresholds used).
- [ ] Major themes and interpretation.

Comparison: 
- [ ] How do these results differ from thresholded analysis in Assignment #2?
- [ ] Key insights: Biological relevance, literature support.
- [ ] Optional deep dive: Post-analysis (TFs, miRNAs, drugs) or detailed pathway view.
