| Field    |   Required    |  Type | Description |
|----------|:-------------:|------:|------------:| 
| variant_annotation_id | Yes | integer | A unique  identifier for each Variant Annotation event. |
| variant_occurrence_id | Yes | integer | A foreign key identifier to the variant_occurrence table for  which the variant annotation is recorded. |
| annotation_database | No | integer | Database name used to annotate variant |
| variant_origin | No | integer | Germline or Somatic |
| affects_function | No | integer | Classification of variants based on the pathogeny. clinvar_significant id |
| allele_frequency | No | integer | Alternative allele frequency at each gene location based on  allele frequency reference (gnomad) |