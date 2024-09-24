Native Installation
===================

1. **Install GLUE Software Framework**  If you haven't installed GLUE yet, follow the [GLUE native installation instructions](http://glue-tools.cvr.gla.ac.uk/#/installation) on the GLUE website.

2. **Download the NCBI-Dengue-GLUE Repository** Clone or download the Dengue-GLUE repository.

3. **Load the Prebuilt Database** A prebuilt version of the NCBI-Dengue-GLUE database is available in the repository, so you don’t need to build it locally. To load this database into your local MySQL system, use the following commands, adjusting to match your MySQL installation:

```
   gunzip ncbi-dengue-glue.sql.gz
   
   /usr/local/mysql/bin/mysql  --user=gluetools --password=glue12345 GLUE_TOOLS < ncbi-dengue-glue.sql
```

This will install a prebuilt project with all full length DENV sequences assigned and aligned.

Alternatively, if you prefer to build the project locally from scratch, follow these steps:

1. **Navigate to the Dengue-GLUE Directory** 

2. **Start the GLUE Command-Line Interpreter** 

3. **Build the Full Genome Extension Project** To build the extension project run the main build file as follows:

```
   Mode path: /
   GLUE> run file ncbiDengueProjectBuild.glue
```

This will build the project for all all full length sequences. 

3. **Build the  Sub-Genomic Sequence Extension**  To add all sub-genomic sequences run the sub-genomic sequence build file as follows:

```
   Mode path: /
   GLUE> run file ncbiDengueProjectBuildShortseqs.glue
```
