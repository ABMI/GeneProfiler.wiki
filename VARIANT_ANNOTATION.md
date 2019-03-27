| Field    |   Required    |  Type | Description |
|----------|:-------------:|:------:|------------| 
| variant_annotation_id | Yes | integer | A unique identifier for each variant annotation event |
| variant_occurrence_id | Yes | integer | A foreign key identifier to the variant_occurrence table for which the variant annotation is recorded |
| anntation_field | Yes | varchar(MAX) | Categories or database name of annotation |
| value_as_string | No | varchar(MAX) | Annotation value as a data type of string |
| value_as_number | No | float | ANnotation value as a data type of number |