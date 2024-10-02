### Generating a Nucleotide Phylogeny Using the RAxml Module

The following command sequence shows how to generate a nucleotide phylogeny using a GLUE module configured to interact with RAxML. This example involves creating the module and using it to generate phylogenies for a specific dataset of Dengue virus sequences.

#### 1. Create a RAxML Phylogeny Generator Module

```
GLUE> create module -f modules/denvNucsRaxmlPhylogenyGenerator.xml
```

-   This command creates a new GLUE module for generating phylogenies using nucleotide sequences.
-   The `-f` option specifies the XML configuration file for the module. In this example, the file is `modules/denvNucsRaxmlPhylogenyGenerator.xml`.
-   After executing, GLUE confirms that the module has been created and sets the mode path to `/project/dengue`.

The newly created module has several management commands, which allow users to:

-   List, load, save, and display configuration.
-   Set, show, or unset properties in the configuration.
-   Validate the configuration.
-   Run batch commands or JavaScript programs from files.
-   Perform file system and data utility operations.
-   Generate both nucleotide and amino acid phylogenies.




#### 2\. Generate a Phylogeny for All DENV Sequences


### Rerooting phylogenies


### Exporting annotations for **[FigTree](https://github.com/rambaut/figtree/)**.