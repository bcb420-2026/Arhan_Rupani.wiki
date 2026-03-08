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