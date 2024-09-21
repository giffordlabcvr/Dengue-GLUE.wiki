Schema extensions are defined [here](https://github.com/giffordlabcvr/Dengue-GLUE/blob/main/glue/dengueSchemaExtensions.glue).

**Hepadnavirus-GLUE** extends GLUE's [**core schema**](http://glue-tools.cvr.gla.ac.uk/#/coreSchema) through the incorporation of additional fields in the sequence table, and a custom table: 'isolate_data'.

These schema extensions are defined [**here**](https://github.com/giffordlabcvr/Hepadnaviridae-GLUE/blob/master/glue/build/hepadnaSchemaExtensions.glue). 

The  'isolate_data' table is linked to the main 'sequence' table via the sequence ID field. It contains information pertaining to viral isolates, e.g., species sampled, date, and location of sample.

## Fields added to 'sequence' table

| Parameter          | Type      | Definition                                   |
|--------------------|-----------|----------------------------------------------|
| _full_name_         | VARCHAR   | Full name of the virus this sequence is derived from |
| _name_              | VARCHAR   | Abbreviated name of the virus this sequence is derived from |
| _gb_create_date_    | GenBank   | GenBank creation date of the sequence        |
| _gb_update_date_    | VARCHAR   | Date of most recent GenBank update  
| _length_            | INTEGER   | Length of the sequence                       |
| _pubmed_id_         | INTEGER   | PubMed ID of manuscript associated with sequence |
| _genus_             | VARCHAR   | Taxonomy - virus genus                       |
| _clade_             | VARCHAR   | Taxonomy - virus clade                       |

## Fields included in 'isolate_data' table

| Parameter          | Type      | Definition                                   |
|--------------------|-----------|----------------------------------------------|
| _isolate_name_      | VARCHAR   | Name of the virus isolate this sequence is derived from |
| _host_sci_name_     | VARCHAR   | Species (Latin binomial) virus was isolated from |
| _host_name_         | VARCHAR   | Species (common name) virus was isolated from          |
| _country_           | VARCHAR   | Country where virus was isolated             |
| _collection_year_   | INTEGER   | Year virus was isolated                      |
| _collection_month_  | VARCHAR   | Month virus was isolated                     |
| _collection_month_day_ | VARCHAR| Day of month virus was isolated              |
