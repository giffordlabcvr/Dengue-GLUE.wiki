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

#### 2. Generate a Phylogeny for DENV1

```
GLUE> module denvNucsRaxmlPhylogenyGenerator generate nucleotide phylogeny AL_UNC_DENV1_YALE -a -o trees/denv1ReferencePhylogenyYale.tree NEWICK_BOOTSTRAPS

```

-   This command instructs the `denvNucsRaxmlPhylogenyGenerator` module to generate a nucleotide phylogeny for the alignment `AL_UNC_DENV1_YALE`.
-   The `-a` option specifies that an alignment is being used.
-   `-o trees/denv1ReferencePhylogenyYale.tree` defines the output file path where the resulting phylogeny will be stored in Newick format, including bootstrap values (`NEWICK_BOOTSTRAPS`).

The output phylogeny will be saved as `trees/denv1ReferencePhylogenyYale.tree`, which can later be used for further analysis or visualization.

### Module Commands Overview

The `denvNucsRaxmlPhylogenyGenerator` module comes with several useful commands for managing the configuration and performing operations:

-   **Configuration Management:**

    -   `list resource` - List stored file resources.
    -   `load configuration` / `save configuration` - Load or save the module configuration from/to a file.
    -   `show configuration` - Display the current module configuration.
-   **Property Management:**

    -   `set property` / `show property` / `unset property` - Set, display, or remove a property in the module configuration.
    -   `create property-group` / `delete property-group` - Create or delete a property group in the configuration.
-   **File System Utilities:**

    -   `file-util delete-file`, `list-files`, `make-directories`, etc., for managing files and directories.
-   **Phylogeny Generation:**

    -   `generate nucleotide phylogeny` - Generate a RAxML phylogeny using a nucleotide alignment.
    -   `generate amino-acid phylogeny` - Generate a RAxML phylogeny using an amino acid alignment.

With these commands, the module provides a flexible and configurable way to handle phylogenetic analysis in GLUE.



#### 2\. Generate a Phylogeny for All DENV Sequences


### Rerooting phylogenies


### Exporting annotations for **[FigTree](https://github.com/rambaut/figtree/)**.