### Project Interaction Overview for GLUE Users

GLUE provides a *command-line interface* for interacting with the Dengue-GLUE project database, executing bioinformatics functions, and exporting results. This page explains how to navigate the GLUE environment, perform database queries, and export the data for further analysis.

### 1\. The GLUE Engine and Command Layer

The **GLUE engine** is a powerful tool for managing virus sequence data resources. Its command layer serves as the public interface, enabling users to manipulate data, extend the project's data schema, and integrate bioinformatics tools such as BLAST, RAxML, and MAFFT into their workflows.

Projects within GLUE are structured according to an underlying [data model](https://github.com/giffordlabcvr/Dengue-GLUE/wiki/Core-Schema), and users interact with data objects using a command-line interface (the GLUE console). The GLUE console operates based on the mode path, which reflects the current position within the data model. Depending on your position in the data model, different commands become available.

For example, in the root mode path (i.e. `Mode path: /`), the list command is available for listing projects.

```
Mode path: /
GLUE> list project 
+========+========================================+
|  name  |              description               |
+========+========================================+
| dengue | A GLUE project for Dengue virus (DENV) |
+========+========================================+
Projects found: 1
```

To display a help page on any command, use the `help` command. For example to get information on the `list` command, type:

```
GLUE> help list 
```


You can use command completion to view available fields and options, such as limiting or filtering data output. For example:

```
GLUE> list sequence
-l                   -o                   -p                   -s                   -w
```

### 2\. GLUE Modules

A significant amount of functionality in the command layer is provided via the "**module**" mechanism. The current release of the GLUE engine includes more than [40 module types](http://glue-tools.cvr.gla.ac.uk/#/moduleReference), all documented online. When a module is created, the associated commands for that module type become available.

Modules are stored as data objects, each containing a configuration document that modulates the operation of its commands. This flexibility allows module functionality to be customized for each project. For example, module commands can:

-   Work with or update the project dataset.
-   Operate on data obtained from the local file system or attached to incoming web requests.
-   Interface with external bioinformatics programs such as BLAST+.

Modules help adapt built-in functionality on a per-project basis, facilitating a wide range of operations.


### 3\. Navigating GLUE Projects

The GLUE console operates based on the mode path, which reflects the current position within the data model. Depending on your position in the data model, different commands become available.

-   **Entering Data Objects:** Move into a specific data object using the following syntax:

```
GLUE> project dengue module denv1MaxLikelihoodGenotyper
```

This command moves you into the `denv1MaxLikelihoodGenotyper` module, changing the mode path to:

```
Mode path: /project/dengue/module/denv1MaxLikelihoodGenotyper
```

-   **Exiting a Level:** To move up one level in the data model:

```
GLUE> exit
```

You will return to the previous level:

```
Mode path: /project/dengue
```

-   **Shortcut to Project or Root Levels:** To return directly to the project or root level:

```
GLUE> project-mode
Mode path: /project/dengue/

GLUE> root-mode
Mode path: /
```

### 4\. Executing Database Queries

Perform a query to list attributes of sequences, filtered by specific conditions.

For example, you can list data rows is table objects as follows:

-   **Core Table Query:**

```
GLUE> list sequence
```

-   **Custom Table Query:** To query a custom table like `isolate_data`:

```
GLUE> list custom-table-row isolate_data
```

For example, to list sequences from a specific source:

```
GLUE> project dengue list sequence sequenceID source.name serotype genotype major_lineage minor_lineage minor_sublineage -w "source.name = 'ncbi-nuccore-short'"
```

Example output:

```
+============+====================+==========+==========+===============+===============+==================+
| sequenceID |    source.name     | serotype | genotype | major_lineage | minor_lineage | minor_sublineage |
+============+====================+==========+==========+===============+===============+==================+
| A91810     | ncbi-nuccore-short | 2        | -        | -             | -             | -                |
| A91814     | ncbi-nuccore-short | 4        | 4II      | 4II_B         | -             | -                |
+============+====================+==========+==========+===============+===============+==================+
```

### 5\. Exporting Results

GLUE allows you to export query results in various formats such as TSV, CSV, and JSON:

-   **Setting the Output Format:** Before running queries, specify the desired output format. For instance, to export in TSV format:

```
GLUE> console set cmd-output-file-format tab
```

-   **Defining the Output File:** Specify the output file for the next command's results:

```
GLUE> console set next-cmd-output-file denv-genotypes-fragment-seqs.tsv
```

-   **Exporting Results:** After running the query, the results will be saved in the specified file (`denv-genotypes-fragment-seqs.tsv`), ready for analysis in spreadsheet software or scripting environments.

### 6\. Advanced Querying

GLUE offers flexibility in querying core and custom tables. You can filter, sort, and join data from various tables to retrieve meaningful insights:

-   **Filtering:** Use the `-w` (where) clause to filter results:

```
GLUE> list sequence -w "genotype = '1'"
```
-   **Sorting:** Add the `-sort` option to organize results by one or more columns.

-   **Joining Core and Custom Tables:** Custom tables extend the core schema, and their fields can be queried alongside core tables. For example, linking custom `isolate_data` with core sequence data:

```
GLUE> list sequence sequenceID isolate_data.country isolate_data.collection_year
```


