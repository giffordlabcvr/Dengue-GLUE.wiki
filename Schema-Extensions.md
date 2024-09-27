Schema Extensions
-----------------

The [core GLUE schema](http://glue-tools.cvr.gla.ac.uk/#/coreSchema) is focused on organising virus nucleotide data. It is present in every GLUE project and forms the basis for the standard, built-in analysis functionality. However there are often auxiliary data items which are important for the analysis of sequence data. These additional, project-specific data objects may have highly structured relationships with each other and with objects in the core schema. The addition of such data into a project can enhance the value of the nucleotide data.

Auxilliary data in GLUE is captured within **schema extensions**. GLUE provides a powerful yet easy-to-use mechanism for extending the database schema on a per-project basis. New fields may be added to objects in the core schema. New custom tables (i.e. object types) may be added, with their own data fields. Finally, custom relational links may be added between any pair of tables in the schema. This is achieved using a small, simplified set of concepts and commands.

The [example GLUE project](http://glue-tools.cvr.gla.ac.uk/#/exampleProject) contains a schema extension which we will use for illustration. Firstly, various custom fields are added to the standard GLUE *Sequence* table. In addition *Sequences* may each be linked with a country of origin, which is defined as a custom object type. Countries are classified and grouped into geographical regions (also custom objects) based on the United Nations [M.49 system](https://unstats.un.org/unsd/methodology/m49/). This could be used for example to analyse sequence variation in association with global region of origin. The schema extension is shown in the Entity-Relationship diagram below.

[![](http://glue-tools.cvr.gla.ac.uk/images/exampleSchemaExtension.png)](http://glue-tools.cvr.gla.ac.uk/images/exampleSchemaExtension.png)

This is merely one example, schema extensions can be used to model a wide variety of data including:

-   The host species of the virus, for example grouped taxonomically
-   Patient-related data, for example sequences from the same patient collected at different dates
-   Associations between sequences which came from the same sample (e.g. different segments of a segmented virus)

The key aspects of schema extensions are covered below