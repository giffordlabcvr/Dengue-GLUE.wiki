###  Welcome to the **Dengue-GLUE** User Guide!

Dengue-GLUE is a sequence-oriented resource for comparative genomic analysis of dengue virus (DENV), developed using the **[GLUE](https://github.com/giffordlabcvr/gluetools)** software framework.

**Dengue virus (DENV)** is a mosquito-borne flavivirus. It causes dengue fever, an endemic disease in tropical and subtropical regions worldwide. Dengue causes illness ranging from mild to severe forms like dengue hemorrhagic fever (DHF) and dengue shock syndrome (DSS).

GLUE is an open, integrated software toolkit designed for storing and interpreting sequence data. It supports the creation of bespoke **projects** that incorporate essential data items for comparative genomic analysis, such as sequences, multiple sequence alignments, genome feature annotations, and other associated data. Projects are loaded into the GLUE "engine," forming a **relational database** that [represents the semantic relationships between data items](https://github.com/giffordlabcvr/Dengue-GLUE/wiki/Core-Schema). This foundation supports systematic comparative analyses and the development of sequence-based resources.

### Key Features


- **Comprehensive Database**: Dengue-GLUE curates DENV feature definitions, genome-length reference sequences, alignments, and standardised metadata for all DENV serotypes and genotypes, as well as all major and minor lineages defined **[here](https://dengue-lineages.org)**. 

- **GLUE Framework Integration**: Built on the GLUE software framework, Dengue-GLUE offers an extensible platform for efficient, standardized, and reproducible computational genomic analysis of dengue virus.

- **Phylogenetic Structure**: Sequence data in Dengue-GLUE is organized in a phylogenetically-structured manner, allowing users to explore evolutionary relationships easily.

- **Rich Annotations**: Annotated reference sequences enable rigorous comparative genomic analysis related to conservation, adaptation, structural context, and genotype-to-phenotype associations.

- **Automated Genotyping**: Dengue-GLUE can perform automated genotyping of DENV sequences (including subgenomic sequences) following [recently proposed lineage nomenclature](https://dengue-lineages.org), via GLUE's [maximum likelihood clade assignment (MLCA) algorithm](https://doi.org/10.1186/s12859-018-2459-9).

- **Exploratory and operational**: The GLUE framework allows sequence-based resources to be used for exploratory work in a research setting, as well as more operational processes performed in a public health setting.

- **Extensible** This Dengue-GLUE base project can be extended with additional layers, openly available via GitHub. These include **[NCBI-Dengue-GLUE](https://github.com/giffordlabcvr/NCBI-Dengue-GLUE)**: which extends Dengue-GLUE through the incorporation of all DENV sequence data published in NCBI GenBank.

### Getting Started

To begin using Dengue-GLUE for comparative genomic analysis, follow these steps:

1. **Install GLUE**: First, install the GLUE software framework, which forms the foundation of Dengue-GLUE. You can either opt for a [[native installation]] or use [Docker](https://github.com/giffordlabcvr/Dengue-GLUE/wiki/Docker-Installation), depending on your preferences and system setup.
2. **Download the Dengue-Project**: Once GLUE is installed, download the Dengue-GLUE project, which contains the essential parvovirus sequences, annotations, and alignment data. 
3. **Create the Project**: Dengue-GLUE can be installed as prebuilt database, or constructed from scratch via a local project build process. The prebuilt database allows for quick setup, while the local build process allows for more customization.


