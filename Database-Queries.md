Querying the Database and Exporting Results
===========================================

This guide explains how to execute database queries in GLUE and export the results. We'll cover how to use the `list` command for core and custom tables, specify conditions with the `where` clause, and configure console output settings for exporting data.

1\. Listing Data Using the `list` Command
-----------------------------------------

The `list` command retrieves data from GLUE's core tables or custom tables defined within a project. The basic structure is as follows

```
list <tableName> <field1> <field2> ... [options]
```

### Example

In the Dengue-GLUE project, the following command lists the sequence ID, source name, and genotype of sequences from a specific source:

```
list sequence sequenceID source.name genotype -w "source.name = 'ncbi-nuccore-short'"
```

**Options for the `list` Command**:

-   `-w "<whereClause>"` : Applies filters (explained below).
-   `-p <pageSize>` : Defines how many results to display per page.
-   `-l <fetchLimit>` : Limits the total number of records fetched.
-   `-o <fetchOffset>` : Skips a number of records.
-   `-s <sortProperties>` : Sorts results by the specified field(s).

### Using the `where` Clause

The `where` clause specifies conditions to filter results. It must be enclosed in double quotes (`" "`). If filtering by a text field (e.g., `varchar` type), values must be enclosed in single quotes (`' '`), within the double-quoted clause.

#### Example:

To list sequences from the `ncbi-nuccore-short` source:

```
-w "source.name = 'ncbi-nuccore-short'"
```

### Command Completion for Table Fields

You can use command completion in the GLUE console to see the fields that can be listed. Type the `list` command followed by the table name, and press `Tab` for auto-completion of fields.


```
Mode path: /project/dengue
GLUE> list sequence 
-l                   -o                   -p                   -s                   -w                   format               gb_create_date       gb_serotype          gb_update_date       genotype             isolate_data         length               
m49_country          major_lineage        minor_lineage        minor_sublineage     pubmed_id            sequenceID           serotype             source.name          variation_present    
```

### Listing Custom Table Rows

Custom tables extend the core database schema to fit the needs of a specific project. Rows from these tables can be listed similarly to core tables.

For example, to list rows from the `isolate_data` custom table:

```
list custom-table-row isolate_data
```

You can also retrieve custom table rows when querying core tables, linking fields via a period (`.`):


```
list sequence sequenceID source.name isolate_data.country isolate_data.collection_year
```
> **Note:** Command completion does not list available custom table row fields when listing fields from core tables.

2\. Exporting Results
---------------------

GLUE allows you to export query results in various formats. You can set the output format and specify whether to export to a file or display results in the console.

### Configuring Console Output

Use the `console set` commands to adjust how output is handled. For example, you can set the output format for commands: