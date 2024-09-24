## Sequences contained within the project repository 

The 'sources' directory contains the following sequence sets:

* **ncbi-master-refseqs**: The 'master' references for each DENV serotype, in GenBank XML format

* **fasta-refseqs-yale-denv1**: Reference sequences for DENV1 lineages, in FASTA format.
* **fasta-refseqs-yale-denv2**: Reference sequences for DENV2 lineages, in FASTA format.
* **fasta-refseqs-yale-denv3**: Reference sequences for DENV3 lineages, in FASTA format.
* **fasta-refseqs-yale-denv4**: Reference sequences for DENV4 lineages, in FASTA format.

* **fasta-testseqs-denv1**: Test sequences for DENV1 lineages, in FASTA format.
* **fasta-testseqs-denv2**: Test sequences for DENV2 lineages, in FASTA format.
* **fasta-testseqs-denv3**: Test sequences for DENV3 lineages, in FASTA format.
* **asta-testseqs-denv4**: Test sequences for DENV4 lineages, in FASTA format.

## Downloading NCBI Sequences

To keep the repository lightweight, NCBI GenBank sequences are not included within it. Follow these steps to download the sequences:
To download sequences >= 5Kb in length run:

```
Mode path: /
GLUE> module dengueNcbiImporterGenBankLong import
```
To download sequences < 5Kb in length run:

```
Mode path: /
GLUE> module dengueNcbiImporterGenBankShort import
```

These commands will download the sequences into sources named ncbi-nuccore (for longer sequences) or ncbi-nuccore-short (for shorter sequences). The sequences will be exported as subdirectories in your current working directory.

Move the exported source folder containing the GenBank XML sequences to your preferred location on your hard drive.

Update the 'import sources' files of the corresponding GLUE project build to point to this new location:

i.e. `import source /path/to/directory/ncbi-nuccore-short`

For the longer sequences update [this file](https://github.com/giffordlabcvr/NCBI-Dengue-GLUE/blob/main/glue/dengueImportSources.glue).

For the shorter sequences update [this file](https://github.com/giffordlabcvr/NCBI-Dengue-GLUE/blob/main/glue/dengueImportSourcesShort.glue).