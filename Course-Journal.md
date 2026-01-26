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
Jan 26, 2026
Working on GEO exploration activity 
- Includes some R related side quests as well
### Namespace (R Packages by Wickham H. ch10.2)
- search path system in R (ch10.3)
- difference between attaching vs loading a packge (ch10.4)
