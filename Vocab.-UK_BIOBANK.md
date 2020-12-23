# UK Biobank

## Sources
[UK Biobank](https://www.ukbiobank.ac.uk/) is a large-scale biomedical database and research resource, containing in-depth genetic and health information from half a million UK participants.

### Transformation
The procedures for transforming Concepts from the source to the OMOP Standard Vocabularies can be found [on the OHDSI GitHub](https://github.com/OHDSI/Vocabulary-v5.0/tree/master/UK_Biobank).

### Concept Names
All Concepts are assigned the longest of all available names.

### Concept Code
{describe provenance and format of the concept codes} 

### Standard Concepts
All xyz codes are non-Standard which means that they are mapped to the respective Standard concepts defined by the vocabulary team. Technically, they have single (1-to-1) or several (1-to-many) "Maps to" relationships in the concept_relationship_table.

## Domains
For each Concept, the Domain is inferred from the SNOMED Concept it is mapped to. If a Source Concept is mapped to more than one target SNOMED Concept, a combination Domain is assigned. If a Concept has no mappings the Domain is inferred from its neighboring codes.

| Domain | Notes | 
| ----- | ----- |  
| Observation | |

## Concept Classes

| Class | Notes | 
| ----- | ----- |  
| Answer | |
| Category | |
| Precoordinated pair | |
| Question | |
| Value | |
| Variable | |