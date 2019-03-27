| Field    |   Required    |  Type | Description |
|----------|:-------------:|:-----:|-------------| 
| target_gene_id | Yes | integer | A system-generated unique identifier for each target region |
| genomic_test_id | Yes | integer | A foreign key identifier to the platform containing the target region. The details of that platform are stored in the Platform_info table |
| hgnc_id | Yes | varchar(50) | Gene ID based on HGNC nomenclature |
| hgnc_symbol | Yes | varchar(50) | Gene Symbol given by HGNC nomenclature |