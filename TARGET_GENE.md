| Field    |   Required    |  Type | Description |
|----------|:-------------:|:-----:|-------------| 
| target_gene_id | Yes | integer | A  system-generated unique identifier for each Target Region. |
| genomic_test_id | Yes | integer | A foreign key identifier to the platform, which contains the target region. The details of that platform are stored in the Platform_info table. |
| hgnc_id | Yes | varchar (MAX) | Gene ID that is given by HGNC nomenclature |
| hgnc_symbol | Yes | varchar (MAX) | GeneSymbolgivenbyHGNCnomenclauture |