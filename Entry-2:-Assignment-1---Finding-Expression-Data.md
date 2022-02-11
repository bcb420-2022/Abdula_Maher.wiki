## Entry Date: February 10, 2022


## Objective
To obtain a RNA-seq dataset from GEO that meets the following criteria: (i) performed on human samples, (ii) associated with a study, (iii) has a counts file, (iv) has at least 3 replicates per sample.

## Estimated duration
Estimated: 2 hours

Actual time: 3.5 hours

## Procedure
1. Run the BCB420 Docker instance: `docker run -e PASSWORD=bcb420 --rm `
  -v ${PWD}:/home/rstudio/projects -p 8787:8787 `
  risserlin/bcb420-base-image:winter2022`
2. Create a new R notebook titled obtain_data.
3. Follow the code format from **Lecture 3.2 - Finding Expression Data** to query on recent (<= 5 years old) datasets on Acute Myeloid Leukemia from human samples, with RNA-seq data, at least 3 sample replicates, and a supplementary read count file.

## Documentation
**Chosen Dataset**

[GSE128603](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE128603) [(study)](https://pubmed.ncbi.nlm.nih.gov/31048683/) was chosen as the dataset for Assignment 1 and for the remaining assignments in the course. It contains RNA-seq data from AML patients with NPM1 mutation at disease diagnosis and relapse.


**Code**

The R Notebook accompanying this exercise can found in the Assignment 1 folder in my GitHub repo or [here.](https://github.com/bcb420-2022/Abdula_Maher/blob/main/Assignment%201/obtain_data.Rmd)

## Conclusion
The procedure set out in Lecture 3 - Finding Expression Data was followed to query and identify the [GSE128603](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE128603) from the GEO database. It was a helpful exercise that allowed me to get comfortable using the GEOmetadb and Bioconductor packages.

## Notes / Outlook for future tasks
* I ran into errors while downloading the latest data from GEO as a SQLite file. After spending some time looking at the errors, I realized that I did not have enough free space on my hard drive. As such, I need to be mindful about my disk space while completing future tasks.
* During the query of the available data, I knew I wanted to focus on AML samples and focus on the difference between relapse, chemotherapy resistance, and diagnosis. While I did find a dataset that compared samples pre and post chemotherapy resistance, it had a RAW dataset, therefore making it inadmissible.
* I narrowed down my choices to [GSE133112](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE133112) and [GSE128603](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE128603), ultimately choosing the latter after reading the study associated with the dataset. In addition, since NPM1 is a important prognostic marker for AML, I was excited to dive into this dataset.

## References
Isserlin, R. (n.d.). Lecture 3 - Finding Expression Data. BCB420 - Computational Systems Biology.

Zhu Y, Davis S, Stephens R, Meltzer PS, Chen Y. GEOmetadb: powerful alternative search engine for the Gene Expression Omnibus. Bioinformatics. 2008 Dec 1;24(23):2798-800. doi:10.1093/bioinformatics/btn520. Epub 2008 Oct 7. PubMed PMID:18842599; PubMed Central PMCID: PMC2639278.