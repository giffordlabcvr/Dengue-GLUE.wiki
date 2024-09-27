Schema Extensions
-----------------

GLUE's **[core schema](https://github.com/giffordlabcvr/Dengue-GLUE/wiki/Core-Schema)** is focused on organising virus nucleotide data. It is present in every GLUE project and forms the basis for the standard, built-in analysis functionality. However there are often auxiliary data items which are important for the analysis of sequence data. These additional, project-specific data objects may have highly structured relationships with each other and with objects in the core schema. The addition of such data into a project can enhance the value of the nucleotide data.

Auxilliary data in GLUE is captured within **schema extensions**. GLUE provides a powerful yet easy-to-use mechanism for extending the database schema on a per-project basis. New fields may be added to objects in the core schema. New custom tables (i.e. object types) may be added, with their own data fields. Finally, custom relational links may be added between any pair of tables in the schema. This is achieved using a small, simplified set of concepts and commands.

The **Dengue-GLUE** project contains a schema extension related which we will use for illustration. Firstly, various custom fields are added to the standard GLUE *Sequence* table. In addition *Sequences* may each be linked with a country of origin, which is defined as a custom object type. Countries are classified and grouped into geographical regions (also custom objects) based on the United Nations [M.49 system](https://unstats.un.org/unsd/methodology/m49/). This could be used for example to analyse sequence variation in association with global region of origin. The schema extension is shown in the Entity-Relationship diagram below.

![Dengue-GLUE schema extensions](./images/exampleSchemaExtension.png)

This is merely one example, schema extensions can be used to model a wide variety of data including:

-   The host species of the virus, for example grouped taxonomically
-   Patient-related data, for example sequences from the same patient collected at different dates
-   Associations between sequences which came from the same sample (e.g. different segments of a segmented virus)

The key aspects of schema extensions are covered below

1.  Defining custom tables and fields
2.  Populating custom tables and fields
3.  Querying custom tables and fields
4.  Defining custom relational links
5.  Source and destination link names
6.  Populating link targets
7.  Querying link targets
8.  Bulk population of schema extensions

### Defining custom tables and fields

The schema of a project is extended by executing commands in the [Schema mode](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_schema-project) for that project. In the example project build, all the commands which extend the schema are executed from the [exampleSchemaExtensions.glue](http://glue-tools.cvr.gla.ac.uk/exampleProject/glue/exampleSchemaExtensions.glue) file; with the M.49 extension commands delegated to the [m49SchemaExtension.glue](http://glue-tools.cvr.gla.ac.uk/exampleProject/glue/m49_countries/m49SchemaExtension.glue) file.

In [m49SchemaExtension.glue](http://glue-tools.cvr.gla.ac.uk/exampleProject/glue/m49_countries/m49SchemaExtension.glue), custom tables are introduced for regions, sub-regions, intermediate regions and countries as required by M.49, using the [create custom-table](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_schema-project/command/create_custom-table) command:

```
create custom-table m49_region
create custom-table m49_sub_region
create custom-table m49_intermediate_region
create custom-table m49_country

```

As a consequence, the example project can contain data objects belonging to any of these 4 custom types alongside standard GLUE object types such as *Sequences* and *Alignments*.

Rows within custom tables must always have an `id` defined when they are created. The `id` string for each row acts as the unique identifier for that row within the table. Additional fields may be defined for each custom object table, using the [create field](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_schema-project_table/command/create_field) command within the [Table mode](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_schema-project_table) for that table, so for example the `m49_country` custom table is fleshed out with various additional fields besides the mandatory `id` field:

```
# id of this table is the ISO-alpha 3 code
table m49_country
  create field m49_code INTEGER
  create field display_name VARCHAR 100
  create field full_name VARCHAR 100
  create field is_ldc BOOLEAN
  create field is_lldc BOOLEAN
  create field is_sids BOOLEAN
  # 'developed' or 'developing'
  create field development_status VARCHAR 20
  exit

```

Custom field definitions may also be added to many of the standard GLUE object types. This is done in exactly the same way: there is a [Table mode](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_schema-project_table) for each of the standard types which may be extended. Within the [exampleSchemaExtensions.glue](http://glue-tools.cvr.gla.ac.uk/exampleProject/glue/exampleSchemaExtensions.glue) file, the example project adds a number of custom fields to the *Sequence* table:

```
  table sequence
    # fields with name gb_... are standard GenBank fields
    create field gb_gi_number VARCHAR
    create field gb_primary_accession VARCHAR
    create field gb_accession_version VARCHAR
    create field gb_locus VARCHAR
    create field gb_organism VARCHAR
    create field gb_create_date DATE
    create field gb_update_date DATE
    create field gb_taxonomy VARCHAR 200
    create field gb_pubmed_id VARCHAR

    create field length INTEGER
    create field isolate VARCHAR
    create field host_species VARCHAR 200
    create field genotype VARCHAR 10
    create field subtype VARCHAR 10
    exit

```

### Populating custom tables and fields

Once custom object types and fields have been defined in a GLUE project, they may be populated with concrete data. Conceptually, the simplest way to do this is to use fine-grained GLUE commands to access the fields and tables. For example to add a new country "Ruritania" (ISO code RUR) to the `m49_country` table, first use the [create custom-table-row](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project/command/create_custom-table-row) command:

```
Mode path: /
GLUE> project example
OK
Mode path: /project/example
GLUE> create custom-table-row m49_country RUR
OK
(1 CustomTableObject_example_m49_country created)
Mode path: /project/example
GLUE>
```

We can then enter the [custom object mode](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project_custom-table-row) for this object, and populate its fields using [set field](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project_custom-table-row/command/set_field).

```
GLUE> custom-table-row m49_country RUR
OK
Mode path: /project/example/custom-table-row/m49_country/RUR
GLUE> set field full_name 'Kingdom of Ruritania'
OK
(1 CustomTableObject_example_m49_country updated)
Mode path: /project/example/custom-table-row/m49_country/RUR
GLUE> set field m49_code 998
OK
(1 CustomTableObject_example_m49_country updated)
Mode path: /project/example/custom-table-row/m49_country/RUR
GLUE> set field display_name Ruritania
OK
(1 CustomTableObject_example_m49_country updated)
Mode path: /project/example/custom-table-row/m49_country/RUR
GLUE> set field development_status developed
OK
(1 CustomTableObject_example_m49_country updated)
Mode path: /project/example/custom-table-row/m49_country/RUR
GLUE>
```

### Querying custom tables and fields

We can query the property values of the custom object representing Ruritania, created in the previous section, using the [show property](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project_custom-table-row/command/show_property) and [list property](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project_custom-table-row/command/list_property) commands in custom object mode:

```
Mode path: /project/example/custom-table-row/m49_country/RUR
GLUE> show property development_status
propertyValueResult
  property: development_status
  value: developed
Mode path: /project/example/custom-table-row/m49_country/RUR
GLUE> list property
+=========================+======================+
|        property         |        value         |
+=========================+======================+
| id                      | RUR                  |
| development_status      | developed            |
| display_name            | Ruritania            |
| full_name               | Kingdom of Ruritania |
| is_ldc                  | -                    |
| is_lldc                 | -                    |
| is_sids                 | -                    |
| m49_code                | 998                  |
| m49_intermediate_region | -                    |
| m49_region              | -                    |
| m49_sub_region          | -                    |
+=========================+======================+

```

Back in project mode, we can use the [list custom-table-row](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project/command/list_custom-table-row) command to list custom objects such as the M.49 sub regions. By default only the IDs of the custom objects will be shown. However as with other "list" commands, you can configure the columns in the result, in this case we select the ID and two other columns.

```
Mode path: /project/example
GLUE> list custom-table-row m49_sub_region id m49_code display_name
+=================================+==========+=================================+
|               id                | m49_code |          display_name           |
+=================================+==========+=================================+
| australia_and_new_zealand       | 53       | Australia and New Zealand       |
| central_asia                    | 143      | Central Asia                    |
| eastern_asia                    | 30       | Eastern Asia                    |
| eastern_europe                  | 151      | Eastern Europe                  |
| latin_america_and_the_caribbean | 419      | Latin America and the Caribbean |
| melanesia                       | 54       | Melanesia                       |
| micronesia                      | 57       | Micronesia                      |
| northern_africa                 | 15       | Northern Africa                 |
| northern_america                | 21       | Northern America                |
| northern_europe                 | 154      | Northern Europe                 |
| polynesia                       | 61       | Polynesia                       |
| southern_asia                   | 34       | Southern Asia                   |
| southern_europe                 | 39       | Southern Europe                 |
| south_eastern_asia              | 35       | South-eastern Asia              |
| sub_saharan_africa              | 202      | Sub-Saharan Africa              |
| western_asia                    | 145      | Western Asia                    |
| western_europe                  | 155      | Western Europe                  |
+=================================+==========+=================================+
CustomTableObject_example_m49_sub_regions found: 17

```

### Defining custom relational links

A country in the M.49 system is associated with a single sub-region, but a sub-region may contain many countries. A *Sequence* is associated with a single country of origin but a country is associated with many *Sequences*. These relationships can be very useful when analysing data. In GLUE, such relationships are modelled by introducing **relational links** into the schema extension, using the [create link](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_schema-project/command/create_link) command. The example project adds a single link in the [exampleSchemaExtensions.glue](http://glue-tools.cvr.gla.ac.uk/exampleProject/glue/exampleSchemaExtensions.glue) file:

```
  # each sequence may be associated with a country
  create link sequence m49_country -m MANY_TO_ONE

```

It also adds several other links in the [m49SchemaExtension.glue](http://glue-tools.cvr.gla.ac.uk/exampleProject/glue/m49_countries/m49SchemaExtension.glue) file:

```
create link m49_country m49_region --multiplicity MANY_TO_ONE
create link m49_country m49_sub_region --multiplicity MANY_TO_ONE
create link m49_country m49_intermediate_region --multiplicity MANY_TO_ONE
create link m49_intermediate_region m49_sub_region --multiplicity MANY_TO_ONE
create link m49_sub_region m49_region --multiplicity MANY_TO_ONE

```

Notice how each of these commands corresponds to one of the association lines in the entity-relationship diagram for the schema extension. Each command names two tables, so that objects in the first table (the "source" table) may be associated with objects in the second table (the "destination" table).

The `--multiplicity` option can be used to specify a multiplicity of `ONE_TO_ONE` (the default), `MANY_TO_ONE` or `ONE_TO_MANY`.

In this command for example, many objects in the source table `m49_sub_region` may be associated with a single object in the destination table `m49_region`:

```
create link m49_sub_region m49_region --multiplicity MANY_TO_ONE

```

### Source and destination link names

The [list link](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_schema-project/command/list_link) command lists all the relational links in the example project:

```
Mode path: /schema-project/example
GLUE> list link
+========================+=========================+=========================+=========================+==============+
|      srcTableName      |       srcLinkName       |      destTableName      |      destLinkName       | multiplicity |
+========================+=========================+=========================+=========================+==============+
|sequence                | m49_country             | m49_country             | sequence                | MANY_TO_ONE  |
|m49_country             | m49_intermediate_region | m49_intermediate_region | m49_country             | MANY_TO_ONE  |
|m49_country             | m49_region              | m49_region              | m49_country             | MANY_TO_ONE  |
|m49_sub_region          | m49_region              | m49_region              | m49_sub_region          | MANY_TO_ONE  |
|m49_country             | m49_sub_region          | m49_sub_region          | m49_country             | MANY_TO_ONE  |
|m49_intermediate_region | m49_sub_region          | m49_sub_region          | m49_intermediate_region | MANY_TO_ONE  |
+========================+=========================+=========================+=========================+==============+
Links found: 6
```

In the above command output we can see that as well as source and destination tables, each link also has a `srcLinkName` and a `destLinkName`. The source link name defines **how the link is referenced by an object in the source table**, and similarly the destination link name defines how it is referenced by a destination table object. The default `srcLinkName` is the destination table name and vice versa.

Link names can be useful in "where clause" filters supplied to GLUE command arguments, for example:

```
Mode path: /project/example
GLUE> list sequence --whereClause "m49_country.m49_region.id = 'europe'" sequenceID m49_country.display_name
+============+==========================+
| sequenceID | m49_country.display_name |
+============+==========================+
| FJ705359   | Germany                  |
| FJ998015   | Germany                  |
| JQ013791   | France                   |
| KP294371   | Germany                  |
+============+==========================+
Sequences found: 4
```

The [list sequence](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project/command/list_sequence) command selects *Sequence* objects. The *Sequence* table is linked to the M.49 countries table by a link named `m49_country` by the *Sequence* table (this is the default `sourceLinkName` given the destination table). The M.49 countries table links to the M.49 regions table by a link it references as `m49_region`. So this allows us to use the property path `m49_country.m49_region.id` to traverse from each *Sequence* object, first to its country of origin, and then to the region, and finally to the ID of that region. Property paths are discussed in more detail in the section on [querying the GLUE database](http://glue-tools.cvr.gla.ac.uk/#/queryingGlue).

While source and destination link name defaults are based on table names, they may be configured in the [create link](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_schema-project/command/create_link) command which creates the link. This allows links from a table to itself or multiple links between the same two tables. For example a `transmission_event` object representing the transmission of a viral infection between distinct individuals would have two associations to the `patient` object table, representing the donor and recipient of the infection, using the GLUE commands below.

[![](http://glue-tools.cvr.gla.ac.uk/images/srcDestLinkNames.png)](http://glue-tools.cvr.gla.ac.uk/images/srcDestLinkNames.png)

```
create link transmission_event --srcLinkName donor patient --destLinkName events_where_donor --multiplicity MANY_TO_ONE
create link transmission_event --srcLinkName recipient patient --destLinkName events_where_recipient --multiplicity MANY_TO_ONE

```

### Populating link targets

Once a link has been defined, objects in the project database may be associated via the link. There are fine-grained GLUE commands in [custom object mode](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project_custom-table-row) for manipulating these associations. The [set link-target](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project_custom-table-row/command/set_link-target) command can be used to set the object on the "ONE" end of a link. So for example we can use it to associate our new country Ruritania with the Eastern Europe sub-region:

```
Mode path: /project/example
GLUE> custom-table-row m49_country RUR
OK
Mode path: /project/example/custom-table-row/m49_country/RUR
GLUE> set link-target m49_sub_region custom-table-row/m49_sub_region/eastern_europe
OK
(1 CustomTableObject_example_m49_country updated)

```

GLUE does not enforce any minimum multiplicity on custom link targets, this is left to the project developer. So in our example, GLUE allows country Ruritania to have no sub region object associated and we can undo the association using the [unset link-target](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project_custom-table-row/command/unset_link-target) command:

```
Mode path: /project/example/custom-table-row/m49_country/RUR
GLUE> unset link-target m49_sub_region
OK
(1 CustomTableObject_example_m49_country updated)

```

We can use the [add link-target](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project_custom-table-row/command/add_link-target) command to add an object to the set of targets on the "MANY" end of a link. So, we can add the same association as before but this time from the other end of the link. We perform this change in the command mode associated with the Eastern Europe sub region:

```
Mode path: /project/example
GLUE> custom-table-row m49_sub_region eastern_europe
OK
Mode path: /project/example/custom-table-row/m49_sub_region/eastern_europe
GLUE> add link-target m49_country custom-table-row/m49_country/RUR
OK
(1 CustomTableObject_example_m49_sub_region updated)

```

### Querying link targets

The target on the "ONE" end of a link can be shown using the [show property](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project_custom-table-row/command/show_property) command:

```
Mode path: /project/example/custom-table-row/m49_country/RUR
GLUE> show property m49_sub_region
propertyValueResult
  property: m49_sub_region
  value: custom-table-row/m49_sub_region/eastern_europe

```

The set of targets on the "MANY" end of a link can be shown using the [list link-target](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project_custom-table-row/command/list_link-target) command:

```
Mode path: /project/example/custom-table-row/m49_sub_region/eastern_europe
GLUE> list link-target m49_country id display_name
+=====+==============+
| id  | display_name |
+=====+==============+
| BGR | Bulgaria     |
| BLR | Belarus      |
| CZE | Czechia      |
| HUN | Hungary      |
| MDA | Moldova      |
| POL | Poland       |
| ROU | Romania      |
| RUR | Ruritania    |
| RUS | Russia       |
| SVK | Slovakia     |
| UKR | Ukraine      |
+=====+==============+
CustomTableObject_example_m49_countrys found: 11
```

A similar result can be produced using the [list custom-table-row](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project/command/list_custom-table-row) command with the appropriate `--whereClause` (see the section on [querying the GLUE database](http://glue-tools.cvr.gla.ac.uk/#/queryingGlue) for more information on "where clauses"):

```
Mode path: /project/example
GLUE> list custom-table-row m49_country --whereClause "m49_sub_region.id = 'eastern_europe'" id display_name

```

### Bulk population of schema extensions

The fine-grained commands in [custom object mode](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project_custom-table-row) are useful for illustration and testing. At a practical level, it is often more convenient to populate field values and link targets in bulk, using various methods. The [multi-set field](http://glue-tools.cvr.gla.ac.uk/#/commandModes/commandMode/root_project/command/multi-set_field) command sets a field to the same value across groups of objects of the same type, the group can be selected using the appropriate `whereClause`.

Field values and link targets of the *Sequence* table can be populated from GenBank XML format using the [genbankXmlPopulator](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/genbankXmlPopulator) module type and from tabular data using the [textFilePopulator](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/textFilePopulator) module type.

The GLUE [scripting layer](http://glue-tools.cvr.gla.ac.uk/#/scriptingLayer) gives a high level of flexibility for populating any part of a schema extension, by invoking fine-grained GLUE commands from a JavaScript program. The example project uses various JavaScript programs to populate the M.49 schema extension objects, field values and link targets. For example, the program below is used to populate the `m49_sub_region` table by first reading in a tabular data file, and then executing the relevant fine-grained GLUE commands.

```
var subRegions;
glue.inMode("module/exampleTabularUtilityCsv", function() {
	subRegions = glue.tableToObjects(glue.command(["load-tabular", "tabular/m49_countries/m49_sub_regions.csv"]));
});
_.each(subRegions, function(subRegion) {
	var subRegionName = subRegion["Sub-region Name"].trim();
	var subRegionId = subRegionName.toLowerCase().replace(/[ -]/g, "_");
	var m49Code = subRegion["Sub-region Code"].trim();
	var regionName = subRegion["Region Name"].trim();
	var regionId = regionName.toLowerCase();
	glue.command(["create", "custom-table-row", "m49_sub_region", subRegionId]);
	glue.inMode("custom-table-row/m49_sub_region/"+subRegionId, function() {
		glue.command(["set", "field", "display_name", subRegionName]);
		glue.command(["set", "field", "m49_code", m49Code]);
		glue.command(["set", "link-target", "m49_region", "custom-table-row/m49_region/"+regionId]);
	});
});

```

* * * * *