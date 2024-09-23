Introduction to Using GLUE
==========================

### 1\. **The GLUE Engine and Command Layer**

The GLUE engine is a powerful software package that supports diverse virus sequence data resources.

Interaction with the engine is achieved through the **command layer**, which serves as the public interface. This command layer enables users to manipulate data, extend the project's data schema, and execute bioinformatics functions without directly depending on the internal Java implementation of the GLUE engine.

GLUE integrates with widely used bioinformatics software, including BLAST, RAXML, and MAFFT, enabling seamless interaction with established tools for sequence alignment and phylogenetic analysis. These integrations provide users with fine-grained control over both standard and custom bioinformatics workflows.

A GLUE project is essentially a virus-specific or analysis-specific dataset structured according to the GLUE data schema. Users develop these projects by collating and curating heterogeneous data, such as sequences, metadata, genome annotations, and phylogenetic trees, and then use command scripts to load and integrate this data within the GLUE database. Custom functionality can also be implemented, including methods for clade assignment, schema extensions, and user-defined analyses.

#### 2\. **Understanding Mode Path and Project Navigation**

When working in the GLUE console, the set of available commands is determined by your current **position in the data model**. This is shown in the **mode path**, displayed before each command prompt.

```
Mode path: /project/dengue
```

In this case, you're within the dengue virus project. Different commands will become available as you move through different sections of the data model.

#### 3\. Basic Navigation in GLUE

Navigating within the GLUE command line interface involves moving through different data objects and levels in the data model. Here are some basic commands to help you navigate effectively:

**Entering a Data Object:** You can move into a specific data object by referring to it on the command line - for example:

```
Mode path: /
GLUE> project dengue module denv1MaxLikelihoodGenotyper
OK
Mode path: /project/dengue/module/denv1MaxLikelihoodGenotyper
```

**Exiting to Move Up a Level:** To return to the previous level in the data model, type:

```
GLUE> exit
OK
Mode path: /project/dengue
```

**Short-cutting to Project Level:** If you want to quickly return to the project level, use:

```
GLUE> project-mode
OK
Mode path: /project/dengue/
```

**Short-cutting to Root Level:** To return to the root mode from any point, simply type:

```
GLUE> root-mode
OK
Mode path: /
```

#### 4\. **Working with Core and Custom Tables**

The core schema of GLUE provides a set of object types and relationships that are relevant to virus sequence data. However, you can also extend the schema with **custom tables** that are project-specific.

-   **Listing core table rows:** You can list records in core tables with commands like:


```
GLUE> list sequence
```

**Listing custom table rows:** Custom tables, such as `isolate_data`, extend the core schema and can be queried similarly:


```
GLUE> list custom-table-row isolate_data
```

**Linking core and custom tables:** Custom tables are often linked to core tables, and you can list fields from custom tables when querying core tables. For example:


```
GLUE> list sequence sequenceID isolate_data.country isolate_data.collection_year
```

#### 5\. **Command Structure and Usage**

Commands depend on the data model's position and offer structured interactions. You can use **command completion** to see available fields and options.

For example, when listing sequences, you may see:

```
GLUE> list sequence
-l                   -o                   -p                   -s                   -w
```

This shows options for limiting, offsetting, sorting, or filtering the data. Filters can be specified using the `--whereClause` option:

```
GLUE> list sequence -w "genotype = '1'"
```

Custom table rows can be linked to core tables using **period notation**, like `isolate_data.country`.

#### 6\. **Conclusion**

The command layer of the GLUE engine provides a flexible interface for navigating projects, working with both core and custom tables, and running bioinformatics analyses. By understanding the mode path and command structure, you can efficiently manage your project and extend its capabilities.


